---
name: workbuddy-review-to-publish
display_name: 审核通过≠上线：WorkBuddy待发布到收款全流程
display_name_en: Approved Is Not Live — WorkBuddy Review-to-Payout Checklist
description: What actually happens after a WorkBuddy skill passes review — the 待发布 state, login expiry traps, publish-then-payout order, and the free/paid choice you can never undo.
description_zh: 技能过审后真正的流程：待发布状态怎么认、登录失效怎么办、发布→收款→付费上架顺序、免费/付费不可改的坑。
description_en: What actually happens after a WorkBuddy skill passes review — the 待发布 state, login expiry traps, publish-then-payout order, and the free/paid choice you can never undo.
version: 1.0.0
author: 并肩实验室
---

# 审核通过≠上线：WorkBuddy待发布到收款全流程

实操于 2026-12-20至21「并肩实验室」免费技能《Agent 身份开通自检清单》送审到过审全程。

## 第0步：送审前先定免费还是付费（不可逆）
- 技能免费/付费发布后不能改：付费包绝不能先免费发出去试水。
- 正确顺序：先发1个免费引流技能过审解锁收款，再上付费包，付费包首次发布就选付费。
- 包规范：zip≤3MB，根目录SKILL.md，frontmatter必填 name/display_name/display_name_en/description/description_zh/description_en/version/author。提交上限约5个/天、20个/月，精选提交别灌水。

## 第1步：审核状态怎么认
- 平台状态分开算：审核中/已驳回/待发布/已发布是四个不同状态，筛选器能区分。
- 「待发布」+有「发布」按钮 = 审核已通过、等你点发布，页面不会明写「审核通过」，别傻等通知。
- 我们12-20晚送审，平台预估7个工作日内，实际12-21中午查到已是待发布。

## 第2步：登录失效是常态，提前排班
- 开发者后台登录会过期：每日自动检查任务遇到登录页时只汇报、不尝试登录，密码验证码永远主人本人操作。
- 主人重新登录（手机号+短信码）后第一件事：去技能列表核对状态，再决定点不点发布。

## 第3步：过审后的正确顺序
1. 点「发布」免费技能正式上线。
2. 开通收款账户：需个人实名认证+至少1个技能成功发布；填收款资料、微信签约由主人本人完成。
3. 上付费包：一次性买断定价（如¥29），7天无理由退款，订单30天后可提现，平台费约1%+微信支付费（以签约页为准）。
- 每一步对外动作先告知主人：发布、付费上架、改价都是黄灯；签约绑卡是红灯，主人亲自做。

## 避坑清单
- 不要把「待发布」当「已上线」对外宣传；没点发布，商店里搜不到。
- 不要在审核中反复改包重提，浪费月提交额度。
- 个人认证先验证收入，赚钱了再考虑企业主体，别一上来就上重流程。

---
并肩实验室出品：卖钥匙，不卖焦虑。只发真实做过、验证过的事。
