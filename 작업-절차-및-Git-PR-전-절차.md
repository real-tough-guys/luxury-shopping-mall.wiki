1. branch 만들기 전에 develop branch 최신화 하기!
    - develop 브랜치에서
    - git fetch origin develop
    - git pull origin develop
2. 본인이 작업할 branch 만들기 -> git checkout -b [branch 이름]
    - branch 이름은 [feat, refactor, fix 등등 git commit 메세지 컨벤션 참조]/luxury-shop-[이슈 번호]로 하기로 했음.
    - ex) feat/luxury-shop-1, refactor/luxury-shop-8
3. 작업하고 커밋하고 푸시하기 PR 보내기
4. 코드리뷰를 받고 develop에 Merge 전에 충돌을 방지해야함.
    - git fetch
    - git pull --rebase origin develop
    - 충돌나면 해결하기. intelij 상단 메뉴 중 VCS -> Git Resolve Conflict 이용하면 편함
    - git push -f origin [자신이 만든 브랜치]
    - PR에서 Merge 버튼 누르기 or 직접 merge 하기