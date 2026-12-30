# 03. 推进状态与方案审批（Workflow Progress & Decisions）

[← 返回全站 9 大模块总览](../README.md)

## 1. ThingWeave 当前现状与痛点

当前推进区把「Agent 工具说明」「未独立核验免责提示」「用户原话转述」堆在同一视觉层级，真正需要用户确认的下一步反而淹没在文字墙里。

## 2. 行业参考实机图

### Linear — `01-linear-project-updates.png`

![Linear - 推进状态与方案审批](../assets/03-workflow-decisions/01-linear-project-updates.png)

> **看点**：用一眼能扫懂的状态灯（On track）配简短人话摘要，右上角仅放一个「Write update」主动作，历史记录按时间收起。  
> **出处**：https://linear.app/docs/project-updates

### Linear — `02-linear-status-timeline.png`

![Linear - 推进状态与方案审批](../assets/03-workflow-decisions/02-linear-status-timeline.png)

> **看点**：顶部显示项目标题与当前主视图，正文首块就是「Latest update」，把「现在进展如何」和「需要谁做什么」直接摆在第一屏。  
> **出处**：https://linear.app/docs/project-updates

## 3. 应该抄什么（核心交互逻辑）

- **首屏只讲三件事**：当前状态灯（待补信息 / 待确认 / 可试算 / 有阻断）、一句话人话结论、唯一主行动按钮。
- **免责与来源说明降噪**：保留诚实边界（例如「未授权采购/制造」），但压成小号胶囊标签或页脚浅灰提示，不抢正文视觉权重。
- **决策记录按时间线收起**：用户只看最新一次结论，点「查看全部记录」再展开过往修订原因与原话。

## 4. 不能照抄什么（ThingWeave 专属安全与体验边界）

- **不要省掉真实风险与未实测提醒**：硬件方案绝不能为了界面清爽就隐去「缺电源保护」「免焊未通过」「未做台架实测」等关键阻断。
- **不要自动替用户批准方案或下单**：AI 只能提交草案和修订建议，所有选择、采购和制造授权必须由用户本人确认。

## 5. 白天审阅待确认点

- [ ] 待确认的「下一步」里，是否把「复制给 AI 的指令」默认收进二级菜单或小按钮，优先突出「自己现在就能在网页上做的事」？
