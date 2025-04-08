## 发布 alpha 版本

`package.json` 修改版本号 `1.2.0-alpha.0`

根目录下执行：

```
npm i
npm run build

npm whoami 看下当前用户是否正确

npm publish --tag=alpha --access=public
```

https://www.npmjs.com/package/@opentiny/tiny-toolkit-pro?activeTab=versions

看下版本发布到 npmjs 没？Total Files 和上一个版本是否一致？

## 验证

```
tiny config set registry https://registry.npmjs.org/
tiny config list
```

```
tiny install @opentiny/tiny-toolkit-pro@1.2.0-alpha.0

cat ~/.tiny/node_modules/@opentiny/tiny-toolkit-pro/package.json
```

```
tiny init pro
```

## 发布正式版本

修改版本号 `1.2.0`

```
npm i
npm run build

npm publish --access=public
```

验证：

```
tiny install @opentiny/tiny-toolkit-pro

cat ~/.tiny/node_modules/@opentiny/tiny-toolkit-pro/package.json
```

```
tiny init pro
```


