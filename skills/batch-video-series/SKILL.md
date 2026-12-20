---
name: batch-video-series
display_name: 批量主题视频系列工作流
display_name_en: Batch Video Series Workflow
description: Generate a themed short-video series in batches with one approved style, a kept checklist, and clean resume after quota limits.
description_zh: 用同一认可风格逐批生成主题短视频系列，清单记进度，额度用完可无缝续批。
version: 1.0.0
author: 并肩实验室
---

# 批量主题视频系列工作流

我们用这套方法逐批生成了 40+ 个城镇氛围短视频（每批 6 个）。

## 核心原则
1. **先定风格，再批量。** 先生成 1 个样片让用户纠正到认可（例如：朴素、有生活气的城镇日常，不要花哨华丽），把认可的风格写成固定提示词模板，之后每批只换地点/主体。
2. **清单记进度。** 用一个 PLAN.md 记录全部地点清单、已完成批次、下一批是什么。用户只需说「继续」，不用重复交代。
3. **每批上限固定。** 每批最多 6 个约 10 秒视频；一批结束只汇报本批清单 + 下一批预告 + 一个「继续」选项。
4. **额度管理。** 生成前查用量；额度用完时明确说清哪一批没做、清单保留、重置时间，重置后从原地续。
5. **版权红线。** 练手可用同人题材；一旦变现，必须换原创角色与世界观。

## 提示词模板结构
[固定风格句] + [本批地点] + [角色日常动作] + [镜头：缓慢推进/固定机位] + [时长约10秒]
