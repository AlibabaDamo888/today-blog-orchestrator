---
name: blog-orchestrator
description: "博客全流程总控：31 个子技能的路由表（写稿、改写、大纲、审稿、事实核查、schema、图表、配图、改写分发、AI 引用优化、多语言）+ 六大支柱方法论与 100 分质检评分。用户说「写一篇博客」时用。"
metadata:
  version: "today.1"
  today:
    category: writing
    include_in_prompt: [interaction, execution]
allowed-tools: "Read, Write"
---

# blog-orchestrator（Today 改造版）

完整上游流程见 `references/upstream-skill.md`。

## 何时用 / 何时不用

- **用**：要写一篇完整博客但不知从哪步开始
- **用**：要把一篇内容做成能排名的文章
- **用**：要按流程做选题→大纲→成稿→审稿
- **不用**：只改一句话
- **不用**：非博客体裁（新闻稿、论文）

## 怎么做

1. 先定路由：选题策略 → blog-strategy；大纲 → blog-outline；写稿 → 按本文件方法自写；事实核查 → blog-factcheck；调性 → blog-style。
2. 按六大支柱搭骨架：搜索意图、信息增量、结构可扫读、E-E-A-T、引用与内链、更新维护。
3. 成稿后过 100 分质检表（搜索意图、深度、原创、结构、引用、CTA）。
4. 列出要人工补的材料（真实经验、数据、截图）。

## 规则

- 信息增量是硬要求：没有别人没说的东西就不发。
- 引用的数据要有出处；没有就让用户补，不编。
- 不堆关键词。
