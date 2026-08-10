# Markdown 写作指南

> 发布于 2026-08-10 · 写作

文章使用 Markdown 编写，保存后即可在本地预览。

## 标题

```markdown
# 一级标题
## 二级标题
### 三级标题
```

每篇文章建议只使用一个一级标题。Docsify 会根据二级、三级标题生成页内目录。

## 链接与图片

```markdown
[链接文字](https://example.com)
![图片说明](/assets/example.png)
```

本地图片建议统一放在 `assets` 目录中。

## 代码块

在三个反引号后填写语言名称，可以启用语法高亮：

````markdown
```javascript
console.log('Hello, Docsify!');
```
````

## 引用与列表

```markdown
> 这是一段引用。

- 第一项
- 第二项
```

写完后，记得在 `_sidebar.md` 中添加文章入口。
