---
title: 博客搭建手记
date: 2026-07-19 18:00:00
categories:
  - 博客
tags:
  - Hexo
  - GitHub Pages
  - Fluid
---

这次把博客从默认脚手架整理成可发布状态，主要做了这些事：

1. **站点信息**：作者改为 tosjob，语言中文，时区 `Asia/Shanghai`
2. **访问地址**：指向用户主页 `https://taostev.github.io`
3. **主题**：换成 Fluid，打开暗色模式、站内搜索与打字机副标题
4. **部署**：通过 GitHub Actions 自动构建并发布到 `taostev.github.io`

## 写新文章

```bash
npx hexo new "文章标题"
# 编辑 source/_posts/文章标题.md
npm run build
```

推送到 `main` 后，Actions 会自动更新线上站点。
