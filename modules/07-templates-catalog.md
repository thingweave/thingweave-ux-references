# 07. 方案库、分类筛选与模板详情（Solution Catalog & Templates）

[← 返回全站 9 大模块总览](../README.md)

## 1. ThingWeave 当前现状与痛点

首页参考方案与详情页需要更强的「一眼看懂能做什么、难度/价格大概多少、怎么直接拿来改」的直观感，减少用户点进去才发现不适合自己。

## 2. 行业参考实机图

### Vercel — `01-vercel-templates.png`

![Vercel - 方案库与模板详情](../assets/07-templates-catalog/01-vercel-templates.png)

> **看点**：大标题 + 一句副标 + 右上角搜索与 Filters，下方 3 列干净网格卡片，封面图 + 标题 + 两行简介，留白极其舒服。  
> **出处**：https://vercel.com/templates

### Vercel — `02-vercel-template-detail.png`

![Vercel - 方案库与模板详情](../assets/07-templates-catalog/02-vercel-template-detail.png)

> **看点**：详情页左侧「标题 + 一句话 + Deploy/View Demo 两个干净按钮 + 大图预览」，右侧纵向精简元信息栏（归属、用途、技术栈、许可）。  
> **出处**：https://vercel.com/templates/next.js/nextjs-boilerplate

## 3. 应该抄什么（核心交互逻辑）

- **卡片只留 3 层信息**：实物/示意图 + 方案名 + 一句能解决什么问题（可加 1 个关键标签，如「免焊」或「需核验」）。
- **详情页把主动作放首屏顶部**：比如「按这个模板新建项目」+「查看零件清单」，右侧放「收货地区可用性 / 免焊状态 / 许可 / 验证状态」。
- **明确标示成熟度**：把「参考草案 / 需焊接 / 已验证」直观放右侧元信息栏，绝不藏在页尾小字。

## 4. 不能照抄什么（ThingWeave 专属安全与体验边界）

- **不要照抄纯黑底代码截图封面**：ThingWeave 面向硬件创客与买家，卡片封面应优先呈现产品外形、功能场景或清晰结构示意，而不是代码黑窗。

## 5. 白天审阅待确认点

- [ ] 首页方案库需要优先按「场景（桌面摆件 / 环境监测 / 语音）」筛选，还是按「制作门槛（免焊 / 需焊接）」筛选？
