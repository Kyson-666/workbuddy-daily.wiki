# DuMate 百度搭子

DuMate 是本仓库 v1.0.1 新增的第四个平台。它与另外三个平台最大的不同：**登录态是 httpOnly cookie，
必须由浏览器扩展读取**，所以登录链路多了一个扩展。

本文记录实现依据与限制，都是实测得到的，不是推测。

---

## 一、为什么需要浏览器扩展

| 事实 | 后果 |
|---|---|
| 百度登录态是 httpOnly cookie（`bce-session` / `bce-sessionid`） | 网页 JS 读不到，只能靠扩展或 CDP |
| 纯 HTTP 复现 `BDUSS → bce-sessionid` 的 CAS 交换不稳定 | 不适合做服务端自动登录 |
| 账号密码直连要过图形验证码 | 同上 |
| 服务部署在 NAS（Linux 无 GUI） | 服务端自己拉不起浏览器 |

结论：**登录动作必须在有浏览器的机器上完成，而 NAS 只负责收 cookie**。
浏览器扩展通过 `chrome.cookies` API 能读 httpOnly cookie（扩展权限高于页面脚本），
这就是选扩展而不是 CDP 的原因 —— 扩展更轻、用户只装一次、换机器可从控制台重新下载。

---

## 二、登录链路

```
控制台「添加账号」
   ↓ 把 NAS 地址 + 登录密码交给扩展（页面消息传递，不硬编码）
扩展读取 httpOnly cookie
   ↓ 后台打开 console.bce.baidu.com/dumate/ 完成 CAS 握手，补种 bce-session
扩展回传 cookie 数组 → POST /dumate/api/login/claim
   ↓
服务端用 cookie 调 /api/dumate/app/token/get 换 app token
   ↓ 失败即拒绝，不发半截账号入列表
AES-256-GCM 加密入库（cookie 走 Ext 字段）
```

要点：

- **扩展不存 NAS 地址**：每次由控制台页面传入，所以同一个扩展能连任意 NAS。
- **权限最小化**：只申请 `cookies` + `tabs`，host 限定 `baidu.com` / `bce.baidu.com`；
  NAS 地址的 host 权限在登录时**动态申请**（MV3 的 `optional_host_permissions`），
  不加 `<all_urls>`，不在后台静默抓取。
- **账号幂等**：同一个百度账号（按 `bce-login-accountid` 判定）重复登录只更新 cookie，不重复建号。

---

## 三、签到接口（实测确认）

签到走 `console.bce.baidu.com` 域，**Cookie 认证**，不需要 app token。

| 用途 | 方法 | 路径 |
|---|---|---|
| 查签到状态 | GET | `/api/dumate/points/loginBonusInfo` |
| 签到领奖 | POST | `/api/dumate/points/loginBonus` |
| 积分口径对照 | GET | `/api/dumate/points/quota_overview` |
| 换 app token（对话链路用） | POST | `/api/dumate/app/token/get` |

`loginBonusInfo` 返回结构：

```json
{
  "code": 0, "success": true,
  "result": {
    "totalTimes": 2,
    "totalPoints": 1000,
    "hasIssued": true,
    "signInDays": ["2026-11-12", "2026-11-13"]
  }
}
```

**每日 +500 积分**：`totalTimes=2` 对应 `totalPoints=1000`，与 `quota_overview` 里两条
`source:"login_bonus"` 各 500 完全吻合。

### 签到状态机（实现依据）

```
1. GET loginBonusInfo
2. hasIssued == true  → already（直接返回，绝不发 POST）
3. POST loginBonus
4. 再 GET loginBonusInfo 复读验证：
   - signInDays 含今日 / hasIssued 变 true → checked，积分 = 前后 totalPoints 差值
   - 仍为 false → 才算失败（重试 2 次）
```

**为什么 `hasIssued` 时不发 POST**：实测上游对重复签到返回 HTTP 200 +
字符串 code `"InternalServerError"`（不是标准错误码）。如果先 POST 再判断，会把
"本来就已签" 误判成 "签到失败"。

**为什么要复读**：POST 与状态查询之间可能被官方客户端抢先签了，只看 POST 返回会误判。
积分也以复读差值为准，**不依赖 POST 返回体里的积分数**。

### 积分字段注意

`quota_overview` 的 `usedPoints` / `totalPoints` 是**字符串化小数**（`"705.48"` / `"6000.00"`），
当 number 解析会出错。

---

## 四、多账号

每账号一条记录、一份独立 cookie。签到各自用 Cookie 调 `loginBonus`，
N 个账号 = N 条记录，不需要多实例、不需要多容器。

在扩展里换百度账号登录一次，就会追加一个新账号；重复登录同一账号只更新。

登录第二个账号时，浏览器里还留着上一个账号的 cookie，登录页通常会直接显示那个号。
这时需要在页面里**退出或切换账号**。扩展不会因为「存在登录痕迹」就认为登录完成，
而是比对身份类 cookie（`bce-session` / `BDUSS` / `bce-login-accountid` 等）的签名，
只有相对启动基线发生变化、且连续两次采样一致，才进入握手与回传阶段。

---

## 五、部署与扩展托管

```yaml
environment:
  DUMATE_EXTENSION_DIR: /data/extension
volumes:
  - ./data:/data
  - ./dumate-extension:/data/extension   # 扩展包持久化
```

- 扩展包由服务自身托管：`GET /dumate/extension/list`、`GET /dumate/extension/<file>`（**需登录口令**）
- 镜像内预置初始版本，首次启动若宿主目录为空会自动播种
- **更新扩展**：替换宿主 `dumate-extension/` 里的文件即可，**不用重建镜像**
- 只允许 `.crx` / `.zip`，防路径穿越

---

## 六、已知限制

| 限制 | 说明 |
|---|---|
| 首次要装扩展 | 浏览器安全策略不允许网页一键静默安装自托管扩展，只能「下载 → 开发者模式加载」两步 |
| 登录态会过期 | cookie 过期后签到报「缺登录 cookie」，重新用扩展登录一次即可 |
| 属客户端逆向 | 无官方 API 授权，**仅限个人自用**，请勿对外分发或商用 |
| Keepalive 只刷 token | DuMate 的 cookie 不轮换，保活只刷新 app token，**不会**导致官方客户端掉线 |

---

## 七、排错

| 现象 | 处理 |
|---|---|
| 扩展装不上 | 必须开「开发者模式」再「加载已解压的扩展程序」，解压 zip 到固定目录 |
| 点登录没反应 | 检查扩展是否有 `baidu.com` 权限；重新点一次并留意扩展弹窗的报错 |
| 回传失败 401 | 控制台地址或登录密码填错，重新在扩展里填 |
| 签到显示「缺登录 cookie」 | cookie 过期，用扩展重新登录该账号 |
| 显示「已签」但没加分 | 正常：今日在客户端已经签过，上游不会再发 |
| 换机器后要重新登录 | 正常：cookie 与设备无关，但扩展需要在新机器装一次 |
