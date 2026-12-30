---
name: github-push-recovery
display_name: 推送连断3次别重做：清单补推恢复系统
display_name_en: Push Failed 3 Times? Recover With a Path Manifest
description: Steal my system — when batch pushes keep interrupting, keep a path manifest of pending files and re-push from the manifest instead of redoing work.
description_zh: Steal my system：批量推送连断时用paths清单记待补推文件，服务恢复后照单补推，不重做、不漏推。
description_en: Steal my system — when batch pushes keep interrupting, keep a path manifest of pending files and re-push from the manifest instead of redoing work.
version: 1.0.0
author: 并肩实验室
---

# 推送连断3次别重做：清单补推恢复系统

实操于 2026-12-27至28「并肩实验室」GitHub技能仓库：本地已备46个技能，远程仍36个，push-files写入多次因服务重启中断。解法不是重做内容，而是清单化补推。

## 清单补推法
- 本地与远程分开记账：本地计数、远程计数、最近commit三数并列，差距就是待补推量（46-36=10个）。
- 待推文件写成paths清单落盘：每次中断后清单还在，下次照单补推，不靠记忆回忆推到哪。
- 补推前先核远程现状：查远程技能数与commit，确认没推上去再推，避免重复覆盖。
- README计数跟本地走、汇报跟远程走：对外文案用真实亮点，内部汇报写清远程实际数，不把本地数说成已上线。

## 防再断
- 大批量拆小批：一次推5个技能+README，单批失败只重推这一批。
- 每日上架后当天记清单，积压不超过两天量。

---
并肩实验室出品：卖钥匙，不卖焦虑。只发真实做过、验证过的事。
