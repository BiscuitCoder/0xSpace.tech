<p align="center">
  <a href="https://vuepress-theme-reco.recoluan.com/en/" target="_blank" rel="noopener noreferrer">
    <img width="200" src="https://user-images.githubusercontent.com/18067907/211360896-daee923a-8b60-4025-9858-172c186d2549.png" alt="logo" />
  </a>
</p>

<p align="center">
  <img alt="GitHub license" src="https://img.shields.io/github/license/vuepress-reco/vuepress-theme-reco?style=flat-square&logo=github&color=616ae5">
  <img alt="GitHub stars" src="https://img.shields.io/github/stars/vuepress-reco/vuepress-theme-reco?style=flat-square&logo=github&color=616ae5">
  <img alt="GitHub forks" src="https://img.shields.io/github/forks/vuepress-reco/vuepress-theme-reco?style=flat-square&logo=github&color=616ae5">
  <img alt="Npm downloads" src="https://img.shields.io/npm/dt/vuepress-theme-reco?style=flat-square&logo=npm&color=616ae5">
  <img alt="GitHub package.json version (subfolder of monorepo)" src="https://img.shields.io/github/package-json/v/vuepress-reco/vuepress-theme-reco?filename=packages%2Fvuepress-theme-reco%2Fpackage.json&style=flat-square&color=616ae5&logo=npm">
  <img alt="Tailwind CSS" src="https://img.shields.io/badge/tailwindcss-3.1.6-616ae5?style=flat-square&logo=tailwindcss">
</p>

## vuepress-theme-reco

[VuePress 2](https://v2.vuepress.vuejs.org/) 博客与文档主题。reco **2.x** 是一套独立实现（不再像 0.x / 1.x 那样在默认主题上做魔改）；样式基于 **Tailwind CSS**，页面扩展主要通过 [`@vuepress-reco/vuepress-plugin-page`](https://github.com/vuepress-reco/vuepress-theme-reco/tree/master/packages/@vuepress-reco/plugin-page) 等插件完成。

> **1.x 用户：** 旧版仓库已迁至 [vuepress-theme-reco-1.x](https://github.com/vuepress-reco/vuepress-theme-reco-1.x)。

配置请以 **[官方文档](https://vuepress-theme-reco.recoluan.com/)** 为准，勿与 VuePress 默认主题文档逐项对照——二者只有少量配置重合。

---

### 演示与文档

| 链接 | 说明 |
| ------ | ------ |
| [Demo](https://www.recoluan.com/) | 线上示例站点 |
| [Docs（中文）](https://vuepress-theme-reco.recoluan.com/) · [English](https://vuepress-theme-reco.recoluan.com/en/) | 使用与配置说明 |

---

### 快速开始

推荐使用 **pnpm**（亦支持 npm / yarn）。Node 建议 **≥ 18.19**（参见主题包的 `engines` 字段）。

**npx（推荐）**

```bash
npx @vuepress-reco/theme-cli init
```

初始化时选择 **2.x**。

**npm**

```bash
npm install @vuepress-reco/theme-cli@1.0.7 -g
theme-cli init
```

**yarn**

```bash
yarn global add @vuepress-reco/theme-cli@1.0.7
theme-cli init
```

---

### 本地开发（本仓库）

本仓库为 **pnpm workspace** 单体仓库，核心包在 `packages/` 下（主题 `vuepress-theme-reco`、`@vuepress-reco/*` 插件等）。

```bash
pnpm install
pnpm dev      # 文档站开发，默认端口 8087
pnpm build    # 构建文档站
pnpm lint     # ESLint
```

---

### 预览

<p>
  <img width="800" alt="home_dark" src="https://github.com/vuepress-reco/vuepress-theme-reco/assets/18067907/5a20e487-e7ff-4820-b9b1-65068da8d8fc">
</p>

<p>
  <img width="800" alt="doc_dark" src="https://github.com/vuepress-reco/vuepress-theme-reco/assets/18067907/909ba49d-72b1-4f90-8950-dadec99741a1">
</p>

<p>
  <img width="800" alt="blog_dark" src="https://github.com/vuepress-reco/vuepress-theme-reco/assets/18067907/f68466fe-ba76-4792-a1cf-9adc5dcbf420">
</p>

<p>
  <img width="800" alt="home_light" src="https://github.com/vuepress-reco/vuepress-theme-reco/assets/18067907/90c09696-f196-481b-b058-1332ce432136">
</p>

<p>
  <img width="800" alt="doc_light" src="https://github.com/vuepress-reco/vuepress-theme-reco/assets/18067907/6c942c42-a2d7-4945-ae07-eb4fdcaedff2">
</p>

<p>
  <img width="800" alt="blog_light" src="https://github.com/vuepress-reco/vuepress-theme-reco/assets/18067907/d3b7c656-b942-4d7e-a2f9-6089de325429">
</p>

---

### 路线图备忘（Alpha）

**功能**

- [x] 自定义首页功能
- [x] nprogress 插件
- [x] back-to-top 插件
- [x] comment 插件（目前仅支持 valine，vssue 还没有支持 Vue3）
- [x] container 插件
- [x] 公告 插件
- [x] 代码预览 插件
- [x] 按照文件夹自动进设置 categories
- [ ] ~~提供 tailwind 自定义 config 入口（后续官方所有风格和插件均采用 css + taiwindcss 方案）~~
- [ ] ~~根据 tag 生成神经网络图（参考 obsidian）~~
- [ ] ~~加密功能~~
- [ ] ~~loading 功能~~
- [ ] ~~增加 icon 功能~~
- [ ] ~~提供自定义任意页面的 API~~

**优化**

- [x] 完善文档
- [x] 侧边栏样式优化
- [x] 去除 scss，采用 css + postcss 方案
- [ ] ~~PWA 样式优化~~

---

### 路线图备忘（Beta）

- [x] 增加 icon 功能
- [x] 整站加密
- [ ] 提供 tailwind 自定义 config 入口（后续官方所有风格和插件均采用 css + taiwindcss 方案）
- [ ] PWA 样式优化
- [x] algolia 搜索样式优化
- [x] comment 插件增强
- [ ] 增加图片适配暗色模式的配置
- [x] 对指定文件夹进行功能支持，比如 series、docs、blogs

---

### 贡献者

<a href="https://github.com/vuepress-reco/vuepress-theme-reco/graphs/contributors" target="_blank" rel="noopener noreferrer">
  <img
    alt="vuepress-theme-reco contributors"
    src="https://img.shields.io/github/contributors/vuepress-reco/vuepress-theme-reco?style=for-the-badge&logo=github&label=vuepress-theme-reco&color=616ae5" />
</a>

感谢 **Zoey** 与 **冰冰** 为主题 Logo 提供的帮助。
