# PR 작업용 로컬 환경 설정

원문: [`doc/contributing/pull-requests.md`](https://github.com/nodejs/node/blob/main/doc/contributing/pull-requests.md)

## 로컬 환경 설정하기

시작하려면 로컬에 `git`이 설치되어 있어야 합니다. 운영체제에 따라 여러 다른 의존성도 필요합니다. 자세한 내용은 [Node.js 빌드하기](./building-node.md)를 참고하세요.

환경에 따라 [IDE configs](https://github.com/nodejs/node-code-ide-configs)에서 IDE별 설정을 가져오고 싶을 수도 있습니다.

`git`이 있고 필요한 의존성이 모두 준비되었다면 fork를 만들 차례입니다.

### Step 1: Fork

[GitHub](https://github.com/nodejs/node)에서 프로젝트를 fork하고, fork한 저장소를 로컬에 clone합니다.

```bash
git clone git@github.com:username/node.git
cd node
git remote add upstream https://github.com/nodejs/node.git
git fetch upstream
```

`git`이 사용자를 알 수 있도록 설정합니다.

```bash
git config user.name "J. Random User"
git config user.email "j.random.user@example.com"
```

여기에는 원하는 이름과 이메일 주소를 사용할 수 있습니다. 이 설정으로 `git`이 생성하는 metadata는 변경 사항을 `AUTHORS` 파일과 changelog에서 올바르게 귀속하는 데만 사용됩니다.

GitHub UI에서 commit을 사용자 계정에 연결하고 변경 사항이 merge된 뒤 `Contributor` label을 부여받고 싶다면, 이 로컬 이메일이 [GitHub email list](https://github.com/settings/emails)에도 추가되어 있어야 합니다.

### Step 2: Branch

개발 환경을 최대한 정리된 상태로 유지하기 위한 best practice로, 작업할 로컬 branch를 만드세요. 이 branch는 upstream default branch에서 직접 만들어야 합니다.

```bash
git checkout -b my-branch -t upstream/HEAD
```

이후 코드 변경, 테스트, commit, PR 제출 절차는 원문 `doc/contributing/pull-requests.md`의 `The process of making changes` 이후 섹션을 참고하세요.
