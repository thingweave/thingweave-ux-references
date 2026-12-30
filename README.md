# ThingWeave 全站功能点梳理与行业 UX 参考图资料包

> **用途**：先梳理 ThingWeave 全站面向普通用户的 **9 大功能模块**，并为每个模块配上已核验的行业标杆产品公开 UI 截图。供白天集中审阅对齐：**先定「参考谁 + 怎么统一视觉」，再决定具体改什么、派谁去做。**（本仓库仅含公开参考图与产品拆解，**不包含任何私有业务数据、源码或内部配置，目前也未改动任何产品代码**。）

> **已定稿（2026-12-30）**：请先看 **[ThingWeave 视觉统一口径与 3 波改版路线图](UNIFIED-DESIGN-DIRECTION.md)**（已锁定品牌色板、顶栏 Notion 式浮层、Linear 导航骨架、PartsBox/Stripe 小票排版与去 Ego 双语文案红线）。

---

## 一、9 大功能模块总览对照表

| 编号 | 功能模块 | 现网核心痛点 | 参考产品 | 核心借鉴点 | 详细拆解 |
| :--- | :--- | :--- | :--- | :--- | :--- |
| 01 | **公开访问与方案投稿** | 目前提交入口埋藏在「项目资料包 → 打开资料包 → 长方案最底部 → 默认折叠栏」三层之下，且展开后充斥哈希、状态枚举、表名等工程黑话，零代码用户找不到也听不懂。 | Notion（Share → Publish 浮层与设置） | 项目页右上角常驻单一入口 + 双标签轻量浮层 + 卡片预览 + 一句人话隐私承诺 + 同位置撤回。 | [查看拆解与全部参考图](modules/01-public-access.md) |
| 02 | **项目管理与工作区导航** | 项目数量超过 10 个后，横向药丸切换栏严重换行挤压首屏，很难一眼扫到项目状态、更新时间与筛选归档入口。 | Linear（Projects / Sidebar / Custom Views） | 左侧清晰分组导航 + 顶部面包屑与视图标签 + 紧凑属性弹窗 + 可保存的筛选视图。 | [查看拆解与全部参考图](modules/02-project-management.md) |
| 03 | **推进状态与方案审批** | 当前推进区把「Agent 工具说明」「未独立核验免责提示」「用户原话转述」堆在同一视觉层级，真正需要用户确认的下一步反而淹没在文字墙里。 | Linear（Project Updates / Initiative Timeline） | 状态绿/黄/红灯徽章 + 一句话当前进展 + 折叠历史记录 + 单一明确「下一步」主按钮。 | [查看拆解与全部参考图](modules/03-workflow-decisions.md) |
| 04 | **资料包阅读器与导出** | 当前资料包内嵌在页面下方展开，按钮排、格式药丸、下载提示与长方案混杂在一起，阅读焦点被打断，也容易让用户在长页面里迷路。 | Notion（右上角菜单导出 & 极简导出弹窗） | 独立专注阅读视图 + 统一右上角导出菜单 + 极简格式选择弹窗（PDF / Markdown / HTML / BOM 表）。 | [查看拆解与全部参考图](modules/04-asset-reader-export.md) |
| 05 | **BOM 算价、替代与小票** | 硬件新手同时面对零件清单、免焊排针阻断、待核价缺项、不同地区币种与总价估算，信息一旦平铺就会既像工程表格又像报错日志。 | PartsBox（硬件 BOM 表格与等价替代件） + Stripe Checkout（结算小票） | 左侧清晰分组清单与替代件（PartsBox 逻辑） + 右侧固定结算小票与收货地切换（Stripe 清晰账单感）。 | [查看拆解与全部参考图](modules/05-bom-sourcing-receipt.md) |
| 06 | **AI 接入与授权管理** | 非技术用户接入不同 AI 客户端时，容易被一堆 OAuth / token / endpoint 词吓退，也不知道自己到底授权过哪些助手、上次什么时候用过、怎么一键断开。 | GitHub（Authorized OAuth Apps） + Vercel（Marketplace / Integrations） | 接入页学 Vercel 的卡片式分类筛选，授权管理页学 GitHub 的「已授权列表 + 上次使用时间 + 一键撤销」。 | [查看拆解与全部参考图](modules/06-agent-oauth-connect.md) |
| 07 | **方案库与模板详情** | 首页参考方案与详情页需要更强的「一眼看懂能做什么、难度/价格大概多少、怎么直接拿来改」的直观感，减少用户点进去才发现不适合自己。 | Vercel（Templates Gallery & Template Detail） | 清爽网格卡片 + 右侧搜索与筛选 + 详情页顶部唯一主按钮（一键基于此方案开新项目）+ 右侧轻量规格栏。 | [查看拆解与全部参考图](modules/07-templates-catalog.md) |
| 08 | **冷启动与新建项目引导** | 零背景用户刚登录时面对空白工作区容易不知道第一步先点「新建项目」「连 AI」还是「贴零件清单」，表单字段一旦过多也会直接劝退。 | Notion（清晰侧栏与首页指引） + Linear（极简创建弹窗） | 清爽空态引导页（3–4 个直接可点的入口卡片） + 极简创建框（只填标题和一句话目标 + 存草稿）。 | [查看拆解与全部参考图](modules/08-onboarding-auth.md) |
| 09 | **容量配额、账单与记录** | 「我的账户」同时塞了容量进度条、登录方式、支付测试说明、最近动态等板块，其中测试/生产支付术语偏重，普通用户一眼分不清自己当前能用什么、超额会怎样。 | Vercel（清晰三档定价页） + Stripe（Billing 套餐对比结构） | 直观额度对比与简单三档方案卡片（零技术名词），动态记录只保留人话短句与时间戳。 | [查看拆解与全部参考图](modules/09-quota-activity.md) |

---

## 二、如何在 ThingWeave 视觉风格下统一这些参考（白天讨论清单）

参考来自 Notion、Linear、PartsBox、Stripe、GitHub、Vercel 等不同产品，直接拼贴会变成「四不像」。建议先锁定下面 **4 条统一规则**：

1. **导航骨架统一**：全站工作区保持「左侧精简导航 + 顶部项目标题与状态栏」单一骨架；当项目超过 3–5 个时彻底告别横向药丸堆叠。
2. **高频全局动作上移顶栏浮层**：`分享与投稿`（抄 Notion `Share → Publish`）、`导出`（抄 Notion `... → Export`）统一收在当前视图右上角轻量浮层/菜单，绝不再埋进长方案底部折叠栏。
3. **视觉调性统一（亮色克制工程纸感）**：以 ThingWeave 现有亮色可读风格为底色（不照抄 Linear 的纯暗黑或 PartsBox 的老派 ERP 表格），吸收：
   - **Linear 的信息秩序**（低噪点、状态灯、清晰层级、紧凑筛选条）
   - **Notion 的轻量浮层**（先看预览卡片 + 一句人话 + 单一主按钮）
   - **Stripe / PartsBox 的账单与清单逻辑**（左清单、右固定小票、替代件原地展开）
4. **去 Ego 双语文案红线**：界面上**禁止**出现内部哈希、数据库表名、状态枚举、幂等术语、OAuth/PKCE 词汇以及中文页混入大段英文说明。所有隐私脱敏与安全门禁继续在服务端严格运行，但对普通用户完全隐身。

---

## 三、9 大模块精选参考图速览（手机 / 电脑直接滑动浏览）

### 01. 公开访问与方案投稿（Public Access & Submission）
- **参考**：Notion（Share → Publish 浮层与设置） · [打开完整拆解（含 2 张图与避坑边界）](modules/01-public-access.md)

![Notion 顶栏常驻 Share 按钮与双标签 Publish 浮层](assets/01-public-access/01-notion-publish-popover.png)
*Notion 顶栏常驻 Share 按钮与双标签 Publish 浮层*

![Notion 发布后的实时预览卡片与极简设置侧栏](assets/01-public-access/02-notion-publish-settings.png)
*Notion 发布后的实时预览卡片与极简设置侧栏*

### 02. 项目管理与工作区导航（Project Management & Workspace Nav）
- **参考**：Linear（Projects / Sidebar / Custom Views） · [打开完整拆解（含 3 张图与避坑边界）](modules/02-project-management.md)

![Linear 左侧分组导航、顶部视图标签与项目概览](assets/02-project-management/01-linear-projects-overview.png)
*Linear 左侧分组导航、顶部视图标签与项目概览*

![Linear 条件筛选条与分组列表视图](assets/02-project-management/03-linear-custom-views.png)
*Linear 条件筛选条与分组列表视图*

### 03. 推进状态与方案审批（Workflow Progress & Decisions）
- **参考**：Linear（Project Updates / Initiative Timeline） · [打开完整拆解（含 2 张图与避坑边界）](modules/03-workflow-decisions.md)

![Linear 状态更新卡片（On track + 简洁进展 + 写更新入口）](assets/03-workflow-decisions/01-linear-project-updates.png)
*Linear 状态更新卡片（On track + 简洁进展 + 写更新入口）*

### 04. 资料包阅读器与多格式导出（Asset Pack Reader & Export）
- **参考**：Notion（右上角菜单导出 & 极简导出弹窗） · [打开完整拆解（含 2 张图与避坑边界）](modules/04-asset-reader-export.md)

![Notion 右上角菜单里的 Export 入口（PDF / HTML / Markdown）](assets/04-asset-reader-export/01-notion-export-menu.png)
*Notion 右上角菜单里的 Export 入口（PDF / HTML / Markdown）*

![Notion 极简导出弹窗](assets/04-asset-reader-export/02-notion-export-pdf.png)
*Notion 极简导出弹窗*

### 05. 区域 BOM 算价、替代件与结算小票（BOM Sourcing & Checkout Receipt）
- **参考**：PartsBox（硬件 BOM 表格与等价替代件） + Stripe Checkout（结算小票） · [打开完整拆解（含 4 张图与避坑边界）](modules/05-bom-sourcing-receipt.md)

![PartsBox BOM 核价表（供应商、库存、单价、小计一目了然）](assets/05-bom-sourcing-receipt/01-partsbox-bom-pricing.png)
*PartsBox BOM 核价表（供应商、库存、单价、小计一目了然）*

![Stripe 托管结账双栏（清晰总价摘要 + 地区切换与明细）](assets/05-bom-sourcing-receipt/04-stripe-checkout-hosted.png)
*Stripe 托管结账双栏（清晰总价摘要 + 地区切换与明细）*

### 06. AI / Agent 接入与授权管理（Agent Connect & OAuth Grants）
- **参考**：GitHub（Authorized OAuth Apps） + Vercel（Marketplace / Integrations） · [打开完整拆解（含 3 张图与避坑边界）](modules/06-agent-oauth-connect.md)

![GitHub 已授权应用列表（最后使用时间 + 归属 + 一键撤销）](assets/06-agent-oauth-connect/02-github-revoke-oauth-app.png)
*GitHub 已授权应用列表（最后使用时间 + 归属 + 一键撤销）*

![Vercel Marketplace 集成卡片网格与顶部筛选](assets/06-agent-oauth-connect/03-vercel-integrations.png)
*Vercel Marketplace 集成卡片网格与顶部筛选*

### 07. 方案库、分类筛选与模板详情（Solution Catalog & Templates）
- **参考**：Vercel（Templates Gallery & Template Detail） · [打开完整拆解（含 2 张图与避坑边界）](modules/07-templates-catalog.md)

![Vercel Templates 网格卡片与简洁搜索筛选](assets/07-templates-catalog/01-vercel-templates.png)
*Vercel Templates 网格卡片与简洁搜索筛选*

![Vercel Template 详情页（双主次按钮 + 右侧元信息栏）](assets/07-templates-catalog/02-vercel-template-detail.png)
*Vercel Template 详情页（双主次按钮 + 右侧元信息栏）*

### 08. 冷启动、新建项目与空态引导（Onboarding, Auth & Empty States）
- **参考**：Notion（清晰侧栏与首页指引） + Linear（极简创建弹窗） · [打开完整拆解（含 2 张图与避坑边界）](modules/08-onboarding-auth.md)

![Notion 亮色首页与清晰「Create a new page」引导](assets/08-onboarding-auth/02-notion-first-page.png)
*Notion 亮色首页与清晰「Create a new page」引导*

![Linear 极简新建弹窗（标题 + 描述 + Save as draft + 主按钮）](assets/08-onboarding-auth/03-linear-create-issue.png)
*Linear 极简新建弹窗（标题 + 描述 + Save as draft + 主按钮）*

### 09. 容量配额、账单方案与操作记录（Quota, Pricing & Activity Log）
- **参考**：Vercel（清晰三档定价页） + Stripe（Billing 套餐对比结构） · [打开完整拆解（含 2 张图与避坑边界）](modules/09-quota-activity.md)

![Vercel 清晰三档定价卡片（大数字 + 短要点清单）](assets/09-quota-activity/02-vercel-pricing.png)
*Vercel 清晰三档定价卡片（大数字 + 短要点清单）*

![Stripe Billing 套餐对比与主次动作结构](assets/09-quota-activity/01-stripe-billing.png)
*Stripe Billing 套餐对比与主次动作结构*

---

## 四、公开图片来源说明

所有截图均采集自对应产品的**官方公开帮助中心、公开文档或无需登录的公开展示页**（未使用任何私人工作区截图，未绕过任何访问控制）：

| 模块 | 图片文件 | 来源产品 | 官方公开页面 |
| :--- | :--- | :--- | :--- |
| 01 公开访问与方案投稿 | `01-notion-publish-popover.png` | Notion | https://www.notion.com/help/public-pages-and-web-publishing |
| 01 公开访问与方案投稿 | `02-notion-publish-settings.png` | Notion | https://www.notion.com/help/public-pages-and-web-publishing |
| 02 项目管理与工作区导航 | `01-linear-projects-overview.png` | Linear | https://linear.app/docs/projects |
| 02 项目管理与工作区导航 | `02-linear-projects-detail.png` | Linear | https://linear.app/docs/projects |
| 02 项目管理与工作区导航 | `03-linear-custom-views.png` | Linear | https://linear.app/docs/custom-views |
| 03 推进状态与方案审批 | `01-linear-project-updates.png` | Linear | https://linear.app/docs/project-updates |
| 03 推进状态与方案审批 | `02-linear-status-timeline.png` | Linear | https://linear.app/docs/project-updates |
| 04 资料包阅读器与导出 | `01-notion-export-menu.png` | Notion | https://www.notion.com/help/export-your-content |
| 04 资料包阅读器与导出 | `02-notion-export-pdf.png` | Notion | https://www.notion.com/help/export-your-content |
| 05 BOM 算价、替代与小票 | `01-partsbox-bom-pricing.png` | PartsBox | https://partsbox.com/ |
| 05 BOM 算价、替代与小票 | `02-partsbox-meta-part.png` | PartsBox | https://partsbox.com/ |
| 05 BOM 算价、替代与小票 | `05-partsbox-main.png` | PartsBox | https://partsbox.com/ |
| 05 BOM 算价、替代与小票 | `04-stripe-checkout-hosted.png` | Stripe | https://docs.stripe.com/payments/checkout |
| 06 AI 接入与授权管理 | `01-github-authorized-oauth-apps.png` | GitHub | https://docs.github.com/en/apps/oauth-apps/using-oauth-apps/reviewing-your-authorized-oauth-apps |
| 06 AI 接入与授权管理 | `02-github-revoke-oauth-app.png` | GitHub | https://docs.github.com/en/apps/oauth-apps/using-oauth-apps/reviewing-your-authorized-oauth-apps |
| 06 AI 接入与授权管理 | `03-vercel-integrations.png` | Vercel | https://vercel.com/integrations |
| 07 方案库与模板详情 | `01-vercel-templates.png` | Vercel | https://vercel.com/templates |
| 07 方案库与模板详情 | `02-vercel-template-detail.png` | Vercel | https://vercel.com/templates/next.js/nextjs-boilerplate |
| 08 冷启动与新建项目引导 | `02-notion-first-page.png` | Notion | https://www.notion.com/help/create-your-first-page |
| 08 冷启动与新建项目引导 | `03-linear-create-issue.png` | Linear | https://linear.app/docs/creating-issues |
| 09 容量配额、账单与记录 | `02-vercel-pricing.png` | Vercel | https://vercel.com/pricing |
| 09 容量配额、账单与记录 | `01-stripe-billing.png` | Stripe | https://stripe.com/billing |
