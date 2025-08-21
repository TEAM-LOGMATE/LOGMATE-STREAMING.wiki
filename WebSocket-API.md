
# 📡 WebSocket API

LogMate Streaming 서버는 실시간 로그 구독을 위해 WebSocket API를 제공합니다.  
Agent에서 수집된 로그는 Kafka로 전달되며, 이를 Streaming 서버에서 WebSocket을 통해 구독자에게 전달합니다.

---

## 🔌 WebSocket 구독 URL

```
/ws/logs/{agentId}/{thNum}
```

- **agentId**: 로그를 수집하는 Agent의 식별자
- **thNum**: Agent가 관리하는 Thread/Task 번호

예시:
```
ws://{host}/ws/logs/agent-abc123/0
```

---

## 📥 연결 방식

WebSocket 클라이언트를 통해 위 URL로 연결합니다.  
연결 시점부터 해당 `agentId`와 `thNum`에 해당하는 로그 스트림을 실시간으로 수신할 수 있습니다.

```json
// 수신 예시 (SpringBootParsedLog)
{
  "formatCorrect": true,
  "timestamp": "2025-08-20T15:34:01",
  "level": "INFO",
  "thread": "main",
  "logger": "com.example.MyService",
  "message": "서비스가 시작되었습니다.",
  "userCode": "team-core"
}
```

---

## ❌ 연결 실패 예시

- `agentId` 또는 `thNum`이 잘못되었을 경우: 로그가 수신되지 않음
- 서버 미기동 상태: WebSocket 연결 실패
- 인증 실패
---

## 📘 참고

WebSocket API는 로그 스트리밍 대시보드와 같은 실시간 모니터링 기능 구현 시 사용됩니다.
보다 상세한 로그 포맷은 Agent에 적용된 로그 파서별로 상이하며, 종류는 [Log Format Wiki](https://github.com/TEAM-LOGMATE/LOGMATE-STREAMING/wiki) 문서를 참고해 주세요.
