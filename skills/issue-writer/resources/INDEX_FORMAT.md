# ISSUE_INDEX.md 格式规范

ISSUE_INDEX.md 是所有 issue 的索引文件，放在 issues/ 目录根部。它的作用是让 differential-review 阶段快速了解全貌并决定分析顺序。

---

## 必需结构

```markdown
# 安全审计 Issue 索引

> 由 issue-writer 基于审计上下文构建输出生成
> 生成时间: YYYY-MM-DD
> 目标项目: {项目名称}

## 统计

| 等级 | 数量 |
|------|------|
| Critical | N |
| High | N |
| Medium | N |
| Low | N |
| **总计** | **N** |

## 按优先级排列

### Critical

| ID | 标题 | 聚类 | 攻击者 | 关键入口 |
|----|------|------|--------|----------|
| [ISSUE-001](cluster-dir/ISSUE-001-xxx.md) | 标题 | 聚类名 | anonymous | /path |

### High

（同上格式）

### Medium

（同上格式）

### Low

（同上格式）

## 聚类概览

### 聚类1: {名称}（N 个 issue）
- 简述此聚类的整体风险主题
- 涉及的 issue 列表

### 聚类2: {名称}（N 个 issue）
...

## 建议分析顺序

按照投入产出比，建议 differential-review 按以下顺序分析：
1. ISSUE-NNN — 理由
2. ISSUE-NNN — 理由
...
```

---

## 设计意图

- **统计表**：一眼看出审计面的规模和风险分布
- **优先级表**：按严重性降序，让 differential-review 从最高风险开始
- **聚类概览**：理解 issue 之间的关联，避免割裂地分析相关问题
- **建议分析顺序**：考虑 issue 间依赖（如某个 issue 的结论会影响其他 issue 的可利用性），给出最优分析路径
