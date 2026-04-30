# master 分支说明

本文档说明当前仓库中 **`master`** 默认主线分支的用途、内容与常用操作。

## 分支定位

`master` 是仓库的默认分支，用于承载以下内容：

- **主题与插件源码**：`packages/vuepress-theme-reco`、`packages/@vuepress-reco/*` 等 monorepo 包（基于 [vuepress-theme-reco](https://github.com/vuepress-reco/vuepress-theme-reco) 体系）。
- **文档站点源码**：根目录下的 `docs/` 为 VuePress 站点（reco 主题），站点标题与 SEO 等配置见 `docs/.vuepress/config.ts`。
- **构建与发布脚本**：如 `scripts/` 下的部署与发布脚本。

远端还可能存在其他功能分支（例如历史 PR 分支）；日常开发与合并仍以 **`master`** 为主线。

## 目录速览

| 路径 | 说明 |
|------|------|
| `docs/` | VuePress 文档与博客 Markdown、`docs/.vuepress` 主题与构建配置 |
| `packages/` | 主题与各 `@vuepress-reco` 插件包 |
| `scripts/` | 文档部署、发布等辅助脚本 |
| `pnpm-workspace.yaml` | pnpm workspace 包声明 |

## 本地开发

1. 安装依赖（需 [pnpm](https://pnpm.io/)）：

   ```bash
   pnpm install
   ```

2. 启动文档站点开发服务器（默认端口见 `package.json` 中 `dev` 脚本，当前为 `8087`）：

   ```bash
   pnpm dev
   ```

3. 构建静态站点：

   ```bash
   pnpm build
   ```

其他脚本（如 `lint`、`docs:deploy`、`release`）见根目录 `package.json` 的 `scripts` 字段。

## 相关文档

- 项目入口说明与上游主题介绍：仓库根目录 [README.md](./README.md)。
