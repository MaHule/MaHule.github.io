---
title: "Skill 收藏总表（持续更新）"
date: 2026-12-19
draft: false
category: "Skill"
subcategory: "合集总表"
icon: "🧩"
description: "收集到的 Skill 一览：内容/视频、研究选题、编程效率、好玩的。标注了安装命令和值不值得装。"
tags: ["清单","合集"]
image: "/images/covers/skill-skill-collection.svg"
featured: true
---

收集来源以 X 上的分享为主，仓库逐个打开核对过。提醒一句：有人实测 6 个热门编程 skill 在真实 bug 上大半反而更差、更烧 token——**热门 ≠ 有用，装前先小测**。

## 内容 / 视频

- **claude-video**：让 AI 看懂视频，见单独一篇。
- **dbskill**：中文内容诊断，见单独一篇。
- **vibe-knowledge-film**：抖音知识短视频画风，Canvas 逐帧渲染。clone 到 `~/.claude/skills/`，先做 30 秒样片再决定。https://github.com/HeyChengC/vibe-knowledge-film
- **story-studio**：历史人物口播全流程（选题→文案→配音→分镜→剪映草稿）。和现有流水线重叠，先看不装。https://github.com/konlu/story-studio
- **video-use**：剪真人素材去停顿、调色、字幕，需 ElevenLabs key。https://github.com/browser-use/video-use
- **HyperFrames**：HTML/CSS/JS 渲染 MP4，Remotion 的备选引擎。`npx skills add heygen-com/hyperframes`
- **seedance2-skill**：帮你写 Seedance 提示词，中文版。`npx skills add dexhunter/seedance2-skill`
- **motion-design-skill**：迪士尼 12 原则动效规范。`npx skills add LottieFiles/motion-design-skill`
- **baoyu-skills**：小红书/信息图/封面/漫画等 20+，只装需要的。`npx skills add jimliu/baoyu-skills`
- **guizang-social-card-skill**：文案转小红书组图+公众号封面。https://github.com/op7418/guizang-social-card-skill

## 研究 / 选题

- **last30days**：30 天多平台热点简报，见单独一篇。

## 编程 / 效率 / 好玩

- **mattpocock/skills**：`/grill-me` 盘问需求、`/tdd`、`/diagnosing-bugs`，别整包装。
- **Graphify**：代码/文档变知识图谱，可给一堆 skill 建图找重复。`uv tool install graphifyy`
- **Caveman**：极简说话省 token，好玩。`npx skills add JuliusBrussee/caveman -g`
- **Taste Skill**：给 Agent 设计品味，治 AI 味页面。`npx skills add Leonxlnx/taste-skill --skill design-taste-frontend`
- **anthropics/skills**：官方库，学 SKILL.md 怎么写。
- **女娲 nuwa-skill**：蒸馏人物思维，见单独一篇。
- **posterskill**：论文转可拖拽 HTML 海报，借鉴交互范式。

## 先别装

- **chengfeng-videocut**：新版需 Runtime ≥ 0.5.9，公开下载还是旧版，现在装会踩坑。
