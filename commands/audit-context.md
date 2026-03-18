---
name: trailofbits:audit-context
description: 在漏洞挖掘之前建立深层架构上下文
argument-hint: "<代码库路径> [--focus <模块>]"
allowed-tools:
  - Read
  - Edit
  - Write
  - Grep
  - Glob
  - Bash
  - WebFetch
  - WebSearch
  - Agent
  - NotebookEdit
  - Task
  - mcp__*
---

# 构建审计上下文

**参数：** $ARGUMENTS

解析参数：
1. **代码库路径**（必需）：要分析的代码库路径
2. **聚焦范围**（可选）：`--focus <模块>` 用于特定模块分析

使用这些参数调用 `audit-context-building` 技能以执行完整工作流。
