## 克隆代码到本地

```
# https
git clone https://github.com/opentiny/tiny-pro.git

# or ssh
# git clone git@github.com:opentiny/tiny-pro.git

# or GitHub CLI
# gh repo clone opentiny/tiny-pro
```

## 安装和启动 MySQL / Redis

TinyPro 是一个包含前后端的完整后台管理项目模板，后端依赖 MySQL / Redis 数据库，需要先启动。

参考以下文章：[https://juejin.cn/post/7488905111479451688](https://juejin.cn/post/7488905111479451688)

MySQL 启动之后需要创建一个空的 demo_tiny_pro 数据库。

## 安装依赖

```shell
pnpm i
```

## 启动前后端

**启动后端**

复制 `tiny-pro/template/nestJs/.env.example`，命名为：`.env`。

```
pnpm -F tiny-pro-nestjs start
```

**启动前端**

```
pnpm -F tiny-pro-vue start
```

访问：[http://localhost:3031](http://localhost:3031)

可以开始开发和调试啦！
