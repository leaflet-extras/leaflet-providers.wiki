# 10 seconds of work release process

```
git checkout master
git pull origin master
npm run release
git checkout gh-pages
git pull origin master
# <commit merge>
git push origin gh-pages
```