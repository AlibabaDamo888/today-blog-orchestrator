# NOTICE

本仓库是 **Today 改造版**，上游为 [AgriciDaniel/claude-blog](https://github.com/AgriciDaniel/claude-blog)（MIT，3251 ★，2026-12-28 查询；© 2026 AgriciDaniel / claude-blog contributors）。

## 改了什么

- 中文入口：给出 Today 下的子技能路由（本批已单列的 blog-outline / blog-factcheck / blog-strategy / blog-style）。
- 去掉上游对 5 个 agent 与 31 个斜杠子命令的依赖，能用本仓库自带的就自带，其余说明缺口。
- references/ 与 templates/ 原样保留。

## 没搬什么

- 上游 agent 编排定义与命令注册表。
- 上游 markdown-seo / chart 等未单列的脚本型子技能（此处只留说明）。

## 版权

- 上游：© 2026 AgriciDaniel / claude-blog contributors，MIT，见 `LICENSE`。
- Today 改造部分（新增的中文 `SKILL.md`、`README.md`、`NOTICE.md` 等）：MIT。
