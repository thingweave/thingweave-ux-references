# 04. 资料包阅读器与多格式导出（Asset Pack Reader & Export）

[← 返回全站 9 大模块总览](../README.md)

## 1. ThingWeave 当前现状与痛点

当前资料包内嵌在页面下方展开，按钮排、格式药丸、下载提示与长方案混杂在一起，阅读焦点被打断，也容易让用户在长页面里迷路。

## 2. 行业参考实机图

### Notion — `01-notion-export-menu.png`

![Notion - 资料包阅读器与导出](../assets/04-asset-reader-export/01-notion-export-menu.png)

> **看点**：导出作为次级高频动作，安静收纳在右上角更多菜单里，副标直接写清支持的格式（PDF, HTML, Markdown），正文零干扰。  
> **出处**：https://www.notion.com/help/export-your-content

### Notion — `02-notion-export-pdf.png`

![Notion - 资料包阅读器与导出](../assets/04-asset-reader-export/02-notion-export-pdf.png)

> **看点**：点开后只留 3–5 个大白话下拉项（格式、包含范围）与唯一蓝色 Export 主按钮，普通用户 2 秒完成下载。  
> **出处**：https://www.notion.com/help/export-your-content

## 3. 应该抄什么（核心交互逻辑）

- **把导出收进右上角工具条**：资料包主阅读区专注排版与可读性，不再在正文顶部横排一堆格式胶囊和重复按钮。
- **菜单项自带副标说明**：比如「导出方案（Markdown / 打印版 / 采购清单 CSV）」，不用点进去就知道有没有自己要的格式。
- **一键复制与下载分清主次**：下载为主按钮，复制为文字图标或次级按钮，失败时只显示人话重试提示。

## 4. 不能照抄什么（ThingWeave 专属安全与体验边界）

- **不要把采购清单 CSV 与通用文本导出混成一个模糊选项**：硬件创客经常需要直接把 BOM 导给元器件商城或贴片厂，格式下拉里要清楚区分「可读方案」与「采购表格」。

## 5. 白天审阅待确认点

- [ ] 资料包打开方式是保持当前页内抽屉/独立阅读视图，还是允许独立 URL 直达（方便用户发给自己留存）？
