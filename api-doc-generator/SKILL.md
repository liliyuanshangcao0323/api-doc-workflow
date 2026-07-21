---
name: api-doc-generator
description: Use when asked to generate or update API documentation, when new controllers/endpoints are added, when backend code changes affect the API surface, or when the user mentions "接口文档", "API doc", "OpenAPI", "Swagger", "生成文档", "更新文档"
---

# API Documentation Generator

Read Spring Boot controller source files, DTOs, and config. Generate accurate API docs per module. Never guess — trace every type to its source file.

## ⛔ Decision Flow

```
生成接口文档
  │
  ├─ 读 ./docs/api/.doc-config.json
  │   ├─ 有 → 直接用缓存的 storage + mode + kbId
  │   └─ 无 → 首次询问 → 写入缓存
  │
  ├─ 范围？
  │   ├─ 全部 → 生成所有模块
  │   └─ 部分 → 手动选 / git
  │
  └─ 生成 → 输出
```

### 配置缓存

`.doc-config.json` 由 api-doc-generator 和 api-lookup 共享：
```json
{"storage":"ima","mode":"team","kbId":"cbdOTL_UArKshDBoog6HD39RMp_FIjGOrBSwiu5Nxr8="}
```

后续调用读缓存跳过询问。"换地方存"或"改配置"时重新写入。

### 存储模式

**所有 IMA 模式必须先 `Skill("ima-skill")` 加载凭证。**

| storage | mode | 文件名 | 行为 |
|---------|------|--------|------|
| local | — | `{模块名}.md` | 存 `./docs/api/` |
| ima | solo | `{模块名}_可用.md` | 上传 IMA，不存本地 |
| ima | team | `{分支名}_{模块名}_{日期}_{可用}.md` | 上传 IMA，不存本地 |

IMA 模式：加载 ima-skill → curl 验证 API → 标记可用/不可用 → 上传。上传后检查 ima-skill 错误码（-100/-200）。

## 手动选模块

首次扫描 controller 目录 → 按 @RequestMapping 分组 → 列出模块 → 用户选 → 写入 `.project-structure.json`。

### 项目结构缓存格式

```json
{"scannedAt":"2026-07-21","modules":[{"name":"题库管理","path":"/contest/question-bank","controllers":["QuestionBankController","QuestionBankFileController","QuestionPermissionController"]}]}
```

有缓存直接读，不重新扫描。用户说"没这个模块"时重新扫描并覆盖缓存。

## Git 变更选择

```bash
git log --oneline -10 --name-only -- "*Controller.java"
```
取最近提交 → 确认 → 是则生成，否往前翻。

## Generate

并行读：`application.yml`、目标 Controller、DTO/VO、Auth interceptor、GlobalExceptionHandler。每模块独立 Markdown 文件。

## Related

使用 `api-lookup` 查找已生成的文档并检查接口可用性。
