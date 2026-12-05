# Joshua Burkhart

## Bio

I am a trained biomedical informatician, scientist, and software architect based in Honolulu, HI. I hold an Affiliate Assistant Professorship at the University of Hawaii John A. Burns School of Medicine, where I focus on systems medicine and networks research. Before that, I worked as a postdoctoral researcher in the U. Hawaii Bioinformatics core. My software development career included positions in enterprise IT, automotive, and defense industries, engineering UX, back-end, and embedded products. I hold a Ph.D. in Biomedical Informatics from Oregon Health & Science University, where my dissertation applied machine learning to improve Reactome tissue specificity, and I am now completing an MBA at the U. Hawaii Shidler College of Business.

This repository is my portfolio: each engagement here is organized by the capability it demonstrates, with the brief, the analysis, and the decision memo that prove it.

## Engagement index

| Engagement | Brief | Analysis | Memo |
| --- | --- | --- | --- |
| Perfect competition | [Brief](docs/briefs/perfect-competition-brief.md) | [Analysis](analysis/2026-11-06-perfect-competition-analysis.md) | [Memo](docs/decisions/2026-11-06-perfect-competition-memo.md) |

## Next steps and future directions

### The research paper's first draft is pushed, and six items remain before it is due on 11 December 2026

The first draft, [`drafts/2026-12-04-draft.md`](drafts/2026-12-04-draft.md) (v10 of the Word manuscript), went up before the BUS 620 early-feedback cutoff of 4 December.

1. Bring the body within the four-page limit (double-spaced, 12-point Times New Roman). A LibreOffice render of v10 places it on pages 2–5, which Word must confirm.
2. Name the course concepts again. The paper page requires linking the challenge to course economics by name, and v7 onward dropped the Equilibrium Principle, the Cost-Benefit Principle, and comparative advantage.
3. Resolve the 11 references left uncited when Appendix A was cut. Cite those whose facts remain in the body: Longbridge for the 0.1% stamp duty, GuruFocus and Pacific Tape for TSMC's premium, and Stock Analysis, Yahoo Finance, and FRED for the price data. Drop the rest.
4. Write the brief and spec at the paths the page gives (`docs/briefs/YYYY-MM-DD-research-brief.md`, `capabilities/economic-research/spec.md`). Create `capabilities/economic-research/README.md` with its "exercised in" line, and add `scratch/` to `.gitignore`.
5. Complete my part of the 2026-12-04 entry in `prompt-log.md` and the closing reflection, including one AI error caught and how I verified it.
6. Answer the feedback on the pushed draft, then upload the reviewed PDF to Lamaku.

### The perfect-competition engagement still has open items from two reviews

- From the 2026-11-09 review, which holds the only open points: add to the Stage 3 reflection one wrong number or claim the assistant gave me, quoted, with how I caught it. Optionally, answer the memo question on how the plan and the $17,600 loss change if the tomato price falls 20%.
- From the 2026-10-18 review:
  - Rebuild the brief's mechanism on the case's per-bed numbers, give the second test a profit or bed-count threshold, and add the season, prices, and labor hours to the problem statement.
  - Name, in the spec's Audit findings, which check would have caught the 10.0040467 bed and the crossing-rule error.
  - Clear the stray "o" in `Model!A1` of `model.xlsx` in desktop Excel. A Python round-trip would drop the Analysis sheet's three charts.

### Three directions would make the Asia–US findings testable rather than reported

- The analysis cannot be re-run from this repository. The price data and the `analysis.py` and `figures.py` scripts named in the draft's methods came from Word sessions and are not committed. Adding them under `analysis/`, with provenance in `data/`, would let a reader reproduce the absorption regression and the fifteen-stock screen.
- The two Sony slopes differ: 0.74 in the one-year screen (Figure 2) and 0.92 in the 63-night panel (Section III.A). This is plausibly because the noisier end-of-day exchange rate attenuates the fitted slope. Measuring both samples against the same exchange rate, timed to the trades, would test that explanation and remove the need for the caption's note.
- Every result rests on daily prints and in-sample thresholds. The paper-trading test the draft recommends would therefore supply the decisive evidence: 40 qualifying nights, with profit after high costs above 15 bp and t ≥ 2.

## Layout

- `capabilities/` — one folder per demonstrated capability
- `docs/briefs/` — scope and hypothesis, written before each engagement
- `docs/decisions/` — the recommendation, written after each engagement
- `data/` — sourced inputs with provenance
- `analysis/` — notebooks, scripts, and figures
- `drafts/` — dated drafts of the research paper, pushed for feedback
- `AGENTS.md` — AI working conventions (canonical)
- `prompt-log.md` — record of AI sessions that mattered
- `RESUME.md` — resume

---

_Bio drafted with help from Claude Code (Anthropic, 2026); reviewed and edited by me._
