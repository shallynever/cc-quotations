---
type: decision
date: 2026-05-14
title: knowledge-accumulation-mvp-design
tags: [knowledge-management, mvp, cc-capture, cognitive-system]
---

## 问题背景

整体愿景分三层：Layer 1 认知提升交互协议（已完成）、Layer 2 知识沉淀（本次）、Layer 3 越用越好用（搁置）。Layer 2 的目标是从 AI 对话中系统性地提取可复用知识，而非让有价值的洞察随对话结束而消失。

## 候选方案及 trade-off

1. **存储方式**：文件记录 vs 数据库 vs 外部工具（Notion/Obsidian）
   - 文件记录：零成本、版本可控、但检索能力弱
   - 数据库：检索强、但引入复杂度、偏离 MVP 原则
2. **触发时机**：对话中随时标记 vs 对话结束后统一回顾
   - 随时标记：捕获及时、但可能打断思路
   - 事后回顾：不打断、但容易遗忘
3. **分类体系**：自定义 vs 复用 cc-cognitive 的 5 类
   - 复用：认知系统一致性、减少认知负担
   - 自定义：可能更贴合知识维度
4. **存储位置**：复用 `quotations/` vs 新建 `knowledge/`
   - 复用：少一个目录、但混淆两种不同性质的内容
   - 新建：概念清晰、职责分离

## 选择及理由

- 文件记录：MVP 原则，先跑起来再优化
- 随时标记（`/cc-capture` 命令）：知识提取的最佳时机是对话发生时
- 复用 cc-cognitive 5 类（decision/diagnosis/exploration/requirement/factual）：交互模式和知识沉淀共用一套分类，降低使用负担
- 新建 `knowledge/` 目录：灵感记录（quotations）和知识沉淀（knowledge）是不同东西，职责分离
- 每类配独立模板：不同场景关注的信息维度不同，模板引导提取

## 二阶效应

- 知识文件积累后可能需要索引/检索机制（可演进为 Layer 3 的数据基础）
- 分类边界可能模糊（一次对话可能跨多个类型），MVP 阶段接受不完美
- 依赖用户主动触发，可能遗忘——未来可考虑对话结束时的自动提醒
