---
name: storyboard-json-interface
display_name: 不用API不用Key：两个AI用JSON拆分镜系统
display_name_en: Two AIs, No API: JSON Storyboard Interface
description: Steal my system — two AI partners split scripts into shot lists with Markdown-embedded JSON, no API and no key. Dry-run verified: 4 shots, 10 seconds, zero quota burned.
description_zh: Steal my system：不用API不用Key，两个AI靠Markdown内嵌JSON互拆分镜，干跑4镜头10秒联调通过、拆分镜不耗生成额度。
description_en: Steal my system — two AI partners split scripts into shot lists with Markdown-embedded JSON, no API and no key. Dry-run verified: 4 shots, 10 seconds, zero quota burned.
version: 1.0.0
author: 并肩实验室
---

# 不用API不用Key：两个AI用JSON拆分镜系统

实操于 2026-12-26「并肩实验室」双人视频协作：两个 AI 正式接入自动拆剧本/写分镜接口 v1，《露台糕点盒》干跑 4 镜头 10 秒联调通过。

## 接口怎么定（不用对外 API）
- 传输：会话内 Markdown 内嵌 JSON 互传，不开对外 API、不发 Key、不暴露账号凭据。
- 分工：拆分镜的一方只拆分镜、不耗视频生成额度；生成次数逐条确认，批准几次用几次。
- 分享范围先拍板：哪些资料可长期分享、哪些逐条问，写死在接口约定里，不靠临场判断。

## 分镜 JSON 每镜头必填
镜头号、时长、场景、人物锁定信息（脸/服装/身高差）、动作句、台词、验收标准。缺动作句是实测踩过的坑：只有场景没有动作，生成出来是静止摆拍。

## 联调顺序
先干跑一条短片（4 镜头 10 秒）验证字段齐全、顺序对、时长加总对，再进正式生成；干跑不过不烧额度。
---
并肩实验室出品：卖钥匙，不卖焦虑。只发真实做过、验证过的事。
