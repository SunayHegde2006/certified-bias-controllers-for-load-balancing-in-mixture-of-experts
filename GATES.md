# Gates: R2 cross-domain research mission (Phases 0-4)

OWNS: data/**, src/**, results/**, paper/**, scripts/**, GATES.md, README.md, requirements.txt, CITATION.cff, reproduce.sh, .venv/**, pip_install.log

Scope: End-to-end autonomous research mission: calibrate hardware, discover and verify a cross-domain hypothesis via Lacuna MCP, run multi-seed local experiments, generate 4 pure-code figures, compile a LaTeX paper PDF, and package a publication-ready git repo.

- [x] G1: All eight required Python packages import cleanly inside .venv (Python 3.13)
  CHECK: .venv/Scripts/python.exe scripts/verify.py G1
  EXPECT: G1 PASS
  EVIDENCE: 2026-12-10 verify.py G1 -> "G1 PASS: torch 2.15.0+cpu cuda False" (all 8 packages import in Python 3.13 venv)

- [x] G2: TeX toolchain present: pdflatex and bibtex run and report versions
  CHECK: .venv/Scripts/python.exe scripts/verify.py G2
  EXPECT: G2 PASS
  EVIDENCE: 2026-12-10 verify.py G2 -> "G2 PASS: pdflatex + bibtex runnable" (TeX Live 2026)

- [x] G3: data/lacuna/proposals_and_sources.json exists, is valid JSON, holds >=5 fully-inspected hypotheses, >=3 source papers with verified identifiers (arXiv/DOI/URL + title), and >=2 linked datasets/resources with URLs
  CHECK: .venv/Scripts/python.exe scripts/verify.py G3
  EXPECT: G3 PASS
  EVIDENCE: 2026-12-10 verify.py G3 -> "G3 PASS: 6 hypotheses, 8 papers, 2 resources" (raw MCP JSON preserved in data/lacuna/raw/)

- [x] G4: results/experimental_protocol.md exists and contains the required sections: formal hypothesis + math formulation, baseline definitions, ablation matrix, verified citations
  CHECK: .venv/Scripts/python.exe scripts/verify.py G4
  EXPECT: G4 PASS
  EVIDENCE: 2026-12-10 verify.py G4 -> "G4 PASS" (protocol frozen before any run; formal hypothesis + math formulation, baseline definitions, ablation matrix, verified citations all present)

- [x] G5: results/metrics.json exists; >=3 conditions x >=3 seeds; every run record has finite accuracy/loss, positive wall-clock latency, and recorded peak memory; no NaN/missing values anywhere
  CHECK: .venv/Scripts/python.exe scripts/verify.py G5
  EXPECT: G5 PASS
  EVIDENCE: 2026-12-10 verify.py G5 -> "G5 PASS: 7 conditions x 5+ seeds, 35 runs" (all values finite; peak memory 832.77 MB via psutil peak_wset; scientific metrics bit-identical across two independent full re-runs — first-run record bundled as results/metrics_run1.json, diff vs results/metrics.json is latency_s only)

- [x] G6: paper/figures contains fig1-fig4 as both .pdf and .png, each file >=10KB, and results/layout_audit.json reports zero overlapping text labels and zero clipped axes
  CHECK: .venv/Scripts/python.exe scripts/verify.py G6
  EXPECT: G6 PASS
  EVIDENCE: 2026-12-11 verify.py G6 -> "G6 PASS: 8 figure files >=10KB, audit clean" (bytes pdf/png: 40089/181378, 206806/460873, 30620/145951, 25472/88505; layout_audit.json: 0 overlapping labels, 0 clipped axes; figures regenerated 2026-12-11 after the visual-QA pass: fig1 panel-A relayout + panel-B sensor arrow; second 2026-12-11 pass: fig1 feedback arrow now loops outside the boxes (rad sign fix) and fig4(b) annotations match Table 1 bound ratios, both re-verified by pixel map + visual crop)

- [x] G7: paper/main.pdf exists (>=40KB); paper/main.log shows zero "!" errors, zero undefined citations, zero undefined references, zero overfull hboxes; all four figures are included via \includegraphics
  CHECK: .venv/Scripts/python.exe scripts/verify.py G7
  EXPECT: G7 PASS
  EVIDENCE: 2026-12-11 verify.py G7 -> "G7 PASS: main.pdf 667KB, log clean" (8 pages; zero ! errors, zero undefined citations/references, zero overfull hboxes; all four figures included via \includegraphics; recompiled 2026-12-11 after caption and manuscript edits; recompiled again 2026-12-11 after the figure fixes)

- [x] G8: Repo package complete: README.md embeds all four .png figures, requirements.txt non-empty, CITATION.cff parses as YAML with title+authors, reproduce.sh exists, git repo has >=1 commit and a clean working tree
  CHECK: .venv/Scripts/python.exe scripts/verify.py G8
  EXPECT: G8 PASS
  EVIDENCE: 2026-12-10 verify.py G8 -> "G8 PASS: all present" (README embeds 4 PNGs; requirements.txt 12 pinned deps; CITATION.cff valid YAML; reproduce.sh present; git repo on main with commits 8065963 + a55789c, clean tree)

- [x] G9: Manuscript is free of AI-process tells (no Lacuna/alien-space/autonomy/gate-count mentions in paper/main.tex) and every file in paper/figures is newer than scripts/generate_figures.py
  CHECK: .venv/Scripts/python.exe scripts/verify.py G9
  EXPECT: G9 PASS
  EVIDENCE: 2026-12-11 verify.py G9 -> "G9 PASS: no process tells in main.tex, all figures newer than generator" (gate added after the visual-QA pass: fig1 panel-A relayout + panel-B sensor arrow, fig3/fig4 captions corrected to match plotted data, discovery narrative and S7/S8 bibitems removed from the paper; figures regenerated again 2026-12-11 after the generator edits, so freshness holds)

# Gates: Manuscript citation + layout audit, v1.0.0 re-release (2026-12-25)

OWNS: paper/main.tex, paper/main.pdf, paper/main.log, paper/figures/**, scripts/generate_figures.py, results/layout_audit.json, GATES.md

Scope: Audit and fix the manuscript bibliography and cross-references against user-verified venues/IDs, confirm Figure 3(b) right-margin label is unclipped, recompile and visually audit main.pdf, then re-release the v1.0.0 GitHub release against the corrected commit via gh. Constraint: no experimental data altered, no simulations re-run (figures only from existing results/metrics.json).

- [x] G10: [2] Chen et al. $\varphi$-Balancing cited as ICML 2026 (PMLR 306) / arXiv:2605.15403 (OpenReview DZbzIOguz4); superseded ID 2602.18916 absent from paper/main.tex
  CHECK: grep -qF 'ICML 2026 (PMLR 306)' paper/main.tex && grep -qF 'arXiv:2605.15403' paper/main.tex && grep -qF 'DZbzIOguz4' paper/main.tex && ! grep -qF '2602.18916' paper/main.tex && echo G10 PASS || echo G10 FAIL
  EXPECT: G10 PASS
  EVIDENCE: 2026-12-25 grep gate -> G10 PASS; rendered refs page 7 of main.pdf shows "ICML 2026 (PMLR 306). arXiv:2605.15403. OpenReview: DZbzIOguz4."

- [x] G11: [3] Hu & Lessard cited as arXiv:1706.04381; wrong ID 1703.08611 absent from paper/main.tex
  CHECK: grep -qF 'arXiv:1706.04381' paper/main.tex && ! grep -qF '1703.08611' paper/main.tex && echo G11 PASS || echo G11 FAIL
  EXPECT: G11 PASS
  EVIDENCE: 2026-12-25 grep gate -> G11 PASS; page 7 shows arXiv:1706.04381; stale ID 1703.08611 remains only in the frozen pre-registration record results/experimental_protocol.md:64 (left untouched on purpose)

- [x] G12: [5] Zhu et al. cited as ICML 2026 with OpenReview forum dNLXIVeCqn and no arXiv ID; 2602.18024 absent from paper/main.tex
  CHECK: grep -qF 'dNLXIVeCqn' paper/main.tex && ! grep -qF '2602.18024' paper/main.tex && echo G12 PASS || echo G12 FAIL
  EXPECT: G12 PASS
  EVIDENCE: 2026-12-25 grep gate -> G12 PASS; page 7 shows "ICML 2026. OpenReview: https://openreview.net/forum?id=dNLXIVeCqn" with no arXiv ID

- [x] G13: [7] Fashion-MNIST lists authors Xiao, Rasul, Vollgraf with arXiv:1708.07747
  CHECK: grep -qF 'Xiao, H., Rasul, K., Vollgraf, R. Fashion-MNIST' paper/main.tex && grep -qF 'arXiv:1708.07747' paper/main.tex && echo G13 PASS || echo G13 FAIL
  EXPECT: G13 PASS
  EVIDENCE: 2026-12-25 grep gate -> G13 PASS; page 8 shows "Xiao, H., Rasul, K., Vollgraf, R. Fashion-MNIST ... arXiv:1708.07747, 2017"

- [x] G14: Section 5.2 cites Table 2 (tab:layerB) in the Layer B accuracy sentence
  CHECK: grep -qF 'In Layer B (Table~\ref{tab:layerB}), accuracy is' paper/main.tex && echo G14 PASS || echo G14 FAIL
  EXPECT: G14 PASS
  EVIDENCE: 2026-12-25 grep gate -> G14 PASS; page 6 shows "In Layer B (Table 2), accuracy is 0.8599 +- 0.0054 vs. 0.8613 +- 0.0045" with the explicit Table 2 citation in-body

- [x] G15: Figure 3(b) right secondary-axis label unclipped: layout audit reports 0 clipped for fig3_ablation_tradeoffs and full-res render shows whitespace right of the label
  CHECK: .venv/Scripts/python.exe -c "import json; d=json.load(open('results/layout_audit.json',encoding='utf-8')); print('G15 PASS' if d['clipped_axes']==0 and d['figures']['fig3_ablation_tradeoffs']['clipped']==0 else 'G15 FAIL')"
  EXPECT: G15 PASS
  EVIDENCE: 2026-12-25 layout_audit.json clipped_axes=0 and fig3_ablation_tradeoffs clipped=0; full-res right-edge crop of the PNG shows clean whitespace right of the rotated "bias chatter (log)" label; page-5 render unclipped

- [x] G16: Recompiled paper/main.log has zero undefined references/citations, zero overfull or underfull boxes, zero missing characters
  CHECK: ! grep -qi 'undefined' paper/main.log && ! grep -qi 'overfull' paper/main.log && ! grep -qF 'Missing character' paper/main.log && echo G16 PASS || echo G16 FAIL
  EXPECT: G16 PASS
  EVIDENCE: 2026-12-25 after pdflatex x2: main.log has no undefined/overfull/underfull/Missing-character lines; verify.py G7 PASS (main.pdf 670KB, log clean, 8 pages)

- [x] G17: Rendered main.pdf pages inspected: references [1]-[7] match verified venues/IDs, fig3(b) label unclipped in the PDF, figures and tables in order (manual visual gate)
  CHECK: pdftoppm -png -r 150 paper/main.pdf <tmp>/moe_page
  EXPECT: rendered pages 1-8 exist; refs page, fig3 page and table pages inspected
  EVIDENCE: 2026-12-25 pdftoppm -r 150 -> 8 pages; inspected pages 5-8: refs [1]-[7] match verified venues/IDs, fig3(b) unclipped, floats in order (fig1 p2, fig2 p3, fig3+Table 1 p5, Table 2+fig4 p6 per main.aux label map)

- [x] G18: GitHub release v1.0.0 tag points at the corrected HEAD commit
  CHECK: [ "$(gh api repos/SunayHegde2006/certified-bias-controllers-for-load-balancing-in-mixture-of-experts/git/ref/tags/v1.0.0 --jq .object.sha)" = "$(git rev-parse HEAD)" ] && echo G18 PASS || echo G18 FAIL
  EXPECT: G18 PASS
  EVIDENCE: 2026-12-25 gh api commits/v1.0.0 sha == git rev-parse HEAD (e110c8f7b6a2ccf4e2fa62d62702aadf64812549); release deleted with --cleanup-tag and recreated against main; release URL published
