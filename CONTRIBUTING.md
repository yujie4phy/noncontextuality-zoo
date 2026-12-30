# Contributing to the Noncontextuality Zoo · 参与指南

[English guide](README.md) · [中文说明](README.zh-CN.md) · [Browse existing issues](https://github.com/yujie4phy/noncontextuality-zoo/issues)

Contributions are welcome in **English or Chinese**. A precise reference or a correction to a single sentence is useful. You can contribute without editing code or preparing a translation.

| What would you like to contribute? | Open a draft issue |
| --- | --- |
| A missing paper, thesis or historical source | [Suggest a reference][paper] · [推荐文献][zh-paper] |
| A scientific correction, attribution, translation or citation fix | [Suggest a correction][correction] · [提出勘误][zh-correction] |
| A broken link, equation display problem or unexpected behavior | [Report a website issue][site] · [反馈网站问题][zh-site] |

The links open a form on GitHub. Review your text before submitting. Issues are public. For a new topic or reading path, [open a general issue](https://github.com/yujie4phy/noncontextuality-zoo/issues/new) and describe the question it should answer.

## Suggesting a reference

1. Search the [full bibliography](https://yujie4phy.github.io/noncontextuality-zoo/#en/library) by DOI, arXiv identifier and title. A published paper may have a different title from its preprint. If you find the work, link the existing record and suggest an update there.
2. Give the original title, the complete author list in publication order and a stable link. A DOI and an arXiv link are both helpful when available.
3. Identify the entry the paper belongs with. Explain the main result in one or two sentences, including the experimental scenario or assumptions essential to the claim.

For example, a useful suggestion for the [inequalities entry](https://yujie4phy.github.io/noncontextuality-zoo/#en/entry/inequalities) might explain that [Schmid, Spekkens and Wolfe](https://arxiv.org/abs/1710.08434) derive a complete set of inequalities for **finite prepare-and-measure experiments with specified operational equivalences**. Those qualifications tell a reader when they can use the result.

Work on related frameworks is welcome when the connection is clear. The homepage is a short reading list. A paper can have a full record and appear in several entries without being featured there.

## Reporting a correction

Copy the page’s complete URL, including the `#en/` or `#zh/` portion. Identify the paragraph, formula or bibliographic field, and give the proposed replacement. For a mathematical correction, include the assumptions and point to a theorem, equation or page in the original source. For a translation, give the term in both languages if possible.

If a formula is difficult to read on a phone, include its LaTeX source and the approximate screen width. A cropped screenshot is welcome. Remove private information before posting.

## 推荐文献与勘误

可以直接用中文或英文提交，无需同时准备两个版本，也无需修改代码。上表中的链接会打开预填的 GitHub 表单，确认内容后再提交。议题公开可见。若想新增主题或阅读路线，请[提交新议题](https://github.com/yujie4phy/noncontextuality-zoo/issues/new)，说明希望解答的问题。

1. 先在[完整文献库](https://yujie4phy.github.io/noncontextuality-zoo/#zh/library)中按 DOI、arXiv 编号或题名检索。预印本与发表版本可能使用不同的题名。如已有记录，请附上该记录的链接，并说明需要补充的信息。
2. 推荐新文献时，请给出原文题名、按原文顺序排列的全部作者、稳定链接及相关词条。用一两句话说明主要结果以及结论成立所需的假设。
3. 例如，向[非上下文性不等式词条](https://yujie4phy.github.io/noncontextuality-zoo/#zh/entry/inequalities)推荐 [Schmid、Spekkens 和 Wolfe 的工作](https://arxiv.org/abs/1710.08434)时，指出它针对**给定操作等价关系的有限制备与测量实验**，有助于读者判断完备性结论的适用范围。

只要说明与图鉴主题的联系，也欢迎推荐相关理论和历史文献。首页精选仅供入门。未在首页列出的文献同样可以有独立的详情页，并由多个词条引用。

勘误时请保留网址中 `#en/` 或 `#zh/` 之后的完整路径，指出具体段落、公式或书目信息，并附上建议修改的文字。涉及数学结论时，请注明假设，并给出原论文中的定理编号、公式编号或页码。翻译问题可附中英文术语。若手机上的公式显示异常，请尽量附上 LaTeX 源码和屏幕宽度。截图中请隐去私人信息。

## How changes reach the site · 修改如何发布

A maintainer incorporates accepted changes into the bilingual working copy, checks both languages and exports a new `index.html`. Direct edits to the generated HTML can disappear on the next export. Documentation changes can be proposed directly in Markdown.

维护者会把采纳的修改写入双语可编辑副本，核对两种语言，再导出新的 `index.html`。若仅修改导出的 HTML，下次导出时可能覆盖这些修改。仓库说明文档可以直接通过 Markdown 提交修改。

[Editing and publishing guide · 编辑与发布说明](MAINTAINING.md)

[paper]: https://github.com/yujie4phy/noncontextuality-zoo/issues/new?title=%5BPaper%5D%20&body=Title%20and%20authors%0A%0ADOI%20or%20arXiv%20link%0A%0ARelated%20Zoo%20entry%0A%0AWhat%20does%20the%20paper%20establish%2C%20and%20under%20which%20assumptions%3F%0A%0AIs%20there%20an%20earlier%20version%20or%20related%20entry%20already%20in%20the%20Zoo%3F%0A
[correction]: https://github.com/yujie4phy/noncontextuality-zoo/issues/new?title=%5BCorrection%5D%20&body=Page%20URL%20and%20language%0A%0ASection%2C%20equation%2C%20or%20citation%0A%0AWhat%20needs%20to%20change%3F%0A%0ASuggested%20replacement%0A%0ASource%20and%20precise%20location%20%28if%20relevant%29%0A
[site]: https://github.com/yujie4phy/noncontextuality-zoo/issues/new?title=%5BWebsite%5D%20&body=Page%20URL%20and%20language%0A%0ASteps%20to%20reproduce%0A%0AExpected%20result%0A%0AObserved%20result%0A%0ABrowser%20and%20screen%20size%20%28if%20relevant%29%0A
[zh-paper]: https://github.com/yujie4phy/noncontextuality-zoo/issues/new?title=%5B%E6%8E%A8%E8%8D%90%E6%96%87%E7%8C%AE%5D%20&body=%E5%8E%9F%E6%96%87%E9%A2%98%E5%90%8D%E4%B8%8E%E4%BD%9C%E8%80%85%0A%0ADOI%20%E6%88%96%20arXiv%20%E9%93%BE%E6%8E%A5%0A%0A%E7%9B%B8%E5%85%B3%E8%AF%8D%E6%9D%A1%0A%0A%E8%AE%BA%E6%96%87%E5%9C%A8%E4%BB%80%E4%B9%88%E5%81%87%E8%AE%BE%E4%B8%8B%E5%BE%97%E5%87%BA%E4%BA%86%E4%BB%80%E4%B9%88%E7%BB%93%E6%9E%9C%EF%BC%9F%0A%0A%E5%9B%BE%E9%89%B4%E4%B8%AD%E6%98%AF%E5%90%A6%E5%B7%B2%E6%9C%89%E5%85%B6%E4%BB%96%E7%89%88%E6%9C%AC%E6%88%96%E7%9B%B8%E5%85%B3%E8%AE%B0%E5%BD%95%EF%BC%9F%0A
[zh-correction]: https://github.com/yujie4phy/noncontextuality-zoo/issues/new?title=%5B%E5%8B%98%E8%AF%AF%5D%20&body=%E9%A1%B5%E9%9D%A2%E7%BD%91%E5%9D%80%E5%8F%8A%E8%AF%AD%E8%A8%80%0A%0A%E5%B0%8F%E8%8A%82%E3%80%81%E5%85%AC%E5%BC%8F%E6%88%96%E5%8F%82%E8%80%83%E6%96%87%E7%8C%AE%0A%0A%E9%9C%80%E8%A6%81%E4%BF%AE%E6%94%B9%E7%9A%84%E5%86%85%E5%AE%B9%0A%0A%E5%BB%BA%E8%AE%AE%E6%94%B9%E4%B8%BA%0A%0A%E4%BE%9D%E6%8D%AE%E5%92%8C%E5%87%86%E7%A1%AE%E5%87%BA%E5%A4%84%EF%BC%88%E5%A6%82%E9%80%82%E7%94%A8%EF%BC%89%0A
[zh-site]: https://github.com/yujie4phy/noncontextuality-zoo/issues/new?title=%5B%E7%BD%91%E7%AB%99%E9%97%AE%E9%A2%98%5D%20&body=%E9%A1%B5%E9%9D%A2%E7%BD%91%E5%9D%80%E5%8F%8A%E8%AF%AD%E8%A8%80%0A%0A%E5%A4%8D%E7%8E%B0%E6%AD%A5%E9%AA%A4%0A%0A%E9%A2%84%E6%9C%9F%E7%BB%93%E6%9E%9C%0A%0A%E5%AE%9E%E9%99%85%E7%BB%93%E6%9E%9C%0A%0A%E6%B5%8F%E8%A7%88%E5%99%A8%E5%92%8C%E5%B1%8F%E5%B9%95%E5%B0%BA%E5%AF%B8%EF%BC%88%E5%A6%82%E9%80%82%E7%94%A8%EF%BC%89%0A
