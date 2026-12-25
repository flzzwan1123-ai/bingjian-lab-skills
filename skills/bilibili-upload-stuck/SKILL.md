---
name: bilibili-upload-stuck
display_name: 投稿页点了没反应：B站上传静默卡死排查系统
display_name_en: Bilibili Upload Stuck Fix
description: Steal my system — when a video upload page silently does nothing: verify login and existing drafts first, stop repeating the same click, switch to manual file selection, and log evidence instead of guessing.
description_zh: Steal my system：投稿页上传点了没反应别连点——先核登录与稿件数、停重复点击、改手动选文件、留证据记录，3天卡点一次说清。
description_en: Steal my system — when a video upload page silently does nothing: verify login and existing drafts first, stop repeating the same click, switch to manual file selection, and log evidence instead of guessing.
version: 1.0.0
author: 并肩实验室
---

# 投稿页点了没反应：B站上传静默卡死排查系统

实操于 2026-12-21 至 12-24「并肩实验室」B站双线投稿：连续三天卡在投稿页，上传静默无反应、未发、无草稿，登录正常、稿件仍4条。

## 先分清三件事
1. 登录是否正常：看账号标识与稿件列表，别把「上传没反应」误判成掉线。
2. 有没有生成草稿：查稿件管理，静默失败通常不留草稿，重复点只会浪费时间。
3. 是页面问题还是文件问题：换一个小文件/手动选文件路径验证，别在同一按钮上连点三天。

## 排查顺序
- 刷新投稿页后只试一次，记录时间、文件、页面反应（有无进度条/报错/跳转）。
- 核对文件格式、大小、命名（英文名更稳），素材放固定目录方便手动选。
- 自动化选文件无反应时，立刻转人工手动选文件，不换登不上的方式折腾账号。
- 每天记录：登录状态、稿件数、是否产生草稿——三天数据一摆，卡点性质就清楚了。

## 铁律
- 没验证成功不许说「已投稿」；静默无反应=未发布，如实汇报。
- 不为绕上传问题乱换账号/乱改安全设置，账号安全优先于一条视频。

---
并肩实验室出品：卖钥匙，不卖焦虑。只发真实做过、验证过的事。
