# Issue 模板

每个 issue 文件必须严格遵循以下结构。这个模板的设计目的是让 differential-review 阶段能够直接拿起一个 issue 文件就开始深入分析，不需要回头翻阅上下文。

---

## 文件命名

`ISSUE-{NNN}-{简短英文标识}.md`

示例：`ISSUE-001-mcp-stdio-rce.md`、`ISSUE-007-dict-keyword-sqli.md`

---

## 必需结构

```markdown
---
id: ISSUE-NNN
title: 简洁的中文标题（一句话描述攻击本质）
cluster: 所属脆弱性聚类名称
severity: critical / high / medium / low
attacker: anonymous / authenticated / privileged / openapi-caller
prerequisites: 攻击前置条件的一行摘要
---

# ISSUE-NNN: {标题}

## 1. 攻击面概述

用 2-3 段话描述这个攻击面的本质：
- 什么功能/端点存在问题
- 为什么它是危险的（根因，不是症状）
- 攻击者的角色和能力要求

## 2. 涉及组件

| 组件 | 类型 | 绝对路径 |
|------|------|----------|
| XxxController.method() | 入口点 | jeecg-boot-module-system/jeecg-system-biz/src/main/java/org/jeecg/modules/system/controller/XxxController.java |
| XxxServiceImpl.method() | 业务逻辑 | jeecg-boot-module-system/jeecg-system-biz/src/main/java/org/jeecg/modules/system/service/impl/XxxServiceImpl.java |
| XxxMapper.xml | 数据层 | jeecg-boot-module-system/jeecg-system-biz/src/main/java/org/jeecg/modules/system/mapper/xml/XxxMapper.xml |

路径必须是从项目根目录开始的完整相对路径（通过 Grep/Glob 在代码库中解析得到），不能只写模块名。如果代码库不可用，标注"待解析"并保留类名。

列出从入口到危险操作的完整调用链上的每个关键组件。

## 3. 数据流

用箭头链描述攻击数据从入口到危险操作的完整流动路径：

```
用户输入 (参数名)
  → Controller.method() [无校验/弱校验]
  → Service.method() [处理逻辑]
  → 危险操作 (SQL执行/命令执行/类加载/网络请求...)
```

标注每个环节的校验/过滤情况。

## 4. 攻击工作流

按步骤描述完整的攻击路径：

1. **步骤1**: 具体的 HTTP 请求（方法、路径、关键参数）
2. **步骤2**: 服务端处理流程
3. **步骤N**: 最终达成的效果

如果攻击需要多个请求的组合，逐一描述。

## 5. 现有防护

列出上下文构建阶段识别到的、与此攻击面相关的所有防护机制：

| 防护机制 | 实现位置 | 覆盖范围 | 已知局限 |
|----------|----------|----------|----------|
| SqlInjectionUtil 黑名单 | base-core/utils/ | SQL关键字检测 | 尾部空格匹配可被\t\n绕过 |

没有防护也是重要信息——明确写"无"。

## 6. 深入分析指引

告诉 differential-review 阶段需要验证什么：

### 6.1 需要验证的假设
- [ ] 假设1：xxx（来源：上下文Phase N）
- [ ] 假设2：xxx
- [ ] 假设3：现有防护怎么绕过

### 6.2 建议检查的代码位置
- `path/to/File.java` 的 methodName() — 验证 xxx
- `path/to/File.xml` 的 SQL 语句 — 检查 xxx

### 6.3 建议的测试方向
- 构造 xxx payload 验证 xxx
- 检查 xxx 边界条件

## 7. 关联 Issue

列出与此 issue 有依赖或互相增强关系的其他 issue：
- ISSUE-NNN: 关联描述
```

---

## 质量要求

- **具体性**：每个字段必须包含具体的类名、方法名、文件路径，不允许"某个控制器"这种模糊描述
- **可操作性**：differential-review 阶段读完一个 issue 后，必须能立即知道该看哪些代码、验证什么假设
- **自包含性**：单个 issue 文件包含足够的上下文，不需要翻阅其他文件就能理解攻击面
- **粒度控制**：一个 issue = 一个可独立验证的攻击假设。如果一个攻击面有多条独立的利用路径，拆成多个 issue
