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


## 研究证据补充与一致性复核（2026-12-01）

在原本跨来源文章与首轮页面构建完成后，补充核查了 2026-11-09 的一手论文 [Looping Deeper Without Growing the KV Cache / Looped CED](https://arxiv.org/abs/2611.13378)。该论文是循环深度与 Serving/KV 关系的核心证据，首版文章未将其机制和 552B Serving 证据单独拆开，故在**同一篇文章**内补入 CED 结构、encoder loop placement、stochastic recurrence depth、fixed-point 诊断、last-round KV 语义、4×GB200/8×H200 作者结果及其局限；没有新增第二篇文章。

- 明确区分 90M–340M 小模型质量实验（作者匹配参数与 tokens，未匹配训练 FLOPs）和 552B 原始未循环训练权重的纯 Serving 成本测试。
- 记录 552B 实验使用 SGLang commit da64c5cbb 与作者 plugin；本次未找到公开 plugin 仓库，不能宣称主线引擎已支持。
- 补充 96GB 单卡无法装载 552B backbone 的资源边界，以及 8×H200 长上下文结果属于预分配 KV decode 测试的限制。
- 视觉教程仍使用共享 visual-explainer 布局；旧方法与新方法同时显示，after 新增 CED 的 global-KV source、固定点训练和 last-round KV 步骤，没有切回 tabs。
- Knowledge Graph 新增 2 个概念节点（CED global-KV source、fixed-point/last-round KV sharing）和 4 条有理由的 typed edges；保留 Paged Experts、ReplaySSM、KVGuard 的不同职责关系。
- Study QA 从真实 Markdown 增补 4 个片段和 3 道题；总计 17 个 documents、194 个 chunks、43 道题。旧文索引与旧题未删除。
- studies.yml 的 purpose/takeaway、贡献/创新边界和 related 说明同步修订；首页、归档继续从统一 studies.yml 渲染。未修改 Guide、共享 Layout、首页或归档模板。



## 导航文案与历史计数同步（2026-12-01）

对知识关系图、研究问答、归档和学习指南做了页面文案回查：将“Connecting the Dots / 知识星图”等不具功能信息的名称改为“知识关系图”，将图谱统计从旧的 12 篇 / 53 节点更新为 17 篇 / 77 节点；将 Study QA 的静态进度数更新为 43 道题。同步修正图谱 JS 的动态计数和关联概念标题，避免加载前后出现不同语言或旧计数。

本次只调整名称、说明和当前数据计数，不改变 Guide 的阅读步骤、研究分类、图谱 schema 或 QA 评估边界。复核 16 篇历史正文与本篇新文的导航/元数据映射；17 个 visual wrapper、17 个 Graph article、17 个 QA documents、194 个 chunks、43 个 questions 均保持一致。文章标题、visual lesson、wrapper 和 QA document 标题已统一。

## Pages 部署状态核验（2026-12-01 09:47 ET）

- 已确认仓库为公开仓库、默认分支为 `main`，当前可见提交头为 `d6974371545a942484b551b012bac0550600c62e`；连接器返回 push 权限。
- 对该提交查询到的 commit status 列表为空；当前可用 GitHub 连接器未提供 main push 对应的 Pages workflow run 列表，不能据此判断构建成功或失败。
- 按 `docs/_config.yml` 的 `url` 与 `baseurl` 推导出文章、交互图、知识图谱和 Study QA 的预期 Pages 路径；本次外部访问检查未能取得这些页面的可读响应。
- **结论：GitHub 源文件和 commit 已确认；GitHub Pages 构建/部署状态未核实，不宣称页面已上线。** 需要在仓库 Settings → Pages / Actions 中查看最近一次 Pages deployment，或在页面可访问后再做端到端验证。
