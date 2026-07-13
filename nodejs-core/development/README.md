# Node.js Core 개발 환경 문서

이 디렉터리는 Node.js 저장소에서 로컬 개발 환경을 준비할 때 필요한 문서의 한국어 번역본입니다. 기존 [`manNomi/node-js-study`](https://github.com/manNomi/node-js-study)의 문서를 통합했으며, 원문 파일은 수정하지 않고 개발 환경 설정에 직접 필요한 섹션을 중심으로 옮겼습니다.

## 문서 목록

* [Node.js 빌드하기](./building-node.md)
  * 원문: [`BUILDING.md`](https://github.com/nodejs/node/blob/main/BUILDING.md)
  * 범위: prerequisites, Unix/macOS, Windows, 테스트, 문서 빌드, 디버그/ASan 빌드, 재빌드 최적화, 문제 해결
* [PR 작업용 로컬 환경 설정](./pull-request-local-environment.md)
  * 원문: [`doc/contributing/pull-requests.md`](https://github.com/nodejs/node/blob/main/doc/contributing/pull-requests.md)
  * 범위: `Setting up your local environment`
* [Dev Container로 개발하기](./using-devcontainer.md)
  * 원문: [`doc/contributing/using-devcontainer.md`](https://github.com/nodejs/node/blob/main/doc/contributing/using-devcontainer.md)
* [온보딩: 로컬 설정](./onboarding-local-setup.md)
  * 원문: [`onboarding.md`](https://github.com/nodejs/node/blob/main/onboarding.md)
  * 범위: `Local setup`
* [Ninja로 Node.js 빌드하기](./building-node-with-ninja.md)
  * 원문: [`doc/contributing/building-node-with-ninja.md`](https://github.com/nodejs/node/blob/main/doc/contributing/building-node-with-ninja.md)

## 빠른 시작

macOS 또는 Linux에서 바로 빌드하려면 [Node.js 빌드하기](./building-node.md)를 먼저 보세요. Docker와 VS Code Dev Containers를 쓸 수 있다면 [Dev Container로 개발하기](./using-devcontainer.md)가 더 빠른 시작점입니다.
