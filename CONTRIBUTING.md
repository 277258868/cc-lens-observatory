# 贡献指南

感谢你对本项目的关注！在提交贡献前，请阅读以下说明。

## 提 Issue

- 提交前先搜索是否已有相同 issue
- Bug 报告请使用 Bug 模板，尽量提供复现步骤
- 功能请求请说明使用场景和动机

## 提交 Pull Request

1. Fork 本仓库并基于 `main` 创建分支
   - 分支命名建议：`feat/xxx`、`fix/xxx`、`docs/xxx`
2. 完成修改并自测
3. 保证提交信息符合 **Conventional Commits** 规范
4. 提交 PR 并填写 PR 模板，关联相关 Issue

## 提交信息规范（Conventional Commits）

格式：`<type>(<scope>): <description>`

常用 type：

| type | 说明 |
|------|------|
| feat | 新功能 |
| fix | Bug 修复 |
| docs | 文档变更 |
| style | 格式（不影响逻辑） |
| refactor | 重构 |
| perf | 性能优化 |
| test | 测试 |
| chore | 构建/工具/杂项 |

示例：

```
feat(auth): 增加 OAuth 登录支持
fix(api): 修复分页参数越界问题
```

## 代码风格

- 提交前请运行项目的格式化与 lint（如配置了 pre-commit 会自动执行）
- 保持改动聚焦，一个 PR 只做一件事

## 行为准则

参与本项目即表示你同意遵守 [行为准则](CODE_OF_CONDUCT.md)。
