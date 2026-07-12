# Node.js QUIC Connection Migration 정리

이 폴더는 Node.js의 실험적 QUIC 구현에서 connection migration(CM)이 어디까지 지원되는지, 그리고 quic-go와 비교했을 때 무엇이 다른지를 정리한 학습 노트이다.

## 읽는 순서

1. `docs-번역본/`
   - Node.js 공식 문서와 내부 README/주석 중 CM과 직접 관련된 부분을 한국어로 발췌 번역했다.
   - 전체 문서 번역이 아니라, connection migration, preferred address, path validation, SessionManager에 필요한 범위만 다룬다.

2. `내-정리본/`
   - Node.js와 quic-go의 기능 차이를 분석한다.
   - 실제로 Node.js에서 공개 API가 없거나, 테스트가 부족하거나, 보안/정확성 관점에서 주의해야 할 지점을 따로 정리한다.

## 분석 기준 버전

- Node.js: `8f5fda2d2354f500ca46e83a8cdc4218df74753e`
- quic-go: `3354ecf0bc6f7b7e781426dee9965233bb3a8fd3`
- 분석일: 2026-07-13

## 한 줄 결론

Node.js QUIC은 preferred address 기반의 자동 connection migration은 지원하지만, quic-go처럼 애플리케이션이 직접 새 UDP 경로를 추가하고 검증한 뒤 전환하는 active migration API는 아직 제공하지 않는다.
