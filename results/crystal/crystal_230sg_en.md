# Crystal Absence Fraction across the 230 Space Groups

**Subtitle**: Universal centering formula, conductor identification, three-phase classification, and finite-resolution codimension decomposition.

This document records the crystal-side result of applying a *forcing × geometry × response* decomposition together with a *conductor* (constraint count under matched scope) to the absence-fraction observable across all 230 crystallographic space groups.

**Scripts**: `crystal_sigmaphi.py` (v1–v3), `crystal_230sg.py`, `crystal_delta_glide.py`, `crystal_t6_codim_precise.py`, `crystal_c8_sqrt_e.py`.

---

## §1 Core result: absence fraction

The **absence fraction** (the fraction of reflections $(h, k, l)$ with $|F(h, k, l)|^2 = 0$) is the correct crystal observable for this analysis.

### Universal centering formula (T1)

$$
\mathrm{abs}_{\text{centering}} = 1 - \frac{1}{n_{\text{centering}}}
$$

where $n_{\text{centering}} = |L / L'|$ is the number of lattice points per conventional cell.

| Centering | $n$ | abs (theory) | abs (measured) | Status |
|---|---|---|---|---|
| P | 1 | 0 % | 0.0 % | EXACT |
| A / B / C | 2 | 50 % | 49.7 % | EXACT |
| I | 2 | 50 % | 50.0 % | EXACT |
| R | 3 | 66.7 % | 70.0 % | CLOSE (+3.4 % from $c$-glide, see §4) |
| F | 4 | 75 % | 74.6 % | EXACT |

**Algebraic derivation**. Each centering translation $\mathbf{t}$ produces the interference factor $(1 + e^{2\pi i\, \mathbf{h} \cdot \mathbf{t}})$ in the structure factor $F(\mathbf{h})$. When $\mathbf{h} \cdot \mathbf{t}$ is half-integer, this factor vanishes (systematic absence). The fraction of absent reflections equals $(n - 1) / n = 1 - 1/n$.

### Centering coherence (T1 corollary)

The same interference factor determines the centering coherence constant:

$$
c_s^2 = \mathbb{E}[\cos^2(\pi\, \mathbf{h} \cdot \mathbf{t})] = \tfrac{1}{2}
$$

for any centering translation with half-integer component, following from the even/odd equipartition of integer $\mathbf{h}$.

---

## §2 Conductor identification

The crystal **conductor equals $n_{\text{centering}}$** — not the space-group order, not a count of constraints.

The key insight is **constraint scope**: centering operates globally (all reflections), while other symmetries operate locally. Only constraints of the same scope can be combined into a scalar conductor.

$R^2$ comparison across 7 candidate conductors against absence fraction across the 230 space groups:

| Conductor candidate | $R^2$ | $\alpha$ |
|---|---|---|
| **centering rank ($P = 0$, $I = 1$, $F = 2$)** | **0.9485** | $+0.606$ |
| Point-group order | 0.8174 | $+2.114$ |
| Space-group order | 0.7916 | $+1.116$ |
| centering rank + $n_{\text{non-symmorphic}}$ | 0.2994 | $+2.775$ |
| Mean Wyckoff multiplicity | 0.0370 | $+0.648$ |
| Max Wyckoff multiplicity | 0.0013 | $+0.108$ |
| Constraint count $N_{\text{constraint}}$ | 0.0000 | $-0.005$ |

**CsCl paradox**. The space group $Pm\bar{3}m$ has space-group order 48 (cubic) but 0 % absences, because its $P$ lattice has no centering. The naive constraint count gives $R^2 = 0.000$ — constraint **type and scope** matter, not number.

---

## §3 Three-phase classification

The 230 space groups partition by centering and (non-)symmorphism:

| Phase | Crystal condition | Count | Absence range |
|---|---|---|---|
| GAS | $P$ lattice, symmorphic | 37 | 0 % |
| LIQUID | $P$ + non-symmorphic, or $A$/$B$/$C$/$I$ | 170 | 0–50 % |
| SOLID | $R$ / $F$ lattice | 23 | 67–82 % |

### Centering distribution across the 230 space groups

- $P$ ($n = 1$): 149 space groups
- $A$ / $B$ / $C$ / $I$ ($n = 2$): 58 space groups
- $R$ ($n = 3$): 7 space groups
- $F$ ($n = 4$): 16 space groups

---

## §4 Finite-resolution corrections: codimension decomposition (T6)

At finite observation resolution $h_{\max}$, the total absence fraction decomposes as

$$
\mathrm{abs}(h) = \mathrm{abs}_{\text{centering}} + \frac{C_1}{h} + \frac{C_2}{h^2} + O(h^{-3})
$$

where the convergence rate is determined by the **codimension** of the extinction zone in reciprocal space:

| Symmetry element | Extinction zone dim. | codim | Convergence | Example |
|---|---|---|---|---|
| Centering (bulk) | 3 (all $hkl$) | 0 | $h$-independent (exact) | $\mathrm{abs} = 1 - 1/n$ |
| Glide plane | 2 (zonal, e.g. $h0l$) | 1 | $O(1/h)$ | $Pc$: $\alpha \to 0.96$ at $h = 20$–$32$ |
| Screw axis | 1 (axial, e.g. $00l$) | 2 | $O(1/h^2)$ | $P2_1$: $\alpha \to 1.94$ at $h = 20$–$32$ |
| Symmorphic | none | — | $\delta = 0$ exactly | all 73 symmorphic SGs |

### Verification across 230 space groups

- 73 symmorphic: $\delta = 0.000\,\%$ exactly.
- 157 non-symmorphic: $\delta = 0\,\%$ to $22.6\,\%$ (peak: $Pn\bar{3}n$, SG #222).
- Two-term fit: $R^2 = 0.99997$–$1.00000$.
- Running $\alpha$ converges monotonically to integer codimension.

### Structure-specific absences ($\delta_{\text{glide}} > 0$ without centering)

$P$-lattice crystals can have non-zero absences from $z + 1/2$ Wyckoff pairing:

| Crystal | SG | abs % | Mechanism |
|---|---|---|---|
| Graphite | $P6_3/mmc$ | 15.6 % | $l$-odd AND $h - k \equiv 0 \pmod 3$: 100 % absent |
| HCP Mg | $P6_3/mmc$ | 15.6 % | same as graphite |
| Wurtzite ZnS | $P6_3mc$ | 15.6 % | $l$-odd AND $h - k \equiv 0 \pmod 3$ |
| Rutile TiO₂ | $P4_2/mnm$ | 7.4 % | mixed $l$-parity conditions |

Effective centering multiplicity: $n_{\text{eff}} = 1 / (1 - \mathrm{abs})$.

- Graphite: $n_{\text{eff}} = 1.184$ (fractional — "partial centering").
- Rutile: $n_{\text{eff}} = 1.080$.

### Cross-term ratio $\rho_{\text{cross}} = |C_2 / C_1|$

Encodes entanglement between symmetry elements:

| System | $\rho_{\text{cross}}$ | Interpretation |
|---|---|---|
| $P2_1/c$ (1 glide) | 0.48 | $C_2 \approx C_1/2$, pure finite-size correction |
| $Pc$ (1 glide) | 0.79 | edge effects in triclinic |
| $R\bar{3}c$ (R + $c$-glide) | 1.19 | centering–glide entanglement amplifies $C_2$ |
| $Pnma$ ($n$ + $2_1$) | 0.63 | glide–screw interaction, moderate |
| $Pn\bar{3}n$ (3 × $n$-glide) | 1.30 | inclusion–exclusion from 3 intersecting planes |

### Centering–glide orthogonality hierarchy

- **Leading order ($C_1$)**: codimension determined purely by non-symmorphic type, independent of centering.
- **Subleading ($C_2$)**: centering × glide entanglement enters (lattice-geometry dependent).

This is a concrete two-layer structured-error decomposition.

---

## §5 Scaling law: sigmoid envelope

The crystal scaling envelope follows the form

$$
\mathrm{amp} = A \cdot \big(1 - \text{base}^{-c}\big)
$$

with $\text{base} = n_{\text{centering}}$ (integer, exact) and $A = 1$.

### Boltzmann codimension weight (T8)

$$
c_s^2 = \mathbb{E}[\cos^2(\pi\, \mathbf{h} \cdot \mathbf{t})] = \tfrac{1}{2}
$$

for any non-symmorphic element with half-integer translation. This is the same T1 mechanism applied to integer $\mathbf{h}$: $\mathbf{h} \cdot \mathbf{t}$ alternates between integer and half-integer with equal probability.

The constant $\sqrt{e}$ does **not** appear as a raw observable ratio in crystal data; it enters through the Boltzmann saddle structure of the generating function (see `crystal_c8_sqrt_e.py`).

---

## §6 β–amp coupling: Debye–Waller

Within crystallography, the Debye–Waller factor couples thermal disorder (β) and structure-factor amplitude (amp): thermal motion increases the coefficient of variation while decreasing the mean $|F|^2$. β and amp are different physical degrees of freedom, coupled through $\exp(-B |\mathbf{h}|^2)$. This is in contrast to systems where β and amp are different statistics of the same spectrum (and therefore independent).

Open: quantify $\mathrm{amp}(B)$ functional form.

---

## §7 Open questions

| ID | Question | Status |
|---|---|---|
| ~~OQ1~~ | ~~Is the sigmoid envelope $A, B$ derivable from first principles?~~ | **RESOLVED** (T8) |
| OQ2 | Does $\alpha = \mathrm{codim}_{\text{constraint}} / \dim_{\text{target}}$? | OPEN |
| ~~OQ6~~ | ~~230-SG $\delta_{\text{glide}}$ systematics?~~ | **RESOLVED** (T6) |
| ERR-C1 | Debye–Waller β–amp coupling functional form | OPEN |

---

## §8 Claim status

- The framework does **not** claim new crystallographic theorems; the underlying group-theoretic content (centering extinction, Wyckoff position analysis, codimension structure of glide / screw zones) is classical.
- The structural content of this document:
  - (a) Identification of $n_{\text{centering}}$ as the correct scalar conductor among 7 candidates ($R^2 = 0.9485$ vs. $\le 0.82$).
  - (b) Universal $1 - 1/n$ centering formula validated across all 230 space groups.
  - (c) Codimension decomposition (T6) of finite-resolution absence fraction, with two-term fit $R^2 \ge 0.99997$ across 230 SGs.
  - (d) Three-phase classification of the 230 SGs.
- The result reads as the **crystal projection** of a *forcing × geometry × response* + matched-scope-conductor reading rule; it is therefore reproducible on any system admitting an analogous decomposition.
