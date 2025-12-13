## 发布 alpha 版本

`package.json` 修改版本号 `1.2.0-alpha.0`

根目录下执行：

```
pnpm i
pnpm build

npm whoami 看下当前用户是否正确

npm publish --tag=alpha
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
pnpm i
pnpm build

npm publish
```

验证：

```
tiny install @opentiny/tiny-toolkit-pro

cat ~/.tiny/node_modules/@opentiny/tiny-toolkit-pro/package.json
```

```
tiny init pro
```

## 自动发布

打 `v*` 开头的 tag，会自动发布 `@opentiny/tiny-toolkit-pro`，版本号从 `package.json` 中的 `version` 获取。

- 如果版本号带 `alpha/beta/rc`，比如：`v1.3.0-beta.0`，那么发布时会带上对应的 `--tag` 标记，并发布对应的版本
- 如果不带任何标记，比如：`v1.3.0`，那么会发布 latest 版本，并自动生成 `Release Notes`

打 tag 的方式（记得提前修改 `package.json` 中的 `version`）：

```shell
git tag -a v1.3.0 -m "release v1.3.0 xxx"
git push origin v1.3.0
```

本地执行以上命令后，会自动跑流水线发布版本。
