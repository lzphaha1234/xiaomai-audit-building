---
name: trailofbits:issue-writer
description: 将审计上下文输出拆解为结构化的候选漏洞 issue 文件
argument-hint: "<代码库路径> <上下文输出文件路径或粘贴内容> [--output <输出目录>]"
allowed-tools:
  - Read
  - Edit
  - Write
  - Grep
  - Glob
  - Bash
  - Agent
  - Task
---

# 撰写审计 Issue

**参数：** $ARGUMENTS

解析参数：
1. **代码库路径**（必需）：被审计项目的根目录，用于搜索类名解析绝对路径
2. **上下文输入**（必需）：审计上下文构建的输出，可以是文件路径或当前对话中的内容
3. **输出目录**（可选）：`--output <目录>` 指定 issue 文件存放位置，默认为代码库根目录下的 `issues/`

使用 `issue-writer` 技能执行完整工作流：解析上下文 → 拆解为 issue → 解析绝对路径 → 填充内容 → 生成索引 → 自检。
