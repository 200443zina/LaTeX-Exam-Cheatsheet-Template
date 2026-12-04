# LaTeX Exam Cheatsheet Template

[中文](#中文) | [English](#english)

> A compact, bilingual LaTeX template for making course-specific exam cheatsheets, plus a practical guide and a completed machine-learning example.

## 中文

### 简介

这是一个适合考试复习速查表（cheatsheet）的 LaTeX 模板项目。默认采用 A4 横版、6 栏的紧凑排版，提供模块标题、公式框、提醒框、表格和代码块。项目还附带中文使用说明，以及一份机器学习课程示例，便于直接查看效果和改写。

### 文件说明与下载

| 位置 | 内容 | 下载 |
| --- | --- | --- |
| [`template/Cheatsheet_Template.tex`](./template/Cheatsheet_Template.tex) | 可编辑的通用模板 | [下载 TEX](./template/Cheatsheet_Template.tex?raw=1) |
| [`guide/README_Guide.tex`](./guide/README_Guide.tex) | 使用说明的 LaTeX 源文件 | [下载 TEX](./guide/README_Guide.tex?raw=1) |
| [`guide/README_Template_Guide.pdf`](./guide/README_Template_Guide.pdf) | 使用说明（7 页）（优先看这个） | [下载 PDF](./guide/README_Template_Guide.pdf?raw=1) |
| [`example/Example.tex`](./example/Example.tex) | 机器学习复习速查表示例源文件 | [下载 TEX](./example/Example.tex?raw=1) |
| [`example/Example.pdf`](./example/Example.pdf) | 已编译的机器学习示例（2 页） | [下载 PDF](./example/Example.pdf?raw=1) |

上表的链接均为仓库内相对路径；将整个文件夹上传到 GitHub 后可直接使用，不需要替换用户名或仓库名。

### 快速开始

1. 下载或克隆本仓库，然后打开 `template/Cheatsheet_Template.tex`。
2. 使用 **XeLaTeX** 编译（不要使用 pdfLaTeX）。模板依赖 `fontspec` 和 `xeCJK`，以支持中英文排版。
3. 先调整文件中的 **03. USER SETTINGS**，例如栏数、字号、行距和页边距。
4. 在 **08. DOCUMENT BODY** 中替换课程内容；编译后检查页数、公式、表格、代码换行与实际打印边缘。
5. 可在 Overleaf 上传 `.tex` 文件，在 Menu / Settings / Compiler 中选择 XeLaTeX 后编译。

默认字体为 `Noto Sans`、`Noto Sans CJK SC` 和 `Noto Sans Mono CJK SC`。如果本地或 Overleaf 环境提示字体缺失，请替换为环境中可用的字体，并重新检查中英文及代码显示。

### 用 AI 边学边完善 cheatsheet

推荐把 cheatsheet 当作复习过程的成果，而不是考前一次性压缩的成品：

1. 汇总课程课件、课堂注释、Notebook、作业、样题和考试范围，先请 AI 梳理课程模块与明确的考试要求。
2. 让 AI 提出按优先级分配空间的初稿；把资料明确支持的内容和补充解释/推测分开。
3. 按模块学习：理解概念、做题或小测、核对错误，再将确认过的定义、公式、代码和易错点加入最新版 TEX。
4. 每次只更新一个模块并立即编译；空间不足时优先去重和压缩低优先级内容，而非一味缩小字体。
5. 最后核对考试范围和样题，检查公式、代码、页数与实际打印可读性。

AI 可以协助解释、整理和排查 LaTeX 错误；内容是否准确、是否符合授课教师要求，以及最终保留哪些内容，仍应由使用者确认。

### 重要说明

- 原始文件已按提供版本原样保留，未改写内容或重命名。
- `guide/README_Guide.tex` 引用了 `fig/1.png` 与 `fig/2.png`，但当前提供的文件夹中没有这两个图片文件。因此本仓库保留了已编译的指南 PDF；若要重新编译该指南源文件，请自行补充相应图片，或修改源文件中的图片引用。
- 模板边距较小。正式打印前请做一次打印测试，避免被打印机的不可打印区域裁切。

### 许可与贡献

当前项目以“保留所有权利”的占位许可发布，**不自动授权他人复制、修改、再发布或商用**。这符合作者尚未确认开放授权范围的状态。请在公开发布前阅读 [`LICENSE.md`](./LICENSE.md) 并确认最终选择：

- 想让他人可使用、修改和分享，同时必须署名：可改用 [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.zh-hans)。
- 想保留对复制、修改和商用的控制：保持当前“保留所有权利”说明即可。

欢迎通过 Issue 或 Pull Request 提交排版错误、兼容性建议和使用反馈。涉及内容改写、再发布或商用前，请先取得作者授权，直至作者明确改用开放许可证。

### 上传到 GitHub

1. 在 GitHub 创建一个新公开仓库，建议名称为 `LaTeX-Exam-Cheatsheet-Template`。
2. 将本文件夹内的所有内容上传到仓库根目录；不要只上传其中的 `.tex` 文件。
3. 确认 GitHub 首页能显示本 README，并分别打开模板、指南 PDF 和示例 PDF 的下载链接测试。
4. 发布前补充作者署名，并按上方说明确认最终许可证。

---

## English

### Overview

This repository contains a compact LaTeX template for course-specific exam cheatsheets. It uses an A4 landscape, six-column layout by default and includes section headers, formula boxes, warning boxes, tables, and code listings. A Chinese usage guide and a completed machine-learning example are included.

### Files and downloads

| Path | Description | Download |
| --- | --- | --- |
| [`template/Cheatsheet_Template.tex`](./template/Cheatsheet_Template.tex) | Editable general-purpose template | [Download TEX](./template/Cheatsheet_Template.tex?raw=1) |
| [`guide/README_Guide.tex`](./guide/README_Guide.tex) | LaTeX source for the usage guide | [Download TEX](./guide/README_Guide.tex?raw=1) |
| [`guide/README_Template_Guide.pdf`](./guide/README_Template_Guide.pdf) | Compiled usage guide (7 pages) | [Download PDF](./guide/README_Template_Guide.pdf?raw=1) |
| [`example/Example.tex`](./example/Example.tex) | Machine-learning cheatsheet source | [Download TEX](./example/Example.tex?raw=1) |
| [`example/Example.pdf`](./example/Example.pdf) | Compiled machine-learning example (2 pages) | [Download PDF](./example/Example.pdf?raw=1) |

These are repository-relative links, so they work after the complete folder is uploaded to GitHub without inserting an account or repository name.

### Getting started

1. Download or clone the repository and open `template/Cheatsheet_Template.tex`.
2. Compile with **XeLaTeX**, not pdfLaTeX. The template uses `fontspec` and `xeCJK` for bilingual typesetting.
3. Start with **03. USER SETTINGS** to change the number of columns, font size, line spacing, and margins.
4. Replace the sample material in **08. DOCUMENT BODY**, then compile and check page count, overflow, and print margins.
5. In Overleaf, upload the `.tex` file and select XeLaTeX in Menu / Settings / Compiler.

The default fonts are `Noto Sans`, `Noto Sans CJK SC`, and `Noto Sans Mono CJK SC`. If any are unavailable, replace them with installed fonts and check Chinese, English, and code rendering again.

### An AI-assisted study workflow

Use the cheatsheet as an outcome of learning rather than a last-minute compression task:

1. Gather slides, annotations, notebooks, homework, practice exams, and the stated exam scope. Ask AI to map the course before writing the sheet.
2. Build a prioritized draft, clearly separating source-backed exam information from supplementary explanation or inference.
3. Study one module at a time: learn the concepts, test yourself, correct gaps, then add verified definitions, formulas, code, and pitfalls to the latest TEX file.
4. Compile after each small update. When space is tight, remove duplication and low-priority content before shrinking text further.
5. Finish by checking the course scope, formulas, code, page count, and a physical print test.

AI can help explain material, organize notes, and troubleshoot LaTeX. The user remains responsible for factual accuracy, course alignment, and the final selection of content.

### Notes

- The supplied files are preserved unchanged and retain their original filenames.
- `guide/README_Guide.tex` references `fig/1.png` and `fig/2.png`, which were not included in the supplied folder. The compiled guide PDF is preserved; add those images or update the references before recompiling the guide source.
- The template uses very small margins. Test-print before relying on it for an exam.

### License and contributions

This project currently carries an all-rights-reserved placeholder and grants no automatic permission to copy, modify, redistribute, or use it commercially. Before publishing, review [`LICENSE.md`](./LICENSE.md) and choose either CC BY 4.0 for attribution-based reuse or the current reserved-rights approach. Contributions and feedback are welcome through Issues and Pull Requests; request permission for substantive reuse until the author selects an open license.

