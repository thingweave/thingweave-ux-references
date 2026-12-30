# ThingWeave 视觉统一口径与 3 波改版路线图（已定稿）

> **定稿依据**：老板于 2026-12-30 在 UX 参考图审阅后正式拍板锁定以下视觉基调、导航骨架、顶栏浮层层级与 3 波实施顺序。本文档作为后续各波研发、走查与签字的**唯一视觉与文案基准**（零内部配置、零业务源码、零私密数据）。

---

## 一、品牌视觉令牌（沿用现网暖白纸感 + 深森绿）

保留 ThingWeave 既有克制、温润、高可读的亮色纸感工程风格，**不照搬**纯暗黑界面或老派 ERP 高密度表格：

| 令牌角色 | 色值 / 尺寸 | 使用场景 |
| :--- | :--- | :--- |
| 页面画布 | `#f5f6f2` | 工作区与公开页底色（暖白纸感） |
| 卡片底色 | `#ffffff` | 内容面板、浮层、小票、列表容器 |
| 侧栏底色 | `#edf1e9` | 左侧精简导航栏（鼠尾草浅绿） |
| 细边框 | `#dfe5dd` | 卡片边框、分隔线、顶栏底线 |
| 主强调色 | `#1e574b` | 主行动按钮、当前选中态、关键链接（深森绿） |
| 主文字 | `#202c29` | 标题与核心正文 |
| 次要文字 | `#526358` | 说明、时间戳、标签 |
| 未知/待核 | `#8f6324` | 待确认报价、待补充信息（暖琥珀） |
| 阻断/危险 | `#b23c33` | 撤销、删除、免焊/安全阻断（柔和砖红） |
| 圆角规范 | 卡片 `14px` · 控件 `8px` | 保持全站圆角与留白节奏一致 |

---

## 二、3 套核心交互原语（统一全站各模块）

1. **右上角轻浮层（参考 Notion `Share → Publish` 与 `Export`）**
   - `分享与投稿`（`Share`）与 `导出`（`Export`）统一常驻在当前项目/资料包顶栏**右上角**；
   - 点击弹出轻量浮层：先给可视化卡片预览，再给一句人话说明与唯一主按钮；
   - 彻底**下线**埋在长方案最底部的 3 层默认折叠栏。
2. **左侧精简导航 + 顶栏项目下拉 + 状态灯秩序（参考 Linear）**
   - 告别超过 10 个项目时的横向药丸瀑布；
   - 改为「左侧精简导航 + 顶栏可搜索项目下拉切换器（支持活跃 / 已归档 / 回收站筛选）+ 项目内清晰顶栏页签（建议 3–4 个）」；
   - 推进概览首屏只讲三件事：**状态灯、一句话进展、唯一主行动按钮**；免责声明压成次级提示，不抢正文视觉权重。
3. **左清单 + 右固定小票（参考 PartsBox + Stripe Checkout）**
   - 区域 BOM 主区按「必买电子件 / 免焊补齐件 / 待确认或自备」分组，替代件原地展开（默认精简 5 列，高级参数折叠）；
   - 右侧固定收货地联动小票（手机端吸底折叠条），严格区分「已知小计」与「待核价行数」，**绝不把待核价格显示成 `$0.00`**；
   - AI 接入与授权管理采用 Vercel 卡片网格 + GitHub 一键撤销列表。

---

## 三、去 Ego 双语文案红线（Wave 1 重点验收项）

> **铁律**：所有隐私脱敏、摘要绑定、默认私密不自动公开、项目进回收站自动撤回等服务端安全机制**100% 保留**，但对普通用户**完全隐身**。

| 位置 | 改前（工程黑话 / 混排） | 改后（ZH 人话定稿） | 改后（EN 同步定稿） |
| :--- | :--- | :--- | :--- |
| 项目顶栏右上角入口 | *（无入口，藏在方案底 3 层）* | `仅自己可见 · 分享与投稿` | `Private · Share` |
| 投稿浮层标题 | `提交为可复用候选方案（仅私有候选）` | `投稿到官方案例库` | `Submit to Examples` |
| 投稿说明 | `只有在你预览确认脱敏投影并主动勾选同意后……` | `默认只有你能看到。提交后先进入人工审核箱，不会自动公开，随时可撤回。` | `Private by default. Submissions go to review first, are never auto-published, and can be withdrawn anytime.` |
| 预览区标题 | `提交前可审核的脱敏投影预览` | `审核人员会看到的内容` | `What reviewers will see` |
| 刷新预览按钮 | `更新预览与摘要哈希` | `更新预览` | `Update preview` |
| 隐私说明 | `自动排除（永不写入候选表）：个人账号信息、原始 project_id / asset_id……` | `已自动隐去：你的邮箱、账号、需求原话、聊天记录和附件。` | `Automatically hidden: your email, account, private notes, chat history, and attachments.` |
| 留存说明 | `提交记录默认仅保留为私有候选草稿（private_candidate / draft）……` | `审核通过前只有你能看到；删除项目时会一并撤回。` | `Only you can see this until approved. Moving the project to Trash withdraws it automatically.` |
| 确认勾选框 1 | `我已审核上方脱敏投影内容与规范投影摘要（projection_sha256）……（不含个人账号 PII）` | `我已确认预览内容无隐私信息，同意提交审核` | `I checked the preview for private info and agree to submit for review` |
| 确认勾选框 2 | `我确认此方案不含未经授权的第三方原文摘录……并按非商用私有候选进入后续独立审核` | `内容为我本人整理，不含受版权限制的原文或密钥` | `This plan is mine to share and contains no copyrighted excerpts or keys` |
| 提交主按钮 | `提交为私有候选方案` | `提交审核` | `Submit for review` |
| 重复提交提示 | `当前版本已提交过完全一致的私有候选记录，已幂等复用。` | `这个版本已经提交过了，无需重复提交。` | `This version is already submitted.` |
| 撤回按钮 | `撤回私有候选` | `撤回投稿` | `Withdraw submission` |
| 导出菜单入口 | *（内嵌正文顶部多排药丸与按钮）* | 右上角 `导出`（副标：`Markdown / PDF / HTML / 采购清单 CSV`） | `Export` (`Markdown / PDF / HTML / BOM CSV`) |
| 中文页次生黑话 | `技术详情（Agent 工具名与输入契约）` | `交给 AI 的指令（默认收起）` | `Instructions for your AI (advanced)` |
| 中文页混入英文 | `候选编号 sense` / 大段英文 Agent 摘要 | 尽量显示人话选项名与中文提示，原始编号默认收起 | Clean native English |

**全站禁用词扫描清单（用户可见面零容忍）**：`脱敏投影`、`projection_sha256`、`摘要哈希`、`private_candidate`、`project_id`、`asset_id`、`已幂等复用`、`个人账号 PII`、`OAuth` / `PKCE` / `callback` / `token`（面向普通创客文案）。

---

## 四、3 波改版实施路线图

| 波次 | 范围 | 参考模块 | 验收硬门禁 |
| :--- | :--- | :--- | :--- |
| **Wave 1（P0 优先）** | 顶栏右上角 Notion 式 `分享与投稿` 双标签浮层 + `导出` 菜单浮层；彻底下线长方案底部折叠栏；清零账户页中英文工程黑话与混排。 | [01 公开访问](modules/01-public-access.md)、[04 阅读器与导出](modules/04-asset-reader-export.md) | 服务端隐私/摘要/撤回/零自动公开门禁全绿；`320px / 390px / 1440px` EN/ZH 实机截图经 `thingweave-pm` 独立去 Ego 签字。 |
| **Wave 2** | 左侧精简导航 + 顶栏可搜索项目下拉切换器（活跃/归档/回收站）+ 项目内顶栏页签 + 状态灯一句话进展概览卡。 | [02 项目管理](modules/02-project-management.md)、[03 推进与审批](modules/03-workflow-decisions.md) | 10+ 项目不挤压首屏；窄屏无横向溢出；切换与刷新不丢项目状态。 |
| **Wave 3** | 统一其余模块：BOM 左清单 + 右固定小票与替代件展开、AI 接入卡片与一键撤销列表、方案库网格与详情、冷启动空态引导、账户配额与人话动态。 | [05 BOM 小票](modules/05-bom-sourcing-receipt.md)、[06 AI 授权](modules/06-agent-oauth-connect.md)、[07 方案库](modules/07-templates-catalog.md)、[08 冷启动](modules/08-onboarding-auth.md)、[09 配额与账单](modules/09-quota-activity.md) | 全站跨模块视觉一致性与双语零黑话走查通过。 |

---

## 五、相关链接

- [返回全站 9 大模块与 22 张参考图总览](README.md)
