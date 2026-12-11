[English](README.md) | [中文](README.zh-CN.md)

# Midmap Skills

为 [Midmap](https://midmap.app) 应用提供的 agent skills。
Midmap 提供 MCP 功能，供这些 skill 操作画板。

## Skills

- **midmap**：与 agent 一起使用 Midmap 记录、整理和讨论信息。
- **midmap-guide**：了解如何使用 Midmap，或创建使用指南画板。
- **grill-with-midmap**：通过持续追问探索和检验想法，并将决策记录在 Midmap 中。灵感来自 mattpocock/skills 的 [grill-with-docs](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs) 和 [grilling](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling)。
- **research-with-midmap**：研究问题，并在 Midmap 中整理发现和来源。
- **organize-with-midmap**：在 Midmap 中将已有信息整理为清晰、持续完善的结构。

## 安装

使用以下命令为你的编码 agent 安装 skills：

```bash
npx skills add midmap-app/skills
```

`skills` CLI 支持多种编码 agent，默认将 skills 安装到当前项目。如需指定 agent，请添加 `--agent <agent>`。

## 前置条件

使用这些 skills 前，请先安装并配置 Midmap 应用，并确保其 MCP 功能已连接到所选的 agent。

安装本仓库只会安装 agent 指引，不会安装 Midmap 或配置其 MCP 功能。

## 仓库结构

`skills/` 下的每个目录都是一个可独立安装的 skill。
