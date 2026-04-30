# 分支说明

本文说明本仓库（vuepress-theme-reco monorepo）中 Git 分支的用途与常见操作。

## 默认分支

- **当前主线分支**：`master`
- 与远端 `origin/master` 保持一致时，表示已集成到主线的稳定开发基线。
- 新功能、修复与文档更新请在从 `master` 拉出的**独立功能分支**上完成，再通过合并请求（Pull Request）合入 `master`。

## 常用操作

### 基于最新主线创建分支

```bash
git fetch origin master
git checkout master
git pull origin master
git checkout -b your-feature-branch
```

### 推送并建立跟踪关系

```bash
git push -u origin your-feature-branch
```

### 与主线同步（在功能分支上）

```bash
git fetch origin master
git merge origin/master
# 或使用 rebase，按团队约定选择
```

## 分支命名建议

- 使用简短、可读的英文或拼音描述用途，例如：`fix/sidebar-scroll`、`feat/algolia-style`。
- 自动化协作场景下若需统一前缀，可采用：`cursor/<简短描述>-<后缀>` 等形式，便于识别来源与任务关联。

## 相关文档

- 项目介绍与快速开始：仓库根目录 [README.md](../README.md)
- 主题与站点文档：在线 [Docs](https://vuepress-theme-reco.recoluan.com/)
