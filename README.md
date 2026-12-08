# 信号与系统习题解答合集

基于 ElegantBook v4.7，合并第二章至第七章，共 114 道习题。PDF 共 89 页（含封面、编者说明与目录）。
保留原教材章号、题号，以及各章现有推导、解答、图示和符号约定。此次汇编统一了版式，没有改写习题解答正文。

## 阅读与修改

- [信号与系统习题解答合集.pdf](信号与系统习题解答合集.pdf)：完整合订本，包含可点击目录与 PDF 书签。
- `main.tex`：主文档、封面信息、统一样式和章节引用。
- `chapters/chapter-2.tex` 至 `chapter-7.tex`：各章解答。
- `images/`：封面及第四章原有图像；其他图示直接由 TikZ/PGFPlots 绘制。
- `source-manifest.json`：原始章节文件的哈希值与题数记录。
- `elegantbook.cls`、`licenses/ElegantBook-LPPL.txt`：上游模板与许可证。
- `TEMPLATE.md`：模板来源及版本说明。

可以用 Codex 的 LaTeX 编辑器打开本目录。也可将整个项目上传到 Overleaf，主文件选择 `main.tex`，编译器选择 **XeLaTeX**。

## 本地编译

需要 TeX Live / MacTeX（含 ctex、Fandol、TikZ/PGFPlots、tcolorbox、biblatex 等模板依赖），使用 XeLaTeX。

推荐：

```sh
latexmk -xelatex -interaction=nonstopmode -halt-on-error main.tex
```

或运行随附的 `build.sh`，等价于：

```sh
xelatex -interaction=nonstopmode -halt-on-error main.tex
bibtex main
xelatex -interaction=nonstopmode -halt-on-error main.tex
xelatex -interaction=nonstopmode -halt-on-error main.tex
```

输出文件为 `main.pdf`。模板默认加载文献模块，本项目选择 BibTeX 后端，以兼容编辑器；虽然本书没有文献引用，首次编译仍运行一次 BibTeX 初始化辅助文件。
主文件为未启用 PDF tagging 的旧版 LaTeX 内核保留了兼容定义；这些定义不会覆盖新内核已存在的命令。模板类文件本身未作修改。

## 内容范围

| 章节 | 题号 | 题数 |
|---|---|---:|
| 第二章：信号 | 2-1—2-11 | 11 |
| 第三章：系统 | 3-1—3-15 | 15 |
| 第四章：线性时不变系统的时域分析 | 4-1—4-31 | 31 |
| 第五章：连续时间系统的傅里叶分析 | 5-1—5-23 | 23 |
| 第六章：连续时间系统的 s 域分析 | 6-1—6-18 | 18 |
| 第七章：离散时间系统的 z 域分析 | 7-1—7-16 | 16 |

第一章不在本次已有解答范围内，故章节从第二章开始。
