# 02. 项目管理与工作区导航（Project Management & Workspace Nav）

[← 返回全站 9 大模块总览](../README.md)

## 1. ThingWeave 当前现状与痛点

项目数量超过 10 个后，横向药丸切换栏严重换行挤压首屏，很难一眼扫到项目状态、更新时间与筛选归档入口。

## 2. 行业参考实机图

### Linear — `01-linear-projects-overview.png`

![Linear - 项目管理与工作区导航](../assets/02-project-management/01-linear-projects-overview.png)

> **看点**：左侧导航把常用入口、工作区、团队层级拆得很清，项目内部用顶部水平标签（Overview / Activity / Signals / Issues）切换，右上角放全局动作。  
> **出处**：https://linear.app/docs/projects

### Linear — `02-linear-projects-detail.png`

![Linear - 项目管理与工作区导航](../assets/02-project-management/02-linear-projects-detail.png)

> **看点**：项目元数据（状态、优先级、归属、关联文档）集中成轻量属性行，修改时弹出搜索选择器，不堆整屏表单。  
> **出处**：https://linear.app/docs/projects

### Linear — `03-linear-custom-views.png`

![Linear - 项目管理与工作区导航](../assets/02-project-management/03-linear-custom-views.png)

> **看点**：列表上方仅保留一条干净的筛选条与 Display 控制，按状态分组展示条目数，项目再多也不会挤爆首屏。  
> **出处**：https://linear.app/docs/custom-views

## 3. 应该抄什么（核心交互逻辑）

- **告别横向药丸瀑布**：当项目超过 3–5 个时，改用左侧可搜索项目列表或紧凑表格/卡片列表，按「活跃 / 已归档 / 回收站」分组。
- **项目内固定顶部标签页**：参考 Overview / Activity / Issues 的思路，把「概览与推进」「零件与试算」「资料包」「AI 连接」变成清晰可预期的页签。
- **轻量属性行**：项目标题下方一行展示收货地区、免焊偏好、当前阶段、最近更新时间，点开即改。

## 4. 不能照抄什么（ThingWeave 专属安全与体验边界）

- **不要照搬多人研发团队层级**：ThingWeave 首访核心用户多为个人创客/小团队，不必一上来塞满 Team / Initiative / Cycle / Priority 等重型组织概念。
- **不要直接采用纯暗黑高密度风格**：保留 ThingWeave 更亲和的亮色工程纸感基调，只借用 Linear 的信息秩序与克制留白。

## 5. 白天审阅待确认点

- [ ] 工作区默认是「进入最近打开的项目」还是先落到「项目列表总览页」？
- [ ] 项目内需要保留几个一级页签（建议控制在 3–4 个以内）？
