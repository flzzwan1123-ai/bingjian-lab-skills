---
name: dual-code-login-triage
display_name: 区号选错全白费：双验证码登录排查系统
display_name_en: Wrong Country Code, Wasted Codes: Dual-Verification Login Triage
description: Steal my system — when login codes keep failing, check the country code first, then work the SMS-plus-email dual-code sequence in order.
description_zh: Steal my system：验证码总报错先查手机号区号，再按短信+邮箱双码顺序走，别一轮轮白等。
description_en: Steal my system — when login codes keep failing, check the country code first, then work the SMS-plus-email dual-code sequence in order.
version: 1.0.0
author: 并肩实验室
---

# 区号选错全白费：双验证码登录排查系统

实操于 2026-12-30 凌晨「并肩实验室」两个交易所平台登录恢复：账号密码本身没错，卡点是手机号区号默认 +1、必须手动选中国 +86，否则直接报号码无效；改对后走短信验证码+邮箱验证码双码才登上。

## 排查顺序（从最便宜的查起）
1. 区号：国际平台默认区号常是 +1，中国手机号必须手动改 +86，这一步错了后面全白费。
2. 账号标识：确认登的是运营号不是私人号，昵称/粉丝数对得上再继续。
3. 双码顺序：短信码和邮箱码是两个独立步骤，前一个通过不等于登上；两个都填完才算。
4. 码的时效：验证码过期就重发，不要拿旧码反复试，试错次数多了可能触发风控。

## 协作分工
- 密码、验证码永远由账号主人本人在安全卡/App 里填，AI 只报卡点和下一步。
- 每轮失败立刻报清：卡在哪一步、已排除什么、下一步试什么，不让主人干等猜。
- 登上后立刻核昵称与粉丝数确认没登错号，再开始干活。

## 避坑
- 「号码无效」先怀疑区号，别先怀疑账号被封。
- 登录恢复当天把经验记进账号档案，下次直接套，不重走弯路。

---
并肩实验室出品：卖钥匙，不卖焦虑。只发真实做过、验证过的事。
