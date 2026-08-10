# 博客搭建完成

> 发布于 2026-08-10 · Docsify

这是博客的第一篇文章。

## 使用的免费服务

本站使用 [Docsify](https://docsify.js.org/) 把 Markdown 文件实时渲染为网页，再使用 [GitHub Pages](https://pages.github.com/) 免费托管。

这种方式不需要数据库和服务器，也没有复杂的编译过程。仓库中的三个基础文件分别负责：

- `index.html`：加载 Docsify 并配置网站。
- `README.md`：作为博客首页。
- `.nojekyll`：让 GitHub Pages 直接发布所有静态文件。

## 新增一篇文章

在 `posts` 目录新建一个 Markdown 文件，例如：

```text
posts/my-new-post.md
```

然后把文章加入 `_sidebar.md`：

```markdown
* [我的新文章](/posts/my-new-post.md)
```

提交并推送到 GitHub 后，Pages 会自动更新。

## 本地预览

在博客根目录运行：

```bash
npx --package docsify-cli@4 docsify serve ./
```

然后访问终端显示的本地地址即可。
