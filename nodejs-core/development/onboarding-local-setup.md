# 온보딩: 로컬 설정

원문: [`onboarding.md`](https://github.com/nodejs/node/blob/main/onboarding.md)

## 로컬 설정

* git:
  * `whitespace=fix`가 설정되어 있는지 확인합니다.

    ```bash
    git config --global --add apply.whitespace fix
    ```

  * Pull request에는 항상 본인의 GitHub fork에 branch를 만들어 사용합니다.
    * `nodejs/node` 저장소의 branch는 release line용으로만 사용합니다.
  * canonical nodejs 저장소를 `upstream` remote로 추가합니다.

    ```bash
    git remote add upstream git@github.com:nodejs/node.git
    ```

  * `upstream`에서 업데이트하려면 다음을 실행합니다.

    ```bash
    git checkout main
    git fetch upstream HEAD
    git reset --hard FETCH_HEAD
    ```

  * 제출하는 pull request마다 새 branch를 만듭니다.
  * Membership: Node.js GitHub organization membership을 공개로 설정하는 것을 고려하세요. 이렇게 하면 collaborator를 식별하기가 더 쉽습니다. 방법은 GitHub 문서의 `Publicizing or hiding organization membership`을 참고하세요.

* Notifications:
  * <https://github.com/notifications>를 사용하거나 email을 설정합니다.
  * main repository를 watch하면 일반적인 평일 기준 수백 개의 notification이 올 수 있으므로 준비가 필요합니다.
  * [collaborators repo](https://github.com/nodejs/collaborators)의 discussion을 watch하는 것이 권장됩니다.

프로젝트에는 실시간 논의 공간이 있습니다.

* [OpenJS Foundation Slack](https://slack-invite.openjsf.org/)의 [`#nodejs-core`](https://openjs-foundation.slack.com/archives/C019Y2T6STH)
