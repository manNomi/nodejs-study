# Node.js Study

Node.js 학습 자료, Stageus 수업 정리, Node.js Core 개발 문서를 한곳에서 관리하는 통합 저장소입니다.

## 자료 구성

| 분류 | 내용 | 시작 문서 |
| --- | --- | --- |
| Stageus | Stageus Express 수업 및 과제, 실습 코드 | [`stageus/`](./stageus/README.md) |
| Node.js 학습 | 입문부터 Express, 데이터베이스, 배포, TypeScript까지의 섹션별 학습 노트 | [`nodejs-learning/`](./nodejs-learning/README.md) |
| Node.js Core | Node.js 소스 빌드, 기여 환경, Dev Container 및 Core 기술 조사 | [`nodejs-core/`](./nodejs-core/README.md) |

## 빠른 시작

- Node.js를 처음 학습한다면 [Node.js 섹션별 학습 노트](./nodejs-learning/README.md)부터 시작합니다.
- Stageus 수업 내용을 찾는다면 [Stageus 자료](./stageus/README.md)에서 주차별 문서를 확인합니다.
- Node.js 자체를 빌드하거나 기여하려면 [Node.js Core 개발 환경](./nodejs-core/development/README.md)을 확인합니다.
- Node.js의 QUIC 및 HTTP/3 구현을 살펴보려면 [Node.js QUIC 리서치](./nodejs-core/research/quic.md)를 확인합니다.

## 통합 기준

- `stageus/`에는 Stageus 수업과 직접 연결된 문서 및 실습 코드만 둡니다.
- `nodejs-learning/`에는 일반적인 Node.js 애플리케이션 개발 학습 자료를 둡니다.
- `nodejs-core/`에는 `nodejs/node` 소스 빌드, 기여 절차, 내부 구현 조사를 둡니다.

`nodejs-core/development/` 문서는 기존 [`manNomi/node-js-study`](https://github.com/manNomi/node-js-study) 저장소에서 통합했습니다. 이 저장소를 전체 자료의 기준 저장소로 사용합니다.
