# Data Manifest

External datasets referenced by the documents in this repository. **No data files are committed**; this manifest lists sources and download instructions. All datasets are released under permissive licences (CC-BY-4.0 or equivalent) and can be re-downloaded.

## Connectomes

### FlyWire FAFB v783 (adult *Drosophila*)

- **Source**: Dorkenwald et al. 2024, *Nature*; Schlegel et al. 2024, *Nature*.
- **Connections**: `proofread_connections_783.feather` (852 MB, aggregated by neuropil) — Zenodo `https://zenodo.org/records/10676866`.
- **Annotations**: `Supplemental_file1_neuron_annotations.tsv` (31 MB) — GitHub `flyconnectome/flywire_annotations`.
- **Licence**: CC-BY-4.0.
- **Reproduction target**: `scripts/connectomes/` FlyWire scripts.

### *C. elegans* hermaphrodite chemical (Cook 2019)

- **Source**: Cook et al. 2019, corrected July 2020.
- **File**: `cook2019_adjacency.xlsx` (~4 MB) — `wormwiring.org/si/SI 5 Connectome adjacency matrices, corrected July 2020.xlsx`.
- **Licence**: as published.
- **Reproduction target**: `scripts/connectomes/run_celegans.py`.

### *Drosophila* larva (Winding 2023)

- **Source**: Winding et al. 2023.
- **Files**: `all-all_connectivity_matrix.csv` and `annotations.csv` (~1 MB compressed total) — GitHub `brain-networks/larval-drosophila-connectome`.
- **Reproduction target**: `scripts/connectomes/run_larval.py`.

### MICrONS minnie65 mouse V1 1 mm³

- **Source**: MICrONS Consortium; Reimann et al. community-aggregated v1181 release.
- **File**: `microns_mm3_connectome_v1181.h5` (1.96 GB) — Zenodo `https://zenodo.org/records/13849415`.
- **Licence**: CC-BY-4.0.
- **Reproduction target**: `scripts/connectomes/run_mouse.py`, `f6_layer_axis.py`.

Total connectome data footprint: ~2.85 GB.

## Crystal

The crystal absence-fraction analysis runs on space-group enumeration data generated from standard references (International Tables for Crystallography, Volume A). The 230 space-group Hermann–Mauguin symbols, centering types, and non-symmorphic-element lists are bundled in the scripts; no external data download is required.

## NTQI

The NTQI manuscript is analytical and self-contained; no external dataset is required. All numerical anchors (Hurwitz zeta values, Stieltjes constants, Lambert W tables) are computed directly via `mpmath`.

## Reproducibility note

After downloading the datasets above and placing them in the paths expected by the scripts (see `scripts/README.md`), the end-to-end wall time for the empirical sections is approximately:

- FlyWire FAFB: ~5 min.
- *Drosophila* larva: < 30 s.
- *C. elegans*: < 5 s.
- MICrONS mouse V1: ~1 min.
- Crystal 230-SG sweep: < 1 min.
- NTQI numerical anchors: ~10 min (mpmath precision-dependent).

All on commodity CPU; no GPU required.
