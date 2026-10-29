# 4-JWT身份认证

> 本页由第四次主题授课课件《JSON Web Token (JWT)》轻度扩写而成，主题为「前后端分离项目中的身份认证」。忠于原课件主题，仅做连句、补上下文、纠翻译腔、重新归纳。

## 基本概念

前后端分离项目里，身份认证要回答三个不同的问题：

| 概念 | 问题 | 示例 |
|---|---|---|
| **认证** Authentication | 你是谁？ | 账号密码、扫码、指纹 |
| **授权** Authorization | 你能干什么？ | 只能看自己的订单 |
| **会话** Session | 「已登录」这个事实谁来记？ | Session-Cookie、JWT |

**关键认知**：JWT 只解决「认证」和「会话」两个问题的一部分。实践中最常见的致命错误，是以为「接口加了 JWT 校验 = 安全了」，结果把 `/api/orders/123` 改成 `/124` 就能看到别人的订单（直接对象引用漏洞）。JWT 证明「你是张三」，**不证明**「这订单是张三的」——资源归属（授权）必须单独校验。

### HTTP 是无状态的

HTTP 本身不记得「上一次请求是谁发的」，每次请求都是独立的拜访。由此引出的核心问题是：**如何安全、高效地证明「你是你」？** 它拆解为几个具体诉求：

- 登录后才能访问个人订单 → **权限控制**
- 开放 API 防止匿名恶意调用 → **接口安全**
- 手机端与 PC 端同时在线且状态一致 → **多端一致性**
- 审计要能追溯「谁做了什么」 → **可追溯**

## 传统方案：Session-Cookie

最直观的做法，是让服务端记住会话状态：

![Session-Cookie 认证流程](images/session-cookie-flow.png)

**图 1：Session-Cookie 认证流程**

流程（如图 1 所示）：浏览器 `POST /login` 提交账号密码 → 服务器创建 Session（如 `abc → userId=42`）→ 通过 `Set-Cookie: SESSION=abc` 下发 → 后续 `GET /orders` 携带 Cookie → 服务器按 `abc` 查会话 → 得到 `userId=42` → 返回订单数据。

### Session 的问题

| 问题 | 具体表现 | 代价 |
|---|---|---|
| **状态集中** | 多节点需共享 Session（Redis） | Redis 成新单点 |
| **跨域受限** | 前后端分域需 CORS | 联调障碍 |
| **移动端不友好** | App/小程序无 Cookie 容器 | 多端各写一套 |
| **扩容成本** | 每加实例都要接同一份存储 | 不能「无脑加机器」 |

## JWT 的本质：把状态搬到客户端

![JWT 与 Session 状态对比](images/jwt-vs-session.png)

**图 2：JWT 与 Session 状态对比**

JWT 与 Session 的根本区别在于「状态」存在哪里（如图 2 所示）：**JWT 把状态放客户端**（服务端只存签名令牌，验签、不存会话），**Session 把状态放服务端**（只存 SessionID，会话数据放 Redis/内存）。由此带来两条必然结果：

- 服务端无状态，无法收回已发令牌；
- 客户端能看见令牌内容。

## JWT (JSON Web Token) 的定义

RFC 7519（2015-05）定义：**紧凑的、URL 安全的、自包含的令牌格式，用于传递经过签名的声明（Claims）。**

- **紧凑 Compact**：一行字符串，可放请求头 / URL / Cookie；
- **自包含 Self-contained**：令牌内带用户标识与声明，业务方不必回查库即可做**基础校验**；
- **声明 Claims**：一组键值对（JSON），描述「谁、何时、能做什么」。

JOSE 家族：JWS（签名，RFC 7515）、JWE（加密，7516）、JWK（密钥，7517）、JWA（算法，7518）。日常所说的 JWT，大多数是 **JWS 形态**——只签名、不加密。

## JWT 的优势

- **自包含**：网关/服务可直接判定身份；
- **无状态**：天然水平扩展；
- **跨域友好**：走 `Authorization` 头，不依赖 Cookie；
- **多端统一**：Web / App / 小程序 / 服务间共用；
- **标准化**：RFC + 各语言成熟库。

## JWT 的代价

- **不可撤销**；
- **内容公开可读**；
- **体积不经济**；
- **泄露即等价于该用户**；
- **排错更依赖规范**（时钟、算法、前缀、预检）。

## JWT 的整体结构

JWT 由三部分组成，用 `.` 分隔，格式为 `Header.Payload.Signature`。

### 组成部分 1：Header

| 字段 | 含义 | 说明 |
|---|---|---|
| `alg` | 签名算法 | HS256 / RS256 / ES256 / none |
| `typ` | 类型 | 固定 JWT（可省，建议保留） |
| `kid` | 密钥标识 | 多密钥轮换时指明用哪个 |

处理：JSON → Base64URL → Header 段。

两个注意：

1. **`alg` 客户端可修改**——服务端不应通过 header 里的 `alg` 来选算法，必须用自己配置的密钥/算法校验签名；
2. **`kid` 是任意字符串**——若拿去拼 SQL / 路径 / URL，会导致注入漏洞。

### 组成部分 2：Payload

| 声明 | 含义 | 说明 |
|---|---|---|
| `iss` | 签发者 | 建议填服务标识（如 practice-api） |
| `sub` | 主体 | 通常放用户 ID |
| `aud` | 接收方 | 多系统共用令牌时必填 |
| `exp` | 过期时间 | Unix 秒 |
| `nbf` | 生效时间 | 早于此时间无效 |
| `iat` | 签发时间 | Unix 秒 |
| `jti` | 令牌唯一 ID | 防重放 / 黑名单 |

### Payload 中的内容

| 可放 | 用户 ID、用户名、粗粒度角色、租户 ID、`type`、`jti` |
|---|---|

**禁止放入的内容及原因：**

| 禁止内容 | 原因 |
|---|---|
| 密码 / 密码哈希 | 明文可读，等于泄露 |
| 身份证号、手机号、住址 | 个人隐私，违反数据保护要求 |
| 银行卡、支付凭证 | 直接资金风险 |
| 大段业务数据 | 令牌膨胀，每请求都在传输 |

### 组成部分 3：Signature 的生成

![JWT 签名生成流程](images/jwt-signature.png)

**图 3：JWT 签名生成流程**

签名公式（如图 3 所示）：

```
H    = base64url(Header)
P    = base64url(Payload)
data = H + "." + P
S    = Sign(data, secretOrPrivateKey, alg)
token = data + "." + base64url(S)
```

### 签名算法

![签名算法对比](images/signature-algorithms.png)

**图 4：签名算法对比**

| 类别 | 算法 | 密钥模型 | 建议 | 场景 |
|---|---|---|---|---|
| HMAC（对称） | HS256/384/512 | 签发验证同一把 Secret | ≥ 32 字节 | 单体、内部服务、课程项目 |
| RSA（非对称） | RS256/384/512 | 私钥签名、公钥校验 | ≥ 2048 bit | 微服务、跨机构、第三方登录 |
| ECDSA（非对称） | ES256/384 | 同上，密钥与签名更短 | P-256 | 移动端、体积敏感 |

**签名不是加密！** 签名只保证「内容没被篡改、确实由持有密钥方签发」，不保证「内容保密」——Payload 依然是明文可读的。

## 双令牌机制

![双令牌机制](images/dual-token-mechanism.png)

**图 5：双令牌机制**

| | Access Token | Refresh Token |
|---|---|---|
| 有效期 | 短（15–30 分） | 长（7–30 天） |
| 用途 | 访问业务接口 | 换新令牌 |
| 存储 | 内存 / sessionStorage | HttpOnly Cookie（推荐） |
| 服务端是否存 | 不存（或仅黑名单） | 必须存（Redis） |
| 泄露影响 | 窗口小 | 窗口大，需重点保护 |

两个要点：

1. 用 `type` 声明区分两种令牌——Access Token **只能**访问业务接口、Refresh Token **只能**换新令牌（反之亦然）；
2. **刷新即轮换**：旧 refresh 作废；若旧 refresh 被二次使用 → 判定泄露 → 撤销该用户全部会话。

![双令牌流转流程](images/dual-token-flow.png)

**图 6：双令牌流转流程**

完整流转（如图 6 所示）：

1. 用户输入账号密码登录 → `POST /auth/login`；
2. 服务端校验身份，生成 **Access（短期）+ Refresh（长期）**，返回两个令牌；
3. 前端把 Access 放内存/存储、Refresh 放 HttpOnly Cookie；
4. `GET /api/data` 带 Access 访问业务接口：
   - Access 未过期 → 正常响应；
   - Access 已过期（401）→ `POST /auth/refresh` 带 Refresh；
5. 服务端校验 Refresh 有效且未被吊销：
   - Refresh 有效 → 签发新 Access（可选轮换 Refresh）→ 重试原请求；
   - Refresh 也失效 → 跳回登录页重新登录。

### 前端：令牌存哪里？

![前端令牌存储方案](images/token-storage.png)

**图 7：前端令牌存储方案**

| 方案 | XSS | CSRF | 刷新保留 | 适用 |
|---|---|---|---|---|
| 内存变量 | 低 | 无 | × 靠 refresh token 恢复 | 高安全 + 有 refresh |
| localStorage | 高（任何 XSS 都能读走） | 无 | √ | 课程项目 |
| sessionStorage | 高，但关标签即清 | 无 | √ | 临时会话 |
| HttpOnly Cookie | 低（JS 读不到） | 有 → 需 CSRF Token | √ | 生产推荐 |

### 日常学习推荐

- access token 放内存 / sessionStorage；refresh token 放 HttpOnly Cookie + https + `SameSite=Lax`；
- 业务接口用 `Authorization: Bearer` 传 access（不受 CSRF 影响）；
- 若用 localStorage，必须在设计文档写明风险；
- 另：`Bearer` 后必须有**一个空格**，前后端约定死一种写法。

## 常见误区

![JWT 常见误区（1–5）](images/jwt-myths.png)

**图 8：JWT 常见误区（1–5）**

![JWT 常见误区（6–10）](images/jwt-myths-2.png)

**图 9：JWT 常见误区（6–10）**

| # | 误区 | 事实 |
|---|---|---|
| 1 | JWT 是加密的，别人看不到 | JWS 只签名，payload 明文可读 |
| 2 | 用了 JWT 就安全了 | 安全来自密钥管理 + 校验 + 资源鉴权 |
| 3 | JWT 可以替代 OAuth2 | 一个是格式，一个是流程 |
| 4 | payload 放手机号没关系 | 拿到令牌的人都能读 |
| 5 | access 设一年省得总登录 | 泄露 = 长期失守，应分钟级 |
| 6 | 前端藏按钮就实现了权限 | 后端必须独立校验 |
| 7 | 签发即不可作废，所以做不了登出 | 黑名单 / 版本号 / 短 TTL |
| 8 | localStorage 是官方推荐 | 有 XSS 风险，生产多用 HttpOnly Cookie |
| 9 | 签名验证通过就能访问该资源 | 签名只验证身份，授权要单独校验 |
| 10 | `parseClaimsJwt` 和 `parseClaimsJws` 差不多 | 前者不验签，误用等于没有安全 |
