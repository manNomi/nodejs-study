# Dev Container로 Node.js 개발하기

원문: [`doc/contributing/using-devcontainer.md`](https://github.com/nodejs/node/blob/main/doc/contributing/using-devcontainer.md)

Node.js는 [Dev Containers](https://containers.dev/)용 [DockerHub nightly image](https://hub.docker.com/r/nodejs/devcontainer)를 제공합니다. 이 이미지를 사용하면 사전 설치된 빌드 의존성과 사전 생성된 build cache가 들어 있는 development container를 띄울 수 있습니다.

main branch에서 몇 가지 변경 사항을 테스트해야 하고 V8 header를 변경할 필요가 없다면, nightly image를 사용해 fresh checkout의 변경 사항을 빠르게 컴파일할 수 있습니다. 특히 V8을 포함한 전체 코드베이스를 처음부터 컴파일하지 않아도 됩니다.

Dev Container를 사용하면 다른 운영체제에서 변경 사항을 테스트할 수도 있고, bug report에 포함된 third-party code를 work-in-progress Node.js branch와 함께 격리된 환경에서 안전하게 테스트할 수도 있습니다.

많은 command line tool, IDE, service가 [Dev Containers를 지원](https://containers.dev/supporting)합니다. 그중 [Visual Studio Code(VS Code)](https://code.visualstudio.com/)가 많이 쓰이는 선택지입니다. 이 가이드는 VS Code를 사용해 Node.js 개발용 Dev Container를 설정하는 과정을 설명합니다. 다른 도구와 서비스에서도 대체로 비슷한 단계로 같은 [`nodejs/devcontainer:nightly` image](https://hub.docker.com/r/nodejs/devcontainer)를 사용할 수 있습니다.

## 사전 요구 사항

시작하기 전에 다음이 설치되어 있는지 확인하세요.

* [Docker](https://www.docker.com/get-started)
* [Visual Studio Code](https://code.visualstudio.com/)
* [VS Code용 Dev Containers extension](https://marketplace.visualstudio.com/items?itemName=ms-vscode-remote.remote-containers)

## Dev Container 설정하기

### 1. Node.js 저장소 clone

아직 clone하지 않았다면 Node.js 저장소를 로컬 머신에 clone합니다.

```bash
git clone https://github.com/nodejs/node.git
```

PR 기여용 git 저장소를 설정하는 중이라면 [이 가이드](./pull-request-local-environment.md)를 따르세요.

### 2. VS Code에서 저장소 열기

VS Code를 실행하고 clone한 Node.js 저장소를 엽니다.

### 3. Dev Container 시작

* `Ctrl+Shift+P` 또는 `Cmd+Shift+P`를 눌러 command palette를 엽니다.
* `Dev Containers: Reopen in Container`를 입력하고 선택합니다.
* drop down에서 적절한 Dev Container configuration을 선택합니다. 이 저장소의 기본 configuration은 `.devcontainer/base/devcontainer.json`에 있는 `Node.js Dev Container`이며, VS Code가 자동으로 감지해야 합니다.

### 4. Container build 대기

VS Code가 configuration file을 기반으로 Dev Container를 빌드합니다. 인터넷 연결과 시스템 성능에 따라 시간이 걸릴 수 있습니다.

Dev Container가 빌드되면 자동으로 시작됩니다. 기본적으로 working directory 파일의 modification time을 복원하기 위해 `git restore-mtime`을 실행합니다. 이는 build cache가 유효하게 유지되도록 하기 위함입니다. 터미널에는 다음과 비슷한 출력이 표시됩니다.

```text
Running the postCreateCommand from devcontainer.json...

[10136 ms] Start: Run in container: /bin/sh -c git restore-mtime
```

몇 초가 걸릴 수 있습니다. 새 터미널을 열기 전에 완료될 때까지 기다리세요.

### 5. 변경 사항 빌드

Dev Container가 실행되면 VS Code에서 터미널을 열고 빌드 명령을 실행할 수 있습니다. 기본적으로 로컬 저장소가 Dev Container 내부 checkout에 mount되므로, 로컬에서 만든 변경 사항이 container 환경에도 반영됩니다.

Dev Container에는 필요한 의존성이 이미 설치되어 있고 Node.js도 이미 컴파일되어 있어 사용할 수 있는 cache가 존재합니다. 더 나은 개발 경험을 위해 Dev Container에서 사용하는 빌드 도구는 `make`가 아니라 `ninja`입니다. `ninja`로 Node.js를 빌드하는 자세한 내용은 [Ninja로 Node.js 빌드하기](./building-node-with-ninja.md)를 참고하세요.

```bash
./configure --ninja
ninja -C out/Release
```

로컬 checkout이 nightly image의 main branch와 크게 다르지 않다면 빌드는 incremental하고 빠르게 진행됩니다.

### 6. Container 나가기

작업이 끝나면 command palette를 다시 열고 `Dev Containers: Reopen Folder locally`를 선택해 로컬 개발 환경으로 돌아갑니다.

## Dev Container customizing

기본 configuration은 `.devcontainer/base/devcontainer.json`에 있으며, 공식 [Node.js Nightly Dev Container image](https://github.com/nodejs/devcontainer)와 함께 사용됩니다. 이 파일은 version control에 포함되어 있습니다. 개인 설정을 만들려면 `.devcontainer/` 아래에 새 디렉터리를 만들고, 예를 들어 `.devcontainer/local/devcontainer.json` 같은 `devcontainer.json` 파일을 추가한 뒤 VS Code가 이를 사용하도록 설정합니다.

## Dev Container 다시 빌드하기

Docker는 이미 다운로드한 Dev Container image를 cache합니다. 새 nightly image를 pull하려면 host machine의 터미널에서 다음을 실행합니다.

```bash
docker pull nodejs/devcontainer:nightly
```

기본 configuration은 Dev Container 재시작 사이에 build output을 cache하기 위한 volume을 만듭니다. build cache를 지우려면 `node-devcontainer-cache`라는 volume을 삭제합니다.

```bash
docker volume rm node-devcontainer-cache
```

VS Code에서 Dev Container를 다시 빌드하려면 command palette를 열고 `Dev Containers: Rebuild and Reopen in Container`를 선택합니다.

## 더 읽을거리

* 공식 Node.js Nightly Dev Container image 변경을 제안하고 싶다면 [nodejs/devcontainer](https://github.com/nodejs/devcontainer)에 feedback을 남길 수 있습니다. 여기에서 Dockerfile과 automated nightly workflow를 찾을 수 있습니다.
* [Visual Studio Code Dev Containers Documentation](https://code.visualstudio.com/docs/remote/containers)
* [GitHub's Introduction to Dev Containers](https://docs.github.com/en/codespaces/setting-up-your-project-for-codespaces/adding-a-dev-container-configuration/introduction-to-dev-containers)
* [The Dev Containers Specification](https://containers.dev/implementors/spec/)
