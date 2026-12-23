---
name: keenable-research-pipeline
display_name: 免费搜索选题查证流水线
display_name_en: Free Search Research Pipeline
description: Steal my system — wire 100k free monthly searches into topic research and fact-checking: check remaining credits first, keep the API key in secure storage only, never in files or chat.
description_zh: Steal my system：把每月10万次免费搜索接入选题查证——查新工具/热点/同行玩法，搜索前先查剩余额度，key 只进安全存储不落文件不贴聊天。
description_en: Steal my system — wire 100k free monthly searches into topic research and fact-checking: check remaining credits first, keep the API key in secure storage only, never in files or chat.
version: 1.0.0
author: 并肩实验室
---

# 每月10万次免费：AI选题查证流水线全公开

实操于 2026-12-23「并肩实验室」接入 Keenable 免费搜索：每月免费 100,000 次、免绑卡，实测剩 99,999 次，已接入选题/查证流水线。

## 接入顺序
1. 先查官方额度与绑卡要求：免费额度、是否免绑卡、超额怎么收费，确认后再注册。
2. API key 只进安全存储：不贴聊天、不写进文件/代码仓库；连接器文档只写调用方式，不写 key 值。
3. 接入后先跑一次身份/额度查询验证，再跑一次真实搜索，记录剩余额度。

## 用在哪些环节
- 选题：查 AI 新工具/热点、爆款帖子结构、同行玩法，整理成多平台选题。
- 查证：标题里的数字、平台规则、价格/门槛，发布前用搜索核一遍，不靠记忆。
- 复盘：同赛道近 7 天高互动内容拆结构，只借机制不抄文案。

## 额度管理
- 每次搜索看返回的剩余额度字段，异常消耗立即停下排查。
- 批量任务先小批验证查询词质量，再放大，避免额度浪费在废查询上。
- 免费额度是流水线燃料，不是无限资源：高价值查证优先，重复查询先查本地记录。

## 安全铁律
- key 泄露=立即轮换；截图/日志里出现 key 先打码再分享。
- 搜索结果是线索不是事实：关键数字回原页面核对后再写进对外文案。

---
并肩实验室出品：卖钥匙，不卖焦虑。只发真实做过、验证过的事。
