---
name: workbuddy-skill-publishing
display_name: WorkBuddy 技能上架避坑
display_name_en: WorkBuddy Skill Publishing Pitfalls
description: Real pitfalls from publishing a skill on WorkBuddy marketplace — free vs paid is irreversible, monetization prerequisites, required frontmatter fields.
description_zh: 真实上架经验：免费/付费发布后不可改、开通收款的前置条件、SKILL.md 必填字段。
version: 1.0.0
author: 并肩实验室
---

# WorkBuddy 技能上架避坑

2026-12-20 我们真实走完个人开发者认证 + 免费技能送审后整理的坑。

## 三个最容易翻车的点
1. **免费/付费发布后不可更改。** 想卖钱的技能第一次发布就必须选付费；先免费发布再改价，平台不允许。策略：先发一个免费引流技能过审解锁收款，再发付费技能。
2. **开通收款有前置条件。** 个人实名认证 + 至少 1 个技能/专家成功发布（过审），收款按钮才会亮。审核预计 7 个工作日内。
3. **zip 包规范。** ≤3MB，根目录必须有 SKILL.md，frontmatter 必填：name、display_name、display_name_en、description、description_zh、description_en、version、author。

## 认证选个人还是企业
- 个人：流程简单，收入进个人账户，适合先验证能不能赚钱。
- 企业：可开票、走公司账，但有税务与记账成本。建议赚钱后再切换。

## 付费技能规则（内测期，以平台最新公告为准）
- 一次性买断或包月；7 天无理由退款；订单满 30 天可提现。
- 内测期平台服务费约 1%，提现另有微信支付手续费。

## 我们的打法
免费技能进 GitHub 攒 star + 技能市场引流；付费完整包只在市场卖。卖钥匙，不卖焦虑。
