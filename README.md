# SLP3 中文翻译电子书

本仓库使用 Jupyter Book 2 和 MyST `book-theme` 渲染中文翻译。

在线阅读：<https://souyerliu.github.io/slp3_translation/>

## 安装

建议使用独立虚拟环境：

```powershell
python -m venv .venv-book
.\.venv-book\Scripts\python.exe -m pip install -r requirements-book.txt
```

## 本地预览

完成上述安装后，在 PowerShell 中启动本地预览：

```powershell
.\.venv-book\Scripts\jupyter.exe book start
```

随后访问 `http://localhost:3000/`。

## 脚注

正文中的脚注使用 MyST 原生语法。引用会显示为可点击的上标数字，注释集中显示在当前页面底部，并可跳回引用位置：

```markdown
这里是正文中的说明。[^1]

[^1]: 这里是页面底部的脚注内容。
```

同一页面内的脚注编号必须唯一。表示词义编号、数学上下标等语义的 `<sup>` 和 `<sub>` 标签不应改成脚注。

## 内容范围

当前目录收录第 1～26 章及附录的中文内容；其中第 12 章的英文原稿仍为占位页，译文已据实标注，第 26 章的英文原稿仅为草稿存根。新增完整章节时，需要同步更新 `toc.yml` 和 `book/progress.md`。
