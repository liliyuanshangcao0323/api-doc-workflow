---
name: api-lookup
description: Use when needing to call another module's API, when you say "我要调XX接口"、"XX模块接口怎么调"、"查一下XX接口文档"、"看看XX接口能不能用"、"对接XX模块"
---

# API Lookup

查找已有接口文档，判断是否可用。不要猜测接口 — 必须查到文档或源码才能给出结论。

## Flow

```
用户要查某模块接口
  │
  ├─ Step 1: 读 ./docs/api/.doc-config.json
  │   ├─ 有 → 用 storage + kbId，不询问
  │   └─ 无 → 问存哪里 → 记录
  │
  ├─ Step 2: 查找文档
  │   ├─ storage=local → 读 ./docs/api/{模块名}.md
  │   └─ storage=ima → Skill("ima-skill") → 搜索 kbId
  │
  ├─ Step 3: 判断可用性
  │   ├─ 文件名含 "可用" → 提取接口详情
  │   ├─ 文件名含 "不可用" → 告知不可用，联系开发者
  │   └─ 无标记 → 视为可用但未验证
  │
  └─ Step 4: 兜底
       └─ 文档不存在 → 读 .project-structure.json → 读 Controller 源码
```

## 判断规则

| 文件名 | 含义 | 行动 |
|--------|------|------|
| `可用` | API 已验证 | 输出接口详情 |
| `不可用` | API 有问题 | 联系 {分支名} 分支开发者 |
| 无标记 | 未验证 | 输出接口详情，标注"状态未验证" |

## 输出格式

找到时：
```
模块：{模块名} | 来源：{本地/IMA} | 状态：可用 ✓
Base URL: http://localhost:5320/api
GET  /xxx → 说明
POST /xxx → 说明
```

不可用时：
```
模块：{模块名} | 状态：不可用 ✗
建议：联系 {分支名} 分支开发者
```

## IMA 查找

从 `.doc-config.json` 读取 kbId，加载 `ima-skill` 搜索对应文档。
