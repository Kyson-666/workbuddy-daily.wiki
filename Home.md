# WorkBuddy 每日签到 · 自托管 Docker 版

把几个平台的每日签到搬到自己的机器上：**一个容器、一个控制台、一条定时任务**。
登录完账号自动进列表，不用复制回调链接。

- 运行时零依赖：`scratch` 镜像，只有一个静态二进制 + CA 证书，拉取约 **3 MB**
- 数据落本地卷，令牌用 AES-256-GCM 加密，任何接口响应都不返回令牌
- 支持 amd64 / arm64（群晖、树莓派、小主机）
- 平台注册表驱动：加一个平台 = 写一个文件 + 注册一行

## 当前版本

**v1.1.1**（2026-12-03）— 修复成长中心「派 Buddy」的时长显示。

```bash
docker pull ghcr.io/kyson-666/workbuddy-daily:v1.1.1
```

## 内置平台

| 平台 | 登录方式 | 签到方式 |
|---|---|---|
| Trae | 抖音扫码（本机访问全自动回调） | 官方签到接口 |
| WorkBuddy | 微信扫码 | 官方签到接口；可选成长中心自动领奖 |
| Qoder | 官方页面登录（PKCE 设备登录） | 活动领取接口 |
| DuMate（百度搭子） | 控制台粘贴 Cookie | Cookie 认证，每日 +500 积分 |

> **WorkBuddy 成长中心**（`WB_GROWTH_ENABLED=on`，默认关闭）：签到之后自动领旅行礼物、
> 每日/等级任务、新手礼包与补偿、活动奖励、连登兑换，开盲盒与能量盒，最后派 Buddy 旅行。
> 复用同一次令牌刷新，不额外刷新；任何失败都不影响签到。详见[配置与定时任务](配置与定时任务)。

## 从这里开始

| 我想… | 看这页 |
|---|---|
| 把服务跑起来 | [快速开始](快速开始) |
| 添加账号 | [平台接入](平台接入) |
| 搞懂 DuMate 怎么实现的 | [DuMate 百度搭子](DuMate-百度搭子) |
| 改配置 / 定时时间 / 开成长中心 | [配置与定时任务](配置与定时任务) |
| 查接口 | [接口速查](接口速查) |
| 出问题了 | [常见问题](常见问题) |
| 看更新记录 | [版本历史](版本历史) |

## 仓库与镜像

- 源码：[Kyson-666/workbuddy-daily](https://github.com/Kyson-666/workbuddy-daily)
- 镜像：`ghcr.io/kyson-666/workbuddy-daily`（`vX.Y.Z` 与 `latest`）
- 完整更新日志：[CHANGELOG.md](https://github.com/Kyson-666/workbuddy-daily/blob/main/CHANGELOG.md)
- 上游算法：[ggzhzc/workbuddy-trae-checkin](https://github.com/ggzhzc/workbuddy-trae-checkin)（Cloudflare Worker 版，本仓库是自托管移植，`upstream/` 原样保留）

## 声明

本项目为非官方工具，与 Trae、WorkBuddy、Qoder、百度及其所属公司无任何隶属关系。
签到接口由客户端逆向得到，平台升级可能导致失效；自动化签到可能涉及服务条款，**建议只给自己的账号使用**。
