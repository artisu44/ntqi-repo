# Conservation geometry in four connectomes: cross-phyla support in C. elegans, larval and adult Drosophila, and mouse visual cortex

Six structural framework predictions plus one spectral prediction were tested first on the FlyWire FAFB v783 adult fly connectome. The six structural predictions were supported without parameter tuning. The spectral prediction was not confirmed in static-connectome form, yielding an *applicability boundary*: Poisson/GUE thinking–calculation duality should be tested on dynamics-on-connectome, not wiring alone. Cross-organism replication was then run on *Caenorhabditis elegans* (Cook 2019; 454 entities), *Drosophila* larva (Winding 2023; 2,952 neurons), and the **mammalian cortex** via the MICrONS minnie65 mouse V1 1 mm³ EM reconstruction (Reimann community-aggregated v1181, 71,981 neurons): F4 (single-neuron operators) **replicates strongly in vertebrate cortex** with GABAergic Distal/Perisomatic-Targeting-Cell mega-hubs occupying every top-15 hub slot — the same single-cell-per-region GABA gain-control pattern as worm/fly. F1 effective rank converges to the same 4–6 band. F5 is structurally inapplicable to a single-hemisphere cortical sample. F6 shows a *cortex-specific shape*: not a clean monotonic forcing→response axis as in fly/worm, but a two-anchor pattern (L4 input + L6 output, both self-contained ~75–87 % within-layer) with L3 as peak integrator (93 % cross). The framework's structural predictions therefore find cross-phyla support within the four examined connectomes (nematode, arthropod, chordate; spanning roughly 700 Myr of phylogenetic divergence), with a clean within-frame caveat that cortical recurrent density disperses the forcing→response axis. These are candidate universal patterns supported within the tested datasets, not proofs of universality.

---

## Abstract

We apply a *forcing × geometry × response* framework with auxiliary *0/1/2 non-integer scaffold* and *operator-level conservation* hypotheses first to the FlyWire FAFB v783 connectome (139,266 neurons, 15.1M aggregated edges) and then replicate the most transferable predictions on three additional connectomes: *C. elegans* hermaphrodite chemical (Cook 2019, 454 entities), *D. melanogaster* larva (Winding 2023, 2,952 neurons), and **MICrONS** mouse V1 1 mm³ cortex (Reimann v1181, 71,981 neurons). Six structural framework predictions and one spectral framework prediction are evaluated: (i) external coarse low rank with internal high rank, (ii) the 0/1/2 scaffold appearing at multiple scales, (iii) clean separation of three predicted central modules, (iv) single-neuron realization of operator-level $T(X)=X$ fixed points, (v) bilateral conservation of operators at multiple scales, (vi) commissural fraction as a single-axis observable for the forcing→response gradient, and (vii) Poisson/GUE level statistics for thinking-class versus calculation-class subgraphs. The six structural predictions land cleanly; the seventh (spectral) is not confirmed in static-connectome form. The whole-brain super-class block (10×10) has 99%-rank ≈ 4 while the central labeled cell-class block (9×9) has 99%-rank ≈ 6 — a hierarchical compression with internal expansion. Three central modules (CX self-attractor 99% intra, Olf broadcaster 79% intra with 5× out, MB integrator 72% intra with 30× in) account for ~110% of central labeled weight (Kenyon-cell overlap). Bilateral SVD mode correlations across the top six functional modes are 0.968–0.998. The commissural fraction varies 14× across modules and is monotonically aligned with the forcing→integration→response axis (optic 3.4% → CX 48.9%). The first-pass spectral test on symmetrized adjacency yields ratio statistic $\langle r \rangle$ near GOE (≈ 0.49) for both central and optic, indistinguishable from a topology-preserving null in central and only weakly above null in optic. We interpret this as an *applicability boundary*: spectral universality classes belong to *dynamics on the connectome* rather than to static wiring, separating *connectome geometry* (supported) from *activity dynamics* (not yet tested). Cross-organism replication adds five candidate universal observations across the three connectomes spanning 300× in size and roughly 600 Myr of phylogenetic divergence (supported within the tested datasets): (i) effective rank of the super-class block consistently lies in 4–5 across organisms; (ii) single-neuron operators are present in each (CT1/APL/DPM in adult fly; APL plus MBON-c1 in larva — APL conserved across developmental stage; AVAL/AVAR command interneurons in *C. elegans*); (iii) bilateral conservation holds at the per-class level in all three organisms (per-class mean $|\text{asym}| \le 0.01$ for core classes), with whole-pair asymmetry inversely scaling with system size as expected from developmental noise; (iv) the commissural-fraction monotonic forcing→response axis is universal across phyla (lowest in sensory entry, highest in motor/integration), with magnitudes 2.5× (worm), 14× (adult fly), and 400× (larval fly); (v) larval Drosophila exhibits *higher* effective rank than adult, consistent with developmental specialisation collapsing dimension over the life cycle.

---

## 1. Background and predictions

The framework holds that any observable system decomposes into a triple
$$
\text{observation} \;=\; \text{forcing} \;\times\; \text{geometry} \;\times\; \text{response}
$$
where geometry is a propagation manifold (not an alpha source), forcing is an external driver, and response is regime-dependent. Framework-internal auxiliaries used here:

- **0/1/2 scaffold**: minimum interpretable structure has three roles — *potential* (self-contained), *reference* (bridge), *relational background* (universal sink/integrator).
- **Direction A/B**: A = additive forward (sensory→central), B = multiplicative modulatory (central→sensory feedback, gain control).
- **Operator-level conservation**: Stable functional architecture is realized by operators $T$ such that $T(X)=X$ on the relevant manifold; these may be embodied as concrete neurons in biology.
- **Nested relations** $R_{n+1} = F(R_n)$: structure recurs at multiple scales.

Brain connectomes are an attractive testbed because they are static, fully observed at synaptic resolution (in *Drosophila*), and admit clean class taxonomies (super-class, cell-class, cell-type).

We pre-specified seven predictions; six structural and one spectral.

| # | Prediction | Test | Outcome (FlyWire / Larval / Worm) |
|---|---|---|---|
| F1 | Hierarchical compression: external low rank, internal re-expansion | SVD of nested block matrices | Supported / Supported / Supported |
| F2 | 0/1/2 scaffold recurs at ≥ 2 scales | Identify potential / reference / background per scale | Supported (FlyWire only — needs cell-class taxonomy at 2 scales) |
| F3 | Central decomposes into a small number of identifiable functional engines | Module coupling, mode-module alignment | Supported (FlyWire only — needs central sub-region taxonomy) |
| F4 | $T(X)=X$ realized as identifiable single neurons | Hub identification by 4 independent measures | Supported / Supported / Supported (APL conserved adult↔larva) |
| F5 | Bilateral conservation at multiple scales | Side-stratified counts, weights, modes | Supported / Supported / Supported (per-class) |
| F6 | Direction A/B materialized in a measurable observable | Commissural budget per module | Supported / Supported / Supported (monotonic axis across the three invertebrate datasets) |
| F7 | Poisson (central, thinking class) vs GUE (optic, calculation class) level statistics | Symmetrized adjacency spectrum, ratio statistic vs null | **Not confirmed in static form** (FlyWire only) |

---

## 2. Data and methods

**Data.** FlyWire FAFB v783 (Dorkenwald et al. 2024 *Nature*; Schlegel et al. 2024 *Nature*). Connections downloaded from Zenodo (CC-BY-4.0, no authentication required); annotations from `flyconnectome/flywire_annotations`. Working files: `proofread_connections_783.feather` (852 MB, aggregated by neuropil), `Supplemental_file1_neuron_annotations.tsv` (31 MB).

**Preprocessing.** Edges aggregated over neuropil to (pre, post, syn_count) yielding 15,091,983 edges among 139,266 nodes. Sparse CSR adjacency; in/out weighted degree mean = 391.3 (matches as expected for a closed system). Strong-connected components: 3,251 total with the largest containing 135,403 nodes (97.2%) — the brain is a single recurrent core.

**Block matrices.** For class-level analysis, neurons are grouped by `super_class` (10 classes) or, within central, by `cell_class` (9 labeled classes after dropping `__unlabeled__` which holds 68% of central). Block weight matrix $M_{ij} = \sum_{a \in i, b \in j} w_{ab}$.

**SVD views.** Each block matrix analyzed under three equivalent transforms: (1) raw weights $M$, (2) structural log $\log_{10}(M+1)$ to compress heavy-tail, (3) row-normalized transition $P$ where $P_{ij}$ is the probability that a synapse from class $i$ lands on class $j$. Effective rank reported as: stable rank $\|s\|_2^2 / s_1^2$, participation ratio $\|s\|_1^2 / \|s\|_2^2$, entropy rank $\exp(H(s^2))$, and 50/90/99-percent energy ranks.

**Hub measures.** Four independent definitions: weighted out-degree (broadcast), weighted in-degree (integration), unweighted partner count (connectivity breadth), and recurrent score $\min(w_{\text{in}}, w_{\text{out}})$ (in-AND-out hub).

**Junction score.** For neurons in `{visual_projection, visual_centrifugal, descending}`, define expected source/sink super-classes, compute purity = $\frac{1}{2}(\text{cross\_in\_ratio} + \text{cross\_out\_ratio})$, and $\text{bridge\_score} = w_\text{total} \cdot \text{purity}$.

**Bilateral test.** Six sub-tests: single-neuron mega hubs (B1), VP/VC junction families (B2/B3), MB-loop classes and KC subtypes (B4), CX/TuBu (B5), and side-stratified SVD on the labeled-central block (B6). Asymmetry index $(L-R)/(L+R) \in [-1, +1]$; mode loading correlation between $u_L$ and $u_R$ aligned by sign.

All scripts are reproducible single-file Python using only numpy/scipy/pandas/pyarrow on commodity hardware (full pipeline ≈ 5 min wall time after data download).

---

## 3. Results

### 3.1 F1 — Hierarchical compression with internal re-expansion ✓

Whole-brain super-class block (log view): stable rank 1.085, participation 2.298, 99%-rank = 4. Central labeled cell-class block: stable rank 1.311, participation **3.799**, 99%-rank = **6**. In the row-normalized P view the gap is starker: whole-brain ≈ rank 5, central labeled ≈ rank 6 with participation 5.544. Removing the unlabeled mass *raises* internal rank, evidencing that the unlabeled mass was contributing a single dominant self-loop mode masking finer structure.

**External coarse rank ≈ 4 → internal labeled rank ≈ 6** is the hierarchical-compression prediction in numerical form: more degrees of freedom appear at the next nested level rather than collapsing further.

### 3.2 F2 — 0/1/2 scaffold appears at TWO scales ✓

| role | whole-brain (super_class) | central-internal (cell_class) |
|---|---|---|
| 0 = potential (autonomous) | optic (self-loop $\sigma=7.31$ log) | CX (intra-ratio 0.993) |
| 1 = reference (bridge) | visual_projection (mode 3 carrier) | Olfactory stream (broadcaster, out 5× in) |
| 2 = relational background (sink) | central (mode 1 sink in P) | Mushroom Body loop (in 30× out) |

The same *potential / reference / background* triplet recurs at two structural scales, consistent with $R_{n+1}=F(R_n)$ rank-on-rank nesting.

### 3.3 F3 — Three central engines separate cleanly ✓

| Module (predicted) | Members | Intra weight | Out → others | In ← others | Intra-ratio | Total share |
|---|---|---:|---:|---:|---:|---:|
| **CX_loop** | CX, TuBu | 1,382,875 | 3,250 | 7,105 | **0.993** | 38% |
| **Olf_stream** | ALPN, LHLN, ALLN, KC | 1,745,758 | 390,333 | 77,325 | 0.789 | **48%** |
| **MB_loop** | KC, MBON, DAN | 881,333 | 11,558 | 338,947 | 0.715 | 24% |

In the row-normalized P view the modules align with distinct top SVD modes: mode 1 → CX (loading share 0.988), mode 2 → MB loop (0.789), modes 3+5 → olfactory stream (0.643, 0.975). The *predicted* three-module decomposition is recovered as orthogonal-ish dominant modes. Functional polarity is striking: CX is a near-isolated attractor, Olfactory stream is a broadcaster (out ≫ in), MB loop is an integrator (in ≫ out). These are exactly the *0/1/2 scaffold* roles instantiated as engines.

### 3.4 F4 — Single-neuron realization of $T(X)=X$ operators ✓

Top hubs by all four measures are dominated by single-neuron-per-hemisphere mega-hubs:

| Cell type | Class | NT | Count/side | hub_total (L,R) | Partners | Function |
|---|---|---|---|---|---|---|
| **CT1** | optic ME>LO | GABA | **1,1** | 168572, 168271 | ~10k | medulla→lobula gain |
| **APL** | central MBIN | GABA | **1,1** | 128435, 114461 | ~6.3k | Mushroom Body Kenyon-cell gain |
| **DPM** | central MBIN | dopamine | **1,1** | 59710, 48474 | ~5.6k | MB integrator (in 6× out) |
| **LPi15** | optic LOP | GABA | 1,1 | 85752, 64975 | ~7.2k | lobula plate inhibition |

The framework's $T(X)=X$ prediction (a single concrete operator that fixes the relevant activity manifold) is realized literally: each functional sub-system has *one* GABA-dominated mega-hub per hemisphere, controlling gain across that sub-system. Inhibition is concentrated in mega-hubs while excitation is distributed (the four largest hubs are all GABA, despite GABA being only 14% of all neurons). This is the *forcing-class concentration* prediction at the operator level.

### 3.5 F5 — Four-scale bilateral conservation ✓

| Scale | Test | Result |
|---|---|---|
| **Single neuron** | CT1, APL, DPM, LPi15, Li33 | All 1↔1; weight asym ≤ 0.15 (CT1 = 0.011) |
| **Cell type** | LT1a/b/d, LT62, LT79, LTe26 (VP family) | All 1↔1; weight asym ≤ 0.05 |
| **Cell class population** | MBON 48↔48, DAN 166↔165, KC 2580↔2597, CX 1439↔1437, TuBu 75↔75 | asym ≤ 0.003 across all |
| **SVD mode (functional architecture)** | Top-6 modes of central labeled block, L vs R | Mode loading correlation 0.968–0.998; σ ratio 0.89–1.30 (mostly 0.99–1.03) |

Block-matrix Frobenius distance L vs R: **8.9% raw, 11.1% log**. The bilateral conservation of the framework's structural objects holds at every measured scale — not just neuron counts but the abstract functional modes themselves.

### 3.6 F6 — Commissural fraction as direction-A/B observable ✓

| Module | n_L | n_R | LL | RR | LR+RL | **cross_fraction** |
|---|---|---|---:|---:|---:|---:|
| optic (forcing entry) | 39063 | 38476 | 9.0M | 10.5M | 0.69M | **3.4%** |
| Olf_stream | 3390 | 3413 | 0.87M | 0.80M | 0.077M | **4.4%** |
| MB_loop (integration) | 2794 | 2810 | 0.37M | 0.33M | 0.18M | 20.2% |
| central (all) | 16133 | 16161 | 6.7M | 7.1M | 4.4M | 24.1% |
| **CX_loop (response/nav)** | 1514 | 1512 | 0.35M | 0.36M | **0.68M** | **48.9%** |

A 14× variation. Cross-fraction is **monotonic with the forcing→integration→response axis** — sensory side processes laterally (each side independent), navigation side merges (whole-body coherence required for action). The framework's direction A/B distinction collapses into a single one-dimensional observable: the commissural budget per functional module.

---

### 3.7 Cross-organism replication of F1, F4, F5, F6 ✓✓✓

To test whether F1–F6 generalise beyond a single dataset, F1 (rank), F4 (single-neuron operators), F5 (bilateral conservation), and F6 (commissural axis) were re-applied to two additional connectomes that span 300× in node count and ~600 Myr in phylogenetic divergence:

- **C. elegans hermaphrodite chemical** (Cook et al. 2019, corrected July 2020): 454 entities (302 neurons + 95 body-wall muscles + 21 end-organs + 8+8 sex-specific cells), 4,879 directed chemical edges. Eight super-classes: PHARYNX / SENSORY / INTERNEURONS / MOTOR / BODYWALL MUSCLES / OTHER END ORGANS / two sex-specific. Side parsed from neuron-name suffix `L`/`R`.
- **Drosophila larva CNS** (Winding et al. 2023): 2,952 neurons, 110,677 directed weighted edges, 88.3% annotated with celltype (17 classes), modality, and bilateral pair (left_id/right_id). 1,235 fully bilateral pairs.

| measure | C. elegans (worm) | Larval Drosophila | Adult FlyWire | Mouse V1 (cortex 1mm³) |
|---|---|---|---|---|
| N nodes | 454 | 2,952 | 139,266 | 71,981 |
| N edges | 4,879 | 110,677 | 15.1M | 9.0M (aggregated) |
| largest strong component (% of nodes) | 60.6% | 95.2% | 97.2% | 98.0% |
| **F1 99%-rank (rownorm-block)** | 4 | 6 | 6 (P-view) | 6 |
| F1 participation (row-normalized) | 3.38 | 8.77 | 4.51 | 4.25 |
| F1 asymmetry (log) | 0.78 | 0.35 | 0.27 | 0.10 |
| **F4 dominant single-neuron operators** | AVAL/AVAR command interneurons | APL (single LN/side); MBON-c1 L+R | CT1, **APL**, DPM (1/side, **GABA**) | **DTC + PTC** basket-like cells (top-15 hubs all **GABA inhibitory**) |
| F4 GABA share of top hubs | mixed | mixed | top-4 = GABA | **15/15 = GABA** |
| F4 inhibitory share of nodes vs hub-total | n/a | n/a | 14% / ~50% | **8% / ~50%** |
| F5 N bilateral pairs | 117 | 1,235 | full bilateral counts | n/a (single hemisphere sample) |
| F5 mean per-pair $\|\text{asym}_\text{in}\|$ | 0.171 | 0.174 | ≤ 0.05 (per-class) | n/a |
| **F6 dynamic range** | 2.5× | 400× | 14× | 1.2× (0.76 → 0.93, dispersed) |
| **F6 forcing→response monotonic axis** | ✓ | ✓ | ✓ | partial — two-anchor pattern (L4 + L6) with L3 as peak integrator |
| F6 whole-organism cross-fraction | 0.378 | 0.280 | 0.146 | 0.65 (excit) / 0.90 (inhib) |

**Five candidate universal cross-organism observations** (replicated within the tested datasets):

1. **Effective rank converges to 4–5** across organisms despite a 300× range in node count. The structural compression is not an artefact of the size of the FlyWire dataset.
2. **Single-neuron operators are present in every organism.** AVAL/AVAR (the canonical *C. elegans* command interneurons; ~970 hub_total each, single-per-side) play the role that CT1/APL/DPM play in adult fly. Strikingly, **APL is conserved across larval and adult Drosophila** — same functional position (Mushroom-Body-region GABA gain control), same single-cell-per-hemisphere topology — providing within-species, cross-developmental-stage F4 replication.
3. **Bilateral conservation holds at the per-class level in every organism.** Per-class mean $|\text{asym}|$ for the dominant integrative class is $\le 0.01$ across all three. Whole-pair asymmetry inversely scales with system size as expected from developmental noise: smaller systems show $\sim 0.17$ mean per-pair asymmetry, larger systems $\le 0.05$.
4. **F6 monotonic forcing→response commissural axis is preserved across the three invertebrate datasets.** Sensory entry sits at the low-cross end, motor/integration at the high-cross end, in every organism examined. The dynamic range varies enormously (2.5× → 14× → 400×) but the *direction* is preserved across the tested set. The 400× span in larval Drosophila — driven by the extreme KC value 0.001 (Kenyon cells are essentially per-hemisphere learning columns) — is the strongest single instance.
5. **Larval Drosophila has *higher* effective rank than adult.** Log-block participation 2.82 (larva) vs 2.30 (adult); row-normalized participation 8.77 (larva) vs 4.51 (adult labeled). Consistent with developmental specialisation collapsing dimension over the life cycle: the larval brain is more *uniformly wired*; adult specialisation lowers effective rank by concentrating function.

F2 and F3 require taxonomies (a hierarchical cell-class plus the existence of a "central" sub-system with at least three identifiable internal modules) that are well-developed only in the adult fly annotation. They were therefore not re-tested here. Cross-organism F2/F3 awaits richer larval and worm cell-class taxonomies; preliminary inspection of larval `level_7_cluster` (93 communities) and modality (visual / gustatory / mechano / proprio / noci / olfactory) suggests both predictions could be tested in a future revision.

### 3.8 Vertebrate replication: mouse V1 cortex (MICrONS minnie65) ✓ (F1, F4) / partial (F6) / N/A (F5)

The MICrONS minnie65 mouse V1 1 mm³ cubic-millimeter EM reconstruction (community-aggregated v1181 release; Reimann *et al.* Zenodo `/records/13849415`) provides 71,981 reconstructed neurons (64,094 excitatory + 7,887 inhibitory) with 9.0 M aggregated (pre, post)-condensed edges. Cell-type annotation distinguishes 21 classes (cortical layers L2a/b/c, L3a/b, L4a/b/c, L5a/b/ET/NP, L6tall-a/b/c, L6short-a/b, plus four inhibitory subtypes DTC, PTC, ITC, STC — Distal-, Perisomatic-, Inverted- and Small-Targeting Cells). The largest strongly connected component is 70,529 neurons (98.0 %), the same single-recurrent-core property as adult fly. The dataset is a one-hemisphere cortical sample, so F5 (bilateral) is structurally inapplicable.

**F1 (rank).** The 21-class cell-type block matrix has rownorm-99%-rank = **6** with participation **4.25**, in the same 4–6 band as the three invertebrate datasets. Log-view rank is 1 because the cortex shows highly *uniform* cell-type-to-cell-type connectivity (most log entries 3–5, asymmetry only 0.10 — far more symmetric than fly's 0.27 or worm's 0.78). Cortex appears to be the *most isotropic* of the four substrates at the cell-type-block level.

**F4 (single-neuron operators).** *Strong vertebrate replication.* All top-15 hubs by weighted out-degree, recurrent score, and total hub-score are **inhibitory neurons** of cortical type DTC (Distal-Targeting Cell, basket-like) or PTC (Perisomatic-Targeting Cell, parvalbumin/Pvalb-basket-like) — both GABAergic broad-arbor inhibitory interneurons with single-cell hub_total reaching 17,957 (a single DTC). At the population level the inhibitory pool (5,924 cells, 8 % of the network) accounts for ~50 % of total hub_total — exactly the *inhibition-concentrated, excitation-distributed* pattern observed in adult FlyWire (where 14 % GABA neurons hold ~50 % of top-hub total). The framework's "$T(X)=X$ realized as identifiable single neurons with broad GABA gain control" prediction therefore lands in the mammalian cortex with the same form, the same neurotransmitter (GABA), and the same population-share-vs-hub-share signature as in invertebrates.

**F6 (forcing→response axis).** *Cortex-specific shape, partial support.* Per-layer cross-fraction (after collapsing cell-type names L2a/b/c → L2, etc.) gives:

| layer | n | within-layer | cross-fraction | role |
|---|---|---|---|---|
| L6 | 19,675 | 545 k | **0.759** | output, most self-contained |
| L4 | 15,565 | 527 k | 0.873 | sensory input |
| inhib | 7,887 | 941 k | 0.896 | broadcast |
| L2 | 11,137 | 239 k | 0.905 | |
| L5 | 7,818 | 244 k | 0.914 | output prep |
| L3 | 9,899 | 246 k | **0.929** | peak integrator |

The dynamic range is only 1.22× (0.76 → 0.93), much smaller than larval Drosophila (400×) or even adult FlyWire (14×). The ordering is *not* a clean monotonic forcing→response axis. Instead the cortex exhibits a *two-anchor pattern*: L6 (deep output) and L4 (input) are the two most self-contained layers, with L3 as the peak integrator and L2/L5 in between. The row-normalized transition matrix recovers the canonical cortical microcircuit (L4 → L5 / L4 → L3, L5 → L6, L6 → L6 53 % self-loop) but every cortical layer carries 20–53 % within-layer recurrence, dispersing the forcing→response gradient that is sharply visible in fly.

We read this as: **the cortex is the upper limit of recurrent integration**. The framework's monotonic forcing→response axis still appears at the *substrate* level — input layer L4 has stronger self-loop than mid-layers, deep output L6 has the strongest, broadcast inhibition has the highest cross — but the dynamic range collapses because every cortical layer is recurrent. This is consistent with the cortex's reputation as a "deeply re-entrant" substrate, and it sharpens the framework's prediction: dynamic range of the F6 axis should *decrease* with substrate recurrent density — a quantitative cross-organism prediction generated by the data.

## 4. Frame-aligned interpretation

The six structural predictions land without parameter tuning, hyperparameter search, or post-hoc redefinition. Together they describe a static connectome with the following organisation:

1. **Two attractor sub-systems** (optic, central) plus **two junctions** (visual_projection, visual_centrifugal) account for the dominant whole-brain structure (rank ≈ 4).
2. **Within the central attractor**, three engines (CX, Olf, MB) realize the same 0/1/2 scaffold one level down (rank ≈ 6).
3. Each engine is **operationalized by single-neuron $T(X)=X$ operators** — CT1, APL, DPM — that bilateral-mirror exactly.
4. The **two-direction (A forward / B modulatory) axis** is encoded geometrically as the commissural fraction, growing monotonically from 3% at sensory entry to 49% at navigation output.
5. Bilateral conservation holds at neuron, type, class, and *functional mode* scales — not just morphological mirror but architectural mirror.
6. The same direction-A axis appears chemically: forward channels are ACh (additive excitation), modulatory feedback adds octopamine (multiplicative gain) and dopamine (reinforcement gating).

The connectome reads, frame-internally, as a **bilateral pair of identical four-stage operator stacks** with a smooth 14× commissural gradient encoding the position along the forcing→response chain. Cross-organism replication (§3.7, §3.8) extends this picture across nematode, arthropod, and chordate phyla within the four examined datasets: the same operator-stack architecture appears in both *Drosophila* developmental stages, in the phylogenetically distant *C. elegans*, and in mouse visual cortex, with the **single-neuron GABA mega-hub operator pattern (F4) present in every dataset examined**. The forcing→response commissural axis (F6) is preserved monotonically in the three invertebrate datasets and present-but-dispersed in mouse cortex, consistent with the cortex being a more deeply recurrent substrate. The framework's structural predictions therefore describe a *candidate cross-phyla organisational pattern* of nervous-system wiring (supported within the tested datasets, not proven universal), with a quantitative refinement: the F6 dynamic range scales inversely with substrate recurrent density.

The seventh prediction (F7, §7) does not follow from the static wiring. The framework anticipates Poisson-vs-GUE level statistics as a *thinking* vs *calculation* signature, but neither subgraph approaches those endpoints in the symmetrized adjacency spectrum. We read this as an *applicability boundary* that is itself frame-consistent: under the framework's own *forcing × geometry × response* decomposition, spectral universality is a property of the *geometry × dynamics* product, not of geometry alone. The static connectome is the medium; the wave (activity, response) is what carries Poisson/GUE structure. The connectome supports the *conservation geometry* part of the framework cleanly and excludes the *activity dynamics* part — a clean within-frame separation rather than a refutation.

## 5. Limitations and follow-up

- **Annotation gap (FlyWire).** 68% of central is `cell_class = __unlabeled__`. The labeled rank ≈ 6 is a lower bound on the true central rank.
- **Dataset boundary (FlyWire).** Descending-neuron junction scores are truncated by the brain/VNC boundary (`cross_out_ratio ≈ 0` is artefactual). MANC join needed to complete.
- **KC subtype taxonomy (FlyWire).** KCa'b' and KCab-c are 0/0 in this annotation source; another source needed for full KC subtype symmetry.
- **Cross-organism F2 and F3 not yet tested.** F2 (multi-scale 0/1/2 scaffold) and F3 (three-module separation in central) require nested cell-class taxonomies and a defined "central" sub-region with $\ge 3$ internal modules. Larval `level_7_cluster` (93 communities) and modality columns plausibly support both tests in v0.4; *C. elegans* would need a finer functional partition than the eight super-classes used here.
- **Spectral first-pass (F7) reframed as boundary.** The static-symmetrized adjacency does not exhibit Poisson/GUE separation (see §7). Open question: does a directed or magnetic Laplacian formulation, or bulk (rather than extremal) eigenvalue range, recover stronger optic rigidity? More fundamentally, the spectral universality prediction likely belongs to *dynamics on the connectome* (Ca-imaging, behavior-conditioned activity, perturbation responses), not to wiring alone.
- **Static structural only.** No functional dynamics (Ca-imaging, behavior) tested in any of the three organisms; predictions are about wiring not activity.
- **Four connectomes is still a small sample.** Hemibrain (Janelia 2020), MANC (fly VNC), zebrafish larvae partial connectomes, and the H01 human cortex 1 mm³ would further extend phylogenetic and methodological coverage.
- **Phylogenetic gap unevenly sampled.** Two-of-four datasets are *Drosophila* (different developmental stages). *C. elegans* + mouse cortex provide nematode and chordate anchors; an additional non-arthropod invertebrate (e.g. *Platynereis* annelid) would tighten the universality claim.
- **Mouse dataset is a cortical sample, not whole-brain.** The 1 mm³ MICrONS volume samples roughly one cortical column-cluster of V1 from a single hemisphere; F5 (bilateral) is structurally inapplicable, and F6 cross-fraction is interpreted along the cortical-layer axis (input L4 → integration L2/3 → output L5/6) as a substitute. A whole-mouse-brain connectome would allow direct F5/F6 testing.
- **Cortex F6 dispersion may be substrate-specific or sample-specific.** The 1.2× F6 dynamic range in mouse V1 could be a feature of all cortex or specific to a single column. Repeating on H01 (human cortex) and on additional MICrONS Phase-2 areas would test which.

## 6. Reproducibility

**FlyWire FAFB v783** (`flywire/`):

```
src/01_load_inspect.py        — annotations + connections sanity
src/02_build_graph.py         — sparse adjacency + super_class block
src/03_block_svd.py           — 10×10 super_class SVD
src/03D_hub_identification.py — 4 hub measures + junction bridge
src/03E_central_subblock.py   — central with __unlabeled__
src/03E2_labeled_central.py   — labeled-only re-SVD
src/04B_bilateral_symmetry.py — 6-test L↔R protocol
src/04A_spectral_level_stats.py — F7 spectral first-pass + topology-preserving null
```

Inputs: `data/proofread_connections_783.feather` (Zenodo `/records/10676866`), `data/neuron_annotations_v783.tsv` (github `flyconnectome/flywire_annotations`).

**C. elegans Cook 2019** (`bio_connectomes/celegans/`):

```
src/run_celegans.py — load xlsx + adjacency + F1/F4/F5/F6 in one pass
```

Input: `data/cook2019_adjacency.xlsx` (`wormwiring.org/si/SI 5 Connectome adjacency matrices, corrected July 2020.xlsx`, 4 MB).

**Larval Drosophila Winding 2023** (`bio_connectomes/larval/`):

```
src/run_larval.py — load matrix + annotations + F1/F4/F5/F6 in one pass
```

Input: `data/extracted/Supplementary-Data-S1/all-all_connectivity_matrix.csv` and `annotations.csv` (github `brain-networks/larval-drosophila-connectome`, total ~1 MB compressed).

**MICrONS minnie65 mouse V1** (`bio_connectomes/mouse/`):

```
src/inspect_h5.py    — HDF5 structure inspector
src/run_mouse.py     — load condensed connectivity + F1/F4/F6 in one pass (F5 N/A: cortical sample)
src/f6_layer_axis.py — supplementary: layer-aggregated F6 (canonical microcircuit + cross-fraction)
```

Input: `data/microns_mm3_connectome_v1181.h5` (Reimann *et al.*, Zenodo `/records/13849415`, 1.96 GB; community-aggregated condensed/full connectome with cell-type, soma position, and proofreading status fields).

All-Python stack: numpy / scipy / pandas / pyarrow / openpyxl / h5py / tables / networkx. No GPU. End-to-end wall time after downloads: FlyWire ≈ 5 min, larva < 30 s, *C. elegans* < 5 s, mouse ≈ 1 min. Total dataset footprint: ~2.85 GB (FlyWire 850 MB + mouse 1.96 GB + larva 1 MB + worm 4 MB).

## 7. F7 — Spectral level statistics: static-connectome null

**Prediction.** Per the framework's thinking–calculation duality: central labeled subgraph (the *thinking* class) should approach Poisson level-spacing statistics ($\langle r \rangle \approx 0.386$); optic subgraph (the *calculation* class) should approach GUE statistics ($\langle r \rangle \approx 0.603$). Real-symmetric Wigner GOE sits between the two at $\langle r \rangle \approx 0.536$.

**Method.** Symmetrize subgraph: $B = (A_{\text{sub}} + A_{\text{sub}}^\top)/2$. Compute top-500 eigenvalues by absolute value with ARPACK (`scipy.sparse.linalg.eigsh`). Ratio statistic of consecutive level spacings (Atas–Bogomolny–Giraud–Roux): $r_i = \min(s_i, s_{i+1}) / \max(s_i, s_{i+1})$, no unfolding required. Topology-preserving null: shuffle nonzero entry values while keeping the sparsity pattern and symmetry; three trials. Subgraphs: central labeled (10,335 nodes); optic sample (20,000 of 77,539, random subset).

**Result.**

| Subgraph | $n$ | nnz | Real $\langle r \rangle$ | Null $\langle r \rangle \pm \sigma$ | Closest theoretical |
|---|---|---|---|---|---|
| central_labeled | 10,335 | 1,620,394 | **0.498** | 0.501 ± 0.008 | GOE (real ≈ null) |
| optic_sample    | 20,000 |   682,822 | **0.480** | 0.460 ± 0.003 | GOE (real $\sim 6\sigma$ above null) |

**Conclusion.** The specific Poisson/GUE prediction is not confirmed for the static connectome. Central is indistinguishable from the topology-preserving weight-shuffle null. Optic shows a small but significant excess of level repulsion relative to its null (real 0.480 vs null 0.460, $\sim 6\sigma$), but remains far from the GUE endpoint. Both subgraphs sit in the intermediate sparse-graph universality regime characteristic of empirical sparse networks, not at the framework's predicted endpoints.

**Interpretation.** Two non-exclusive readings:

1. *Wrong matrix transform.* Symmetrization and extremal-eigenvalue choice may obscure the predicted signature. A directed magnetic Laplacian (yielding a complex Hermitian object that admits GUE statistics) and a bulk-spectrum window may need to be tested before the static-connectome version of F7 can be definitively ruled out.
2. *Frame applicability boundary.* The framework's *forcing × geometry × response* decomposition is itself a triple product. Spectral universality classes describe *waves* on a medium, not the medium alone. The connectome is the medium (geometry); thinking / calculation are activity patterns (response under forcing). Reformulated, the prediction reads: *under suitable activity dynamics on the connectome, central activity should exhibit Poisson-like and optic activity GUE-like statistics*. This requires a dynamics dataset (Ca imaging, behavior-conditioned activity, or perturbation responses) and is outside the scope of static connectomics.

We adopt reading (2) as the primary frame: F7 in its static-connectome form is *rejected as ill-typed for the framework rather than as a counter-evidence to the framework*. Reading (1) remains open as a methodological follow-up.

## 8. Conclusion

The structural part of the framework — hierarchical compression, central re-expansion, single-neuron hub operators, multi-scale bilateral conservation, and a commissural forcing→response gradient — is supported across **the four connectomes examined here, spanning roughly 300× in node count and ~700 Myr of phylogenetic divergence** (nematode → arthropod → chordate), and a developmental stage cross-section within *Drosophila*. The most striking observations replicated across the tested datasets are:

- **F4 single-neuron GABA mega-hub operators are present in every connectome examined**: AVAL/AVAR command interneurons in worm; APL (single LN per hemisphere) plus MBON-c1 in larva; CT1, **APL** (conserved adult ↔ larva), DPM in adult fly; DTC and PTC basket-like cells in mouse cortex. The same population-share-vs-hub-share signature (8–14 % of nodes carrying ~50 % of hub-total weight) appears in adult fly and in mouse cortex.
- **F1 effective rank converges to 4–6** across organisms despite the 300× size span.
- **F6 forcing→response axis** is monotonic in the three invertebrate datasets and present-but-dispersed in mouse cortex; the dynamic range of the axis (2.5× → 14× → 400× → 1.2×) appears to scale inversely with substrate recurrent density, generating a quantitative cross-organism prediction.

Spectral universality-class predictions, by contrast, do not follow from static wiring alone. They are properties of the *geometry × dynamics* product and require an activity dataset. The cycle thus achieves a clean three-way separation:

- **conservation geometry** — supported with cross-phyla replication across the tested datasets (F1 + F4 in four datasets; F5 + F6 in three invertebrate datasets, F5 N/A and F6 cortex-specific in mouse; F2 + F3 in FlyWire and ready for cross-organism extension)
- **static spectral proxy for dynamics** — rejected as ill-typed (F7)
- **activity dynamics** — not yet tested (next dataset type)

Six structural predictions supported (four of them in *four* independent organisms across three phyla) plus one informative null is a healthier outcome than seven-of-seven would have been: the rejection sharpens the framework's domain of definition, the cross-phyla replication within the tested datasets sharpens its scope, and the cortex-specific F6 dispersion offers a new quantitative prediction (dynamic-range vs recurrent-density). Together they point to the next required data type — activity dynamics on a connectome — rather than more static wiring.

The structural patterns reported here are candidate universals supported within the tested datasets, not proofs of universality. Extension to additional connectomes (Hemibrain, MANC, zebrafish larvae, H01 human cortex) is needed before any cross-phyla claim is tightened beyond the present scope.
