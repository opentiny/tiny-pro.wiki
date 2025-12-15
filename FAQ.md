## 点击登录按钮，/auth/login 接口报错 500，查看日志提示：structuredClone is not defined

原因是 Node.js 版本太低，需要升级到 Node.js 18 及以上版本

```
ERROR [ExceptionsHandler] structuredClone is not defined
```

## 登录失败，登录接口报错：Invalid setExpirationTime input

原因是环境变量未配置

```
ERROR [ExceptionsHandler] Invalid setExpirationTime input
```
