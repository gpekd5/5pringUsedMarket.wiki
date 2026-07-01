# 트러블슈팅: DB 상태 변경 후 클라이언트 화면 실시간 미반영 문제

## 1. 배경

채팅 기능은 REST API와 WebSocket(STOMP) 두 채널을 함께 사용한다.

읽음 처리, CS 상태 변경, 관리자 입장은 모두 REST API로 처리되며 DB 상태를 변경한다.
그런데 이 변경 사항이 **이미 채팅방에 접속 중인 상대방 화면에 실시간으로 반영되어야 하는 요구사항**이 있었다.

예를 들어 카카오톡에서 상대방이 채팅방에 들어오면 내가 보낸 메시지의 `1` 표시가 즉시 사라지는 것처럼, 서버 상태 변경이 WebSocket을 통해 클라이언트에 즉시 전달되어야 했다.

---

## 2. 문제 상황

세 가지 케이스에서 공통으로 같은 문제가 발생했다.

| 케이스 | DB 변경 | 실시간 반영 여부 |
|--------|---------|----------------|
| 읽음 처리 | unreadCount = 0 | ❌ 새로고침 전까지 `1` 유지 |
| CS 상태 변경 | csStatus 갱신 | ⚠️ 텍스트 메시지만 전달, 상태값 없음 |
| 관리자 입장 | csStatus = IN_PROGRESS | ❌ 고객에게 아무것도 전달되지 않음 |

### 케이스 1 — 읽음 처리

`PATCH /read` 호출 시 DB의 `unreadCount`는 0이 되지만, 이미 채팅방에 접속 중인 상대방 화면의 `1` 표시는 새로고침 전까지 사라지지 않았다.

### 케이스 2 — CS 상태 변경

관리자가 CS 문의를 `COMPLETED`로 변경하면 고객 화면의 입력창이 비활성화되어야 한다.
시스템 메시지는 브로드캐스트되고 있었지만 `csStatus` 값 없이 텍스트만 전달되어, 클라이언트가 UI를 전환하려면 텍스트를 직접 파싱하거나 REST API를 추가 호출해야 했다.

### 케이스 3 — 관리자 입장

관리자가 CS 채팅방에 입장하면 고객 화면에 "상담사가 연결되었습니다." 메시지가 실시간으로 표시되어야 한다.
그러나 `adminEnterCsRoom()`은 `csStatus`를 변경하기만 할 뿐, 시스템 메시지 저장도 없고 브로드캐스트도 없었다.

---

## 3. 원인 분석

세 케이스 모두 **DB 상태는 변경했지만 WebSocket으로 이벤트를 발행하지 않은 것**이 원인이었다.

WebSocket은 HTTP와 달리 서버가 능동적으로 이벤트를 발행해야 클라이언트가 수신할 수 있다.
REST API로 상태를 바꾸고 별도 이벤트를 발행하지 않으면 클라이언트는 변경 사실을 알 수 없다.

```
상태 변경 → DB 갱신 → 끝  ← 클라이언트에게 전달되는 것이 없음
```

케이스별로 구체적인 원인 코드를 보면 아래와 같다.

```java
// 케이스 1 — ChatService.markAsRead()
chatMember.resetUnreadCount();
// publish 없음 ❌

// 케이스 2 — AdminChatService.changeCsStatus()
chatRedisPublisher.publish(roomId, ChatMessageBroadcast.from(systemMessage));
// csStatus 값이 포함되지 않음 ❌

// 케이스 3 — AdminChatService.adminEnterCsRoom()
room.changeCsStatus(CsStatus.IN_PROGRESS);
return new AdminEnterResponse(...);
// 시스템 메시지 저장 없음, publish 없음 ❌
```

---

## 4. 해결 방법

공통 해결 원칙은 **DB 상태 변경 후 Redis Pub/Sub으로 이벤트를 발행**하는 것이다.

이미 메시지 브로드캐스트에 Redis Pub/Sub이 구성되어 있어, 기존 채널(`chat-room:{roomId}`)에 `type` 필드만 구분해 흘려보내는 방식으로 세 케이스를 모두 해결했다. 별도 채널 추가나 인프라 변경이 필요하지 않았다.

### 케이스 1 — 읽음 처리

`type: "READ"` 이벤트를 발행한다. 클라이언트는 `senderId`를 기준으로 해당 메시지의 `1` 표시를 제거한다.

```java
// ChatService.markAsRead() — 수정 후
chatMember.resetUnreadCount();
chatRedisPublisher.publish(roomId, ChatMessageBroadcast.readEvent(roomId, memberId)); // ✅
```

### 케이스 2 — CS 상태 변경

`ChatMessageBroadcast`에 `csStatus` 필드를 추가하고 상태값을 포함해 발행한다.

```java
// AdminChatService.changeCsStatus() — 수정 후
chatRedisPublisher.publish(roomId, ChatMessageBroadcast.csStatusEvent(systemMessage, newStatus.name())); // ✅
// → { type: "SYSTEM", content: "...", csStatus: "COMPLETED" }
```

클라이언트는 `csStatus` 값으로 UI를 전환한다.

```
csStatus: "IN_PROGRESS" → "상담 중" 표시
csStatus: "COMPLETED"   → 입력창 비활성화, 문의 종료 UI
csStatus: null          → 일반 시스템 메시지 (UI 변경 없음)
```

### 케이스 3 — 관리자 입장

서버에서 직접 시스템 메시지를 저장하고 브로드캐스트한다.

```java
// AdminChatService.adminEnterCsRoom() — 수정 후
room.changeCsStatus(CsStatus.IN_PROGRESS);

ChatMessage systemMessage = chatMessageRepository.save(
    ChatMessage.createSystem(room, "상담사가 연결되었습니다.")
);
room.updateLastMessage(systemMessage.getContent(), systemMessage.getCreatedAt());
chatRedisPublisher.publish(roomId,
    ChatMessageBroadcast.csStatusEvent(systemMessage, CsStatus.IN_PROGRESS.name())); // ✅
```

시스템 메시지를 DB에 저장하므로 오프라인 고객도 나중에 채팅 내역에서 확인할 수 있다.

---

## 5. 적용 결과

| 이벤트 | type | 추가 필드 | 클라이언트 처리 |
|--------|------|-----------|----------------|
| 일반 메시지 | `TALK` | — | 메시지 렌더링 |
| 읽음 처리 | `READ` | `senderId` | 해당 멤버 메시지의 `1` 제거 |
| CS 상태 변경 | `SYSTEM` | `csStatus` | UI 상태 전환 |
| 관리자 입장 | `SYSTEM` | `csStatus: "IN_PROGRESS"` | "상담 중" UI + 시스템 메시지 표시 |

---

## 6. 정리

REST API로 상태를 변경하는 로직에서는 DB 갱신만으로 끝내는 것이 아니라, **접속 중인 클라이언트에게 변경 사실을 전달하는 이벤트 발행까지 세트로 고려해야 한다.**

특히 WebSocket 기반 실시간 서비스에서는 "DB에 저장됐으니 클라이언트도 알겠지"가 아니라, "DB를 바꿨으면 WebSocket으로도 알려야 한다"는 관점이 필요하다.

---

## 관련 파일

- [`chat/service/ChatService.java`](../src/main/java/com/example/fivespringusedmarket/chat/service/ChatService.java) — `markAsRead()` 수정
- [`chat/service/AdminChatService.java`](../src/main/java/com/example/fivespringusedmarket/chat/service/AdminChatService.java) — `changeCsStatus()`, `adminEnterCsRoom()` 수정
- [`chat/dto/response/ChatMessageBroadcast.java`](../src/main/java/com/example/fivespringusedmarket/chat/dto/response/ChatMessageBroadcast.java) — `csStatus` 필드 추가, `csStatusEvent()` / `readEvent()` 팩토리 메서드
- [`chat/redis/ChatRedisPublisher.java`](../src/main/java/com/example/fivespringusedmarket/chat/redis/ChatRedisPublisher.java) — 이벤트 발행
- [`chat/redis/ChatRedisSubscriber.java`](../src/main/java/com/example/fivespringusedmarket/chat/redis/ChatRedisSubscriber.java) — 브로드캐스트 수신
