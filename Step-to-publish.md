# Steps to Publish NutritionAI-React-Native-SDK-v2


## Publish - Steps to publish SDK

1. Checkout `master` branch:
```
$ git checkout master
```
2. Merge `vx.x.x` to `master`:
```
$ git merge vx.x.x
```
3. Check again, make sure `package.json` to reflect the master version. E.g. '2.2.7'.
4. Push to remote:
```
$ git push
```
5. Tag the latest commit on `master` branch:
```
$ git tag -a '2.2.7' -m '2.2.7'
```
6. Push tags to `origin`:
```
$ git push origin master --tags
```
7. Publish the package to the Github Package Registry:
```
$ npm publish
```


