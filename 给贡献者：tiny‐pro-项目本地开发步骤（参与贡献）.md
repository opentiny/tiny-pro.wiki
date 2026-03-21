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
pnpm dev:backend
```

**启动前端**

```
pnpm dev
```

访问：[http://localhost:3031](http://localhost:3031)

可以开始开发和调试啦！

## 注意事项

默认情况下启动的 TinyPro 项目，只有只读权限，没有写权限，如果需要写权限，编辑菜单等内容，需要注释掉以下代码：

tiny-pro/template/nestJs/src/app.module.ts

```diff
providers: [
-  {
-    provide: APP_GUARD,
-    useClass: RejectRequestGuard,
-  }
]
```

配置 `nestJs/.env` 环境变量即可，不需要注释代码了。

```yaml
# 是否启用演示模式
PREVIEW_MODE=false
```

有时需要删除数据库，重新初始化数据库，这时经常会出现无法登录的情况，需要执行 Redis 的 `flushdb` 命令。

先执行 `redis-cli` 进入 Redis 命令终端，然后执行 `flushdb` 刷新 Redis 数据库。
