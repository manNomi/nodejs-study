# docs 번역본

이 폴더는 Node.js QUIC 문서와 내부 구현 주석 중 connection migration 학습에 필요한 부분만 발췌해서 번역한 것이다.

## 포함 범위

- QUIC session과 endpoint의 관계
- `session.path`
- `session.onpathvalidation`
- `preferredAddressPolicy`
- server preferred address transport parameter
- diagnostics channel의 path validation 이벤트
- 내부 `SessionManager` 역할

## 원문 위치

- Node.js API 문서: `doc/api/quic.md`
- Node.js QUIC 내부 README: `src/quic/README.md`
- Node.js QUIC 내부 헤더: `src/quic/session_manager.h`

## 주의

Node.js QUIC은 실험적 기능이며, 이 정리는 특정 시점의 소스 기준이다. 이후 Node.js에서 QUIC API가 변경되면 결론도 달라질 수 있다.
