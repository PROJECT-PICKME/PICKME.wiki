## Github 분기 이슈

- 분기 이슈가 발생하는 이유는 보통 3가지 경우의 수가 있는데 아래와 같은 이유로 발생한다.
    1. 강제 푸시로 인한 브랜치 꼬임
        - **상황** : 팀원이 자신의 로컬 브랜치에 강제로 푸시(git push —force)를 하게 되면 원격 저장소의 프랜치 히스토리가 덮어써지거나 뒤틀릴 수 있다.
        - **결과** : 다른 팀원이 이미 작헙한 변경 사항이 **원격 저장소에서 사라지거나 무시**될 수 있고, 원격 브랜치와 로컬 브랜치가 다른 히스토리를 갖게 된다.
    2. 충돌 해결 중 잘못된 병합(주된 이유)
        - **상황** : 병합(Merge) 시 충돌(conflict)이 발생했을 때, 충돌을 제대로 해결하지 않거나, **충돌 해결 과정에서 잘못된 커밋**을 할 경우
        - **결과** : 충돌이 제대로 해결되지 않으면, 브랜치 이력이 꼬여서 **다른 팀원의 변경 사항이 손실**되거나 **이상한 코드가 병합**될 수 있다.
    3. 로컬에서 오래된 브랜치에 작업 후 푸시(주된 이유)
        - **상황** : 오래된 브랜치에서 작업을 계속한 후 최신 상태로 동기화하지 않고 **푸시(pull 없이 push)**하는 경우
        - **결과 :** 다른 팀원이 이미 병합한 변경 사항이 **사라지거나 무시**될 수 있으며, 푸시 후 `pull` 시 심각한 충돌
    4. 그 외 : Merge와 Reabse의 혼용, git cherry-pick, 브랜치 간 병합 순서가 꼬인 경우, 병합하지 않고 삭제된 브랜치, rebase 후 강제 푸시로 인한 꼬임


### 첫 번째 이슈 - git revert

- `git revert` : 특정 커밋을 취소하기 위해 사용되는 명령어
- 정확한 원인이 아직 판단되지는 않지만 높은 확률로 main에서 pull을 받은 뒤 pull 받기 이전 버전으로 git revert를 진행하였고, 팀원이 full 받은 버전을 삭제하고 push를 하는 바람에 팀원이 작업한 내용이 사라지는 현상이 발생하였다.


### 두 번째 이슈 - git fetch

- `git fetch` : 원격 저장소의 최신 상태(최신commit)을 로컬로 가져오는 git 명령어
- main brach로 checkout 후 pull 받은 내용이 main에는 적용되나 로컬에서 작업중인 branch에는 적용이 안되는 이슈가 발생하였고, 정확한 원인을 찾지는 못하였으나 위에서 나열한 github 분기 이슈의 2번 또는 3번 이유로 예상되었으며 해당 이슈를 해결하기 위해 첫 번째 단계로 아래의 블로그 내용대로 진행하였다.

```
// main branch로 이동
$ git checkout main

// 메인 브랜치를 최신화(원격 저장소의 commit 내용들을 다 끌어옴)
$ git fetch

// FETCH_HEAD에 main 으로 담기
$ git pull origin main

// 적용이 안되는 내 브랜치고 이동
$ git checkout feat/16

// 현재 작업한 내용 임시 저장
$ git stash

// main 브랜치로 덮기
$ git reset --hard origin/main

// stash로 저장된 내용을 apply로 merge
$ git stash apply
```

[[[git] 리모트 저장소와 브랜치 최신화 하기](https://jnoony-code.tistory.com/32)](https://jnoony-code.tistory.com/32)

- 해당 작업을 통해 main 버전의 pull이 내 브랜치에 적용되었고 조금 더 최신 환경에서 작업을 진행할 수 있었다.
- 하지만 여기서 추가 이슈가 발생하게 된다.


### 세 번째 이슈 - git rebase

- `git rebase` : git에서 브랜치의 commit 히스토리를 재정렬하고, 다른 브랜치의 커밋들을 자신의 브랜치에 있는 커밋을 다시 적용하는데 사용
- 해당 이슈도 앞의 이슈를 해결하고자 작업할 때 작업하던 폴더를 날리고 새로 clone하여 시도한 적도 있는데 git에서는 이를 다른 팀원이 작업한 것이라 판단하여 똑같은 feat/16 브랜치로 작업하였으나 다른 팀원이 작업한 것이라 판단하여 로컬 브랜치가 원격 브랜치보다 뒤쳐진다고 판단하게 되었다.
- 이로인해 작업 완료 후 commit - push를 진행하였으나 push 과정에서 아래의 에러가 발생하였다.

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/045dcbf6-fcc4-489a-a593-b175b20a78f4/5ed50297-de7a-4b32-8be9-eae6656e2ea1/image.png)

- 이를 해결하기 위해 다양한 방법을 찾던 중 3가지 해결방안을 찾았는데 이는 다음과 같다.
    1. git pull로 병합
        - 작업하는 브랜치에서 `git pull`로 원격 브랜치의 변경 사항을 로컬로 가져오기
        - 충돌 가능성이 높음
        - `git pull origin feat/16`
    2. rebase로 변경 사항을 적용
        - git pull은 merge 방식을 사용하기 때문에 병합 커밋이 생길 수 있어 깔끔한 commit 기록을 위해 rebase를 권장
        - `git pull —rebase origin feat/16`
    3. 강제 push(비추천)
        - 만약 원격 브랜치의 변경 사항을 무시하고 로컬 브랜치의 상태로 덮어쓰고 싶다면 강제로 push 할 수 있다.
        - 이 방식은 팀 협업에서 굉장히 위험하다.
        - `git push origin feat/16 —force`

- 가장 안전한 방법은 pull이지만 커밋 기록을 깔끔하게 유지하려면 rebase를 추천한다고 되어있는데 여기서 내가 망각한 부분은 개인 리포지토리가 아니라 팀 프로젝트에서 `rebase`를 함부로 사용했다는 점이다.
- 이후 팀원들이 작업한 파일과 내가 작업한 파일들의 무수한 conflict를 해결하고 이제 되었나 싶었지만 git의 분기를 보는 순간 잘못되었음을 직감하였다…

![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/045dcbf6-fcc4-489a-a593-b175b20a78f4/19462c5a-eade-45c1-99b7-2076082063c8/image.png)

- 팀원들이 작업한 내용이 나의 commit으로 분류되어 재나열되고 있었고 개인 리포지토리처럼 단순하게 commit들만 재정렬 하는 작업이란 것을 뒤늦게 알게 되었다.
- 또한 팀원들 역시 나로인해 pull 받았을 때 무수한 conflict에 시달린다는 것을 알게 되었고 git rebase 작업한 내용을 다시 rebase하기 전으로 돌아가는 작업을 진행하였다.

- **git rebase 되돌리기**
    1. git reflog 확인
        - `git reflog` : git이 최근에 이동한 커밋의 히스토리를 출력(checkout까지 모두 포함)
    2. 원하는 commit hash 확인
        
        ![image.png](https://prod-files-secure.s3.us-west-2.amazonaws.com/045dcbf6-fcc4-489a-a593-b175b20a78f4/fe1b5ce4-4080-43aa-9aa3-ff5f6d7d99fb/image.png)
        
    3. git reset을 사용하여 되돌리기
        - 원하는 commit 버전으로 되돌린다.
        - `git reset —hrad 12a34bc5`

- 위의 과정들을 통해 내 로컬에서는 모두 복구 및 push를 성공적으로 진행하였다.


### 네 번째 이슈

- 내 로컬에선 이슈가 해결된 것 처럼 보였지만 push후 원격 저장소에 rebase로 인한 팀원들의 과거 commit 내용이 모두 내 브랜치에 한번 더 보여짐
- 해결 : 내 commit 이력으로 덮기 위해 main으로 이동하여 pull 후 당겨오는것이 아닌 브랜치 자체에서 브랜치를 pull
    - `git pull origin feat/16`