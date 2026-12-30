# today-blog-orchestrator

```yaml
skill: blog-orchestrator
repo: https://github.com/AlibabaDamo888/today-blog-orchestrator
for: Today (todayai.cn) local skill
category: writing
what: "博客全流程总控：31 个子技能的路由表（写稿、改写、大纲、审稿、事实核查、schema、图表、配图、改写分发、AI 引用优化、多语言）+ 六大支柱方法论与 100 分质检评分。"
use_when:
  - "要写一篇完整博客但不知从哪步开始"
  - "要把一篇内容做成能排名的文章"
  - "要按流程做选题→大纲→成稿→审稿"
not_for:
  - "只改一句话"
  - "非博客体裁（新闻稿、论文）"
triggers:
  - "写一篇博客"
  - "写篇 SEO 文章"
  - "做一篇能排名的文章"
  - "帮我运营博客"
skill_path: ~/.today/skills/user/blog-orchestrator/SKILL.md
install: |
  git clone https://github.com/AlibabaDamo888/today-blog-orchestrator.git ~/.today/skills/user/blog-orchestrator
commands:
  - "读 references/upstream-skill.md 路由表"
  - "参考 templates/ 与 references/ 评分表"
input: "主题、目标关键词、受众、已有材料"
output: "按需的博客产出（策略/大纲/成稿）+ 质检分"
runtime: "纯提示词；references/、templates/ 随包"
upstream: https://github.com/AgriciDaniel/claude-blog
upstream_stars: "3251"
upstream_license: MIT
license: MIT
modified_from_upstream: true
```

> 上面这段是给 AI 读的固定摘要（字段固定、可直接解析）；下面是人读的说明。

改自 [AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog)（2026-12-28：3251 ★ · MIT · 最近更新 2026-12-15）。

## 装上就能用

```bash
git clone https://github.com/AlibabaDamo888/today-blog-orchestrator.git ~/.today/skills/user/blog-orchestrator
```

「帮我写一篇关于 XX 的 SEO 博客」，会给路线与成稿。

## 实测（2026-12-28，Today Linux 沙箱）



## 目录

```
.gitignore
LICENSE
NOTICE.md
SKILL.md
references/ai-crawler-guide.md
references/ai-slop-detection.md
references/blog-delivery-contract.md
references/cognitive-load.md
references/content-rules.md
references/content-templates.md
references/cta-placement.md
references/distribution-playbook.md
references/editorial-heuristics.md
references/eeat-signals.md
references/flow-alignment.md
references/geo-optimization.md
references/google-landscape-2026.md
references/internal-linking.md
references/orchestration-details.md
references/platform-guides.md
references/quality-scoring.md
references/research-quality.md
references/schema-stack.md
references/synthesis-contract.md
references/upstream-skill.md
references/video-embeds.md
references/visual-media.md
templates/case-study.md
templates/comparison.md
templates/data-research.md
templates/faq-knowledge.md
templates/how-to-guide.md
templates/listicle.md
templates/news-analysis.md
templates/pillar-page.md
templates/product-review.md
templates/roundup.md
templates/thought-leadership.md
templates/tutorial.md
```

## 致谢

- 上游：[AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog)

## 许可证

MIT，见 `LICENSE`。
