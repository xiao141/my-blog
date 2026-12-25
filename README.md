# 小141 的技术笔记

一个纯静态的个人技术博客：手写 HTML + CSS，无构建步骤、无框架、无外部依赖，托管在 GitHub Pages。

## 目录结构

```
my-blog/
├── index.html                  # 首页：简介 + 文章列表 + 关于
├── style.css                   # 全站样式（含深色模式）
├── posts/
│   └── github-pages-blog.html  # 文章：用 GitHub Pages 搭静态博客
├── README.md
└── .nojekyll                   # 空文件，关闭 Jekyll 处理
```

## 发布新文章

1. 复制 `posts/github-pages-blog.html`，另存为 `posts/your-slug.html`（文件名用英文 + 连字符）。
2. 修改 `<title>`、`<h1>`、日期和正文；页面的 `<link>`、导航链接保持 `../style.css`、`../index.html` 不动。
3. 在 `index.html` 的 `<ul class="post-list">` 里复制一份 `<li class="post-item">`，改标题、日期、标签、摘要和链接。
4. 提交并推送：

```bash
git add .
git commit -m "post: 文章标题"
git push
```

## 本地预览

直接双击 `index.html` 用浏览器打开即可；或者起一个静态服务：

```bash
python -m http.server 8000
# 浏览器访问 http://localhost:8000
```

## 部署

仓库 **Settings → Pages**：Source 选 `Deploy from a branch`，Branch 选 `main`，目录选 `/ (root)`，保存后等待一两分钟。

注意：页面内所有链接都使用相对路径，因此仓库名为 `用户名.github.io`（站点在域名根路径）或任意名称（站点在子路径）都能正常工作。

## 写作约定

- 文章文件名：英文小写 + 连字符，例如 `git-branch-basics.html`
- 标签：两到三个，用 `<span class="tag">` 包住
- 代码块：`<pre><code>`，HTML 特殊字符记得转义（`&amp;`、`&lt;`、`&gt;`）

## License

文章内容版权归作者所有；样式与模板可随意取用。
