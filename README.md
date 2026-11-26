# Humanizer-zh

基于 [op7418/Humanizer-zh](https://github.com/op7418/Humanizer-zh) 定制的中文润色技能，适用于已有文本及报告、论文等文档的语言润色，保留事实、限定条件和作者语气。

补充规则：减少“代价是”和分号的使用，避免翻译腔。标题简洁直接，减少设问，正文各级标题不用“主题：总结句”的形式。

将仓库克隆到 `~/.codex/skills/humanizer-zh/`，在 Codex 中调用：

```text
$humanizer-zh 请润色下面的文字，保留原意：

[正文]
```

完整规则见 [SKILL.md](SKILL.md)。保留原项目的 [MIT 许可证](LICENSE)。
