# quanMonkey.github.io

基于 [Hexo](https://hexo.io) + [Fluid](https://github.com/fluid-dev/hexo-theme-fluid) 的个人博客，
由 GitHub Actions 自动构建并发布到 GitHub Pages：<https://quanMonkey.github.io/>

## 目录结构

```
.
├── _config.yml                   # Hexo 站点配置：标题、作者、URL、永久链接
├── _config.fluid.yml             # Fluid 主题配置：导航、首页、文章页、页脚等
├── scaffolds/                    # `hexo new` 使用的模板
├── source/
│   ├── _posts/                   # 文章（Markdown）
│   ├── about/index.md            # 关于页
│   └── 404.md                    # 404 页
├── .github/workflows/pages.yml   # 自动部署工作流
└── package.json
```

## 本地预览

需要 Node.js ≥ 20.19。

```bash
npm install
npm run server      # 打开 http://localhost:4000
```

## 写新文章

在 `source/_posts/` 下新建 `文件名.md`（文件名会成为 URL 的一部分，建议用英文）：

```markdown
---
title: 文章标题
date: 2026-12-13 10:00:00
tags: [标签1, 标签2]
categories: [分类]
---

正文
```

也可以用 `npx hexo new "文件名"` 生成带模板的新文件。

## 发布

提交并推送到 `main` 分支，GitHub Actions 会自动构建并发布：

```bash
git add .
git commit -m "发布：新增文章"
git push
```

进度可在仓库的 Actions 页面查看。

## 修改站点信息

- 站点标题、作者、简介、永久链接格式：`_config.yml`
- 主题外观与功能（导航菜单、首页标语、代码高亮、深色模式、评论系统等）：`_config.fluid.yml`，
  参考 [Fluid 配置指南](https://hexo.fluid-dev.com/docs/guide/)
