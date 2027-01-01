# Scaling-down laws for LLM compression — paper source

LaTeX source of the ICML 2027 submission *Capability Scaling-Down Laws for LLM Compression*
(anonymous, recycled from an earlier ICLR 2027 submission whose source stays in the git history).
This repository is the one Overleaf syncs with.

- **Main document:** `main.tex` (ICML 2027 style from the official `icml2027.zip`: two-column body,
  one-column appendix, Impact and AI Disclosure statements in `statements.tex` before the references).
- **Sections:** `intro.tex`, `prelim.tex`, `laws.tex` (theory, with `framework_figure.tex`), `experiments.tex`,
  `related.tex`, `learned.tex` (conclusion), `appendix.tex`.
- **Generated content:** `tables/*.tex` and `figs/*.pdf`. They are written by
  `analysis/c5_derived.py` (and `c3_law.py`, `c4_background.py`, `c4_forecast.py` for the older panels)
  and must not be edited by hand; the next run overwrites the edit.
- **Bibliography:** `references.bib` (every entry verified against arXiv, DBLP, or the
  publisher's proceedings; the audit lives in the companion repository).
- **Build locally:** pdfLaTeX, as Overleaf does: `pdflatex main && bibtex main && pdflatex main && pdflatex main`.

## Companion repository

Experiment code, frozen predictions, measurements, figures' source data, the results
ledger, and the claim-evidence matrix live in
[XueqiC/ICLR27_scaling_down](https://github.com/XueqiC/ICLR27_scaling_down).
Paper text changes go here; experiment and analysis changes go there.
