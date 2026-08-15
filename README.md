# Platinum Skills 共享技能库

证道白金（Platinum）的共享 AI 写作技能库。用户可在软件内「技能库」面板搜索、查看简介并下载安装。

## 技能列表

| 技能 | 说明 |
|---|---|
| 一致性比对 | 正文大纲 vs 用户大纲差异审查，只报告不修改 |
| 分段写作 | 写正文万能引擎：创作/润色/复制润色/定点润色四种模式 |
| 多章创作 | 自动编排的多章节持续创作流水线 |

## 文件结构

- `index.json` —— 技能清单（软件拉取此文件获取列表）
- `*.md` —— 技能正文（frontmatter 含 name/description/category/mode/version）

## 添加新技能

1. 将技能 .md 放入本仓库根目录；
2. 在 `index.json` 的 `skills` 数组追加一项（name 与 .md 文件名一致）；
3. 提交推送，软件内刷新「技能库」即可看到。

> 技能格式规范与内置技能一致：YAML frontmatter（name/description/category/mode/version）+ Markdown 正文。
