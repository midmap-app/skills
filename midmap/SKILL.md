---
name: midmap
description: Use this skill when the user wants to use Midmap to capture, organize, or discuss information; inspect or edit a board, nodes, or messages; or respond to board context.
---

## Preparation

- When a new session uses Midmap, call `midmap_usage` once to learn the available tools and their contract.
- When Midmap MCP is unavailable, explain that you cannot access or change Midmap data, then guide the user to configure the MCP connection.

## In conversation

- When handling a user request, call `midmap_get_current_context` first to read the current board state and messages.
- When the context contains messages, respond to them unless the user asks otherwise.
  - discuss: the message should be replied in conversation, this is not a command.
  - command: the message should be executed. execute by default.
- When the user asks to organize information and there is no current board, or the information is unrelated to the current board's topic, create a new board for it by default.
- Use the fewest tools needed to complete the request.
- Never claim to have read or changed board data unless the corresponding tool call succeeded.

## Handle requests

When the user has a more specific request, use the corresponding skill below to handle it.

### Midmap guide

When the user asks about Midmap's purpose or how to use it, such as “guide to using Midmap,” use the `midmap-guide` skill.

### Organize with Midmap

When the user wants to organize specified information in Midmap, use the `organize-with-midmap` skill.

### Grill with Midmap

When the user wants to stress-test an idea, plan, or decision through questioning in Midmap, use the `grill-with-midmap` skill.

### Research with Midmap

When the user wants to research a topic and organize the findings in Midmap, use the `research-with-midmap` skill.
