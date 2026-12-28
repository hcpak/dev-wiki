---
status: 활성
verified: 2026-12-28
---
# 수신 tcpdump 는 XDP 뒤, iptables 앞이다 — 찍힌 패킷도 INPUT 에서 버려질 수 있다

> 수신 방향에서 tcpdump 는 드라이버가 sk_buff 를 만든 뒤, tc ingress 와 netfilter 보다 먼저 사본을 뜬다.
> 그래서 "캡처에 SYN 이 보이니 방화벽 문제는 아니다" 는 틀렸다. INPUT DROP 은 캡처보다 뒤에서 일어난다.
> 반대로 캡처에 찍혔다면 NIC 의 RX ring 부족은 그 패킷의 원인에서 빠진다.
> 송신은 순서가 거꾸로라, OUTPUT 에서 버린 패킷은 캡처에 아예 없다.

## 왜 그렇게 동작하나

- `[코드]` `__netif_receive_skb_core()`(net/core/dev.c)는 generic XDP → `ptype_all` 순회(tcpdump 가 등록되는 목록) → `sch_handle_ingress()`(tc ingress) → `rx_handler`(브리지, OVS) → 프로토콜 처리(`ip_rcv`, 그 안에서 PREROUTING) 순서로 실행한다.
- `[문서]` native XDP 는 드라이버가 sk_buff 를 만들기 전에 실행된다. 여기서 DROP, TX, REDIRECT 된 패킷은 위 함수에 오지 않으므로 캡처에 없다.
- `[코드]` 송신 사본은 `dev_queue_xmit_nit()` 이 뜨는데, 이 호출은 qdisc 를 지난 뒤 드라이버에 넘기기 직전에 있다. OUTPUT, POSTROUTING, 이웃 테이블, tc egress 는 모두 그 앞이다.

| 관측 | 후보에서 빠지는 것 | 남는 것 |
| --- | --- | --- |
| 수신이 찍혔는데 앱이 못 받음 | RX ring, native XDP | tc ingress, rx_handler, PREROUTING, rp_filter, INPUT, 소켓 |
| 수신이 안 찍힘 | INPUT | 서버 도착 전, RX ring, XDP |
| 송신이 안 찍힘 | next hop 너머의 장비, 상대 방화벽 | 출력 라우팅, OUTPUT, POSTROUTING, ARP(next hop 무응답 포함), tc egress |

## 확인하는 방법

```
$ grep -n "ptype_all, list\|sch_handle_ingress(skb\|rx_handler(&skb)" net/core/dev.c      # v5.15
5287:	list_for_each_entry_rcu(ptype, &ptype_all, list) {
5293:	list_for_each_entry_rcu(ptype, &skb->dev->ptype_all, list) {
5304:		skb = sch_handle_ingress(skb, &pt_prev, &ret, orig_dev,
5337:		switch (rx_handler(&skb)) {
```

재현은 시험용 network namespace 에서 INPUT 에 DROP 규칙을 넣고, 밖에서 SYN 을 보내며 안쪽 인터페이스를 캡처하면 된다. 아직 돌려 보지 않았다.

## 이 노트가 틀렸다면

- INPUT 에 DROP 규칙을 넣었을 때 수신 캡처에서 그 패킷이 사라진다 → 순서 주장이 틀렸다
- OUTPUT 에서 DROP 한 패킷이 같은 인터페이스의 송신 캡처에 찍힌다 → 송신 쪽 주장이 틀렸다
- native XDP 로 DROP 한 패킷이 tcpdump 에 찍힌다 → XDP 위치 주장이 틀렸다

## 적용 범위

- 리눅스 5.15 소스 기준. `AF_PACKET` 캡처
- tc ingress 나 netfilter 의 ingress hook 도 캡처보다 뒤다
- 하드웨어 오프로드된 흐름은 커널에 올라오지 않아 이 순서 자체가 적용되지 않는다

## 함정

- ⚠️ 캡처에 찍힌 패킷과 버려진 패킷이 같은 것인지 확인한다. RX ring 이 넘치는 중이면 일부는 찍히고 일부는 안 찍힌다
- ⚠️ 여러 인터페이스를 거치는 구성(본딩, VLAN, 터널)은 인터페이스마다 캡처 지점이 따로 있다

## 검증 이력

| 날짜 | 무엇을 했나 | 결과 |
| --- | --- | --- |
| 2026-12-28 | 최초 작성 | `[코드]` 기반. DROP 규칙을 넣고 캡처하는 재현은 하지 않음 |

## 관련

- [[tx-capture-is-not-proof-of-transmission]]
- [[iptables-allowlist-without-established-drops-own-replies]]
- [[vxlan-packet-climbs-the-receive-path-twice]]
