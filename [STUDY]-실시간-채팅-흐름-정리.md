# 실시간 채팅 흐름 (5pringUsedMarket)

## 전체 구조

```
클라이언트
  │
  ├── HTTP REST API (ChatController)
  │     채팅방 생성/조회, 메시지 내역, 읽음 처리
  │
  └── WebSocket + STOMP (StompController)
        실시간 메시지 송수신
              │
              ├── 송신: /pub/chat/rooms/{roomId}/messages
              └── 수신: /sub/chat/rooms/{roomId}
                          ↕ Redis Pub/Sub (다중 서버 브로드캐스트)
```

---

## 1단계 — 채팅방 입장 전 (HTTP)

### 채팅방 생성 또는 조회

구매자가 상품 상세 페이지에서 "채팅하기"를 누르면 REST API를 호출한다.

```
POST /api/chat/rooms/trade
Body: { "productId": 101 }
```

```java
// ChatService.findOrCreateTradeRoom()
Optional<ChatRoom> existingRoom =
    chatRoomRepository.findTradeChatRoom(buyerId, seller.getId(), product.getId());

if (existingRoom.isPresent()) {
    return TradeChatRoomCreateResponse.of(existingRoom.get(), ...);  // 기존 방 반환
}

// 신규 생성
ChatRoom room = chatRoomRepository.save(ChatRoom.createTradeRoom(product));
chatMemberRepository.save(ChatMember.create(room, buyer, ChatMemberRole.MEMBER));
chatMemberRepository.save(ChatMember.create(room, seller, ChatMemberRole.MEMBER));
```

- 같은 상품에 대해 구매자-판매자 간 채팅방이 이미 있으면 **기존 방 ID를 반환**한다 (중복 생성 방지)
- 신규 생성 시 구매자·판매자 두 명을 `chat_member`에 동시 등록한다

응답으로 받은 `roomId`를 이후 WebSocket 연결과 메시지 조회에 사용한다.

---

### 이전 메시지 내역 조회 (커서 기반 페이징)

채팅 화면에 진입하면 과거 메시지를 불러온다.

```
GET /api/chat/rooms/{roomId}/messages?size=20
GET /api/chat/rooms/{roomId}/messages?lastMessageId=500&size=20  ← 다음 페이지
```

```java
// ChatService.getMessages()
List<ChatMessage> fetched =
    chatMessageRepository.findMessagesByCursor(roomId, lastMessageId, PageRequest.of(0, size + 1));

// size+1개 조회 → hasNext 판단 → 실제로는 size개만 반환
boolean hasNext = fetched.size() > size;
```

- `OFFSET` 방식 대신 **커서(lastMessageId) 기반 페이징** — 메시지가 많아도 성능 저하 없음
- DB에서 최신순(DESC)으로 가져온 뒤 뒤집어서 오래된 순(ASC)으로 반환

---

## 2단계 — WebSocket 연결 (STOMP CONNECT)

```
클라이언트 → STOMP CONNECT
  Header: Authorization: Bearer {accessToken}
```

```java
// StompChannelInterceptor — CONNECT 분기
jwtUtil.isValidToken(token);                            // JWT 유효성 검사
if (accessTokenBlacklistRepository.exists(token)) {    // 로그아웃 토큰 차단
    throw new IllegalArgumentException("로그아웃된 토큰");
}
AuthMember authMember = jwtUtil.extractAuthMember(token);
accessor.setUser(new StompPrincipal(String.valueOf(authMember.memberId())));
// 이후 모든 STOMP 프레임에서 principal.getName() = memberId
```

- HTTP 필터는 WebSocket 연결 업그레이드 이후에는 동작하지 않는다
- STOMP CONNECT 시점에 `ChannelInterceptor`에서 JWT를 직접 검증한다
- 검증된 `memberId`를 `Principal`로 세션에 저장해 이후 프레임에서 재사용한다

---

## 3단계 — 채팅방 구독 (STOMP SUBSCRIBE)

```
클라이언트 → STOMP SUBSCRIBE /sub/chat/rooms/{roomId}
```

```java
// StompChannelInterceptor — SUBSCRIBE 분기
Long roomId = parseRoomId(destination);
Long memberId = Long.parseLong(accessor.getUser().getName());

if (!chatMemberRepository.existsByChatRoomIdAndMemberId(roomId, memberId)) {
    throw new IllegalArgumentException("채팅방 구독 권한이 없습니다.");
}
```

- `chat_member` 테이블 조회로 해당 채팅방 참여자인지 검증한다
- 검증 실패 시 STOMP ERROR 프레임 반환 후 연결 종료
- CONNECT(인증)와 SUBSCRIBE(인가)를 분리하여 **타인의 채팅방 무단 구독을 방지**한다

---

## 4단계 — 메시지 전송 (STOMP SEND)

```
클라이언트 → STOMP SEND /pub/chat/rooms/{roomId}/messages
Body: { "type": "TALK", "content": "안녕하세요" }
```

```java
// StompController.handleMessage()
Long memberId = Long.parseLong(principal.getName());  // CONNECT에서 설정한 Principal

ChatMessageBroadcast broadcast = switch (request.type()) {
    case TALK   -> stompService.sendMessage(roomId, memberId, request);
    case SYSTEM -> throw new CustomException(ErrorCode.INVALID_MESSAGE_TYPE);
};

chatRedisPublisher.publish(roomId, broadcast);
```

### StompService.sendMessage() 내부 처리

```java
// 1. 채팅방 존재 확인
ChatRoom room = chatRoomCommonMethod.getChatRoomOrThrow(roomId);

// 2. 참여자 여부 재검증 (SUBSCRIBE 이후 퇴장 가능성 대비)
chatRoomCommonMethod.validateChatMember(roomId, senderId);

// 3. COMPLETED 상태 CS 방은 전송 불가
if (room.getType() == ChatRoomType.CS && room.getCsStatus() == CsStatus.COMPLETED) {
    throw new CustomException(ErrorCode.CHAT_COMPLETED);
}

// 4. 메시지 DB 저장
ChatMessage message = chatMessageRepository.save(
    ChatMessage.createTalk(room, sender, request.content()));

// 5. 채팅방 목록 정렬 기준 갱신 (lastMessageContent, lastMessageAt)
room.updateLastMessage(message.getContent(), message.getCreatedAt());

// 6. 상대방 unreadCount +1
chatMemberRepository.findByChatRoomIdWithMember(roomId).stream()
    .filter(cm -> !cm.getMember().getId().equals(senderId))
    .findFirst()
    .ifPresent(ChatMember::incrementUnreadCount);
```

---

## 5단계 — Redis Pub/Sub 브로드캐스트

### 발행 (ChatRedisPublisher)

```java
// 채널명: "chat-room:{roomId}"
String json = objectMapper.writeValueAsString(broadcast);
redisTemplate.convertAndSend("chat-room:" + roomId, json);
```

### 구독 (ChatRedisSubscriber)

```java
// 서버 시작 시 패턴 구독 등록
@PostConstruct
public void init() {
    container.addMessageListener(this, new PatternTopic("chat-room:*"));
    // chat-room:1, chat-room:42, ... 모든 채팅방 채널을 단일 리스너로 처리
}

@Override
public void onMessage(Message message, byte[] pattern) {
    String channel = new String(message.getChannel());   // "chat-room:42"
    String roomId = channel.substring("chat-room:".length());  // "42"

    ChatMessageBroadcast broadcast = objectMapper.readValue(message.getBody(), ...);
    messagingTemplate.convertAndSend("/sub/chat/rooms/" + roomId, broadcast);
    // 이 서버의 WebSocket 세션 중 해당 방 구독자에게 전달
}
```

다중 서버 환경에서의 흐름:

```
[서버 1]                    Redis                    [서버 2]
사용자 A 연결               chat-room:42             사용자 B 연결
    │                          │                         │
    ├── PUBLISH ──────────────►│                         │
    │                          ├── onMessage ───────────►│
    │                          │                         └── B 세션에 전달 ✅
    │
    └── onMessage (자기 자신도 수신)
        └── A 세션에 전달 ✅ (발신자도 브로드캐스트로 수신)
```

---

## 6단계 — 읽음 처리 (HTTP)

채팅 화면에서 나가거나 메시지를 확인했을 때 호출한다.

```
PATCH /api/chat/rooms/{roomId}/read
```

```java
// ChatService.markAsRead()
ChatMember chatMember = chatMemberRepository
    .findByChatRoomIdAndMemberId(roomId, memberId).orElseThrow(...);

chatMessageRepository.findTopByChatRoomIdOrderByIdDesc(roomId)
    .ifPresent(latestMessage -> {
        chatMember.updateLastReadMessageId(latestMessage.getId());
        chatMember.resetUnreadCount();   // unreadCount = 0
    });
```

---

## 전체 흐름 요약

```
① POST /api/chat/rooms/trade          채팅방 생성 또는 기존 방 조회
② GET  /api/chat/rooms/{id}/messages  이전 메시지 내역 로드 (커서 페이징)
③ STOMP CONNECT                       JWT 검증 → Principal 설정
④ STOMP SUBSCRIBE /sub/chat/rooms/{id} 참여자 여부 검증
⑤ STOMP SEND /pub/chat/rooms/{id}/messages
     └─ DB 저장 → lastMessage 갱신 → unreadCount+1
     └─ Redis PUBLISH chat-room:{id}
          └─ 모든 서버의 ChatRedisSubscriber.onMessage()
               └─ SimpMessagingTemplate → /sub/chat/rooms/{id} 브로드캐스트
⑥ PATCH /api/chat/rooms/{id}/read    읽음 처리 (unreadCount 0, lastReadMessageId 갱신)
```

---

## 관련 파일

| 역할 | 파일 |
|------|------|
| REST API (채팅방/메시지/읽음) | [`chat/controller/ChatController.java`](../src/main/java/com/example/fivespringusedmarket/chat/controller/ChatController.java) |
| STOMP 메시지 수신 핸들러 | [`chat/controller/StompController.java`](../src/main/java/com/example/fivespringusedmarket/chat/controller/StompController.java) |
| 메시지 저장 / unreadCount / lastMessage | [`chat/service/StompService.java`](../src/main/java/com/example/fivespringusedmarket/chat/service/StompService.java) |
| 채팅방 생성·조회·읽음 처리 | [`chat/service/ChatService.java`](../src/main/java/com/example/fivespringusedmarket/chat/service/ChatService.java) |
| Redis PUBLISH | [`chat/redis/ChatRedisPublisher.java`](../src/main/java/com/example/fivespringusedmarket/chat/redis/ChatRedisPublisher.java) |
| Redis SUBSCRIBE → STOMP 브로드캐스트 | [`chat/redis/ChatRedisSubscriber.java`](../src/main/java/com/example/fivespringusedmarket/chat/redis/ChatRedisSubscriber.java) |
| CONNECT 인증 / SUBSCRIBE 인가 | [`common/security/StompChannelInterceptor.java`](../src/main/java/com/example/fivespringusedmarket/common/security/StompChannelInterceptor.java) |
