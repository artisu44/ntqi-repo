# Scripts — Reproduction Notes

Numerical scripts backing the documents in `papers/` and `results/`. All scripts are intended to be reproducible single-file Python on commodity hardware.

## Layout

```
scripts/
├── ntqi/          numerics for papers/ntqi/NTQI.md
├── crystal/       numerics for results/crystal/crystal_230sg_en.md
└── connectomes/   numerics for results/connectomes/connectomes_4organism_en.md
```

The actual `.py` files are not included in this initial commit — only the structure and reproduction notes. To populate, copy the scripts referenced in each document:

### `scripts/ntqi/`

Referenced in `papers/ntqi/NTQI.md`:

- `ntqi_holevo_chi_q_compute.py` — main driver: recursion, Vandermonde extraction, Darboux verification, $q$-sweep.
- `ntqi_qsweep_robust.py` — robust real-zero finder and Darboux ratio verification at $n = 24$.
- `ntqi_complex_zero_scan.py` — polar-grid complex-zero exclusion scan.
- `ntqi_large_q_asymptotic.py` — Lambert W asymptotic verification, $q$ up to 1000.
- `ntqi_rank_gap_decomposition.py` — three-way identity verification at $q \in \{3, 5, 7, 8, 12\}$, $\sigma \in \{1.5, 2, 3, 5\}$.
- `ntqi_qutip_demo.py` — QuTiP demonstration of the Paper II construction at $q = 3$, $\sigma = 2$.

Stack: `mpmath`, `qutip`, `python>=3.10`.

### `scripts/crystal/`

Referenced in `results/crystal/crystal_230sg_en.md`:

- `crystal_sigmaphi.py` (v1–v3) — absence-fraction analysis driver.
- `crystal_230sg.py` — full 230-SG sweep.
- `crystal_delta_glide.py` — glide / screw codimension decomposition verification.
- `crystal_t6_codim_precise.py` — high-precision T6 two-term fit.
- `crystal_c8_sqrt_e.py` — Boltzmann codim weight (T8).

Stack: `numpy`, `scipy`.

### `scripts/connectomes/`

Referenced in `results/connectomes/connectomes_4organism_en.md`:

FlyWire FAFB v783:

- `01_load_inspect.py` — annotations and connection sanity.
- `02_build_graph.py` — sparse adjacency and super-class block.
- `03_block_svd.py` — 10×10 super-class SVD.
- `03D_hub_identification.py` — four hub measures and junction bridge.
- `03E_central_subblock.py` / `03E2_labeled_central.py` — central sub-blocks.
- `04A_spectral_level_stats.py` — F7 spectral first-pass with topology-preserving null.
- `04B_bilateral_symmetry.py` — six-test L↔R protocol.

*C. elegans* Cook 2019: `run_celegans.py` — load xlsx + adjacency + F1/F4/F5/F6 in one pass.

*Drosophila* larva Winding 2023: `run_larval.py` — load matrix + annotations + F1/F4/F5/F6 in one pass.

MICrONS mouse V1: `inspect_h5.py`, `run_mouse.py`, `f6_layer_axis.py`.

Stack: `numpy`, `scipy`, `pandas`, `pyarrow`, `openpyxl`, `h5py`, `tables`, `networkx`. No GPU. End-to-end wall time after data downloads: FlyWire ≈ 5 min, larva < 30 s, *C. elegans* < 5 s, mouse ≈ 1 min.

## Data

External dataset pointers and download instructions are in [`../data/DATA_MANIFEST.md`](../data/DATA_MANIFEST.md).
