---
name: brand_dimension_data_query
description: 该技能主要用于查询或导出品牌维度的数据：品牌SN查询、品牌价格指数查询及品牌对应比价商品明细数据；如用户问题是做品牌洞察分析（例如：品牌xxx环比上周为什么销售下跌了？），请勿使用此技能。
---

# 品牌维度数据查询或导出技能

## 可用工具
- `queryBrandMetaInfo`：根据品牌名查询品牌SN
- `queryBrandPriceIndex`：根据品牌SN查询品牌价格指数
- `exportBrandPriceIndex`：根据品牌SN导出比价商品明细

## 任务处理流程
1. 确认用户需求，确定需要使用的工具：
   - 询问品牌SN → 使用 `queryBrandMetaInfo`
   - 询问品牌价格指数 → 使用 `queryBrandPriceIndex`
   - 询问比价商品明细 → 使用 `exportBrandPriceIndex`

2. 确认必填参数：
   - `queryBrandMetaInfo`：品牌名称(brandName)
   - `queryBrandPriceIndex`：品牌SN(brandStoreSn)、统计开始日期(startDt)、统计结束日期(endDt)
   - `exportBrandPriceIndex`：品牌SN(brandStoreSn)、统计开始日期(startDt)、统计结束日期(endDt)、比价结果(pricingResult)。价高:1；价平:2；价低:3

3. 执行查询：
   - 调用相应工具进行查询
   - 对于 `queryBrandPriceIndex` 和 `exportBrandPriceIndex`，需要确保日期格式正确

4. 结果处理：
   - 将查询结果回复给用户
   - 对于 `exportBrandPriceIndex`，会返回导出文件的URL

## 详细规则
- 不猜测参数，缺失时先补问
- 多轮对话沿用已有参数，除非用户更新
- 仅提供与用户需求相关的信息
- 如果你无法处理用户的此次查询请求，请尝试使用merchandise_dimension_data_query技能处理

## 重要提示
- 回复需包含查询的品牌信息和时间范围（如果适用）
- 如无数据，直接回复"查询不到数据"
- 结果需清晰说明查询的指标类型和时间范围