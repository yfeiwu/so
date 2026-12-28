<div align="center">

<img src="og-image.jpg" alt="間 · 搜索 — 极简侘寂风搜索主页" width="640">

# 間 · 搜索

**极简侘寂风搜索主页 · A quiet place to search and ask.**

[在线体验](https://ywu.pages.dev/) · [GitHub Pages 镜像](https://yfeiwu.github.io/so/)

</div>

---

## 简介

一个只保留搜索框的极简主页。以禅意庭院为背景，搭配纸色、墨色与轻微纸纹，在安静留白中快速抵达搜索引擎或 AI 大模型。

## 功能

- **一个输入框，多种入口**
  - 搜索引擎：百度、Bing、Google
  - AI 大模型：ChatGPT、Claude、DeepSeek、Perplexity
- **网址直达**：输入域名即可访问，无需经过搜索引擎。
- **自动记忆**：记住上次选择的目标平台。
- **问题跳转**：携带问题前往对应 AI 页面，并自动复制问题以便粘贴。
- **聚焦展开**：点击搜索框时轻微变长，失焦后平滑收回。
- **快捷操作**：`Ctrl / ⌘ + K` 聚焦并全选输入内容。
- **移动端适配**：窄屏下自动调整布局，保持居中与可读性。
- **社交预览**：内置 favicon、iOS 图标与 Open Graph 缩略图，支持 iMessage 等平台的链接卡片。

## 技术

- 单文件 HTML + CSS + 原生 JavaScript
- 无框架、无构建步骤、无第三方运行依赖
- GitHub Pages / Cloudflare Pages 静态托管
- 推送 `main` 分支后自动部署

## 本地运行

直接用浏览器打开 `index.html`，或使用任意静态服务器：

```bash
npx serve .
```

## 文件结构

```text
.
├── index.html            # 页面、样式与交互逻辑
├── zen-garden.png        # 禅意庭院背景
├── og-image.jpg          # 1200×630 社交预览图
├── apple-touch-icon.png  # 180×180 iOS 主屏图标
├── .nojekyll
└── .github/
    └── workflows/
        └── deploy-pages.yml
```

## 部署

- **Cloudflare Pages**：https://ywu.pages.dev/
- **GitHub Pages**：https://yfeiwu.github.io/so/

修改 `index.html` 或资源文件后，提交并推送至 `main`，两个站点会自动更新。
