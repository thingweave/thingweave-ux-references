# 05. 区域 BOM 算价、替代件与结算小票（BOM Sourcing & Checkout Receipt）

[← 返回全站 9 大模块总览](../README.md)

## 1. ThingWeave 当前现状与痛点

硬件新手同时面对零件清单、免焊排针阻断、待核价缺项、不同地区币种与总价估算，信息一旦平铺就会既像工程表格又像报错日志。

## 2. 行业参考实机图

### PartsBox — `01-partsbox-bom-pricing.png`

![PartsBox - BOM 算价、替代与小票](../assets/05-bom-sourcing-receipt/01-partsbox-bom-pricing.png)

> **看点**：每一行清晰展示器件、作用、库存、选中商家报价与行小计；未匹配或待核价行用留白和明确状态区分，不误标成 0 元。  
> **出处**：https://partsbox.com/

### PartsBox — `02-partsbox-meta-part.png`

![PartsBox - BOM 算价、替代与小票](../assets/05-bom-sourcing-receipt/02-partsbox-meta-part.png)

> **看点**：等价替代件（Meta-part）详情页直观列出所有可互换型号与各自库存，硬件买手一眼就能判断断货后换哪个。  
> **出处**：https://partsbox.com/

### PartsBox — `05-partsbox-main.png`

![PartsBox - BOM 算价、替代与小票](../assets/05-bom-sourcing-receipt/05-partsbox-main.png)

> **看点**：顶部一级功能分类（零件 / 仓储 / 项目 / 采购 / 报表）克制干净，适合后续扩展个人零件库与库存管理。  
> **出处**：https://partsbox.com/

### Stripe — `04-stripe-checkout-hosted.png`

![Stripe - BOM 算价、替代与小票](../assets/05-bom-sourcing-receipt/04-stripe-checkout-hosted.png)

> **看点**：双栏视觉把「要付多少钱 / 包含什么」与「收货国家与表单」彻底拆开，字体层级清楚、信任感极强。  
> **出处**：https://docs.stripe.com/payments/checkout

## 3. 应该抄什么（核心交互逻辑）

- **双栏心智**：主区按「必买电子件 / 免焊补齐件 / 待确认或自备」分组；右侧固定「小票总结卡」，明确区分「已知小计」与「待核价行数」。
- **替代件原地展开**：点击「没焊排针 / 缺货」旁的「查看替代」即可像 PartsBox 一样展开已核验或待确认替代方案，不必跳转迷路。
- **收货地联动币种清晰透明**：切换地区立即更新分店小计与运税状态，绝不把「待结账确认」显示成 `$0.00`。

## 4. 不能照抄什么（ThingWeave 专属安全与体验边界）

- **不要照搬重度工厂 ERP 列宽**：PartsBox 面向专业电子厂，列太多（Lot/Local Stock/Excluded）。ThingWeave 面向普通创客，默认只留「零件用途 / 状态 / 数量 / 预估价 / 替代或提醒」5 列，高级参数折叠。
- **不要假装已经能直接扣款下单**：未接通真实结账或运税待核时，小票主按钮应写「去试算核对」或「查看购买清单」，而不是让人误解成「立即付款」。

## 5. 白天审阅待确认点

- [ ] 桌面端 BOM 页是否统一采用「左清单 + 右固定小票」布局（手机端小票自动吸底折叠条）？
