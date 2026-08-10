# GitHub Pages 发布步骤

本地博客已经准备好。按照参考教程，在 GitHub 上完成以下操作即可免费发布。

## 1. 创建远程仓库

在 GitHub 新建一个公开仓库，建议命名为 `blog`，不要勾选自动创建 README。

然后在本目录执行：

```bash
git add .
git commit -m "Initialize Docsify blog"
git remote add origin https://github.com/<你的用户名>/blog.git
git push -u origin main
```

## 2. 开启 GitHub Pages

1. 打开仓库的 `Settings`。
2. 进入左侧 `Pages`。
3. 在 `Build and deployment` 的 `Source` 中选择 `Deploy from a branch`。
4. Branch 选择 `main`，目录选择 `/ (root)`，点击 `Save`。

等待 GitHub 完成部署后，访问：

```text
https://<你的用户名>.github.io/blog/
```

## 3. 更新文章

修改或新增 Markdown 文件后执行：

```bash
git add .
git commit -m "Publish new post"
git push
```

GitHub Pages 会使用最新提交自动更新博客。
