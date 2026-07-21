# API Doc Workflow

Claude Code 接口文档管理技能集，用于多人协作开发时的 API 文档生成、查找和同步。

## 安装

将仓库中三个文件夹复制到 `~/.claude/skills/`：

```
~/.claude/skills/
├── api-doc-generator/
├── api-lookup/
└── ima-skill/
```

## Skills

### api-doc-generator — 生成接口文档

自动扫描 Spring Boot Controller 源码生成 Markdown 接口文档。支持本地存储和 IMA 云端同步。

**用法：** "生成接口文档"
- 首次询问存储位置和模式，后续读缓存跳过
- 支持全部/部分/按 Git 提交生成

### api-lookup — 查找接口文档

对接其他模块时快速查找接口文档，判断接口可用性。

**用法：** "查XX模块接口" 或 "XX接口怎么调"
- 读共享配置定位文档，从文件名判断状态
- 文档不存在时回退到源码查找

### ima-skill — IMA 知识库管理

腾讯 IMA 知识库操作，支持文件上传、笔记管理。

**前置条件：** https://ima.qq.com/agent-interface 获取凭证

## 工作流程

```
开发 → api-doc-generator 生成文档 → IMA/本地
                                      ↓
对接 ← api-lookup 查找文档 ← 判断可用性
```

## 命名规范

| 模式 | 文件名 |
|------|--------|
| 个人 | `{模块名}_可用.md` |
| 团队 | `{分支名}_{模块名}_{日期}_{可用}.md` |

## 配置文件

`docs/api/` 下自动生成：
- `.doc-config.json` — 存储偏好（skill 间共享）
- `.project-structure.json` — 项目模块缓存
