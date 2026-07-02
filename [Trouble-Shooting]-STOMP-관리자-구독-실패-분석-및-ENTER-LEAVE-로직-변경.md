## 1. 배경

* 이번 프로젝트에서 STOMP 기반 실시간 채팅을 구현했다.
* 채팅 참여자는 고객(MEMBER)과 관리자(ADMIN) 두 종류가 있으며, 관리자는 WAITING 상태인 CS 채팅방에 배정되는 구조다.
* STOMP 연결 흐름은 CONNECT → SUBSCRIBE → SEND 순서로 진행되며, SUBSCRIBE 시점에 채팅방 참여 여부를 검증하도록 `StompChannelInterceptor`를 구현했다.

---

## 2. 문제 상황

* 관리자가 CS 채팅방에 접속할 때 STOMP 연결이 실패했다.

```
ERROR content-length:0
message:Failed to send message to ExecutorSubscribableChannel[clientInboundChannel]
Whoops! Lost connection to http://localhost:8080/ws-chat
```

* `StompChannelInterceptor`의 SUBSCRIBE 검증 로직은 다음과 같다.

```java
if (!chatMemberRepository.existsByChatRoomIdAndMemberId(roomId, memberId)) {
    throw new IllegalArgumentException("채팅방 구독 권한이 없습니다.");
}
```

* 처음에는 관리자 role이면 SUBSCRIBE를 허용하도록 인터셉터에 예외 처리를 추가해야 하는 문제로 판단했다.

---

## 3. 원인 분석

* 관리자가 아직 `ChatMember`에 추가되지 않은 상태에서 SUBSCRIBE를 시도했기 때문이었다.
* 관리자를 `ChatMember`에 추가하는 시점은 REST API `POST /api/admin/chat/rooms/cs/{roomId}/enter` 호출 시점이다.
* 즉 코드 버그가 아니라 **API 호출 순서 문제**였다.

| 잘못된 순서 | 올바른 순서 |
|---|---|
| STOMP SUBSCRIBE → REST 입장 API | REST 입장 API → STOMP SUBSCRIBE |

* REST 입장 API를 먼저 호출하면 `ChatMember`에 관리자가 추가되고, 이후 SUBSCRIBE 시 `existsByChatRoomIdAndMemberId()` 가 true를 반환하여 자연스럽게 통과된다.

---

## 4. 추가 고민 — ENTER/LEAVE 메시지가 필요한가?

* 원인을 파악하고 나서 ENTER 메시지 자체의 필요성에 대해 다시 고민했다.
* 기존 구현은 STOMP CONNECT 후 클라이언트가 ENTER 메시지를 별도로 전송해야 입장 시스템 메시지가 브로드캐스트되는 구조였다.
* 하지만 당근마켓을 참고했을 때 "OOO님이 입장했습니다" 같은 메시지 없이 채팅창이 바로 열리고 메시지를 주고받는 방식을 사용하고 있었다.
* 거래가 완료된 이후에도 문제가 생기면 상대방과 채팅이 가능해야 하고, 채팅방은 나가기 없이 항상 유지되는 구조가 더 자연스럽다고 판단했다.

---

## 5. 해결 방법

**① API 호출 순서를 API 명세에 명시**

```
1. REST  POST /api/admin/chat/rooms/cs/{roomId}/enter  →  ChatMember 추가, IN_PROGRESS 전이
2. STOMP SUBSCRIBE /sub/chat/rooms/{roomId}             →  참여자 검증 통과
3. STOMP SEND TALK                                      →  메시지 전송
```

**② ENTER/LEAVE 메시지 제거**

* `MessageType`에서 `ENTER`, `LEAVE` 제거 → `TALK`, `SYSTEM`만 유지
* `ChatMessage.createEnter()`, `createLeave()` 제거
* `StompService.enterRoom()`, `leaveRoom()` 제거
* `StompController`에서 ENTER/LEAVE case 제거

**③ 관련 클래스 제거**

* ENTER/LEAVE 제거로 비정상 종료 시 퇴장 처리가 불필요해짐
* `WebSocketEventListener`, `StompSessionRegistry` 전체 삭제

---

## 6. 결과

* 관리자가 REST 입장 API → STOMP SUBSCRIBE 순서를 지키면 연결이 정상 동작한다.
* 인터셉터에 관리자 예외 처리를 추가하지 않아도 되어 보안 구멍 없이 해결됐다.
* ENTER/LEAVE 제거로 클라이언트는 TALK 메시지만 전송하면 되는 단순한 구조가 됐다.
* `WebSocketEventListener`, `StompSessionRegistry` 제거로 불필요한 코드가 사라졌다.

---

## 7. 배운 점

* 에러 메시지만 보고 코드 문제라고 단정짓지 않고, **API 호출 흐름 전체를 먼저 분석하는 것이 중요하다.**
* 기능을 추가하기 전에 "이 기능이 정말 필요한가?"를 먼저 질문하면 오히려 코드가 단순해지는 경우가 있다.