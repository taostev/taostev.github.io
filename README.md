# tosjob 的博客

基于 [Hexo](https://hexo.io/) + [Fluid](https://hexo.fluid-dev.com/) 的个人博客。

- 线上地址：https://taostev.github.io
- 作者：tosjob
- 源码：本仓库与 [`taostev.github.io`](https://github.com/taostev/taostev.github.io) 保持同步；**站点由 `taostev.github.io` 的 GitHub Actions 自动构建发布**

## 本地开发

```bash
npm install
npm run server   # http://localhost:4000
```

## 常用命令

| 命令 | 说明 |
|------|------|
| `npm run server` | 本地预览 |
| `npm run build` | 生成静态站点到 `public/` |
| `npm run clean` | 清理缓存与 `public/` |
| `npm run deploy` | 本地手动用 git 发布（需 SSH 权限） |

## 写文章并发布

```bash
npx hexo new "文章标题"
# 编辑 source/_posts/文章标题.md
git add -A && git commit -m "post: 文章标题"
git push origin main
git push pages main   # 推到 taostev.github.io，触发自动部署
```

首次克隆后可添加发布远程：

```bash
git remote add pages git@github.com:taostev/taostev.github.io.git
```

## 目录说明

```
source/_posts/    # 文章
source/about/     # 关于页
_config.yml       # Hexo 主配置
_config.fluid.yml # Fluid 主题配置
.github/workflows # 自动构建与 GitHub Pages 部署
```
