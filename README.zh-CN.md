# 非上下文性图鉴 · Noncontextuality Zoo

**[进入中文网站](https://yujie4phy.github.io/noncontextuality-zoo/#zh/)** · **[English website](https://yujie4phy.github.io/noncontextuality-zoo/#en/)** · [English README](README.md) · [推荐文献或提出勘误](CONTRIBUTING.md)

《非上下文性图鉴》是一份介绍量子基础中广义非上下文性的中英文双语指南。读者可以从一个具体实验出发，了解操作等价、非上下文性不等式及其在量子信息任务中的应用。[全站 34 个词条](https://yujie4phy.github.io/noncontextuality-zoo/#zh/topics)均列出了相关原始文献。

**如果两种制备在所有允许的实验中都无法区分，本体模型是否也应该用相同的方式描述它们？**

以一个量子比特为例。第一种制备以相同概率选取 $Z$ 的两个本征态之一，第二种制备则以相同概率选取 $X$ 的两个本征态之一。两者制备的密度算符都是 $I/2$，因此对任意测量给出的结果分布都相同。[制备非上下文性](https://yujie4phy.github.io/noncontextuality-zoo/#zh/entry/preparation)进一步要求，两种制备在本体态空间上诱导出相同的概率分布。[Spekkens 提出的操作框架](https://arxiv.org/abs/quant-ph/0406166)也将这一原则用于测量和变换。

## 从两个交互示例开始

1. **[如何区分两种混合制备？](https://yujie4phy.github.io/noncontextuality-zoo/#zh/entry/equivalence)** 把 $X$ 和 $Z$ 两种混合制备中正本征态的权重都调到 0.80。选择 $Y$ 测量，两种制备得到正结果的概率均为 0.50。改为 $X$ 测量，这两个概率分别变为 0.80 和 0.50。可见，判断两种制备是否操作等价，首先要明确允许哪些测量。
2. **[量子优势能容忍多大的噪声？](https://yujie4phy.github.io/noncontextuality-zoo/#zh/entry/pom)** Alice 将两个独立、均匀分布的随机比特编码到一个系统中。Bob 随机收到其中一位的编号，需要猜出该位的值。任何允许的测量都不能泄露这两个比特的奇偶性。在这一约束下，制备非上下文模型的平均成功率至多为 $3/4$。对[原论文](https://arxiv.org/abs/0805.1463)中的量子比特编码，若退极化后的可见度为 $v$，则成功率为

$$
p_{\mathrm{succ}}(v)=\frac{1}{2}\left(1+\frac{v}{\sqrt{2}}\right).
$$

试着把可见度从 0.70 调到 0.71。成功率在 $v=1/\sqrt{2}$ 处恰好达到非上下文上界，随后超过该上界。可见度为 1 时，成功率约为 85.36%。即使成功率低于上界，仍需另行判断是否存在能重现全部数据的非上下文模型。

## 选择阅读路线

从下表任一路线进入，点击词条末尾的「继续阅读」即可按顺序学习。

| 阅读路线 | 主要问题 |
| --- | --- |
| [初识非上下文性](https://yujie4phy.github.io/noncontextuality-zoo/#zh/entry/welcome/0) | 什么是操作等价？它对本体模型施加了哪些约束？ |
| [从数据到检验](https://yujie4phy.github.io/noncontextuality-zoo/#zh/entry/tomography/1) | 哪些测量足以完成层析？如何从给定的操作等价关系出发推导不等式，或用线性规划检验数据？ |
| [量子关联](https://yujie4phy.github.io/noncontextuality-zoo/#zh/entry/bell/2) | 远程制备、量子导引和纠缠认证与单个量子过程的经典性有何联系？ |
| [操作任务](https://yujie4phy.github.io/noncontextuality-zoo/#zh/entry/pom/3) | 通信、态判别、克隆及相位估计中的性能界限分别依赖哪些假设？ |

[操作任务对照表](https://yujie4phy.github.io/noncontextuality-zoo/#zh/topics/tasks)列出各项任务的约束、评分方式及相应界限。[概念图](https://yujie4phy.github.io/noncontextuality-zoo/#zh/map)中的连线表示词条之间的阅读关联，不能据此推断两个命题之间存在逻辑蕴含关系。

## 历史路线与概念联系

[历史路线图](https://yujie4phy.github.io/noncontextuality-zoo/#zh/roadmap)收录 22 个节点，从 [1932 年 Wigner 的相空间表示](https://yujie4phy.github.io/noncontextuality-zoo/#zh/roadmap/1932)，经 [1967 年 Kochen–Specker 定理](https://yujie4phy.github.io/noncontextuality-zoo/#zh/roadmap/1967) 和 [2005 年 Spekkens 的推广](https://yujie4phy.github.io/noncontextuality-zoo/#zh/roadmap/2005)，延伸至 [2026 年关于单个量子过程与纠缠认证的研究](https://yujie4phy.github.io/noncontextuality-zoo/#zh/roadmap/2026)。

三篇专题文章分别讨论不同非经典性概念之间的联系，重点说明各项结论成立所需的假设。

- **[Kochen–Specker 上下文性](https://yujie4phy.github.io/noncontextuality-zoo/#zh/connections/ks)** 从 18 条射线的构造出发，说明如何利用完美可预测性导出结果确定性，以及在有噪声时如何得到仍可检验的非上下文性不等式。
- **[Bell 非局域性](https://yujie4phy.github.io/noncontextuality-zoo/#zh/connections/bell)** 针对特定的一族远程制备，构造 Bell 局域模型与制备非上下文模型之间的对应，并举例说明加入额外操作等价关系后会发生什么变化。
- **[准概率表示与负性](https://yujie4phy.github.io/noncontextuality-zoo/#zh/connections/quasi)** 讨论态与测量效应能否在同一表示下同时非负。一个经典比特的例子说明了为什么仅凭某个特定表示中出现负值，还不能回答这个问题。

## 检索与引用文献

首页列出 **11 篇精选文献**。本版[文献库](https://yujie4phy.github.io/noncontextuality-zoo/#zh/library)共收录 **224 篇文献**，其中 146 篇主要研究广义非上下文性，另有 78 篇涉及历史背景及相关理论。分类依据是各文献的研究重点，欢迎推荐遗漏的工作。

- 按 `/` 键进行全站检索。在文献库中，可组合使用作者、主题及关联词条筛选，也可直接输入 arXiv 编号或 DOI。
- 例如，搜索 `1710.08434`，即可找到[在给定操作等价关系下求出全部非上下文性不等式的工作](https://yujie4phy.github.io/noncontextuality-zoo/#zh/paper/e-all)。可以将文中的假设与[量子电路的结构定理](https://yujie4phy.github.io/noncontextuality-zoo/#zh/paper/f-structure)所需的假设相比较。
- 文献详情页的 **BibTeX** 按钮可导出单条引用。文献库的「下载 BibTeX」可导出全部筛选结果。正式引用前请核对版本与期刊信息。
- 文献库优先使用 arXiv 首次提交年份，首页精选文献与历史路线图采用发表年份。中文题名为本站译名，同时保留原文题名，方便检索。

引用具体研究结果时，请引用原论文。若要引用图鉴中的讲解，请注明词条标题、包含 `#` 后路径的完整网址以及访问日期。如需指明所用版本，可以附上[对应的 GitHub 提交记录](https://github.com/yujie4phy/noncontextuality-zoo/commits/main/)。

## 离线阅读与参与维护

下载 [index.html](https://raw.githubusercontent.com/yujie4phy/noncontextuality-zoo/main/index.html)，用启用了 JavaScript 的浏览器打开即可离线阅读。正文、交互示例、[KaTeX](https://katex.org/) 公式渲染器、字体和插图都包含在文件内。打开外部论文链接需要联网。点击 **EN** 或 **中文**，可切换当前词条的语言。独立公式旁的复制按钮可复制 LaTeX 源码。

本仓库通过 GitHub Pages 发布阅读版。维护者使用单独保存的可编辑副本修改内容，再导出 `index.html`。有关推荐文献、勘误和更新网站的具体步骤，请参阅[参与指南](CONTRIBUTING.md)和[编辑与发布说明](MAINTAINING.md)。

图鉴的组织方式借鉴了 [Entropy Zoo](https://phfaist.com/entropyzoo) 和 [Error Correction Zoo](https://errorcorrectionzoo.org/)。
