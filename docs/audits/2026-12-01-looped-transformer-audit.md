---
layout: default
title: "2026-12-01 Looped Transformer 发布审计"
permalink: /audits/2026-12-01-looped-transformer-audit/
---
# 2026-12-01 Looped Transformer 发布审计

## 范围

- 新增一篇跨来源工程综合，不新增第二篇部署路径文章。
- 新增一份共享 visual-explainer lesson 与 Wrapper。
- 更新 studies.yml、Knowledge Graph、Study QA corpus 和题库、选题记录。
- 不修改 learning-guide、共享视觉 Layout、Study QA 前端、首页模板或归档模板；本期没有改变全站方法论。

## 旧库回查

提交前读取了原有 16 篇 Markdown 正文，并检查各篇标题、章节结构、结论、metadata、Graph article ID、lesson ID 和 QA document ID。重点复核 Paged Experts（MoE 专家权重驻留与 Host/GPU 分页）、ReplaySSM（SSM recurrent state 的 HBM 写回与输入重放）、KVGuard（PagedAttention 物理 KV block 的请求归属与生命周期）以及其他 13 篇文章的主题、部署轨道、旧文关联和导航字段。

三篇相关研究不是同一个算法：本篇分别以 shares-core-problem、contrasts、complements 关系连接，正文说明各自负责的系统对象。

## 数据一致性

- studies.yml：16 → 17 个研究条目。
- Knowledge Graph：新增 1 个 article、7 个 concept 和有理由的 typed edges。
- visual_lessons.json：16 → 17；新增 before/after 双列步骤，全部步骤摘要可见，详情按需展开。
- Study QA：保留原有 16 个 documents、156 个 chunks、37 道题；新增 1 个 document、按 Markdown 章节抽取的片段和 3 道题。
- 题目 document ID、corpus document ID、chunk docId、Graph article ID 和页面路径均以 a-looped-transformer 为准。
- 首页和 archive 继续读取 studies.yml；未改写旧硬编码模板。
- 无 API QA 的能力边界未改变；不保存用户输入、不接入模型 API。

## 公开数据与安全

只写入公开论文、公开模型卡、公开代码仓库和合成实验示例。没有上传雇主配置、内网地址、日志、客户数据、凭据或模型 API Key。没有修改 FlowMind 仓库或读取其浏览器数据。

## 部署验证

Git commit 只证明代码进入 main，不等于 GitHub Pages 已部署。Pages 构建状态与页面 URL 在提交后单独核验；若 Actions 尚在运行，通知中应标记为 pending，而不是宣称已上线。
