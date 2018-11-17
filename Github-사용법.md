## Merge 전략

- merge
  - ff merge
    - branch에서 push한 내용 그대로 merge
  - no-ff merge [v]
    - merge commit을 생성하면서 merge
> 기본적으로 merge를 하게 되면, 변경 사항을 확인해서 자동으로 ff 또는 no-ff를 해주지만, 우리는 no-ff를 기본적으로 진행!

- rebase
  - feature에서 develop을 rebase
    - 가독성을 높이기 위해
    - 테스트를 각 feature 별로 진행

## Branch 전략
- git flow
- hub flow
- lab flow

### J-flow

- master (릴리즈 버전만)
  - master `merge` 시 `commit` 메세지 Tag에 version을 표시

- develop (전체 테스트 진행)
  - 테스트 완료시 master로 `merge`

- feature (작업단위 별로 branch 생성)
  - 예 : feature/vcs-140-login
  - 각 테스트는 feature에서 진행!

> 각자 feature 에서 개발한 내용을 테스트 하기 위해 develop branch를 `rebase`하고 테스트 통과시 `merge`




