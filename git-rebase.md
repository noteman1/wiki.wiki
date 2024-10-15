```sh
git checkout -b feature main        # main에서 feature 브랜치 생성
# 코드 변경 및 기능 개발
git add .                           # 변경사항 스테이징
git commit -m "Add new feature"     # 변경사항 커밋
git checkout main
git pull origin main                # main 브랜치 최신화
git checkout feature
git rebase main                     # feature를 main에 rebase
# 충돌 발생 시
git status                          # 충돌 파일 확인
# 충돌 해결 (에디터로 충돌 파일 수정)
git add .                           # 해결된 충돌 스테이징
git rebase --continue               # rebase 계속
# 필요시 위의 충돌 해결 과정 반복
git push --force-with-lease origin feature  # 원격에 push
```