# 06. AI / Agent 接入与授权管理（Agent Connect & OAuth Grants）

[← 返回全站 9 大模块总览](../README.md)

## 1. ThingWeave 当前现状与痛点

非技术用户接入不同 AI 客户端时，容易被一堆 OAuth / token / endpoint 词吓退，也不知道自己到底授权过哪些助手、上次什么时候用过、怎么一键断开。

## 2. 行业参考实机图

### GitHub — `01-github-authorized-oauth-apps.png`

![GitHub - AI 接入与授权管理](../assets/06-agent-oauth-connect/01-github-authorized-oauth-apps.png)

> **看点**：清晰用顶部标签区分不同接入类型，配一句大白话介绍用途。  
> **出处**：https://docs.github.com/en/apps/oauth-apps/using-oauth-apps/reviewing-your-authorized-oauth-apps

### GitHub — `02-github-revoke-oauth-app.png`

![GitHub - AI 接入与授权管理](../assets/06-agent-oauth-connect/02-github-revoke-oauth-app.png)

> **看点**：每条授权明确写清应用名、最近使用时间（Last used）与开发方，右上角提供醒目但克制的 Revoke all 与单项断开操作。  
> **出处**：https://docs.github.com/en/apps/oauth-apps/using-oauth-apps/reviewing-your-authorized-oauth-apps

### Vercel — `03-vercel-integrations.png`

![Vercel - AI 接入与授权管理](../assets/06-agent-oauth-connect/03-vercel-integrations.png)

> **看点**：用统一的卡片网格 + 顶部类型/分类筛选与搜索框展示可连接客户端，视觉整洁、零门槛扫描。  
> **出处**：https://vercel.com/integrations

## 3. 应该抄什么（核心交互逻辑）

- **授权列表三要素**：接入了哪个 AI 助手、能读写哪些内容（人话，例如「只能读写你的私有项目」）、最近使用时间 + 一键断开按钮。
- **接入客户端卡片化**：把 Orca / Codex / Cursor / Claude / Gemini CLI 等做成统一图标卡片，点击后弹出对应最简安装步骤。
- **权限范围最小化展示**：用「已允许 / 不允许」对照短句代替 `project:write`、`offline_access` 等原始 scope 名。

## 4. 不能照抄什么（ThingWeave 专属安全与体验边界）

- **不要在界面暴露令牌、客户端密钥或回调地址排查术语**：普通用户只需完成一次浏览器确认授权，不应看到 `PKCE`、`loopback`、`callback`、`token`。

## 5. 白天审阅待确认点

- [ ] 授权管理页是否直接并入工作区「AI 连接」页签，避免再跳去单独的 `/oauth/grants` 路由？
