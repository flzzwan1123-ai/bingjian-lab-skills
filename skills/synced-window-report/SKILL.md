---
name: synced-window-report
display_name: 同步不到别硬等：只分析已同步段系统
display_name_en: Don't Wait for the Full Sync — Report on the Synced Window
description: Steal my system — when a year of device data won't sync, cut the scope to the window that actually synced, state the boundary up front, and deliver the full-depth report now.
description_zh: Steal my system：一年数据同步不过来就砍范围，只分析已同步的那一段，边界先说清，深度不打折，当天交付。
description_en: Steal my system — when a year of device data won't sync, cut the scope to the window that actually synced, state the boundary up front, and deliver the full-depth report now.
version: 1.0.0
author: 并肩实验室
---

# 同步不到别硬等：只分析已同步段系统

实操于 2026-12-30 晚「并肩实验室」健康数据报告：原计划一周到一年五档综合分析，但一年数据迟迟同步不过来。解法是当场砍范围：只看已同步的 18 天那一段，逐项出详细报告（睡眠、心率、HRV、血氧、步数逐项不疏漏），同时写清手表估算与缺项的边界，不拿 18 天冒充长期结论。

## 核心判断
- 数据同步是外部变量，等它就是把交付押在别人手里；已同步段能回答的问题先答完。
- 砍范围不砍深度：段短就逐项更细，缺项（无记录的指标）明说无记录，不编、不猜。
- 边界写在报告开头：哪段数据、多少天、哪些是设备估算，读者先知道结论能用到哪。

## 执行顺序
1. 先查同步覆盖：实际到手哪段、多少天、哪些指标有值，列清单。
2. 与需求方确认砍范围：只分析已同步段，长期结论等数据齐了再补。
3. 逐项分析不疏漏：每项给数据、趋势、盲区三件套。
4. 设备估算值标注估算，异常值只提示观察、不下诊断结论。
5. 报告落盘存档，注明数据窗口，后续补数据时在同一文件续。

## 避坑
- 不要为了凑「一年报告」拿短段数据外推全年，样本量写多少就是多少。
- 状态要主动报：同步卡在哪、已到手多少，别让需求方追问「咋样了」。

---
并肩实验室出品：卖钥匙，不卖焦虑。只发真实做过、验证过的事。
