# 《走出戈壁》PDF / EPUB 与校订文字稿｜单伟建

本项目基于单伟建《走出戈壁》（Out of the Gobi）扫描本整理，提供简繁体校订文字稿、EPUB 与文字重排 PDF、原书图片和阅读器。PDF 可搜索和复制正文。

**本项目仅供学习与参考，所提供的整理版为非正式出版物。**

## 阅读与下载

### 项目网站与在线阅读

GitHub Pages 部署配置已提供，首次成功部署后可访问：[项目首页](https://always1010.github.io/Out_of_the_Gobi/) · [简体在线阅读器](https://always1010.github.io/Out_of_the_Gobi/read/)。首页提供简繁体 PDF / EPUB 下载和整理说明，在线阅读器支持目录、全文搜索、翻页、阅读进度及图片放大。

首次启用、自动更新与 Google Search Console 验证见 [网站部署说明](web/DEPLOYMENT.md)。

### 电子书

提供四种阅读文件：简体 EPUB、简体 PDF、繁体 EPUB、繁体 PDF。

四个下载链接随 GitHub 标记的最新 Release 更新。源码提交和附件校验值见 [最新 Release](https://github.com/Always1010/Out_of_the_Gobi/releases/latest)。

- 简体：[EPUB](https://github.com/Always1010/Out_of_the_Gobi/releases/latest/download/out-of-the-gobi-zh-Hans.epub) · [PDF](https://github.com/Always1010/Out_of_the_Gobi/releases/latest/download/out-of-the-gobi-zh-Hans.pdf)
- 繁体：[EPUB](https://github.com/Always1010/Out_of_the_Gobi/releases/latest/download/out-of-the-gobi-zh-Hant.epub) · [PDF](https://github.com/Always1010/Out_of_the_Gobi/releases/latest/download/out-of-the-gobi-zh-Hant.pdf)

后续版本使用新 `book-v*` 标签触发构建与发布。发布后保留四个附件的文件名，并在 GitHub 将该版本设为 Latest。手动补发已有标签时填写 `release_tag`。历史构建记录和发布步骤见[电子书构建与发布说明](book_reader/BUILD_EBOOKS.md)。

### 文字稿与离线阅读

- 直接阅读：[简体连续稿](book_reader/text/book-simplified-continuous.md) · [繁体连续稿](book_reader/text/book-traditional-continuous.md)。
- 回查原页：[简体分页稿](book_reader/text/book-simplified.md) · [繁体分页稿](book_reader/text/book-traditional.md)，保留原扫描 PDF 页码定位。
- 离线阅读器支持目录、全文搜索、字体与主题设置、阅读进度及图片放大。使用方式见[离线阅读器说明](book_reader/site/README.md)。

## 校对与修订说明

全书文字稿已完成校对与修订，已确认的转写、繁简转换、段落结构及图注问题已修正；原书自身仍存疑的内容予以保留并另作说明。

**整理版仍可能存在错字、漏字、标点、排版或图片标注偏差。**

如发现问题，请在 [Issues](https://github.com/Always1010/Out_of_the_Gobi/issues) 中注明文件名、章节、问题片段和建议更正；如方便，也请附原扫描页码。

- [本次修改说明](book_reader/qa/本次修改说明.md)：修改范围、卷首恢复、页码处理及成品交付状态。
- [原文疑点说明](book_reader/qa/原文疑点说明.md)：保留的原书疑点及处理依据。

## 项目目录与文档

| 路径 | 内容 |
| --- | --- |
| `book_reader/text/` | 简繁体分页稿、连续稿、全书汇编及卷首内容 |
| `book_reader/ocr/` | 420 个 PDF 物理页的原始 OCR JSON；纯文本/索引可按需再生 |
| `book_reader/images/` | 原书图片、卷首原图、图注与图片清单 |
| `book_reader/scripts/` | 文字稿整理、电子书及阅读器构建、校验脚本 |
| `book_reader/qa/` | 修改说明、疑点记录、校改清单与核验记录 |
| `book_reader/output/` | 本地生成的 EPUB/PDF，不纳入 Git |
| `web/` | GitHub Pages 介绍首页与部署说明 |

处理流程见 [book_reader/README.md](book_reader/README.md)，构建与发布见 [BUILD_EBOOKS.md](book_reader/BUILD_EBOOKS.md)，工具分类见 [脚本说明](book_reader/SCRIPTS.md)，历史采集与环境记录见 [归档说明](book_reader/archive/README.md)。
