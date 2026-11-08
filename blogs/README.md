# 博客写作规范

放在 `blogs/` 下、符合下面规范的 Markdown 会自动出现在 `blogs.html` 列表里，并渲染成文章页。不需要改任何 HTML。

## 1. 两种形式，任选其一

| 形式 | 路径 | 线上地址 | 适用场景 |
| --- | --- | --- | --- |
| 单文件 | `blogs/<slug>.md` | `/blogs/<slug>.html` | 纯文字 |
| 文件夹 | `blogs/<slug>/index.md` | `/blogs/<slug>/` | 带图片、附件等资源 |

文件夹里的资源与 `index.md` 放在一起，用相对路径引用：

```
blogs/
├── hello-world.md
└── my-trip/
    ├── index.md        ← 正文，只认这个文件名
    ├── cover.jpg       ← ![封面](cover.jpg)
    └── data.pdf        ← [下载](data.pdf)
```

## 2. 命名规则

- `<slug>` 就是网址的一部分，**只用小写英文字母、数字和连字符 `-`**，例如 `llm-agent-notes`。不要用中文、空格或大写。
- 中文标题写在 front matter 的 `title` 里，和文件名无关。
- 发布后不要再改 slug，否则旧链接会失效。

## 3. 文件开头必须有 front matter

```markdown
---
title: 文章标题
date: 2026-11-09
tags: [随笔, LLM]
summary: 一句话简介，显示在列表页。
---

正文从这里开始，用 `##` 作为一级小节。
```

| 字段 | 必填 | 说明 |
| --- | --- | --- |
| `title` | 是 | 文章标题，正文里**不要**再写 `# 标题` |
| `date` | 是 | `YYYY-MM-DD`，列表按它倒序排列 |
| `tags` | 否 | 标签数组 |
| `summary` | 否 | 列表页的简介，也用作页面 description |
| `published` | 否 | 写 `false` 就是草稿：线上不发布，本地预览可见 |

缺少开头的 `---` front matter 的文件不会被渲染。

## 4. 正文支持

GitHub 风格 Markdown：表格、代码块（` ```python ` 带语法高亮）、引用、任务列表、图片等。

## 5. 本地预览

第一次需要安装依赖（使用 Homebrew 的 Ruby 3.3，GitHub Pages 的依赖不支持 Ruby 4）：

```bash
brew install ruby@3.3
export PATH=/opt/homebrew/opt/ruby@3.3/bin:$PATH
bundle config set --local path vendor/bundle
bundle install
```

之后每次预览：

```bash
export PATH=/opt/homebrew/opt/ruby@3.3/bin:$PATH
bundle exec jekyll serve --unpublished --livereload
```

打开 <http://127.0.0.1:4000/blogs.html>。`--unpublished` 会把草稿也显示出来，去掉它就和线上效果一致。

## 6. 发布

`git push` 到 `main` 即可，GitHub Pages 会自动构建，通常一两分钟后生效。
