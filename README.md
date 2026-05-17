# Sigma-Phi / NTQI

Framework notes, layer maps, and reproducible structural experiments.

This repository collects publication-ready manuscripts, framework-level layer maps, and domain-specific empirical tests developed around a *forcing × geometry × response* reading rule with auxiliary *nested-relations*, *conductor*, and *layer-Gödel periodicity* hypotheses. It does **not** claim proofs of the Riemann Hypothesis, Langlands functoriality, BSD, the measurement problem, the Yang–Mills mass gap, the black-hole information paradox, or new theorems in number theory, quantum theory, or crystallography.

Concretely, this repository contains:

- A standalone integrated manuscript on the Dirichlet-character Holevo ensemble (NTQI), including its number-theoretic, bosonic, thermodynamic, and Pretty-Good-Measurement saturation readings.
- A 3-way (NT / Q / I) framework backbone and three layer-meta documents that articulate where famous open problems sit at $L_n + L_{n+1}$ boundaries.
- Two domain-specific structural experiments — one on four animal connectomes (FlyWire FAFB v783, *C. elegans* Cook 2019, *Drosophila* larva Winding 2023, MICrONS mouse V1) and one on the absence fraction across all 230 crystallographic space groups.

For the full scope-and-disclaimers statement, see [`framework/claim_scope.md`](framework/claim_scope.md).

---

## Reading order

1. **[`papers/ntqi/NTQI.md`](papers/ntqi/NTQI.md)** — start here. The integrated paper is the most self-contained item and demonstrates the level of claim discipline used throughout the repository.
2. **[`framework/nt_q_i_sister_table_en.md`](framework/nt_q_i_sister_table_en.md)** — the canonical 3-way (A direction / B direction / I bridge) backbone. Use as a reading map for the layer-meta documents.
3. **[`framework/claim_scope.md`](framework/claim_scope.md)** — what is and is not claimed, in one place. Read before interpreting any specific result.
4. **[`results/crystal/crystal_230sg_en.md`](results/crystal/crystal_230sg_en.md)** — concrete result on the 230 space groups: $n_{\text{centering}}$ as the correct scalar conductor ($R^2 = 0.9485$ vs. up to $0.82$ for alternatives), universal $1 - 1/n$ formula, and codimension decomposition of finite-resolution corrections.
5. **[`results/connectomes/connectomes_4organism_en.md`](results/connectomes/connectomes_4organism_en.md)** — six structural predictions supported across four connectomes spanning roughly 700 Myr of phylogenetic divergence, plus one spectral prediction that fails on static wiring (read as an applicability boundary for the framework, not as a refutation).

The two layer-meta documents [`framework/nt_layer_meta_en.md`](framework/nt_layer_meta_en.md) and [`framework/q_layer_meta_en.md`](framework/q_layer_meta_en.md), together with the bridge meta [`framework/i_layer_meta_en.md`](framework/i_layer_meta_en.md), are projections of the sister table along the A direction, B direction, and I bridge respectively. They are classification and reading tools, not theorem statements.

---

## Repository structure

```
.
├── README.md
├── LICENSE                            Apache-2.0 (code, scripts, notebooks)
├── LICENSE-DOCS.md                    CC BY 4.0 (text, manuscripts, tables, figures)
├── CITATION.cff
│
├── papers/
│   └── ntqi/
│       └── NTQI.md                    integrated paper
│
├── framework/
│   ├── nt_q_i_sister_table_en.md      canonical 3-way backbone
│   ├── nt_layer_meta_en.md            A direction (NT) projection
│   ├── q_layer_meta_en.md             B direction (Q) projection
│   ├── i_layer_meta_en.md             bridge (I) projection
│   └── claim_scope.md                 what is / is not claimed
│
├── results/
│   ├── connectomes/
│   │   └── connectomes_4organism_en.md
│   └── crystal/
│       └── crystal_230sg_en.md
│
├── scripts/
│   └── README.md                      reproduction notes (no .py committed yet)
│
└── data/
    └── DATA_MANIFEST.md               external dataset pointers
```

---

## Status

These documents are public research notes and reproducible structural experiments, not peer-reviewed publications. The NTQI manuscript is the most polished item and has been through internal cross-model review passes; it is at the level of *external-review-ready* but has not been submitted. The framework documents are structural-articulation level: they classify and read, they do not prove. The two results documents report empirical findings with explicit datasets, scripts, and applicability boundaries.

Citations, refinements, contradictions, and replication attempts are welcome.

---

## License

- Code, scripts, and notebooks are licensed under the **Apache License 2.0** — see [`LICENSE`](LICENSE).
- Text, manuscripts, tables, figures, and diagrams are licensed under **Creative Commons Attribution 4.0 International (CC BY 4.0)** — see [`LICENSE-DOCS.md`](LICENSE-DOCS.md).
- External datasets remain under their original licences — see [`data/DATA_MANIFEST.md`](data/DATA_MANIFEST.md).

## Citation

See [`CITATION.cff`](CITATION.cff) for a machine-readable citation entry. Suggested form:

> Tamura, Yukari. *Sigma-Phi / NTQI Framework Notes*. 2026. Licensed under Apache-2.0 (code) and CC BY 4.0 (text).
