# Omar Mohamed

I'm an Electrical Engineering student at The City College of New York. Currently working on software, AI, and quantum computing.

## Exact-Verified Research Repositories

Open-source (MIT) explicit constructions, proofs, counterexamples, and deterministic zero-float / exact-integer verification certificates. Every repository or module includes a standalone `./verify.sh` (and SHA-256 `CHECKSUMS.sha256` where applicable).

### Flagship Quantum Computing Families

| Repository | Focus | Highlights |
| :--- | :--- | :--- |
| [`pure-t-msd-frontier`](https://github.com/omar7550/pure-t-msd-frontier) | Pure-$T$ magic-state distillation | 36 exact-certified triorthogonal factories (Phases 1–13), including `[[55904, 9632, 8]]` ($\gamma \approx 0.8457$) and `[[121536, 9536, 16]]` ($\gamma \approx 0.9180$), dual-engine UBSan C11 verified |
| [`qudit-msd-frontier`](https://github.com/omar7550/qudit-msd-frontier) | Qudit magic-state distillation ($p = 3, 5, 7$) | Compact punctured Reed–Muller factories including `[[5699, 862, >=7]]_3` ($\gamma \le 0.9706$), `[[532, 93, 8]]_5` ($\gamma \approx 0.8387$), and `[[2100, 301, >=6]]_7` |
| [`low-weight-qldpc-frontier`](https://github.com/omar7550/low-weight-qldpc-frontier) | Low-weight CSS qLDPC codes ($w \le 6, 8$) | Exact-distance finite-group lift codes (`d` up to `24`); 38/38 submitted code PRs merged into `unitaryfoundation/qldpc-challenge` |
| [`oqp35-ame-open-cases`](https://github.com/omar7550/oqp35-ame-open-cases) | IQOQI Open Quantum Problem #35 (AME states) | Dual-engine certified pure stabilizer `AME(21, 16)` (`[[21, 0, 11]]_16`, all `352,716` bipartitions) and coupled `AME(N, 2q)` threshold reductions at `N = 19, 21, 23` |
| [`bell-polytope-complete-facets`](https://github.com/omar7550/bell-polytope-complete-facets) | Bell nonlocality & facet geometry | Complete exact-arithmetic Bell polytope facet classifications and quantum violation bounds |
| [`stabilizer-codetables-records`](https://github.com/omar7550/stabilizer-codetables-records) | `codetables.de` records ($q = 2, 3, 4, 5, 7, 8$) | 59 explicit quantum stabilizer codes improving live May 2024 lower bounds across all six alphabets (incl. 25 exact-optimal closures at $q = 4, 5, 7, 8$) |

### Domain Collections

| Repository | Modules | Scope |
| :--- | ---: | :--- |
| [`quantum-exact-certificates`](https://github.com/omar7550/quantum-exact-certificates) | 7 | Zero-ancilla Clifford+$T$ synthesis, Quantum MaxCut Level-2 bounds, five-setting Bell & state-discrimination facets, Grothendieck $K_G(3)$ bound, quantum coloring value |
| [`math-open-problems`](https://github.com/omar7550/math-open-problems) | 44 | Published open problems in combinatorics, extremal graph theory, algebraic combinatorics, and discrete geometry (exact integer & Lean 4 certificates) |
| [`ml-optimization-frontiers`](https://github.com/omar7550/ml-optimization-frontiers) | 97 | Exact symbolic and rational PEP convergence-rate proofs, step-size frontiers (GD, SAG, Chambolle–Pock, Mirror-Prox, FPGM/PGM, quasi-Newton), and COLT open problems |
