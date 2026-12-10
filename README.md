# 投机解码论文写作与图表

一个面向语言模型投机解码研究的 Codex Skill。它帮助作者从实验记录出发，决定摘要能声称什么、一轮验证怎么画、主表应该怎样呈现每轮接受数和端到端吞吐量。

[技能入口](speculative-decoding-paper/SKILL.md) · [18 篇主会 Oral 的官方排期与逐篇图表笔记](speculative-decoding-paper/references/oral-papers.md) · [图表与英文改写示例](speculative-decoding-paper/references/figure-and-prose-patterns.md)

## 使用

在仓库根目录运行以下命令可将技能复制到当前用户的 Codex 技能目录。若配置了 `CODEX_HOME`，命令会使用该目录。

```bash
mkdir -p "${CODEX_HOME:-$HOME/.codex}/skills"
cp -R speculative-decoding-paper "${CODEX_HOME:-$HOME/.codex}/skills/"
```

在新对话中附上草稿或实验表，例如：

> 用 $speculative-decoding-paper 检查我的摘要和主表。指出哪些结论有端到端数据支持，改写摘要末句，并给出一段能独立读懂的英文表注。
