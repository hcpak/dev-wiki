---
status: 활성
verified: 2026-12-28
---
# TCP 소켓은 포트나 클라이언트 IP 가 아니라 연결마다 하나씩 생긴다 — listen 소켓은 따로 남는다

> 소켓은 커널이 통신 하나의 주소, 버퍼, 상태를 담아 관리하는 객체이고, 앱은 fd 라는 번호로 그것을 가리킨다.
> 서버 포트 하나에 1,000 명이 연결하면 소켓은 1,001 개다. listen 소켓 1개와 연결 소켓 1,000개다.
> 클라이언트가 모두 같은 NAT IP 로 보여도 출발지 포트가 달라 연결은 따로 생긴다.
> 그래서 fd 한도와 메모리는 "사용자 수" 가 아니라 "연결 수" 로 계산한다.

## 왜 그렇게 동작하나

- `[문서]` TCP 연결은 출발지 IP, 출발지 포트, 목적지 IP, 목적지 포트 네 값으로 구분한다. 순서 번호와 재전송 상태는 연결마다 달라 한 소켓에 섞을 수 없다.
- `[코드]` 패킷이 오면 커널은 네 값이 모두 맞는 연결 소켓을 먼저 찾고, 없으면 목적지 주소와 포트로 listen 소켓을 찾는다(`__inet_lookup_skb` → established 표 → listener 표).
- `[문서]` 연결 소켓은 handshake 가 끝날 때 커널이 만들어 대기열에 넣는다. `accept()` 는 소켓을 만드는 것이 아니라 대기열에서 꺼내 fd 를 붙인다.
- `[실측]` 같은 IP 에서 50개를 연결하면 서버에 fd 가 50개 늘고, listen 소켓은 그대로 남는다. 서버 쪽 포트는 전부 같다.

## 확인하는 방법

```
$ python3 -c '
import socket, os
s = socket.socket(); s.bind(("127.0.0.1", 0)); s.listen(100); p = s.getsockname()[1]
c = [socket.create_connection(("127.0.0.1", p)) for _ in range(50)]
n = len(os.listdir("/dev/fd"))
a = [s.accept() for _ in range(50)]
print(len(os.listdir("/dev/fd")) - n, s.fileno() > 0,
      len({x[1][0] for x in a}), len({x[1][1] for x in a}), {x[0].getsockname()[1] == p for x in a})'
50 True 1 50 {True}
```

순서대로 accept 로 늘어난 fd 수, listen 소켓이 살아 있는지, 서로 다른 클라이언트 IP 수, 서로 다른 클라이언트 포트 수, 서버 쪽 포트가 listen 포트와 같은지다.

## 이 노트가 틀렸다면

- 위 실험에서 늘어난 fd 가 연결 수보다 적다 → 연결마다 하나라는 주장이 틀렸다
- 같은 클라이언트 IP 와 포트로 같은 서버 IP 와 포트에 동시에 두 연결이 ESTABLISHED 로 보인다(같은 network namespace) → 네 값으로 구분한다는 주장이 틀렸다

## 적용 범위

- TCP. UDP 는 연결이 없어 보통 소켓 하나로 여러 상대를 받는다
- fd 실험은 macOS 에서 돌렸다. 리눅스의 소켓 검색 순서는 v5.15 소스로 확인했다
- `SO_REUSEPORT` 로 listen 소켓을 여러 개 띄우면 listen 소켓 수가 그만큼 늘어난다

## 함정

- ⚠️ 프록시는 클라이언트 쪽과 서버 쪽 연결을 따로 가지므로, 요청 하나에 연결 소켓이 2개 필요하다. fd 한도는 동시 연결 수의 2배 넘게 잡는다
- ⚠️ NAT IP 하나가 같은 서버 IP 와 포트로 동시에 맺을 수 있는 연결은 출발지 포트 수(약 65,000)가 한도다

## 검증 이력

| 날짜 | 무엇을 했나 | 결과 |
| --- | --- | --- |
| 2026-12-28 | 최초 작성. 한 IP 에서 50개 연결 후 서버 쪽 fd 수 비교(macOS) | fd 증가 부분은 `[실측]`, 커널 검색 순서는 `[코드]` |

## 관련

- [[listen-backlog-is-the-accept-queue]]
- [[synack-loss-looks-like-slow-accept]]
