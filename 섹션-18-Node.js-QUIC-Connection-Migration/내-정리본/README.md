# 내 정리본

이 폴더는 Node.js QUIC connection migration을 quic-go와 비교해 분석한 개인 정리이다.

## 문서 목록

- `01-node-vs-quic-go-connection-migration.md`
  - Node.js와 quic-go의 기능 차이, 구현 근거, 결론

- `02-node-미구현-보안-체크리스트.md`
  - Node.js에서 실제로 비어 있거나 주의해야 할 지점만 따로 모은 체크리스트

## 핵심 요약

Node.js는 preferred address 기반 migration은 지원한다. 하지만 quic-go처럼 애플리케이션이 새 UDP transport/path를 추가하고, PATH_CHALLENGE/PATH_RESPONSE로 검증한 뒤, 명시적으로 path를 switch하는 public API는 없다.

따라서 Node.js에서 "QUIC 서버/클라이언트를 띄워서 migration이 되는가?"라는 질문의 답은 다음처럼 나뉜다.

- preferred address migration: 가능
- NAT rebinding 대응: ngtcp2 내부 처리 가능성은 있지만 Node 통합 테스트 근거는 부족
- 앱 주도 active migration: 현재 public API 기준 불가능
