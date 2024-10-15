```sh
mkdir integrated_repo
cd integrated_repo
git init
git remote add repo1 <repo1의 URL>
git remote add repo2 <repo2의 URL>
git fetch repo1
git fetch repo2
git merge repo1/master --allow-unrelated-histories
git merge repo2/master --allow-unrelated-histories
git add .
git commit -m "Merge repositories"
git push origin master
```