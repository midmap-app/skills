[English](README.md) | [中文](README.zh-CN.md)

# Midmap Skills

Supporting agent skills for the [Midmap](https://midmap.app) application.
Midmap provides MCP capabilities that these skills use to work with Midmap boards.

## Skills

- **midmap**: Use Midmap to capture, organize, and discuss information with an agent.
- **midmap-guide**: Learn how to use Midmap or create a guide board.
- **grill-with-midmap**: Explore and stress-test an idea through iterative questions, recording decisions in Midmap. Inspired by [grill-with-docs](https://github.com/mattpocock/skills/tree/main/skills/engineering/grill-with-docs) and [grilling](https://github.com/mattpocock/skills/tree/main/skills/productivity/grilling) from mattpocock/skills.
- **research-with-midmap**: Investigate a question and organize findings and sources in Midmap.
- **organize-with-midmap**: Turn existing information into a clear, evolving structure in Midmap.

## Install

Install the skills for your coding agent with:

```bash
npx skills add midmap-app/skills
```

The `skills` CLI supports multiple coding agents and installs the skills to the current project by default. Add `--agent <agent>` when you want to target a specific agent.

## Prerequisites

Install and configure the Midmap application, then make sure its MCP capabilities are connected to the selected agent before using these skills.

Installing this repository installs the agent instructions only; it does not install Midmap or configure its MCP capabilities.

## Repository layout

Each directory under `skills/` is an independently installable skill.
