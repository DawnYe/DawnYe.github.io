# DawnYe 的个人博客

基于 [DawnYe.github.io](https://dawnye.github.io) 仓库构建的个人博客，记录学习与技术：编程、数据分析、数学以及更多值得分享的内容。

## 技术栈

- [Astro](https://astro.build/) — 静态站点生成
- [Firefly](https://github.com/CuteLeaf/Firefly) 主题模板（基于 [Fuwari](https://github.com/saicaca/fuwari) 二次开发，MIT License）
- TailwindCSS 4 + Svelte
- KaTeX 数学公式 / Pagefind 全文搜索
- 部署于 GitHub Pages

## 本地开发

```bash
pnpm install    # 安装依赖（需 Node.js >= 22, pnpm）
pnpm dev        # 开发服务器 http://127.0.0.1:4321
pnpm build      # 生产构建
pnpm new-post 文章标题   # 新建文章模板
```

## 写文章

在 `src/content/posts/` 下新建 Markdown 文件：

```markdown
---
title: 文章标题
published: 2027-01-01
description: 摘要
tags: [标签1, 标签2]
---

正文（支持 KaTeX 公式：$E = mc^2$）
```

推送后 GitHub Actions 自动构建并部署到 https://dawnye.github.io, 约 1-2 分钟生效。

## 许可

- 网站代码：[MIT](./LICENSE)
- 文章内容：[CC BY-NC-SA 4.0](https://creativecommons.org/licenses/by-nc-sa/4.0/)
