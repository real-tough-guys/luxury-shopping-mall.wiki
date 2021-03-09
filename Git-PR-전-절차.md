1. 본인이 작업할 branch 만들기 -> git checkout -b [branch 이름] 작업 전에 git pull --rebase origin develop
2. 작업하고 커밋하고 푸시하기
3. git fetch
4. git pull --rebase origin develop
5. 충돌나면 해결하기. intelij에 VCS -> Git Resolve Conflict 이용하면 편함
6. git push -f origin develop
7. PR하기. 