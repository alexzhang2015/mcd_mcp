---
name: mcd-activities
description: 查询麦当劳活动日历。当用户询问麦当劳活动、营销活动、最近有什么活动、本月活动、优惠活动日历等内容时使用。适用于"麦当劳有什么活动"、"最近有啥优惠活动"、"这个月麦当劳有什么"等请求。
allowed-tools: mcp__mcd-mcp__campaign-calender
---

# 麦当劳活动日历查询

调用 `campaign-calender` 工具查询当月营销活动（进行中、往期和未来）。

如果用户指定了日期，传入 `specifiedDate` 参数（格式: yyyy-MM-dd）。

展示活动信息：活动日期、标题、内容介绍、图片（如有）。
