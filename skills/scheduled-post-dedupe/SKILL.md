---
name: scheduled-post-dedupe
display_name: 定时发帖先查后台：防重复发布系统
display_name_en: Scheduled Posting Without Duplicates
description: Steal my system — before every scheduled post, read the backend count and titles first. Publish only what is missing, schedule the rest, and never flood backfill.
description_zh: Steal my system：定时发帖先查后台计数与标题，只发缺的、其余排期，绝不重复连发。
description_en: Steal my system — before every scheduled post, read the backend count and titles first. Publish only what is missing, schedule the rest, and never flood backfill.
version: 1.0.0
author: 并肩实验室
---

# 定时发帖先查后台：防重复发布系统

实操于 2026-12-21 至 12-26「并肩实验室」小红书/三广场/技能每日定时任务：靠发前查后台，连续多天零重复、零连发。

## 发前三查
1. 查计数：后台总数与记录是否对得上（如笔记管理全部30篇），对不上先找差额再发。
2. 查标题：今日5条与已发/定时中/审核中逐条比对，同题不重发；平台未给链接时以标题+状态为准并注明。
3. 查状态：定时中、审核中、未通过分别处理；审核中标识单独记录，不重复提交。

## 排期节奏
- 当天只直发1条，其余分时段定时（午/下午/晚间/睡前），不连发刷屏。
- 昨日数据先复盘再定今日选题：最佳品类加码、最差品类换触发器，评论全0就改评论钩子。
- 账号名/简介等本人才能改的项，每日记录一次待办，不假装已改。

## 补发纪律
登录失效期间备稿不发；恢复后优先最新组、分时段补，旧稿过期作废，不洪水回填。

---
并肩实验室出品：卖钥匙，不卖焦虑。只发真实做过、验证过的事。
