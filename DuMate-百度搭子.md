# DuMate 百度搭子

DuMate 是本仓库的第四个平台。它与另外三个平台最大的不同：**登录态是百度云的 Cookie，
没有可自动化的授权页**，所以从 v1.0.8 起改为在控制台**粘贴 Cookie**登录，不再需要浏览器插件。

本文记录实现依据与限制。

---

## 一、为什么是粘贴 Cookie

| 事实 | 后果 |
|---|---|
| 登录态是 Cookie（关键为 `BDUSS` + `bce-user-info`） | 需要用户从浏览器导出 |
| 没有可自动化的 OAuth / 授权页 | 无法像 WorkBuddy/Qoder 那样轮询登录 |
| 账号密码直连要过图形验证码 | 不适合做服务端自动登录 |
| 服务部署在 NAS（Linux 无 GUI） | 服务端自己拉不起浏览器 |

v1.0.8 之前曾用浏览器扩展读取 httpOnly cookie，但扩展需要用户安装、维护成本高，
且百度侧改版频繁；现在直接用「粘贴 Cookie」，**零插件、换机器也不用装东西**。

---

## 二、登录链路

```
控制台「添加账号」→ 创建登录会话（15 分钟）
   ↓
用户登录 console.bce.baidu.com/dumate/，复制整段 Cookie
   ↓
POST /dumate/api/login/claim  { "text": "BDUSS=…; bce-user-info=…" }
   ↓
服务端先 GET loginBonusInfo 只读验证
   ↓ 通过才入库（AES-256-GCM，cookie 存 Ext 字段）
账号出现在列表
```

要点：

- **只读验证后再入库**：cookie 无效时直接拒绝，不会把半截账号写进列表。
- **账号幂等**：`bce-user-info` 相同的账号重复粘贴只更新 Cookie，不重复建号。
- **关键 Cookie**：`BDUSS` 与 `bce-user-info` 缺一不可；游客态两条都没有。

---

## 三、请求头（掉线的根因）

签到与状态查询都走 `console.bce.baidu.com`，Cookie 认证，但**不是只带 Cookie 就行**：

```
Cookie: <整串 Cookie>
csrftoken: <bce-user-info 的值，去掉外层引号>
X-Requested-With: XMLHttpRequest
Origin: https://console.bce.baidu.com
Referer: https://console.bce.baidu.com/dumate/
```

**缺 `csrftoken` 会被网关打回登录页**，表现为「莫名掉线」——这是按 SigninHub 实测口径
修正的核心点。`csrftoken` 不是独立 Cookie，而是从 `bce-user-info` 解码/去引号得到。

---

## 四、签到接口

| 用途 | 方法 | 路径 |
|---|---|---|
| 查签到状态 | GET | `/api/dumate/points/loginBonusInfo` |
| 签到领奖 | POST | `/api/dumate/points/loginBonus` |

`loginBonusInfo` 返回结构：

```json
{
  "code": 0,
  "result": {
    "totalTimes": 2,
    "totalPoints": 1000,
    "hasIssued": true,
    "signInDays": ["2026-12-01"]
  }
}
```

**每日 +500 积分**。

### 签到状态机

```
1. GET loginBonusInfo
2. hasIssued == true → already（直接返回，绝不发 POST）
3. POST loginBonus
4. 再 GET loginBonusInfo 复读验证：
   - signInDays 含今日 / hasIssued 变 true → checked
   - 仍未签 → 才算失败
```

**为什么先查后签**：已签时上游对重复 POST 的返回不稳定，先查可以避免把「本来就已签」
误判成「签到失败」，也少一次写请求。

### 未登录的判据（按响应结构，不只看状态码）

| 表现 | 判定 |
|---|---|
| `200` + 登录页 HTML | 未登录 |
| `200` 但响应不是 JSON | 未登录 |
| `message.redirect` 非空 | 未登录（被重定向） |
| `401` / `403` | 未登录 |
| `5xx` | 网关错误，**不算**登录失效，只记日志 |

---

## 五、保持在线

DuMate **没有可续期的 token**，会话就是 Cookie。所以保活的方式是：

- 容器每 4 小时（默认 6 个时间点）用正确请求头**只读**查一次 `loginBonusInfo`；
- **绝不发签到写请求**；
- 只针对 DuMate，不会给 Trae / WorkBuddy / Qoder 发请求。

```env
DUMATE_KEEPALIVE_SLOTS=00:05,04:05,08:05,12:05,16:05,20:05
# off = 关闭
```

---

## 六、多账号

每账号一条记录、一份独立 Cookie，签到各用自己的 Cookie。
重复粘贴同一账号只更新 Cookie，不会重复建号。

---

## 七、排错

| 现象 | 处理 |
|---|---|
| 粘贴后提示「缺少关键 Cookie」 | 必须含 `BDUSS` 与 `bce-user-info`，复制 `console.bce.baidu.com` 的完整 Cookie |
| 粘贴后提示「登录失效」 | Cookie 已过期，重新登录浏览器再复制 |
| 签到显示「已签」但没加分 | 正常：今日在客户端已经签过，上游不会再发 |
| 每隔几天掉线 | 检查容器时间是否准确；`csrftoken` 由 `bce-user-info` 生成，Cookie 更新后需重新粘贴 |
| 换机器后要重新登录 | 正常：Cookie 与设备无关，但需要重新粘贴一次 |
