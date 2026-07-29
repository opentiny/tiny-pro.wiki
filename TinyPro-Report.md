---

description: TinyPro 当前Sprintboot与NestJS模板能力差异对比，以及与业务竞品部分能力差异  
created: 2026-07-29

---


## 一、HTTP 接口对照表

### 1.1 认证 Auth（`/api/auth`）

| # | 方法 | 路径 | 简介 | NestJS | Spring Boot | 前端 | 备注 |
|---|---|---|---|---|---|---|---|
| A01 | POST | `/auth/login` | 用户登录，返回双 Token | ✅ | ✅ | ✅ | Spring Boot 仅返回单 Token |
| A02 | POST | `/auth/logout` | 登出，吊销 Token | ✅ | ✅ | ✅ | |
| A03 | POST | `/auth/token/refresh` | 刷新令牌（Refresh Token） | ✅ | ❌ | ✅ | **Spring Boot 需补齐** |
| A04 | POST | `/auth/api-token` | 生成 API Token | ✅ | ❌ | — | **Spring Boot 需补齐** |
| A05 | POST | `/auth/revoke-api-token` | 撤销 API Token | ✅ | ❌ | — | **Spring Boot 需补齐** |
| A06 | POST | `/auth/kickOut`（或 `/user/kickOut`） | 强制下线 | ⚠️ service 内有 `kickOut()`，未对外暴露 | ❌ | — | 两端均需补齐对外接口 |
| A07 | GET | `/healthCheck` | 健康检查 | ✅ | ❌ | — | Spring Boot 建议用 Actuator `/actuator/health` |
| A08 | GET | `/auth/test` | 测试接口 | — | ✅ | — | Spring Boot 仅用于调试 |

### 1.2 用户 User（`/api/user`）

| # | 方法 | 路径 | 简介 | NestJS | Spring Boot | 前端 | 备注 |
|---|---|---|---|---|---|---|---|
| U01 | POST | `/user/reg` | 创建用户 | ✅ | ✅ | ✅ | |
| U02 | GET | `/user/info/:email?` | 获取用户信息 | ✅ | ✅ | ✅ | |
| U03 | DELETE | `/user/:email` | 删除用户 | ✅ | ✅ | ✅ | |
| U04 | PATCH | `/user/update` | 更新用户 | ✅ | ✅ | ✅ | |
| U05 | GET | `/user` | 分页查询 | ✅ | ✅ | ✅ | |
| U06 | PATCH | `/user/admin/updatePwd` | 管理员重置密码 | ✅ | ✅ | ✅ | |
| U07 | PATCH | `/user/updatePwd` | 用户改密 | ✅ | ✅ | ✅ | |
| U08 | POST | `/user/batch` | 批量删除 | ✅ | ✅ | ✅ | |
| U09 | GET | `/user/permission` | 获取用户权限列表 | ✅ (`getUserPermission`) | ❌ | — | **Spring Boot 需补齐** |

### 1.3 角色 Role（`/api/role`）

| # | 方法 | 路径 | 简介 | NestJS | Spring Boot | 前端 |
|---|---|---|---|---|---|---|
| R01 | POST | `/role` | 创建角色 | ✅ | ✅ | ✅ |
| R02 | GET | `/role` | 查询所有角色 | ✅ | ✅ | ✅ |
| R03 | GET | `/role/detail` | 分页角色详情（含权限/菜单） | ✅ | ✅ | ✅ |
| R04 | PATCH | `/role` | 更新角色 | ✅ | ✅ | ✅ |
| R05 | DELETE | `/role/:id` | 删除角色 | ✅ | ✅ | ✅ |
| R06 | GET | `/role/info/:id` | 角色详情 | ✅ | ✅ | ✅ |

### 1.4 菜单 Menu（`/api/menu`）

| # | 方法 | 路径 | 简介 | NestJS | Spring Boot | 前端 |
|---|---|---|---|---|---|---|
| M01 | GET | `/menu/role/:email` | 用户菜单树 | ✅ | ✅ | ✅ |
| M02 | GET | `/menu` | 完整菜单树 | ✅ | ✅ | ✅ |
| M03 | POST | `/menu` | 新建菜单 | ✅ | ✅ | ✅ |
| M04 | PATCH | `/menu` | 更新菜单 | ✅ | ✅ | ✅ |
| M05 | DELETE | `/menu` | 删除菜单 | ✅ | ✅ | ✅ |

### 1.5 权限 Permission（`/api/permission`）

| # | 方法 | 路径 | 简介 | NestJS | Spring Boot | 前端 |
|---|---|---|---|---|---|---|
| P01 | POST | `/permission` | 创建权限 | ✅ | ✅ | ✅ |
| P02 | PATCH | `/permission` | 更新权限 | ✅ | ✅ | ✅ |
| P03 | GET | `/permission` | 分页查询权限 | ✅ | ✅ | ✅ |
| P04 | DELETE | `/permission/:id` | 删除权限 | ✅ | ✅ | ✅ |

### 1.6 语言 Lang（`/api/lang`）

| # | 方法 | 路径 | 简介 | NestJS | Spring Boot | 前端 |
|---|---|---|---|---|---|---|
| L01 | POST | `/lang` | 创建语言 | ✅ | ✅ | ✅ |
| L02 | GET | `/lang` | 获取所有语言 | ✅ | ✅ | ✅ |
| L03 | PATCH | `/lang/:id` | 更新语言 | ✅ | ✅ | ✅ |
| L04 | DELETE | `/lang/:id` | 删除语言 | ✅ | ✅ | ✅ |

### 1.7 国际化 I18n（`/api/i18`）

| # | 方法 | 路径 | 简介 | NestJS | Spring Boot | 前端 |
|---|---|---|---|---|---|---|
| I01 | POST | `/i18` | 创建词条 | ✅ | ✅ | ✅ |
| I02 | GET | `/i18/format` | 格式化词条树 | ✅ | ✅ | ✅ |
| I03 | GET | `/i18` | 分页查询 | ✅ | ✅ | ✅ |
| I04 | GET | `/i18/:id` | 获取单条 | ✅ | ✅ | ✅ |
| I05 | PATCH | `/i18/:id` | 更新词条 | ✅ | ✅ | ✅ |
| I06 | DELETE | `/i18/:id` | 删除词条 | ✅ | ✅ | ✅ |
| I07 | POST | `/i18/batch` | 批量删除 | ✅ | ✅ | ✅ |

### 1.8 员工 Employees / 应用 / Mock

| # | 方法 | 路径 | 简介 | NestJS | Spring Boot | 前端 |
|---|---|---|---|---|---|---|
| E01 | POST | `/employee/getEmployee` | 批量查询员工 | ✅ | ✅ | ✅ |
| E02 | GET | `/employee/getEmployee/:id` | 单个员工 | ✅ | ✅ | ✅ |
| AP01 | GET | `/application` | 应用列表 | ✅ | ❌ | ⚠️ |
| MK01 | GET/POST | `/mock/*` | Mock 数据 | ✅ | ✅ | ✅ |

**接口计数**：总计 45 个契约接口
- ✅ 完全一致：37 个
- ❌ Spring Boot 缺失：6 个（A03 / A04 / A05 / A07 / U09 / AP01）
- ⚠️ NestJS 内部实现但未对外：1 个（A06 kickOut）

---

## 二、能力对照矩阵（非接口层）

### 2.1 鉴权与会话

| # | 能力 | NestJS | Spring Boot | 一致性 | 补齐建议 |
|---|---|---|---|---|---|
| S01 | JWT 访问令牌 | ✅ | ✅ | 一致 | — |
| S02 | JWT 刷新令牌 | ✅ | ❌ | 差异 | Spring Boot 实现 `/auth/token/refresh` |
| S03 | API Token（对外） | ✅ | ❌ | 差异 | Spring Boot 增加生成/校验/撤销 |
| S04 | 多设备登录上限 | ✅ `DEVICE_LIMIT` | ❌ | 差异 | Redis 维护 Token 列表 |
| S05 | 强制下线（kickOut） | ⚠️ 仅 service | ❌ | 差异 | 两端都补对外接口 |
| S06 | 公开接口注解 | ✅ `@Public()` | ✅ `@IsPublic` | 一致 | — |
| S07 | 权限注解 | ✅ `@Permission('x::y')` | ✅ `@PermissionAnnotation("x::y")` | 命名差异 | 建议统一命名 |
| S08 | 通配符权限（`*`） | ✅ | ✅ | 一致 | — |
| S09 | 密码加密算法 | SHA-256 + salt（自实现） | SHA-256 + salt（自实现） | 一致但弱 | 统一升级 BCrypt |
| S10 | 演示模式 | ✅ `PREVIEW_MODE` | ✅ `@Reject` + `reject.start` | 等价 | — |

### 2.2 数据层

| # | 能力 | NestJS | Spring Boot | 一致性 | 补齐建议 |
|---|---|---|---|---|---|
| D01 | ORM | TypeORM 0.3.22 | Spring Data JPA + MyBatis-Plus | 实现差异 | 不强制对齐 |
| D02 | 连接池 | mysql2 默认 | HikariCP | — | — |
| D03 | 数据库迁移 | ✅ `migrations/` + `migrate.js` | ❌ `ddl-auto=update` | 差异 | 引入 Flyway |
| D04 | 种子数据初始化 | ✅ 多 Initializer | ✅ `DataInitializer` | 实现差异 | 配合 Flyway schema/seed |
| D05 | 分布式初始化锁 | ✅ `install-lock.ts` (Redis) | ❌ | 差异 | Redisson / SET NX |
| D06 | 分页 | nestjs-typeorm-paginate | Spring Data Page + PageWrapper | 等价 | 响应结构对齐 `{items, meta}` |

### 2.3 缓存与会话存储

| # | 能力 | NestJS | Spring Boot | 一致性 |
|---|---|---|---|---|
| C01 | Redis 客户端 | ioredis 5.4 + redis 4.6 | spring-boot-starter-data-redis | — |
| C02 | 会话 Key 设计 | `user:{email}:token`、`at:{uid}:{jti}`、`rt:{uid}:{jti}`、`user:{email}:api:{tokenId}` | `user:{email}:token` | **NestJS 更细** |
| C03 | 分布式锁 | ✅ Lua + Redis | ❌ | 差异 |

### 2.4 国际化

| # | 能力 | NestJS | Spring Boot | 一致性 |
|---|---|---|---|---|
| L01 | 后端 i18n 框架 | nestjs-i18n 10.4 | Spring MessageSource | 等价 |
| L02 | DB 词条管理（Lang/I18） | ✅ | ✅ | 一致 |
| L03 | 语言解析 Header | `x-lang` | `Accept-Language` | **差异**，需统一 |
| L04 | 异常消息国际化 | ✅ | ✅（`exception.` 前缀） | 命名约定需统一 |

### 2.5 可观测与文档

| # | 能力 | NestJS | Spring Boot | 一致性 | 补齐建议 |
|---|---|---|---|---|---|
| O01 | 健康检查 | ✅ `/healthCheck` | ❌ | 差异 | Spring Actuator |
| O02 | Swagger / OpenAPI | ✅ `@nestjs/swagger` | ❌ 依赖被注释 | 差异 | 启用 springdoc + knife4j |
| O03 | 日志轮转 | ✅ Winston daily-rotate | ⚠️ 默认 Logback | 差异 | `logback-spring.xml` |
| O04 | 错误监控 | `utils/monitor.ts`（前端） | — | 前端单边 | 可选 Sentry |
| O05 | 配置 Schema 校验 | ✅ Joi (`config-schema.ts`) | ❌ | 差异 | `@ConfigurationProperties` + validation |

### 2.6 安全与最佳实践

| # | 能力 | NestJS | Spring Boot | 一致性 | 补齐建议 |
|---|---|---|---|---|---|
| SE01 | 跨域配置 | ✅ `app.enableCors` | ❌ 未显式配置 | 差异 | `WebMvcConfig.addCorsMappings` |
| SE02 | CSRF | ❌ | ❌ | 一致缺失 | 按 Cookie 策略决定 |
| SE03 | 限流 | ❌ | ❌ | 一致缺失 | NestJS: `@nestjs/throttler`；Spring: Sentinel |
| SE04 | 参数校验 | ✅ class-validator | ✅ spring-boot-starter-validation | 等价 | — |
| SE05 | 统一异常处理 | ✅ 异常过滤器 | ✅ `@RestControllerAdvice` | 等价 | 错误码体系需统一 |
| SE06 | 统一返回结构 | ✅ | ✅ `ApiResponse` | 命名差异 | 字段对齐 `{data, code, msg}` |

### 2.7 部署与容器

| # | 能力 | NestJS | Spring Boot | 一致性 |
|---|---|---|---|---|
| DE01 | Dockerfile | ✅ | ✅ 多阶段构建 | 一致 |
| DE02 | docker-compose | ✅ mysql + redis + app | ✅ mysql + redis + app | 一致 |
| DE03 | 健康检查探针 | ✅ | ❌ | 差异 |
| DE04 | 数据卷持久化 | ✅ | ✅ | 一致 |

### 2.8 测试

| # | 能力 | NestJS | Spring Boot | 一致性 |
|---|---|---|---|---|
| T01 | 单元测试框架 | Jest | JUnit 5 + Mockito | 等价 |
| T02 | HTTP 集成测试 | supertest | Spring Boot Test | 等价 |
| T03 | 业务模块覆盖 | auth/i18/menu/permission/role/user | 8 个 ControllerTest | 大致相当 |
| T04 | 基础设施覆盖 | db/redis/locker | ❌ | 差异 |
| T05 | 前端测试 | ❌ | — | 一致缺失（前端补 Vitest + Playwright） |

---

## 三、权限标识对照（按钮级 / 接口级）

前端 `v-permission` 指令与后端 `@Permission` 注解共享同一标识字符串。下表为现有全集：

| 标识 | 用途 | NestJS 注解位置 | Spring Boot 注解位置 | 前端使用点 |
|---|---|---|---|---|
| `user::add` | 创建用户 | ✅ | ✅ | ✅ |
| `user::remove` | 删除用户 | ✅ | ✅ | ✅ |
| `user::update` | 更新用户 | ✅ | ✅ | ✅ |
| `user::query` | 查询用户 | ✅ | ✅ | ✅ |
| `user::password::force-update` | 强制改密 | ✅ | ✅ | ✅ |
| `user::batch-remove` | 批量删除 | ✅ | ✅ | ✅ |
| `role::add` / `role::update` / `role::remove` / `role::query` | 角色管理 | ✅ | ✅ | ✅ |
| `menu::add` / `menu::update` / `menu::remove` / `menu::query` | 菜单管理 | ✅ | ✅ | ✅ |
| `permission::add` / `permission::update` / `permission::remove` / `permission::get` | 权限管理 | ✅ | ✅ | ✅ |
| `lang::add` / `lang::update` / `lang::remove` / `lang::query` | 语言管理 | ✅ | ✅ | ✅ |
| `i18n::add` / `i18n::update` / `i18n::remove` / `i18n::query` / `i18n::batch-remove` | 国际化 | ✅ | ✅ | ✅ |

**命名差异提醒**：NestJS 使用 `permission::get` 与 `permission::query` 混用（Spring Boot 统一用 `permission::get`），建议两端统一。

---

## 四、数据模型对照

| 实体 | NestJS (`libs/models/src/`) | Spring Boot (`entity/po/`) | 字段一致性 |
|---|---|---|---|
| User | `user.ts` | `User.java` | ✅ 基本一致（含部门、试用期、合同等 HR 字段） |
| Role | `role.ts` | `Role.java` | ✅ 多对多 user/permission/menu |
| Permission | `permission.ts` | `Permission.java` | ✅ name + desc |
| Menu | `menu.ts` | `Menu.java` | ✅ 树形 + component + locale |
| Lang | `lang.ts` | `Lang.java` | ✅ |
| I18 | `i18.ts` | `I18.java` | ✅ |
| Employee | Sequelize 模型 | `Employee.java` | ⚠️ NestJS 用 Sequelize（与其他模块 TypeORM 不统一） |
| Application | `application.ts` | ❌ | ❌ Spring Boot 缺失 |

---

## 五、配置项对照（关键 env / properties）

| 配置 | NestJS | Spring Boot | 备注 |
|---|---|---|---|
| 数据库主机 | `DATABASE_HOST` | `spring.datasource.url` | |
| 数据库端口 | `DATABASE_PORT` | 同上 | |
| 数据库用户 | `DATABASE_USERNAME` | `spring.datasource.username` | |
| 数据库密码 | `DATABASE_PASSWORD` | `spring.datasource.password` | |
| 数据库名 | `DATABASE_NAME` | — | |
| Redis 主机 | `REDIS_HOST` | `spring.data.redis.host` | |
| Redis 端口 | `REDIS_PORT` | `spring.data.redis.port` | |
| JWT 密钥 | `AUTH_SECRET` | `jwt.secret` | |
| 访问 Token TTL | `REDIS_SECONDS` | ❌ | Spring Boot 需补 |
| 刷新 Token TTL | `REFRESH_TOKEN_TTL` | ❌ | Spring Boot 需补 |
| 设备数量上限 | `DEVICE_LIMIT` | ❌ | Spring Boot 需补 |
| 演示模式 | `PREVIEW_MODE` | `reject.start` | 命名不一致 |
| Swagger 开关 | `ENABLE_SWAGGER` | ❌ | Spring Boot 需补 |
| 自动同步表结构 | `DATABASE_SYNCHRONIZE` | `spring.jpa.hibernate.ddl-auto` | |

---

## 六、能力差异汇总（Spring Boot 待补齐清单）

> 仅列出 Spring Boot 模板相对 NestJS 模板的缺失/差异项，按优先级排序。

### P0（安全与契约对齐）

- [ ] **BC-1** 实现 `/auth/token/refresh` 双令牌机制
- [ ] **BC-2** 实现 `/auth/api-token` + `/auth/revoke-api-token`
- [ ] **BC-3** 实现多设备登录上限（`app.auth.device-limit`）
- [ ] **BC-4** 密码加密升级为 BCrypt（含历史哈希平滑迁移）
- [ ] **BC-5** 配置类化 + `@Validated` 校验
- [ ] **BC-6** 引入 Flyway 数据库迁移

### P1（可观测与文档）

- [ ] **OB-1** 引入 `spring-boot-starter-actuator` 健康检查
- [ ] **OB-2** 启用 `springdoc-openapi` + Knife4j，所有 Controller 增加注解
- [ ] **OB-3** 自定义 `logback-spring.xml` 日志轮转
- [ ] **OB-4** 分布式初始化锁（Redisson / SET NX + Lua）

### P2（一致性收敛）

- [ ] **UN-1** 统一权限标识命名（`permission::get` vs `query`）
- [ ] **UN-2** 统一国际化 Header（`x-lang` vs `Accept-Language`）
- [ ] **UN-3** 显式 CORS 配置
- [ ] **UN-4** 统一异常 key 命名前缀（`exception.*`）
- [ ] **UN-5** 统一错误码体系与响应结构 `{data, code, msg}`
- [ ] **UN-6** 补齐 `Application` 模块（或两端都裁剪）

### P3（基础设施补强）

- [ ] **TS-1** 补 `JwtUtilTest` / `RedisUtilTest` / `PermissionAspectTest` / `UserGuardsFilterTest`
- [ ] **CL-1** 明确 Spring Cloud 边界（如对外称 Spring Cloud，需引入 Nacos / Sentinel / OpenFeign）

---

## 七、共同补齐清单（两端均缺失）

> 这些是面向「企业级中后台」的标准能力，建议两端同步交付，避免再次产生能力漂移。

- [ ] **CO-1** 字典管理（DictType + DictData）
- [ ] **CO-2** 操作日志（AOP 采集）
- [ ] **CO-3** 登录日志
- [ ] **CO-4** 在线用户 + 强制下线
- [ ] **CO-5** 数据权限（部门 + 数据范围）
- [ ] **CO-6** 文件上传 / 对象存储（本地 / MinIO / OSS / S3）
- [ ] **CO-7** 消息中心 + WebSocket 推送
- [ ] **CO-8** 定时任务管理（Quartz / Node-Schedule）
- [ ] **CO-9** Excel 导入导出通用组件
- [ ] **CO-10** 代码生成器（表结构 → 前后端 CRUD）
- [ ] **CO-11** 限流（`@nestjs/throttler` / Sentinel）
- [ ] **CO-12** 富文本 / Markdown 编辑器统一封装
