# Claim Scope

**Purpose**: Consolidate, in one place, the scope-and-disclaimers statements that apply across this repository. Read this before interpreting any specific document.

---

## §1 Overall stance

This repository contains **operational reading rules and reproducible structural experiments**, not proofs of mathematical conjectures or new physical theorems.

Where a result identifies a closed-form expression, a numerical match, a structural correspondence between domains, or a cross-organism replication, the framing is consistently:

- "Within the tested range / examined datasets" rather than "universal".
- "Reading rule" or "classification tool" rather than "theorem".
- "Candidate pattern" rather than "established law".
- "Operator-level analogy" or "structural correspondence" rather than "identity".

---

## §2 What is claimed

### Across the repository

- **A layer-by-layer reading rule** organising number-theoretic, quantum-theoretic, and information-theoretic objects into a recursion $R_{n+1} = F(R_n)$ with a three-direction backbone (A / B / I bridge).
- **A periodic prediction** that famous open problems sit at $L_n + L_{n+1}$ layer interfaces. The prediction is the *placement*, not a solution.
- **A scope-discrimination discipline**: identifying when a cross-domain analogy holds at the structural-articulation level, when it holds at the operator level, and when it fails altogether.

### In the NTQI manuscript (`papers/ntqi/`)

- Six structural identifications between Holevo-side observables of the uniform Dirichlet-character ensemble and classical analytic-number-theory objects (Hurwitz zeta values, generalized Stieltjes constants, Hurwitz zero radius, Darboux exponent, Lambert W asymptotic), verified within the tested range $q \in \{3, \ldots, 15\}$ and numerically up to $q = 1000$ for the large-$q$ asymptotic.
- A literal multi-mode bosonic phase-thermal realization of the same ensemble.
- A 5-way identity rewriting the rank gap as combinatorial / quantum-information / number-theoretic / per-class / thermodynamic quantities.
- A closed-form Pretty Good Measurement transition kernel and a quantitative saturation gap to the Holevo bound.

### In the crystal result (`results/crystal/`)

- Identification of $n_{\text{centering}}$ as the correct scalar conductor among seven candidates ($R^2 = 0.9485$ vs. $\le 0.82$ for alternatives) for the absence-fraction observable across the 230 crystallographic space groups.
- Validation of the universal $1 - 1/n$ centering formula across all 230 SGs.
- A finite-resolution codimension decomposition with two-term fit $R^2 \ge 0.99997$.

### In the connectomes result (`results/connectomes/`)

- Six structural predictions supported on the FlyWire FAFB v783 adult fly connectome without parameter tuning.
- Four of the six structural predictions (F1, F4, F5, F6) replicated within three additional connectomes (*C. elegans* Cook 2019, *Drosophila* larva Winding 2023, MICrONS mouse V1).
- The spectral prediction (F7) **not** supported on static wiring — read as an applicability boundary, not a refutation, of the framework.

---

## §3 What is not claimed

### Number theory

- No progress toward the Riemann Hypothesis, the Generalized Riemann Hypothesis, the Birch and Swinnerton-Dyer Conjecture, the ABC Conjecture, Langlands functoriality, the geometric Langlands correspondence, or any other open problem in analytic or algebraic number theory.
- No new theorems about Riemann zeta, Hurwitz zeta, Dirichlet $L$-functions, or generalized Stieltjes constants beyond what is verified within explicit tested ranges.

### Quantum theory and quantum information

- No HSW-style block-coding capacity theorem for arithmetic ensembles. The NTQI construction is a *source*, not a *channel*.
- No Gaussian-channel reduction. The per-prime states are phase-thermal pure states, not Glauber coherent states or Gaussian mixed states.
- No operator-, Choi-, or diamond-norm-level equivalence between the adelic $L^2$ space and Hilbert–Schmidt $L^2$ on $M_d(\mathbb{C})$.
- No $C^*$-algebraic, GNS-representation, KMS-state-classification, Type III factor, or Galois-automorphism-level construction. The connection to the Bost–Connes / Connes 1999 literature is at the level of **state-space and partition-function structure only**.
- No resolution of the measurement problem, the quantum-classical boundary, the Yang–Mills mass gap, or the black-hole information paradox. The layer-Gödel periodicity prediction places these as structural features at specific layer interfaces; it does not solve them.

### Crystallography

- No new theorems in crystallography or group theory. The group-theoretic content underlying the absence-fraction formula (centering extinction, glide / screw codimension, Wyckoff position analysis) is classical.
- The contribution is the **identification of the correct conductor** (matched-scope constraint count) and the **codimension decomposition** as a reading rule, not the structure-factor formalism itself.

### Connectomes

- No claim of universality beyond the four examined datasets. The structural patterns reported are candidate cross-phyla regularities supported within the tested set, not proofs of universality.
- The spectral prediction (Poisson vs GUE level statistics) is **not** supported on static connectomes. We read this as an applicability boundary indicating that spectral universality is a property of *geometry × dynamics*, not geometry alone. Activity dynamics on a connectome remain untested in this repository.
- No claim that single-neuron GABA mega-hubs are the unique architectural realization of operator-level fixed points — only that they are present in every connectome examined.

### Information theory and bridges

- No proof of the Shannon coding theorem, the HSW capacity theorem, the Ryu–Takayanagi formula, or any other foundational result in information theory.
- The I-side bridge layer table articulates canonical bridge content per NT/Q layer pair as a reading rule. It does not pick a canonical universal bridge channel; bridge placement is a Pareto-frontier choice between compute cost and precision constraint.

---

## §4 Methodological discipline

The following discipline is applied throughout:

1. **Layer pinning**: when comparing two objects, pin the layer pair $(L_n, L_{n+1})$ at which the comparison is made, and the operator level (Kraus, generator, Choi, diamond, etc.) at which the claim holds.
2. **Direction tagging**: A direction (NT, discrete → continuous), B direction (Q, continuous → discrete), or I bridge. Cross-direction identity claims require an explicit bridge operator.
3. **Frozen-snapshot caveat**: a result verified within a tested range $q \in \{3, \ldots, 15\}$, on $N$ datasets, or at a given resolution, is *conjectured* outside that range and labelled accordingly.
4. **Failure documentation**: failures (e.g. the spectral F7 prediction on static connectomes; the absence of a Gaussian-channel reduction of the NTQI ensemble) are recorded as applicability boundaries with the same prominence as successes.
5. **Source / channel separation**: the NTQI ensemble is a *source*; bosonic Gaussian-channel theorems do not transfer.
6. **State-space vs. operator-algebra separation**: structural correspondences at the state-space and partition-function level are recorded as such; they do not promote to $C^*$-algebraic, KMS, or spectral-triple statements.

---

## §5 What kind of object this repository is

Closer to *research notes and reproducible structural experiments* than to *peer-reviewed publications*. The NTQI manuscript is at the level of external-review-ready but has not been submitted. The framework documents are structural articulations, not theorems. The results documents report empirical findings with explicit datasets, scripts, and applicability boundaries.

Refinements, contradictions, and replication attempts that pin the level of claim correctly are welcome.
