# 실시간 채팅 아키텍처 대안 비교 학습

> 현재 프로젝트에서는 **WebSocket + STOMP + Redis Pub/Sub + MySQL** 조합으로 채팅을 구현했다.
> 아래는 각 레이어에서 선택 가능한 대안들을 비교한 학습 기록이다.

---

## 1. 실시간 통신 프로토콜 — STOMP vs MQTT vs SSE

### 현재 선택: WebSocket + STOMP

STOMP(Simple Text Oriented Messaging Protocol)는 WebSocket 위에서 동작하는 메시징 프로토콜이다.
Spring의 `@MessageMapping`, `SimpMessagingTemplate`, `StompChannelInterceptor` 등 풍부한 지원을 제공한다.

```
클라이언트 ──STOMP CONNECT──► Spring MessageBroker
           ──SUBSCRIBE /sub/chat/rooms/{roomId}──►
           ──SEND /pub/chat/rooms/{roomId}──►
```

### 대안 1: MQTT (Message Queuing Telemetry Transport)

| 항목 | STOMP | MQTT |
|------|-------|------|
| 설계 목적 | 메시지 지향 미들웨어 | IoT / 저전력 디바이스 |
| 연결 방식 | WebSocket 위에서 동작 | TCP 직접 또는 WebSocket |
| 패킷 크기 | 상대적으로 큼 | 2바이트 고정 헤더 (매우 작음) |
| QoS 보장 | 없음 (브로커에 위임) | 0 / 1 / 2 세 단계 선택 가능 |
| Spring 지원 | Spring WebSocket 네이티브 지원 | 별도 MQTT 브로커 필요 (Mosquitto 등) |
| 적합한 사례 | 웹 채팅, 알림 | IoT 센서, 스마트홈, 드론 |

**MQTT가 유리한 상황:** 모바일 앱에서 배터리와 네트워크 대역폭이 중요할 때, 수백만 대의 디바이스가 동시에 연결될 때.

**채팅 서비스에서 STOMP를 선택한 이유:** Spring Boot와의 통합이 쉽고, 웹 브라우저에서 WebSocket을 그대로 사용할 수 있으며, 중고거래 채팅 규모에서 MQTT의 QoS 복잡도는 오버엔지니어링이다.

---

### 대안 2: SSE (Server-Sent Events)

SSE는 서버 → 클라이언트 단방향 스트림이다. HTTP를 그대로 사용하며 별도 연결 업그레이드가 없다.

| 항목 | WebSocket + STOMP | SSE |
|------|-------------------|-----|
| 통신 방향 | 양방향 | 서버 → 클라이언트 단방향 |
| 프로토콜 | ws:// / wss:// | HTTP (text/event-stream) |
| 연결 수립 비용 | 핸드셰이크 필요 | 일반 HTTP 요청 |
| 자동 재연결 | 직접 구현 | 브라우저가 기본 제공 |
| Spring 지원 | Spring WebSocket | `SseEmitter` |
| 적합한 사례 | 채팅, 게임, 협업 도구 | 알림, 피드, 주식 시세 |

**SSE가 유리한 상황:** 채팅 메시지 전송은 REST API로 처리하고, 수신만 실시간으로 받으면 될 때. 구현이 단순하고 HTTP/2와 잘 맞는다.

**채팅에서 WebSocket을 선택한 이유:** 메시지 전송(클라이언트 → 서버)도 WebSocket으로 처리해야 지연 없이 연결을 재사용할 수 있다. SSE를 사용하면 전송은 REST, 수신은 SSE로 분리되어 코드가 복잡해진다.

---

## 2. 메시지 브로커 — Redis Pub/Sub vs Kafka vs RabbitMQ

### 현재 선택: Redis Pub/Sub

여러 EC2 인스턴스(또는 여러 Spring 인스턴스)가 뜨면 WebSocket 세션이 서버마다 분산된다.
Redis Pub/Sub을 브로커로 두면 어느 서버가 메시지를 받아도 모든 서버에 브로드캐스트할 수 있다.

```
[서버 A에 연결된 클라이언트] ──SEND──► [서버 A] ──PUBLISH──► Redis
                                                              │
[서버 B에 연결된 클라이언트] ◄──SUBSCRIBE─── [서버 B] ◄──SUBSCRIBE──┘
```

### 대안 1: Kafka

| 항목 | Redis Pub/Sub | Kafka |
|------|---------------|-------|
| 메시지 영속성 | 없음 (구독 중인 Consumer만 수신) | 디스크에 저장, 재처리 가능 |
| 처리량 | 낮음~중간 | 매우 높음 (수백만 msg/s) |
| 지연(Latency) | 매우 낮음 (ms 이하) | 낮음 (수 ms~수십 ms) |
| 메시지 보장 | At-most-once | At-least-once / Exactly-once |
| 운영 복잡도 | Redis만 있으면 됨 | Zookeeper / KRaft 필요 |
| Consumer Group | 없음 | 있음 (파티션 기반 병렬 소비) |
| 적합한 사례 | 실시간 브로드캐스트 | 이벤트 소싱, 로그 파이프라인, 대용량 처리 |

**Kafka가 유리한 상황:**
- 메시지를 나중에 재처리해야 할 때 (예: 알림 재발송, 감사 로그)
- 채팅 메시지를 분석 파이프라인으로 흘려보내야 할 때
- 일 수억 건 이상의 트래픽

**Redis Pub/Sub을 선택한 이유:** 현재 규모에서 Kafka의 운영 복잡도(클러스터, 파티션 관리)는 과도하다. 채팅 메시지는 MySQL에 별도 저장하므로 Pub/Sub의 비영속성은 문제가 되지 않는다.

---

### 대안 2: RabbitMQ

| 항목 | Redis Pub/Sub | RabbitMQ |
|------|---------------|----------|
| 메시지 영속성 | 없음 | 큐에 저장 가능 |
| 라우팅 | 채널(토픽) 기반 | Exchange → Queue 유연한 라우팅 |
| ACK / 재전송 | 없음 | Consumer ACK 기반 재전송 지원 |
| STOMP 지원 | 없음 (별도 구현) | STOMP 플러그인 내장 지원 |
| 운영 복잡도 | 낮음 | 중간 |
| 적합한 사례 | 실시간 브로드캐스트 | 작업 큐, 이메일 발송, 결제 처리 |

**RabbitMQ가 유리한 상황:**
- 메시지 전달 보장이 중요한 비동기 작업 (이메일, 알림, 결제)
- STOMP를 메시지 브로커와 직접 연결하고 싶을 때 (Spring의 외부 브로커 모드)

**Redis Pub/Sub을 선택한 이유:** 이미 캐싱과 분산 락에 Redis를 사용 중이므로 인프라를 추가하지 않아도 된다. 채팅 브로드캐스트는 "메시지 유실 시 재전송"보다 "낮은 지연"이 더 중요하다.

---

## 3. 채팅 메시지 저장소 — MySQL vs MongoDB

### 현재 선택: MySQL (RDBMS)

채팅 메시지를 `chat_message` 테이블에 저장하고 `chat_room`, `chat_member`와 FK로 연결한다.

```sql
chat_room (1) ──── (N) chat_message
chat_room (1) ──── (N) chat_member (N) ──── (1) member
```

### 대안: MongoDB (Document DB)

채팅 메시지를 JSON Document로 저장한다.

```json
{
  "_id": "ObjectId(...)",
  "roomId": 42,
  "senderId": 7,
  "content": "안녕하세요",
  "sentAt": "2025-06-30T10:00:00Z",
  "readBy": [7, 12]
}
```

| 항목 | MySQL | MongoDB |
|------|-------|---------|
| 스키마 | 고정 (ALTER TABLE 필요) | 유연 (필드 추가 자유) |
| 쓰기 성능 | 행 단위 Insert | Document Insert (인덱스만 잘 잡으면 빠름) |
| 조회 패턴 | JOIN이 강력 | 단일 컬렉션 조회에 최적화 |
| 페이징 | OFFSET / cursor 방식 | `_id` 기반 커서 페이징이 자연스러움 |
| 트랜잭션 | 완전 지원 | 4.0 이상에서 멀티 도큐먼트 트랜잭션 지원 |
| 읽음 여부 관리 | 별도 테이블 또는 컬럼 | `readBy: [memberId, ...]` 배열로 내장 |
| 적합한 사례 | 정형 데이터, 복잡한 관계 | 비정형 데이터, 대용량 단순 쓰기 |

**MongoDB가 유리한 상황:**
- 메시지에 "읽음 여부", "리액션", "첨부파일 메타데이터" 등 필드가 가변적일 때
- 메시지 수가 수억 건 이상으로 RDBMS 파티셔닝이 필요한 규모일 때
- 샤딩(Sharding)으로 수평 확장이 필요할 때

**MySQL을 선택한 이유:**
- 현재 규모(중고거래 플랫폼)에서 채팅 메시지는 MySQL로 충분히 처리 가능하다
- 회원, 상품, 거래 도메인이 모두 MySQL에 있어 JOIN 및 트랜잭션 일관성을 유지하기 쉽다
- MongoDB를 추가하면 인프라와 운영 비용이 늘어난다

**현실적인 전환 시점:** DAU가 수십만을 넘고 채팅 메시지 테이블이 수천만 건에 달할 때, 메시지 도메인만 MongoDB로 분리하는 CQRS 패턴을 고려할 수 있다.

---

## 정리

| 레이어 | 현재 선택 | 검토 대안 | 전환을 고려할 시점 |
|--------|-----------|-----------|-------------------|
| 통신 프로토콜 | WebSocket + STOMP | MQTT, SSE | IoT 클라이언트 지원 또는 단방향 알림만 필요할 때 |
| 메시지 브로커 | Redis Pub/Sub | Kafka, RabbitMQ | 메시지 재처리·이벤트 소싱이 필요하거나 트래픽이 대규모일 때 |
| 메시지 저장 | MySQL | MongoDB | 채팅 메시지가 수천만 건을 넘거나 스키마 유연성이 필요할 때 |

> 기술 선택은 "최신·최고"가 아니라 **현재 규모와 팀 역량에 맞는 것**이 옳다.
> 지금 선택한 스택은 이 프로젝트 규모에서 충분하며, 위 대안들은 서비스가 성장했을 때 전환 근거가 된다.
