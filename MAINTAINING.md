# Editing and publishing the Zoo · 编辑与发布

[English README](README.md) · [中文说明](README.zh-CN.md) · [Suggest a change · 提出修改](CONTRIBUTING.md)

## Which file do I open?

**To change an article, open the latest editable copy on your computer.** The editor and the reader both use the `.html` extension. Each opens in a browser, and each contains a copy of the bilingual content.

| File | What it contains | Where it belongs |
| --- | --- | --- |
| `Noncontextuality-Zoo-Editor.html` or a dated `Zoo-Editor-…html` | Content, editing forms, previews and export controls | Keep privately, with a backup |
| `index.html` | The exported reader, including both languages, equations, figures and interactive examples | The root of `main` in this repository |
| `README.md`, `README.zh-CN.md` and the two guides | The documentation you are reading | Edit directly on GitHub |

**Save editable copy** downloads a new editor with your changes. **Export website** downloads the reader. Both actions leave the live website unchanged. GitHub Pages updates the site once you commit the exported reader to `main` and deployment succeeds.

Changes made directly to `index.html` on GitHub do not flow back into the editor. They can disappear on the next export. For a correction to the website, make the change in the editable copy first.

## Example — add a paper

1. Open the latest editor. Under **Literature**, search for the title, DOI or arXiv ID. Update the existing record if the paper now has a journal version.
2. For a new record, choose **New**. Enter the original and Chinese titles, authors in order separated by commas, first posting or publication year, scope and an arXiv abstract or DOI link. Add journal details under **Publication details** when available.
3. Switch between **EN** and **中文** to write the two notes. Select at least one subject. Under **Linked articles**, click **Choose**, select the relevant entries and click **Apply**. **Selected on homepage** is optional.
4. Click **Preview site**. Resolve any validation errors. Look up the paper in both languages, check the links from the corresponding articles and inspect the BibTeX record.

For an article, click a sentence in the editor preview to find its field. Write inline math as `$\rho=I/d$`. The shared display field takes plain LaTeX such as `\sum_k p(k\mid M,P)=1` without dollar signs. Use `\allowbreak` for optional breaks in long expressions. Check the result on a narrow screen.

## Save, publish and verify

1. Choose **Save editable copy**. Keep the dated `Zoo-Editor-YYYY-MM-DD-HHMMSS.html` and reopen it to verify your changes. Use that copy next time. A browser draft can be lost when browser data is cleared.
2. Choose **Export website**. Open the download locally and check both languages. If your browser renamed it `index (1).html`, move the new file to a separate folder and rename it `index.html`.
3. Open [Upload files on GitHub](https://github.com/yujie4phy/noncontextuality-zoo/upload/main). Check that the only website file being replaced is `index.html` at the repository root. Keep the editor private. Describe the change and commit to `main`.
4. Check the [Pages deployment](https://github.com/yujie4phy/noncontextuality-zoo/actions/workflows/pages/pages-build-deployment). Open the changed page on the [English site](https://yujie4phy.github.io/noncontextuality-zoo/#en/) and the [Chinese site](https://yujie4phy.github.io/noncontextuality-zoo/#zh/). If totals have changed, update both READMEs.
5. To undo a release, use the [history of index.html](https://github.com/yujie4phy/noncontextuality-zoo/commits/main/index.html) to download the last correct version. Upload it as `index.html` in a new commit and resume editing from the matching private backup.

## 中文维护说明

**修改网站内容时，请打开电脑上最新的可编辑副本。** 编辑器与阅读版都是能用浏览器打开的 HTML 文件，各自包含一份完整的双语内容。

| 文件 | 用途 | 保存位置 |
| --- | --- | --- |
| `Noncontextuality-Zoo-Editor.html` 或带日期的 `Zoo-Editor-…html` | 编辑、预览、保存与导出 | 私下保存并备份 |
| `index.html` | 读者访问的双语网站，含公式、插图与交互示例 | GitHub 仓库 `main` 分支的根目录 |
| 两份 README 及参与和维护指南 | GitHub 项目说明 | 可直接在 GitHub 修改 |

「保存可编辑副本」会下载含最新修改的编辑器。「导出网站」会下载阅读版。两者都不会自动更新线上网站。将阅读版提交到 `main` 分支，待 GitHub Pages 部署成功后，读者才能看到新内容。直接在 GitHub 修改 `index.html` 不会同步回编辑器，下次导出时可能丢失这些修改。

### 以添加一篇论文为例

1. 打开最新的编辑器，在「文献库」中按题名、DOI 或 arXiv 编号检索。若预印本已有对应记录，请直接补充发表信息。
2. 点击「新增」，填写原文题名、中文题名、按原文顺序排列的作者（用英文逗号分隔）、首发年份、范围及 arXiv 摘要页或 DOI 链接。期刊信息填在「发表信息」中。
3. 切换 **EN** 和 **中文**，分别填写导读。至少选一个研究主题。在「关联词条」中点击「选择」，勾选相关词条并点击「确认」。可按需勾选「在首页精选中展示」。
4. 点击「网站预览」，解决校验提示的问题。在两种语言下分别检索新论文，检查相关词条中的引用链接及 BibTeX 信息。

修改词条时，点击编辑器预览中的句子即可定位到对应文本框。行内公式写成 `$\rho=I/d$`。中英文共用的独立公式框只填 LaTeX，例如 `\sum_k p(k\mid M,P)=1`，无需加美元符号。长公式中可用 `\allowbreak` 指定允许换行的位置，再检查窄屏显示效果。

### 保存、发布与恢复

1. 点击「保存可编辑副本」，备份下载的 `Zoo-Editor-YYYY-MM-DD-HHMMSS.html`，重新打开并确认修改已保存。下次从这份副本继续编辑。清理浏览器数据可能导致临时草稿丢失。
2. 点击「导出网站」，在本地打开阅读版，核对中英文内容。如果浏览器将文件命名为 `index (1).html`，请移到单独的文件夹并改名为 `index.html`。
3. 打开 [GitHub 上传页面](https://github.com/yujie4phy/noncontextuality-zoo/upload/main)，确认本次发布只替换仓库根目录下的 `index.html`，编辑器留在本地。填写本次修改的简要说明并提交到 `main`。
4. 查看 [Pages 部署状态](https://github.com/yujie4phy/noncontextuality-zoo/actions/workflows/pages/pages-build-deployment)。部署完成后，分别打开[英文网站](https://yujie4phy.github.io/noncontextuality-zoo/#en/)和[中文网站](https://yujie4phy.github.io/noncontextuality-zoo/#zh/)，核对修改过的页面。若条目数量有变化，请同步更新两份 README。
5. 如需恢复旧版，可从 [index.html 的历史记录](https://github.com/yujie4phy/noncontextuality-zoo/commits/main/index.html)下载上次正确的版本，以 `index.html` 为文件名重新提交。后续编辑请从对应的可编辑副本继续。
