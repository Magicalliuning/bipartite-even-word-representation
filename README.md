# The sharp word-representation bound for bipartite graphs with a fixed even part

**Author:** Liuning Peng (`Magicalliuning`, Independent Researcher)
**Date:** 29 December 2026 (Preprint draft v1.0)
**Status:** Unrefereed preprint draft; Lean 4.33.1 + Mathlib formalization included in `even-words-supplement.zip`.

## Abstract

The representation number of a graph is the least positive integer $m$ for which a word containing each vertex $m$ times represents adjacency by alternation. We prove that the largest representation number of a bipartite graph with one part of size $2k$ is $k+1$ for every $k\ge 3$. Equality holds for the incidence graph of a $2k$-element set and its power set, and still holds if one retains only the subsets omitting between one and $k-1$ elements. With six left vertices, exactly eight right vertices are needed to attain four; we give a direct obstruction on fourteen vertices and use 26 words to cover all graphs with at most seven right vertices.

## Files

- `even-words.pdf` — Preprint manuscript PDF.
- `even-words.tex` — LaTeX source.
- `even-words-supplement.zip` — Lean 4.33.1 formalization and verification supplement (zero `sorry`, standard axioms only).
- `SHA256SUMS` — File integrity checksums.

## Notes on Related Work & AI Assistance

- **AI Assistance Disclosure:** OpenAI Codex assisted with proof drafting, Lean 4.33.1 formalization, and verification checks. Antigravity assisted with repository packaging and publication. The manuscript has not undergone peer review.
- **Related Work to Integrate in Revision:** A local novelty audit on 2026-12-29 found no prior complete proof of the main theorem, and flagged three methodological references to cite explicitly prior to formal journal submission: Hefty et al. (2024, *Electron. J. Combin.*, doi:10.37236/12806, p. 17), Kitaev (2013, arXiv:1403.1616, Thm. 23), and the Colbrook–Drysdale Lean source (`CrownLowerOrder.lean`).

## License

- Manuscript & LaTeX (`even-words.pdf`, `even-words.tex`): **CC BY 4.0**.
- Code & verification supplement (`even-words-supplement.zip`): **Apache 2.0**.
