# [Note on Claude Conjectures #60] One region or two in Figure 4?

- **Target source** — Anthropic, [*Bdelloid rotifers may precisely excise hundreds of DNA segments from the genome in most of their cells*](https://conjectures.claude.com/genome-gazing/60), version 1, 17 December 2026.
- **Focus of this report** — The number of regions that retained a set of DNA markers in the [Figure 4 main test](https://conjectures.claude.com/genome-gazing/60#b-ev-lines).

In [*Claude Conjectures* #60](https://conjectures.claude.com/genome-gazing/60), Anthropic proposes that bdelloid rotifers may cut hundreds of segments out of their DNA as they develop. For example, an embryo could inherit `A–B–C` from the egg and produce `A–C` by cutting out `B`.

The egg might already have carried `A–C` alongside `A–B–C`. In **Evidence 2**, Anthropic tested this possibility by tracking sets of DNA markers called *haplotypes* in **16 regions** of the descendants’ genomes ([Fig. 4](https://conjectures.claude.com/genome-gazing/60#b-ev-lines)).

**This GitHub repository points out a discrepancy between the Figure 4 caption, which reports that the markers persisted in 2 of 16 regions, and the Limitations paragraph immediately below, which reports 1 of 16.** This discrepancy does not appear to change the main test’s conclusion. Neither count rules out the possibility that the egg already carried `A–C` alongside `A–B–C`.

![Anthropic’s Figure 4 caption reports 2 of 16 regions, while Limitations reports 1 of 16. Neither count rules out the possibility that the egg already carried both long and short DNA copies.](diagram.svg)

### Contributions

- **Contribution 1** — Compares the two statements in [Evidence 2](https://conjectures.claude.com/genome-gazing/60#b-ev-lines) and explains why a second region matters for interpreting the test.

## 1. Background and problem statement

### Background

The single-celled protist [*Paramecium tetraurelia*](https://journals.plos.org/plosgenetics/article?id=10.1371/journal.pgen.1002984) cuts out thousands of DNA segments and precisely rejoins the ends. Whether animals routinely do this with similar precision across their genomes [remains an open question](https://conjectures.claude.com/genome-gazing/60#b-sig).

In public DNA sequencing data from the rotifer *Adineta vaga*, Anthropic found long and short versions of DNA at about **1,450 sites**. Where `B` was missing, `A` and `C` usually joined exactly at its boundaries ([Fig. 3](https://conjectures.claude.com/genome-gazing/60#b-ev-molecules)). That pattern alone cannot tell us whether the animal cut out `B` or inherited `A–C`.

### Anthropic’s two statements about Figure 4

Anthropic found both `A–B–C` and `A–C` in all 22 rotifer lines it examined. Each line descended from a single egg.

To test whether the egg had passed on `A–B–C` and `A–C` separately, Anthropic examined **16 genomic regions** for traces of a lost *haplotype* ([Fig. 4](https://conjectures.claude.com/genome-gazing/60#b-ev-lines)).

Anthropic gives two different counts for the regions in which the lost haplotype persisted.

- **Figure 4 caption** — “**two regions** retained the lost haplotype”
- **Limitations** — “lost haplotypes survived in **1 of 16 regions**”

### This GitHub repository’s observation

Both passages describe the same 16 regions. Anthropic reports that nearly all 836 DNA reads supporting the lost haplotype came from one region. That tells us where most of the evidence came from, but it leaves unclear whether a second region also met the retention threshold.

## 2. How this observation changes the interpretation

**The discrepancy between 1 of 16 and 2 of 16 regions does not appear to affect the conclusion of the main test in Figure 4.** Neither count rules out the possibility that the egg already carried both `A–B–C` and `A–C`.

If **one region** qualified, the evidence for separate inheritance could reflect something unusual about that region alone. If **two regions** qualified, an explanation specific to the first region would leave the second finding unexplained.

## AI disclosure

Kenta Kitamura ([KitaKen1](https://github.com/KitaKen1) on GitHub) prepared this report with assistance from a large language model (LLM).

## Appendix A. Feedback to Anthropic

*Submitted to Anthropic on 19 December 2026 regarding version 1 (17 December 2026).*

> About Claude Conjectures #60
>
> https://conjectures.claude.com/genome-gazing/60#b-ev-lines
>
> The Figure 4 caption reports that the lost haplotype persisted in 2 of 16 regions in the main test, while the Limitations paragraph directly below reports 1 of 16.
>
> This discrepancy does not appear to affect the conclusion that separate inheritance remains possible.
>
> It may be worth checking the original results and updating the caption or the Limitations paragraph so that both report the correct count.
>
> I’ve posted a more detailed explanation in the repository below.
>
> GitHub: https://github.com/KitaKen1/note-claude-conjectures-60-figure-4

## History of this repository

- **19 December 2026** — Published this note on GitHub ([Wayback Machine snapshot of this repository](https://web.archive.org/web/20261219082149/https://github.com/KitaKen1/note-claude-conjectures-60-figure-4)).
- **19 December 2026** — Archived Anthropic’s [Genome Gazing #60](https://conjectures.claude.com/genome-gazing/60) to preserve the wording of the Figure 4 caption and the Limitations paragraph ([Wayback Machine snapshot of the original report](https://web.archive.org/web/20261219082239/https://conjectures.claude.com/genome-gazing/60)).
- **19 December 2026** — Submitted [feedback](#appendix-a-feedback-to-anthropic) to Anthropic on [Genome Gazing #60](https://conjectures.claude.com/genome-gazing/60).
