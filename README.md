# Noncontextuality Zoo · 非上下文性图鉴

**[Read in English](https://yujie4phy.github.io/noncontextuality-zoo/#en/)** · **[中文网站](https://yujie4phy.github.io/noncontextuality-zoo/#zh/)** · [中文说明](README.zh-CN.md) · [Suggest a paper or correction](CONTRIBUTING.md)

The **Noncontextuality Zoo** is a bilingual guide to generalized noncontextuality in quantum foundations. It connects operational definitions to no-go theorems, experimental tests and quantum information tasks. Each of the [34 entries](https://yujie4phy.github.io/noncontextuality-zoo/#en/topics) links to the papers behind the results.

**When two preparations are indistinguishable in every allowed experiment, must a model describe them in the same way?**

Consider a qubit prepared by choosing uniformly between the two eigenstates of $Z$. Another procedure does the same with $X$. Both prepare $I/2$. Quantum theory therefore predicts identical statistics for every measurement. [Preparation noncontextuality](https://yujie4phy.github.io/noncontextuality-zoo/#en/entry/preparation) asks that the two procedures also induce the same probability distribution over the underlying physical states. [Spekkens’ operational framework](https://arxiv.org/abs/quant-ph/0406166) applies the same principle to measurements and transformations.

## Try the experiments

1. **[Can you distinguish two mixtures?](https://yujie4phy.github.io/noncontextuality-zoo/#en/entry/equivalence)** Set the weight of the positive eigenstate to 0.80 for both the $X$ and $Z$ mixtures. Measuring $Y$ gives a positive outcome with probability 0.50 in either case. Switch to $X$. The probabilities are now 0.80 and 0.50. Whether the preparations are operationally equivalent depends on which measurements are allowed.
2. **[How much noise can a quantum advantage tolerate?](https://yujie4phy.github.io/noncontextuality-zoo/#en/entry/pom)** Alice encodes two independent, uniformly random bits. Bob is asked for one of them at random. No measurement may reveal their parity. Under this constraint, preparation noncontextuality bounds Bob’s average success probability by $3/4$. The qubit strategy in the [original protocol](https://arxiv.org/abs/0805.1463), with depolarizing visibility $v$, gives

$$
p_{\mathrm{succ}}(v)=\frac{1}{2}\left(1+\frac{v}{\sqrt{2}}\right).
$$

Move the visibility slider from 0.70 to 0.71. The score crosses the bound at $v=1/\sqrt{2}$. At full visibility it reaches approximately 85.36%. A score below the bound leaves open whether a noncontextual model reproduces the full data.

## Choose a reading path

Each starting link opens a sequence of articles. Use **Continue reading** at the end of an entry to stay on that path.

| Start here | Questions along the way |
| --- | --- |
| [A first encounter](https://yujie4phy.github.io/noncontextuality-zoo/#en/entry/welcome/0) | What is an operational equivalence? How does it constrain an ontological model? |
| [From data to a test](https://yujie4phy.github.io/noncontextuality-zoo/#en/entry/tomography/1) | Which measurements suffice for tomography? How do fixed equivalences lead to inequalities and linear programs? |
| [Quantum correlations](https://yujie4phy.github.io/noncontextuality-zoo/#en/entry/bell/2) | How do remote preparation, steering and entanglement certification relate to the classicality of individual processes? |
| [Operational tasks](https://yujie4phy.github.io/noncontextuality-zoo/#en/entry/pom/3) | What limits performance in communication, state discrimination, cloning and phase estimation? |

The [task comparison](https://yujie4phy.github.io/noncontextuality-zoo/#en/topics/tasks) places each score next to its assumptions. The [concept map](https://yujie4phy.github.io/noncontextuality-zoo/#en/map) shows which entries refer to one another. A link on the map indicates related reading, without implying a theorem in either direction.

## History and connections

The [historical roadmap](https://yujie4phy.github.io/noncontextuality-zoo/#en/roadmap) follows 22 milestones from [Wigner’s phase-space formulation in 1932](https://yujie4phy.github.io/noncontextuality-zoo/#en/roadmap/1932) through [Kochen and Specker in 1967](https://yujie4phy.github.io/noncontextuality-zoo/#en/roadmap/1967) and [Spekkens’ generalization in 2005](https://yujie4phy.github.io/noncontextuality-zoo/#en/roadmap/2005) to [individual processes and entanglement certification in 2026](https://yujie4phy.github.io/noncontextuality-zoo/#en/roadmap/2026).

Three longer guides examine the assumptions needed to connect different notions of nonclassicality.

- **[Kochen–Specker contextuality](https://yujie4phy.github.io/noncontextuality-zoo/#en/connections/ks)** follows an 18-ray construction from a deterministic contradiction to a noise-robust inequality. It identifies the role of perfect predictability in deriving outcome determinism.
- **[Bell nonlocality](https://yujie4phy.github.io/noncontextuality-zoo/#en/connections/bell)** constructs the correspondence between Bell-local models and preparation-noncontextual models for a specified family of remote preparations. An example shows what changes when further operational equivalences are imposed.
- **[Quasiprobability and negativity](https://yujie4phy.github.io/noncontextuality-zoo/#en/connections/quasi)** asks whether states and effects admit a common nonnegative representation. A classical bit illustrates why negativity in one particular representation cannot settle this question.

## Find and cite research

The homepage highlights **11 selected papers**. The [literature index](https://yujie4phy.github.io/noncontextuality-zoo/#en/library) contains **224 annotated works** in this edition, including 146 focused on generalized noncontextuality and 78 covering historical foundations and related approaches. The collection is open to additions. The categories describe each work’s focus.

- Press `/` to search the entire site. In **Literature**, combine an author, subject and linked entry, or search for an arXiv ID or DOI.
- For example, search for `1710.08434` to find [all inequalities for fixed operational equivalences](https://yujie4phy.github.io/noncontextuality-zoo/#en/paper/e-all). Compare the assumptions with those of the [structure theorem for circuits](https://yujie4phy.github.io/noncontextuality-zoo/#en/paper/f-structure).
- Choose **BibTeX** on a paper page for one reference, or **Download BibTeX** in the index for the filtered set. Check the version and journal details before citing.
- The index uses the first arXiv posting year when available. Selected papers and the roadmap use publication years. Chinese titles are editorial translations, with the original titles retained for lookup.

For a scientific result, cite the original work. To refer to the Zoo’s exposition, include the entry title, its full URL including the part after `#`, and your access date. For a reproducible snapshot, link to the corresponding [repository revision](https://github.com/yujie4phy/noncontextuality-zoo/commits/main/).

## Reading offline and contributing

Download [index.html](https://raw.githubusercontent.com/yujie4phy/noncontextuality-zoo/main/index.html) and open it in a browser with JavaScript enabled. The text, interactive examples, [KaTeX](https://katex.org/) renderer, fonts and illustrations are embedded. External papers require an internet connection. Use **EN** or **中文** to switch languages on the same entry. The copy button beside a displayed equation gives its LaTeX source.

This repository hosts the reader on GitHub Pages. The maintainer edits a separate working copy and exports `index.html`. See [how to suggest changes](CONTRIBUTING.md) and the [editing and publishing guide](MAINTAINING.md).

The organization of this guide draws inspiration from the [Entropy Zoo](https://phfaist.com/entropyzoo) and the [Error Correction Zoo](https://errorcorrectionzoo.org/).
