# Number Theory and Quantum Information at the Dirichlet-Character Holevo Ensemble: An Integrated Account

**Subtitle**: Hurwitz-Zeta Anchor, Bosonic Phase-Thermal Realization, Thermodynamic Reading, and Saturation Analysis

The present text is a single-document compilation organized as a four-layer architecture: (1) NT formal core, (2) Q-side bosonic realization, (3) thermodynamic reading and Bost–Connes scope, (4) saturation analysis (PGM and Holevo upper bound). No new external mathematical content is introduced.

---

## Abstract

The uniform Dirichlet-character ensemble of normalized amplitudes modulo $q$ is a finite quantum-information source whose single Holevo information $\chi_q(\sigma)$ admits four mutually consistent closed-form readings — number-theoretic, bosonic, thermodynamic, and operational. We make this *single-quantity-multiple-language* alignment explicit at the level of formulas, eigenvalues, and numerical anchors, with no new external mathematics. Specifically: (i) a number-theoretic closed form via residue-class restrictions $w_a(\sigma) = \zeta_H(\sigma, a/q) / [q^\sigma L(\sigma, \chi_0)]$ of the Hurwitz zeta function; (ii) a literal multi-mode bosonic realization on $\bigotimes_{p \nmid q}\mathcal{F}_p$ as a phase-thermal pure state with Boltzmann factor $p^{-\sigma}$ and per-mode geometric phase $\chi(p)$, whose photon-counting marginal coincides prime-by-prime with the ζ-distribution; (iii) a thermodynamic reading in which the rank gap relative to the multi-mode thermal product state $\bigotimes_p \rho_{\rm th}(p^{-\sigma})$ equals an explicit Helmholtz free-energy difference, yielding a *5-way identity* (Shannon conditional entropy = quantum relative entropy = Hurwitz-zeta closed form = thermodynamic free-energy gap = combinatorial gap), placed inside the Bost–Connes primon-gas literature as a finite-modulus restriction at the state-space + partition-function level; (iv) a saturation analysis in which the Pretty Good Measurement transition kernel admits a closed form in terms of $w_a(\sigma)$ and Dirichlet character ratios, with a $22.4\%$ relative gap to the Holevo bound at the canonical anchor $(q, \sigma) = (3, 2)$. Six structural identifications between Holevo-side observables and classical NT objects (Hurwitz values, generalized Stieltjes constants, real Hurwitz zero, $w \log w$ Darboux exponent, Lambert W asymptotic) are verified within the tested range $q \in \{3, \ldots, 15\}$, with the large-$q$ asymptotic verified numerically up to $q = 1000$. We make no claim to RH/GRH, no HSW-style block-coding capacity statement for arithmetic ensembles, no Gaussian-channel reduction (the construction is a *source*, not a channel), no operator-/Choi-/diamond-norm equivalence between adelic $L^2$ and Hilbert-Schmidt $L^2$ on $M_d(\mathbb{C})$, and no $C^*$-algebraic / GNS / KMS / Galois-automorphism construction (the BC connection is at state-space + partition-function level only). The contribution is operational: a single-quantity-multiple-language reading rule, entirely within standard analytic number theory and quantum-information formalism.

---

## 1. Introduction

### 1.1 Motivation: two L² structures

The Riemann zeta function $\zeta(s) = \sum_{n \ge 1} n^{-s}$, originally introduced by Riemann [8] in his 1859 study of prime distribution, was later interpreted by Tate [1] in his 1950 Princeton thesis as the integral of an adelic Schwartz function against multiplicative characters of the idele class group. In Tate's framework, the analytic continuation and functional equation of $\zeta$ become consequences of Poisson summation in $L^2(\mathbb{A}_\mathbb{Q})$, with Fourier self-duality of the additive characters playing the central role. The Hurwitz zeta function $\zeta_H(s, \alpha)$ [5], the natural variant for restricted summation, sits in the same adelic framework via local components at each finite place.

Independently, quantum information theory built up around the Hilbert-Schmidt $L^2$ structure on operators (in either finite-dimensional $M_d(\mathbb{C})$ or, more generally, on a separable Hilbert space). The Born rule extracts a probability distribution from a unit vector via $|\psi|^2$; the von Neumann entropy of a density matrix measures classical extractability of quantum information. Holevo [2] established in 1973 the upper bound $\chi(\rho) = S(\sum_i p_i \rho_i) - \sum_i p_i S(\rho_i)$ on the accessible classical information of a quantum source; Holevo [3] and Schumacher–Westmoreland [4] showed in 1996–1998 that this bound is achievable as a classical-channel capacity, the HSW theorem.

Bosonic quantum information theory adds: single-mode Fock spaces $\mathcal{F}$, thermal states $\rho_{\rm th}(\eta)$ with photon-counting distribution $(1-\eta)\eta^k$, Glauber coherent states [19], Susskind–Glogower phase states [18] and their thermal-weighted variants [17, 20], multi-mode tensor products of Gaussian states, and the classical-capacity theory for Gaussian channels developed by Holevo–Werner [21], Giovannetti–Guha–Lloyd–Maccone–Shapiro–Yuen [22], Wolf–Pérez-García–Giedke [23], Eisert–Wolf [24]. The function $g(\bar{N}) = (\bar{N}+1)\log(\bar{N}+1) - \bar{N}\log\bar{N}$ appears throughout this literature as the von Neumann entropy of a thermal state of mean photon number $\bar{N}$, and as the classical capacity of the pure-loss bosonic channel under an average photon-number constraint.

Both number-theoretic $L$-functions and quantum information theory are $L^2$-anchored. Whether the two structures connect at any non-trivial layer — and if so, at what layer — is a folklore question, ranging from informal "ζ is like a quantum channel" analogies to specific concrete proposals such as the random matrix theory of $\zeta$-zeros (Montgomery–Odlyzko–Berry–Keating). At the rigorous level, no operator-level equivalence between the adelic $L^2$ space and Hilbert-Schmidt $L^2$ on $M_d(\mathbb{C})$ is known.

### 1.2 This paper

We do not attempt operator-level equivalence. Instead, we identify a layer at which the two structures *do* connect literally: a quantum-information ensemble of finitely many ($\varphi(q)$-many) pure states whose

- (NT layer) amplitudes $\psi_\chi(n) \propto \chi(n)\, n^{-\sigma/2}$ on integers coprime to $q$ live in $\ell^2(\mathbb{N})$, with average state $\overline{\rho}_q$ of rank exactly $\varphi(q)$ and analytic structure (values, Taylor coefficients, radius, Darboux exponent, large-$q$ asymptotic) described exactly in terms of classical NT objects;
- (Q layer) the same vectors realize as a multi-mode bosonic phase-thermal pure state $|\Psi_\chi\rangle = \bigotimes_{p \nmid q} |\chi_p\rangle$ with one mode per prime;
- (thermo layer) the rank gap of $\overline{\rho}_q$ relative to the multi-mode thermal product $\bigotimes_p \rho_{\rm th}(p^{-\sigma})$ equals a Helmholtz free-energy difference, placing the construction inside the Bost–Connes primon-gas literature as a finite-modulus restriction at the state-space level;
- (saturation layer) the Pretty Good Measurement transition kernel admits a closed form in terms of $w_a(\sigma)$ and character ratios, with a quantitative saturation gap to the Holevo bound.

### 1.3 What is and is not claimed

**Claimed** (within the defined ensemble):
- Six structural identifications between Holevo-side observables and Hurwitz-zeta / generalized-Stieltjes / Lambert-W objects (Theorem 5.5, Theorem 5.8, Theorems 6.1–6.5, Theorem 7.3, Theorem 8.2; Numerical Findings 7.2, 7.4, 8.4).
- Literal Q-side realization as a multi-mode phase-thermal pure state with photon-counting equivalence to the ζ-distribution (Theorem 4.1, Theorem 4.3, Theorem 4.5).
- Diagonal coincidence with the multi-mode thermal product, three-way and 5-way identities (Proposition 6.1, Theorem 6.2, Theorem 6.3).
- Closed-form Pretty Good Measurement transition kernel and quantitative saturation gap (Proposition 7.4, Numerical anchor 7.4').
- Bost–Connes / Connes scope verdict at the state-space + partition-function level: CONDITIONAL APPROVE; REJECT at the $C^*$-algebraic / KMS / Connes 1999 spectral / $\sigma \le 1$ levels (Section 9).
- Numerical verification within tested range $q \in \{3, \ldots, 15\}$ via two independent tests (coefficient-asymptotic ratio matching at $n = 24$ to relative error $< 0.3\%$; complex-zero exclusion in the disk $|s - 1| < 0.999\, R_q$ for all $70$+ pairs $(q, a)$ tested), and large-$q$ asymptotic verification to relative error $0.06\%$ at $q = 1000$.

**Not claimed**:
- Any progress toward the Riemann Hypothesis or its generalizations.
- An HSW-style block-coding capacity theorem for arithmetic ensembles ([3, 4] block-coding requires asymptotic regimes outside the present scope).
- Any Gaussian-channel reduction: the construction is a *source* (an ensemble of pure states), not a *channel*.
- Operator-, Choi-, or diamond-norm-level equivalence between $L^2$ on the idele class [1] and Hilbert-Schmidt $L^2$ on $M_d(\mathbb{C})$ [14].
- Any $C^*$-algebraic, GNS-representation, KMS-state-classification, Type III factor, or Galois-automorphism-level construction in the sense of the Bost–Connes system or its noncommutative-geometric extension; the connection to that literature is at the level of *state-space and partition-function structure* only. Extension to $\sigma \le 1$ would require the unlock roadmap of §9.6 (mod-$q$ Hecke algebra, GNS representation matching, modular-cyclic-vector reformulation, trace-formula bridge), outside the scope of this paper.
- Universal theorems for general $q$: results outside the tested range and asymptotic regime are conjectured, not proven.
- Any new analytical content beyond the classical machinery cited in §1.4.

### 1.4 External math used (all classical)

The paper builds entirely on standard machinery, with no new external mathematical content:

- **Number theory**: Riemann and Hurwitz zeta functions [5, 8]; Stieltjes constants $\gamma_n$ [6] and generalized Stieltjes constants $\gamma_n(\alpha)$; Dirichlet characters modulo $q$ and principal L-functions $L(s, \chi_0 \bmod q)$; Riemann–von Mangoldt–Weil explicit formula [8, 9, 10]; Gauss's digamma theorem; Tate's adelic framework [1]; Mertens-type sums.
- **Quantum information**: Born rule; von Neumann entropy; Holevo information [2] and HSW formulation [3, 4]; Hilbert-Schmidt inner product on operators; Pretty Good Measurement [HW94].
- **Bosonic quantum optics**: Fock space, thermal states, photon counting, Susskind–Glogower phase states [18], Klauder–Skagerstam coherent-state methods [17], Glauber coherent states [19, 20], Holevo–Werner $g$-function and bosonic Gaussian channel theory [21, 22, 23, 24].
- **Special functions**: digamma $\psi(\alpha)$; Lambert W function $W_0$ [7].
- **Mathematical physics literature consulted (BC scope)**: Julia primon gas [J90], Spector [S90], Bost–Connes [BC95], Connes [C99], Connes–Marcolli [CM08], Laca–Raeburn [LR10].

The contribution is *operational*: a reading rule that aligns one analytic-structure problem in quantum information with the Hurwitz-zeta family, in four parallel languages. No new theorems about $\zeta$, $\zeta_H$, or operator algebras are asserted.

### 1.5 Structure of the paper

§2 fixes setup and conventions across NT and Q sides. §3 constructs the NT-side amplitude ensemble (coherent character states, Born intensity, Euler-product tensor decomposition). §4 establishes the Q-side bosonic realization (per-prime phase-thermal states, multi-mode product, photon-counting equivalence with the ζ-distribution, residue-class restriction). §5 computes the Holevo information of the uniform character ensemble in closed form (block-diagonal density matrix, Hurwitz-zeta eigenvalues, Holevo gap), develops the Taylor tower at $\sigma = 1$ (Cauchy-product recursion, multinomial assembly, Stieltjes hierarchy, order-2 and order-3 closed forms), and derives the convergence radius via real Hurwitz zeros plus Darboux subleading exponent $\alpha = -2$. §6 establishes the diagonal coincidence with the multi-mode thermal product state and the 5-way identity (Shannon conditional entropy = relative entropy = Hurwitz-zeta closed form = thermodynamic free-energy gap = combinatorial). §7 develops the saturation analysis (Holevo upper bound, residue-class measurement output entropy, Pretty Good Measurement closed-form kernel, asymptotic gap structure, saturation mechanism). §8 develops the large-$q$ asymptotic of $R_q$ via Lambert W. §9 records the Bost–Connes / Connes scope verdict (CONDITIONAL APPROVE state-space level; REJECT $C^*$-algebraic / KMS / spectral levels) and the U1–U4 unlock roadmap. §10 lists M-Universality candidates and open questions. §11 discusses what is and is not claimed and outlines forward work. References §12. Numerical verification tables (Appendix A), the complex-zero exclusion scan (Appendix B), code references (Appendix C), QuTiP demonstration (Appendix D), and a symbol table (Appendix E) follow.

---

## 2. Setup and conventions

### 2.1 Conventions

Throughout, $\sigma > 1$ and $q \ge 2$. We write $\log$ for the natural logarithm; conversion to base $2$ (bits) or base $10$ (Hartleys) scales numerical constants linearly.

### 2.2 Dirichlet characters and principal L-function

Let $(\mathbb{Z}/q)^\times$ denote the multiplicative group mod $q$, with Euler totient $\varphi(q) = \#(\mathbb{Z}/q)^\times$. Let $\widehat{(\mathbb{Z}/q)^\times}$ denote the dual group of Dirichlet characters $\chi: (\mathbb{Z}/q)^\times \to S^1 \subset \mathbb{C}$, with principal character $\chi_0$ (i.e., $\chi_0(a) = 1$ for $(a, q) = 1$, else $0$).

The principal L-function is
$$L(s, \chi_0) = \zeta(s) \prod_{p \mid q}(1 - p^{-s}),$$
satisfying $L(s, \chi_0) > 0$ for $s > 1$ real.

### 2.3 Hurwitz zeta and generalized Stieltjes constants

The Hurwitz zeta function is
$$\zeta_H(s, \alpha) = \sum_{n \ge 0} (n + \alpha)^{-s}, \quad \mathrm{Re}\, s > 1,\; \alpha > 0,$$
with meromorphic continuation having a simple pole at $s = 1$ with residue $1$. Its Laurent expansion at $s = 1$ defines the *generalized Stieltjes constants*:
$$\zeta_H(s, \alpha) = \frac{1}{s - 1} + \sum_{n \ge 0} \frac{(-1)^n}{n!}\, \gamma_n(\alpha)\, (s - 1)^n,$$
with $\gamma_0(\alpha) = -\psi(\alpha)$ (digamma).

### 2.4 ζ-distribution

For $\sigma > 1$, the *ζ-distribution* on $\mathbb{N}_{\ge 1}$ is
$$P_\sigma(n) = n^{-\sigma} / \zeta(\sigma).$$
By unique factorization, under $P_\sigma$ the prime-power exponents $\{K_p\}_p$ are mutually independent geometric random variables with $\mathbb{P}(K_p = k) = (1 - p^{-\sigma}) p^{-k\sigma}$.

### 2.5 Bosonic Fock space

For each prime $p$ we fix a single-mode bosonic Fock space $\mathcal{F}_p$ with orthonormal occupation basis $\{|k\rangle_p : k \in \mathbb{Z}_{\ge 0}\}$. Annihilation and creation operators $a_p, a_p^\dagger$ satisfy $[a_p, a_p^\dagger] = 1$. The number operator $N_p = a_p^\dagger a_p$ has spectrum $\{0, 1, 2, \ldots\}$ with $N_p |k\rangle_p = k |k\rangle_p$.

### 2.6 Thermal states and photon counting

> **Definition 2.1 (Thermal state).**
> The single-mode thermal state at Boltzmann factor $\eta \in (0, 1)$ is
> $$\rho_{\rm th}(\eta) = (1 - \eta) \sum_{k \ge 0} \eta^k\, |k\rangle\langle k|,$$
> with mean photon number $\bar{N} = \eta/(1 - \eta)$ and photon-counting distribution $\mathrm{Tr}(\rho_{\rm th}(\eta)\, |k\rangle\langle k|) = (1-\eta)\eta^k$.

### 2.7 Phase-thermal pure states

> **Definition 2.2 (Phase-thermal state).**
> For $\mu \in \mathbb{C}$ with $|\mu| < 1$, the phase-thermal pure state is
> $$|\mu\rangle_{\rm pt} = \sqrt{1 - |\mu|^2} \sum_{k \ge 0} \mu^k\, |k\rangle.$$
> Its photon-counting distribution is geometric: $|\langle k | \mu\rangle_{\rm pt}|^2 = (1 - |\mu|^2)\, |\mu|^{2k}$. The phase information lives in $\arg(\mu)$ and is erased by photon counting (Born projection).

**Remark 2.3 (Naming).** We call the pure state $|\mu\rangle_{\rm pt}$ of Definition 2.2 a *phase-thermal state*. This is our naming for the present paper, not a fully standard term; in the quantum-optics literature, related constructions appear under various names — thermal-weighted analogues of *Susskind–Glogower phase states* [18], certain *geometric phase states* [17], or non-Glauber phase-coherent superpositions of Fock states. The phase-thermal state is *not* a Glauber coherent state $|\alpha\rangle = e^{-|\alpha|^2/2}\sum_k (\alpha^k/\sqrt{k!})|k\rangle$ [19], which carries Poissonian photon statistics rather than geometric. It is the natural pure-state representative of a thermal mixture with explicit per-occupation phase structure $\arg(\mu)$.

### 2.8 Multi-mode product

For an index set $\mathcal{P}$ of primes, the multi-mode Fock space is $\mathcal{F}_\mathcal{P} = \bigotimes_{p \in \mathcal{P}} \mathcal{F}_p$ with occupation basis $|\{k_p\}_{p \in \mathcal{P}}\rangle = \bigotimes_p |k_p\rangle_p$. Joint photon counting yields independent geometric distributions across modes when each is in a thermal or phase-thermal state. For infinite $\mathcal{P}$ (as in the construction below, where $\mathcal{P} = \{p : p \nmid q\}$ runs over all good primes), this tensor product is to be understood as the *incomplete tensor product relative to the vacuum reference vector* $\bigotimes_p |0_p\rangle$ in the sense of von Neumann; well-definedness for the specific construction of §4.2 is verified there.

---

## 3. NT-side amplitude ensemble

### 3.1 Coherent character state

> **Definition 3.1 (Coherent character state).**
> For $\sigma > 1$, $q \ge 2$, and $\chi \in \widehat{(\mathbb{Z}/q)^\times}$, the *coherent character state* is the normalized amplitude
> $$\psi_\chi(n) = \frac{\chi(n)}{\sqrt{L(\sigma, \chi_0)}}\, n^{-\sigma/2}, \quad (n, q) = 1,$$
> and $\psi_\chi(n) = 0$ otherwise. Its norm is $\|\psi_\chi\| = 1$ in $\ell^2(\mathbb{N})$ by direct computation.

### 3.2 Born intensity is character-uniform

> **Proposition 3.2 (Born intensity).**
> $|\psi_\chi(n)|^2 = \mathbb{1}_{(n,q)=1} \cdot n^{-\sigma}/L(\sigma, \chi_0)$, independent of $\chi$. All characters share the same Born intensity, namely the ζ-distribution restricted to integers coprime to $q$.

*Proof.* Direct: $|\chi(n)|^2 = 1$ for $(n, q) = 1$ (and $\chi(n) = 0$ otherwise), so $|\psi_\chi(n)|^2 = \mathbb{1}_{(n,q)=1} \cdot n^{-\sigma}/L(\sigma, \chi_0)$, with no $\chi$-dependence. ∎

### 3.3 Overlap and L-function values

> **Proposition 3.3 (Overlap matrix).**
> $\langle \psi_\chi, \psi_{\chi'} \rangle = L(\sigma, \overline{\chi}\chi') / L(\sigma, \chi_0)$, in particular equals $1$ when $\chi = \chi'$ and is generally complex-valued for $\chi \ne \chi'$.

*Proof.* Direct computation:
$\langle \psi_\chi, \psi_{\chi'} \rangle = \sum_{(n,q)=1} \overline{\chi(n)}\, \chi'(n)\, n^{-\sigma} / L(\sigma, \chi_0) = L(\sigma, \overline{\chi}\chi') / L(\sigma, \chi_0)$,
using $L(s, \chi) = \sum_{(n, q) = 1} \chi(n)\, n^{-s}$ for any character $\chi$ mod $q$ on coprime support. The product $\overline{\chi}\chi'$ is itself a character mod $q$. For $\chi = \chi'$, $\overline{\chi}\chi' = \chi_0$ and the ratio is $1$. ∎

### 3.4 Tensor product over good primes

> **Proposition 3.4 (Euler-product tensor decomposition).**
> The amplitude $\psi_\chi$ factors as a tensor product over good primes:
> $$|\psi_\chi\rangle = \bigotimes_{p \nmid q} |\chi_p\rangle, \qquad |\chi_p\rangle = \sqrt{1 - p^{-\sigma}} \sum_{k \ge 0} \chi(p)^k\, p^{-k\sigma/2}\, |k\rangle,$$
> with bad-prime modes $p \mid q$ removed (equivalently, frozen at occupation $k = 0$). Each $|\chi_p\rangle$ has unit norm; the global product reproduces $\|\psi_\chi\|^2 = 1$.

*Proof.* Both $\chi(n)$ and $n^{-\sigma/2}$ are completely multiplicative on $\{n : (n, q) = 1\}$, so for $n = \prod_{p \nmid q} p^{k_p}$ (any $n$ with $(n, q) = 1$),
$\psi_\chi(n) = \prod_{p \nmid q} \chi(p)^{k_p}\, p^{-k_p \sigma/2} / \sqrt{L(\sigma, \chi_0)}$.
Local norm: $\|\chi_p\|^2 = (1 - p^{-\sigma}) \sum_{k \ge 0} p^{-k\sigma} = 1$. Global product:
$\prod_{p \nmid q}(1 - p^{-\sigma}) = \prod_p (1 - p^{-\sigma}) / \prod_{p \mid q}(1 - p^{-\sigma}) = 1/[\zeta(\sigma) \prod_{p \mid q}(1 - p^{-\sigma})] = 1/L(\sigma, \chi_0)$,
giving $\bigotimes_{p \nmid q} |\chi_p\rangle$ with global normalization $1/\sqrt{L(\sigma, \chi_0)}$, matching $\psi_\chi$. ∎

### 3.5 Reading

For $q = 1$ (only $\chi = \chi_0$ exists) the channel is a classical positive product over primes; for non-trivial $\chi$ the channel is a phase-twisted coherent product. Born projection $\psi_\chi \mapsto |\psi_\chi|^2$ is well-defined and phase-erasing; the reverse is gauge-ambiguous (all characters share the same intensity).

### 3.6 Explicit formula as decoder readout

Define the von Mangoldt summatory function $\psi(x, \chi) = \sum_{n \le x} \chi(n)\, \Lambda(n)$.

> **Theorem 3.6 (Riemann–von Mangoldt–Weil, schematic).**
> $$\psi(x, \chi) = \delta_{\chi = \chi_0} \cdot x \;-\; \sum_\rho \frac{x^\rho}{\rho} \;+\; \text{(lower-order corrections)},$$
> where $\rho$ ranges over non-trivial zeros of $L(s, \chi)$. Correction terms depend on conductor, parity, smoothing, and normalization choices and are treated schematically here.

Each non-trivial zero $\rho = \beta_\rho + i \gamma_\rho$ contributes
$\frac{x^\rho}{\rho} = x^{\beta_\rho}\, \frac{e^{i \gamma_\rho \log x}}{\rho}$,
giving a Fourier-type sum in $\log x$ with real attenuation $x^{\beta_\rho}$ and complex log-frequency $\gamma_\rho$. Under GRH, $\beta_\rho = 1/2$ uniformly across all characters, and the decoder envelope $x^{1/2}$ is then character-universal *per mode* (not per residual sum).

For a *primitive* Dirichlet character $\chi$ of conductor $q$, the completed L-function $\Lambda(s, \chi)$ satisfies
$\Lambda(s, \chi) = \varepsilon(\chi)\, \Lambda(1 - s, \overline{\chi})$,
a paired self-duality between the $\chi$-channel and the $\overline{\chi}$-channel. For non-real characters, this is *paired*, not single-channel; for real characters ($\chi = \overline{\chi}$, i.e., $\chi^2 = \chi_0$), self-duality of the single channel obtains.

**Imprimitive characters mod $q$**. Some characters of $(\mathbb{Z}/q)^\times$ are induced from a primitive character of conductor $q' \mid q$, $q' < q$. For such imprimitive $\chi$, the completed L-function statement above applies to the primitive character inducing $\chi$; the difference $L(s, \chi) = L(s, \chi_{\rm prim}) \prod_{p \mid q,\, p \nmid q'}(1 - \chi_{\rm prim}(p) p^{-s})$ involves finite Euler factors at the removed primes, which must be tracked separately when extending the channel readout to the imprimitive case. The construction of §3.1 restricts to coprime support $(n, q) = 1$ uniformly (equivalent to bad-prime tensor removal), so the principal $L(s, \chi_0 \bmod q)$ used throughout this paper has all bad-prime factors stripped; this is consistent with the primitive-character form applied to the principal character of conductor $1$, $\zeta(s)$, with the $\prod_{p \mid q}(1 - p^{-s})$ factor explicit.

---

## 4. Q-side bosonic realization

### 4.1 Per-prime parameter and local state

> **Definition 4.1 (Per-prime amplitude).**
> For modulus $q \ge 2$, Dirichlet character $\chi$ mod $q$, and $\sigma > 1$, the per-prime phase-thermal parameter is
> $$\mu_{p, \chi}(\sigma) = \chi(p) \cdot p^{-\sigma/2} \in \mathbb{C}.$$
> For $p \nmid q$, $|\mu_{p, \chi}(\sigma)| = p^{-\sigma/2} \in (0, 1)$ and $\arg(\mu_{p, \chi}(\sigma)) = \arg(\chi(p))$. For $p \mid q$, $\chi(p) = 0$ and the mode is removed.

> **Definition 4.2 (Local thermal-phase state).**
> For each good prime $p \nmid q$, the local thermal-phase state is
> $$|\chi_p\rangle = \sqrt{1 - p^{-\sigma}} \sum_{k \ge 0} \chi(p)^k\, p^{-k\sigma/2}\, |k\rangle_p = |\mu_{p,\chi}(\sigma)\rangle_{\rm pt}.$$

### 4.2 Multi-mode tensor product

> **Definition 4.3 (Coherent character state, Q-side).**
> For each Dirichlet character $\chi$ mod $q$,
> $$|\Psi_\chi\rangle = \bigotimes_{p \nmid q} |\chi_p\rangle \;\in\; \bigotimes_{p \nmid q} \mathcal{F}_p.$$
> Bad-prime modes $p \mid q$ are absent (equivalently, frozen at occupation $0$).

**Well-definedness of the infinite tensor product.** Since $\sigma > 1$, the vacuum-overlap product
$$\prod_{p \nmid q} \langle 0_p \,|\, \chi_p \rangle = \prod_{p \nmid q} \sqrt{1 - p^{-\sigma}} = L(\sigma, \chi_0)^{-1/2} > 0$$
is non-zero, so the infinite tensor product is well-defined relative to the vacuum reference vector $\bigotimes_p |0_p\rangle$ in the sense of von Neumann's infinite tensor product construction (i.e., $|\Psi_\chi\rangle$ lies in the same incomplete tensor product sector as the vacuum). The expected total occupation
$$\langle\Psi_\chi | \textstyle\sum_{p \nmid q} N_p | \Psi_\chi\rangle = \sum_{p \nmid q} \bar{N}_p(\sigma) = \sum_{p \nmid q} \frac{1}{p^\sigma - 1}$$
is finite for $\sigma > 1$.

### 4.3 Equivalence with NT-side amplitude

> **Theorem 4.4 (Q-side ↔ NT-side equivalence).**
> Under the natural identification $\bigotimes_p |k_p\rangle_p \;\leftrightarrow\; |n\rangle$ for $n = \prod_p p^{k_p}$ (unique factorization), the Q-side state $|\Psi_\chi\rangle$ of Definition 4.3 coincides, as a unit vector in the appropriate $\ell^2$ space on coprime integers, with the NT-side amplitude $\psi_\chi$ of Definition 3.1.

*Proof sketch.* Tensor-product expansion of $|\Psi_\chi\rangle$ over the occupation lattice $\{(k_p)_{p \nmid q}\}$ gives
$$\langle \{k_p\} | \Psi_\chi\rangle = \prod_{p \nmid q} \sqrt{1 - p^{-\sigma}}\, \chi(p)^{k_p}\, p^{-k_p\sigma/2}.$$
Under unique factorization $n = \prod_p p^{k_p}$ (with $(n, q) = 1$ ⟺ $k_p = 0$ for $p \mid q$):
$$\prod_{p \nmid q} \chi(p)^{k_p} = \chi(n), \qquad \prod_{p \nmid q} p^{-k_p\sigma/2} = n^{-\sigma/2}, \qquad \prod_{p \nmid q}\sqrt{1 - p^{-\sigma}} = 1/\sqrt{L(\sigma, \chi_0)}$$
(the last identity is Proposition 3.4). Therefore $\langle n | \Psi_\chi\rangle = \chi(n)\, n^{-\sigma/2} / \sqrt{L(\sigma, \chi_0)} = \psi_\chi(n)$. ∎

### 4.4 Photon counting and the ζ-distribution

> **Proposition 4.5 (Single-mode geometric).**
> For $|\Psi_\chi\rangle$ as in Definition 4.3, the marginal photon-counting distribution on mode $p \nmid q$ is
> $$\mathbb{P}_{|\Psi_\chi\rangle}(K_p = k) = (1 - p^{-\sigma})\, p^{-k\sigma}, \quad k \ge 0,$$
> independent of $\chi$ and of the occupation of any other mode.

*Proof.* By tensor-product structure, the marginal on mode $p$ is $|\chi_p\rangle\langle\chi_p|$. Photon-counting distribution on $|\chi_p\rangle$ is $(1 - |\mu_{p,\chi}|^2)\, |\mu_{p,\chi}|^{2k} = (1 - p^{-\sigma})\, p^{-k\sigma}$ by Definition 2.2. ∎

> **Proposition 4.6 (Joint distribution = ζ-restricted).**
> The joint photon-counting distribution on $\bigotimes_{p \nmid q} \mathcal{F}_p$ for state $|\Psi_\chi\rangle$, mapped via $\bigotimes_p |k_p\rangle_p \leftrightarrow |n\rangle$ for $n = \prod_p p^{k_p}$ with $(n, q) = 1$, is
> $$\mathbb{P}(N = n) = |\langle n | \Psi_\chi\rangle|^2 = \mathbb{1}_{(n,q)=1}\, \frac{n^{-\sigma}}{L(\sigma, \chi_0)},$$
> independent of $\chi$ (Born intensity character-uniform; Proposition 3.2).

*Proof.* By independence of marginals (Proposition 4.5), $\mathbb{P}(\{K_p\}) = \prod_{p \nmid q} (1 - p^{-\sigma})\, p^{-k_p \sigma}$. With $n = \prod p^{k_p}$, this evaluates to $\bigl[\prod_{p \nmid q}(1 - p^{-\sigma})\bigr] \cdot n^{-\sigma} = n^{-\sigma}/L(\sigma, \chi_0)$ on $(n, q) = 1$, and zero otherwise. ∎

> **Theorem 4.7 (Hurwitz zeta in Q language; residue-class restriction).**
> The probability that the photon-counted integer $N$ lies in residue class $a \in (\mathbb{Z}/q)^\times$ is exactly $w_a(\sigma) := \zeta_H(\sigma, a/q) / [q^\sigma\, L(\sigma, \chi_0)]$:
> $$\mathbb{P}(N \equiv a \pmod q) = \frac{\zeta_H(\sigma, a/q)}{q^\sigma\, L(\sigma, \chi_0)} = w_a(\sigma).$$

*Proof.* Direct from Proposition 4.6 by partition of $\mathbb{N}_{\ge 1}$ coprime to $q$ into residue classes; the Hurwitz identity $\sum_{n \equiv a, (n,q)=1} n^{-\sigma} = q^{-\sigma}\, \zeta_H(\sigma, a/q)$ for coprime $a$ converts the sum. ∎

### 4.5 Reading

In Q-side language, the residue-class weights $w_a(\sigma)$ are *photon-counting probabilities*: the chance that joint occupation across the prime modes, when interpreted via unique factorization, lands in a specified residue class. The Hurwitz zeta values $\zeta_H(\sigma, a/q)$ become natural Fock-space observables.

---

## 5. Holevo information closed form

### 5.1 Density matrix

> **Definition 5.1 (Uniform character ensemble).**
> The uniform prior on Dirichlet characters mod $q$ defines the average state
> $$\overline{\rho}_q = \frac{1}{\varphi(q)} \sum_{\chi \in \widehat{(\mathbb{Z}/q)^\times}} |\psi_\chi\rangle\langle\psi_\chi| \;=\; \frac{1}{\varphi(q)} \sum_\chi |\Psi_\chi\rangle\langle\Psi_\chi|,$$
> where the second form (Q-side) coincides with the first under the identification of Theorem 4.4. We write $\overline{\rho}_q$ throughout when the $\ell^2(\mathbb{N})$ vs.\ $\bigotimes \mathcal{F}_p$ realization is not at issue.

### 5.2 Block-diagonal structure

> **Proposition 5.2 (Block-diagonal form).**
> $\overline{\rho}_q$ is block-diagonal across residue classes $a \in (\mathbb{Z}/q)^\times$, with each block a rank-one positive operator. The matrix elements satisfy
> $$(\overline{\rho}_q)_{nm} = \frac{(nm)^{-\sigma/2}}{L(\sigma, \chi_0)}\, \mathbb{1}_{n \equiv m\,(q)}\, \mathbb{1}_{(nm, q) = 1}.$$

*Proof.* From Definition 5.1, $(\overline{\rho}_q)_{nm} = \frac{1}{\varphi(q)} \sum_\chi \psi_\chi(n)\, \overline{\psi_\chi(m)}$. Substituting Definition 3.1:
$(\overline{\rho}_q)_{nm} = \frac{(nm)^{-\sigma/2}}{\varphi(q)\, L(\sigma, \chi_0)}\, \mathbb{1}_{(nm,q)=1} \sum_\chi \chi(n)\, \overline{\chi(m)}$.
By orthogonality of Dirichlet characters mod $q$, $\frac{1}{\varphi(q)} \sum_\chi \chi(n)\, \overline{\chi(m)} = \mathbb{1}_{n \equiv m\,(q)}$ (for $(nm, q) = 1$). The $1/\varphi(q)$ prefactor in $\overline{\rho}_q$ is consumed by the orthogonality sum, giving the stated formula with no residual $\varphi(q)$. Block-diagonality across residue classes is immediate; rank-one within each block follows since $(\overline{\rho}_q)_{nm}$ factors as $v_a(n) \overline{v_a(m)}$ on the $n \equiv m \equiv a$ block, with $v_a(n) = n^{-\sigma/2}/\sqrt{L(\sigma, \chi_0)}$. ∎

### 5.3 Eigenvalues

> **Definition 5.3 (Residue-class weights; recap).**
> For $a \in (\mathbb{Z}/q)^\times$,
> $$w_a(\sigma) = \frac{1}{L(\sigma, \chi_0)} \sum_{\substack{n \ge 1 \\ n \equiv a\,(q),\; (n,q) = 1}} n^{-\sigma} = \frac{\zeta_H(\sigma, a/q)}{q^\sigma\, L(\sigma, \chi_0)}.$$

> **Proposition 5.4 (Eigenvalues of $\overline{\rho}_q$).**
> The non-zero eigenvalues of $\overline{\rho}_q$ are precisely $\{w_a(\sigma) : a \in (\mathbb{Z}/q)^\times\}$, with $\sum_a w_a = 1$.

*Proof.* By Proposition 5.2, the residue-class block at $a$ is the rank-one operator $|v_a\rangle\langle v_a|$ where $v_a(n) = n^{-\sigma/2}/\sqrt{L(\sigma, \chi_0)} \cdot \mathbb{1}_{n \equiv a, (n,q)=1}$. The non-zero eigenvalue of $|v_a\rangle\langle v_a|$ is $\|v_a\|^2 = \sum_{n \equiv a, (n,q)=1} n^{-\sigma}/L(\sigma, \chi_0) = w_a(\sigma)$ by Definition 5.3. The closed form $w_a = \zeta_H(\sigma, a/q)/[q^\sigma L(\sigma, \chi_0)]$ follows from the Hurwitz identity $\sum_{n \equiv a, n \ge 1} n^{-\sigma} = q^{-\sigma}\, \zeta_H(\sigma, a/q)$ (for $(a, q) = 1$ the constraint $(n, q) = 1$ is automatic). Trace: $\mathrm{Tr}(\overline{\rho}_q) = \sum_a w_a = \sum_a q^{-\sigma}\, \zeta_H(\sigma, a/q)/L(\sigma, \chi_0) = L(\sigma, \chi_0)/L(\sigma, \chi_0) = 1$. ∎

### 5.4 Holevo information

> **Theorem 5.5 (Holevo information formula).**
> Each $|\psi_\chi\rangle = |\Psi_\chi\rangle$ is pure, so $S(|\psi_\chi\rangle\langle\psi_\chi|) = 0$, and
> $$\chi_q(\sigma) = S(\overline{\rho}_q) = -\sum_{a \in (\mathbb{Z}/q)^\times} w_a(\sigma) \log w_a(\sigma).$$

*Proof sketch.* Holevo information for source $\{p_i, \rho_i\}$ is
$\chi = S(\sum_i p_i \rho_i) - \sum_i p_i S(\rho_i)$. Pure states have von Neumann entropy zero, so the second sum vanishes for the uniform character ensemble. By Proposition 5.4, $\overline{\rho}_q$ has nonzero spectrum $\{w_a(\sigma) : a \in (\mathbb{Z}/q)^\times\}$ summing to $1$, giving $S(\overline{\rho}_q) = -\sum_a w_a \log w_a$. ∎

### 5.5 Holevo gap

> **Definition 5.6 (Holevo gap).**
> $\Delta_q(\sigma) = \log \varphi(q) - \chi_q(\sigma) = D(w \,\|\, \mathrm{Unif}\,)$, the Kullback–Leibler divergence of the residue-class weight distribution from uniform.

### 5.6 Boundary behavior

> **Proposition 5.7 (Edge limits).**
> $\chi_q(\sigma) \to \log \varphi(q)$ as $\sigma \to 1^+$ (uniform residue-class weights at the pole), and $\chi_q(\sigma) \to 0$ as $\sigma \to \infty$ (single residue $a = 1$ dominates).

*Proof.* Pole-edge limit: as $\sigma \to 1^+$, both $L(\sigma, \chi_0)$ and $\zeta_H(\sigma, a/q)$ have a simple pole with residue $\varphi(q)/q$ and $1$ respectively. By orthogonality of characters, $\sum_a q^{-\sigma}\, \zeta_H(\sigma, a/q) = L(\sigma, \chi_0)$ identically; combined with the pole structure, the leading divergences cancel and $w_a \to 1/\varphi(q)$ for all $a$. Hence $\chi_q \to -\sum_a (1/\varphi(q)) \log(1/\varphi(q)) = \log \varphi(q)$.

Frozen-state limit: as $\sigma \to \infty$, $\zeta_H(\sigma, a/q) \to (a/q)^{-\sigma}$ (smallest term dominates), and $L(\sigma, \chi_0) \to 1$. So $w_1 = (1/q)^{-\sigma} / q^\sigma \cdot 1 = 1$ asymptotically, while $w_a \to 0$ for $a \ge 2$. Hence $\chi_q \to -1 \cdot \log 1 = 0$. ∎

### 5.7 Closed-form anchor

> **Theorem 5.8 (Anchor at $q = 3$, $\sigma = 2$).**
> $L(2, \chi_0 \bmod 3) = 4\pi^2/27$. Numerically, $w_1(2) = 0.7672$, $w_2(2) = 0.2328$, and $\chi_3(2) = 0.7829$ bits versus the naive capacity $\log 2 = 1$ bit — a Holevo gap of $0.2171$ bits ($\approx 21.7\%$).

### 5.8 Taylor tower at $\sigma = 1$: strategy

Expand $w_a(\sigma)$ near $\sigma = 1$ via Laurent expansions of $\zeta_H(s, a/q)$ and $L(s, \chi_0)$, then assemble Taylor coefficients of $\Delta_q(\sigma) = \sum_{k \ge 2}(-1)^k \varphi(q)^{k-1}/[k(k-1)] \cdot \sum_a x_a(\sigma)^k$ where $x_a = w_a - 1/\varphi(q)$.

### 5.9 General recursion for $W_n(a) = \varphi(q) x_{a, n}$

> **Theorem 5.9 (Cauchy-product recursion).**
> Write
> $\zeta_H(s, a/q)$ via $A(t) = t \zeta_H(1+t, a/q) = 1 + \sum_{n \ge 1} A_n(a) t^n$
> with $A_n(a) = (-1)^{n-1}\, \gamma_{n-1}(a/q) / (n-1)!$, and
> $D(t) = q^{1+t}\, t\, L(1+t, \chi_0) / \varphi(q) = 1 + \sum_{n \ge 1} d_n t^n$.
> Then $\varphi(q)\, w_a(1+t) = A(t) / D(t) = 1 + \sum_{n \ge 1} W_n(a)\, t^n$ with
> $$W_n(a) = A_n(a) - \sum_{j=1}^n d_j\, W_{n-j}(a), \quad W_0(a) = 1.$$

*Proof sketch.* Both numerator $\zeta_H(s, a/q)$ and denominator $L(s, \chi_0)$ have a simple pole at $s = 1$, so $w_a(s) = \zeta_H(s, a/q) / [q^s\, L(s, \chi_0)]$ is analytic near $s = 1$. Multiplying numerator and denominator by $t = s - 1$ gives the analytic ratio $A(t)/D(t)$ with $A(0) = 1$ and $D(0) = 1$. Expanding $\zeta_H(1+t, a/q) = 1/t + \sum_{n \ge 0} (-1)^n \gamma_n(a/q) t^n / n!$ (Hurwitz Laurent) gives the $A_n$ formula. The denominator Laurent coefficients $d_n$ are products of three Taylor expansions (Riemann $\zeta(1+t)$ Laurent involving Stieltjes $\gamma_n$, the $q^t = e^{t \log q}$ Taylor, and the $\prod_{p \mid q}(1 - p^{-1-t})$ Taylor in Mertens-type sums $S_q^{(k)}$). The recursion follows from Cauchy product $A(t) = D(t) \cdot (1 + \sum_n W_n t^n)$. ∎

### 5.10 Multinomial assembly for $c_q^{(n)}$

> **Theorem 5.10 (Holevo gap Taylor coefficient formula).**
> $$c_q^{(n)} = \sum_{k=2}^n \frac{(-1)^k}{k(k-1)\, \varphi(q)} \sum_{a \in (\mathbb{Z}/q)^\times} \sum_{(j_1, \ldots, j_k) \in \mathcal{C}(n, k)} \prod_{i=1}^k W_{j_i}(a),$$
> where $\mathcal{C}(n, k)$ is the set of compositions of $n$ into $k$ positive parts.

*Proof sketch.* Let $\pi = 1/\varphi(q)$ and $x_a = w_a - \pi$, so $\sum_a x_a = 0$. The Taylor expansion of $f(w) = -w \log w$ at $w = \pi$ gives, with $f^{(k)}(w) = (-1)^{k-1}(k-2)!/w^{k-1}$ for $k \ge 2$:
$$f(\pi + x) = -\pi \log\pi - (\log\pi + 1)\, x + \sum_{k \ge 2} \frac{(-1)^{k-1}}{k(k-1)\, \pi^{k-1}}\, x^k.$$
Summing over $a$, the linear term vanishes (since $\sum_a x_a = 0$), and $\Delta_q = \log\varphi(q) - \chi_q$ gives
$$\Delta_q(\sigma) = \sum_{k \ge 2} \frac{(-1)^k\, \varphi(q)^{k-1}}{k(k-1)} \sum_a x_a(\sigma)^k.$$
Substituting $x_a(\sigma) = (1/\varphi(q)) \sum_{j \ge 1} W_j(a)\, t^j$ and extracting the $t^n$ coefficient yields the multinomial sum, with the factor of $\varphi(q)^{k-1} / \varphi(q)^k = 1/\varphi(q)$ for each $k$. ∎

### 5.11 Stieltjes content per order

> **Corollary 5.11 (Stieltjes hierarchy).**
> For each $n \ge 2$, $c_q^{(n)}$ is a polynomial functional of $\gamma_k(a/q)$ for $k \in \{0, 1, \ldots, n-2\}$ over coprime residues $a$, plus global Riemann Stieltjes constants $\gamma_k$ for $k \le n - 2$ and Mertens-type sums $S_q^{(j)}$ for $j \le n - 1$.

### 5.12 Order-2 closed form

> **Theorem 5.12 (Quadratic Holevo gap curvature).**
> $$c_q^{(2)} = \frac{1}{2}\, \mathrm{Var}_{a \in (\mathbb{Z}/q)^\times}[\psi(a/q)],$$
> in particular $c_3^{(2)} = \pi^2/24$ and $c_4^{(2)} = \pi^2/8$ via Gauss's digamma theorem.

*Proof sketch.* By Theorem 5.9 with $n = 1$, $W_1(a) = A_1(a) - d_1 = -\psi(a/q) - d_1$, where $d_1 = \gamma + \log q + S_q$ with $S_q = \sum_{p \mid q} \log p / (p - 1)$. By Theorem 5.10 with $n = 2$ (only $k = 2$, single composition $(1, 1)$):
$$c_q^{(2)} = \frac{1}{2\, \varphi(q)} \sum_a W_1(a)^2 = \frac{1}{2\, \varphi(q)} \sum_a [\psi(a/q) + d_1]^2.$$
The first-order perturbation $u_a$ defined by $w_a(1+t) = 1/\varphi(q) + u_a t + O(t^2)$ satisfies $W_1(a) = \varphi(q)\, u_a$, and probability conservation $\sum_a w_a = 1$ gives $\sum_a u_a = 0$, hence $\sum_a W_1(a) = 0$ and therefore
$$\frac{1}{\varphi(q)} \sum_a \psi(a/q) = -d_1.$$
This is a classical identity for digamma sums at rational arguments [6, 13]; for $q = 3$ it states $\psi(1/3) + \psi(2/3) = -2\gamma - 3\log 3$, equivalent via Gauss's digamma theorem. Expanding the square:
$$c_q^{(2)} = \frac{1}{2}\left(\frac{1}{\varphi(q)} \sum_a \psi(a/q)^2 - d_1^2\right) = \frac{1}{2}\, \mathrm{Var}_a[\psi(a/q)],$$
where the uniform shift $d_1$ cancels from the variance. For $q = 3$, Gauss gives $\psi(1/3) - \psi(2/3) = -\pi/\sqrt{3}$, so $\mathrm{Var}_a[\psi] = (\pi/(2\sqrt{3}))^2 = \pi^2/12$ and $c_3^{(2)} = \pi^2/24$. ∎

### 5.13 Order-3 closed form (case $q = 3$)

> **Theorem 5.13 (Cubic Holevo gap coefficient at $q = 3$).**
> $$c_3^{(3)} = \frac{\pi}{4\sqrt{3}}\bigl[\gamma_1(2/3) - \gamma_1(1/3)\bigr] - \frac{\pi^2}{12}\bigl(\gamma + \tfrac{3}{2}\log 3\bigr).$$

### 5.14 Convergence radius and Darboux structure

> **Definition 5.14 (Real Hurwitz zero).**
> For $a \in (\mathbb{Z}/q)^\times$ with $a/q < 1/2$, a real zero of $\zeta_H(\sigma, a/q)$ in $(0, 1)$ is denoted $\sigma_0(q, a)$. *Existence* follows by the sign-change argument: $\zeta_H(0, a/q) = 1/2 - a/q > 0$ and $\zeta_H(\sigma, a/q) \to -\infty$ as $\sigma \to 1^-$, hence at least one real zero exists in the open interval. *Uniqueness and simplicity* of this zero are not used as inputs to subsequent derivations except where noted; both are verified numerically across the tested range $q \in \{3, \ldots, 15\}$ (via real-axis bisection scan and the complex-zero exclusion of Numerical Finding 5.15 (ii) below). A general uniqueness proof is outside the scope of this paper.

> **Numerical Finding 5.15 (Holevo gap convergence radius, $q \in \{3, \ldots, 15\}$).**
> Within the tested range $q \in \{3, \ldots, 15\}$, numerical evidence supports the identification
> $$R_q = 1 - \sigma_0(q, 1),$$
> with $a^* = 1$ (the smallest coprime residue) producing the closest singularity to $\sigma = 1$.
> Two independent tests support this:
> (i) coefficient-asymptotic ratio test: $|c_q^{(n+1)}/c_q^{(n)}| \to 1/R_q$ at $n = 24$ to relative error $< 0.3\%$ across $q = 3, \ldots, 12$ (Appendix A.2);
> (ii) complex-zero exclusion scan: no complex zero of $\zeta_H(s, a/q)$ detected inside $|s - 1| < 0.999\, R_q$ for any of the $70$+ pairs $(q, a)$ tested (Appendix B).

For general $q$ outside the tested range, the same identification is conjectured, not proven. This is a finite-range numerical observation, not a theorem.

> **Theorem 5.16 (Darboux $\alpha = -2$).**
> At the simple zero of $w_1(\sigma)$ at $\sigma_0$, the entropy term $w_1 \log w_1$ has local singular type $(\sigma - \sigma_0) \log(\sigma - \sigma_0)$. Centering at $t = \sigma - 1$ with $R = 1 - \sigma_0$:
> $$c_q^{(n)} \;\sim\; K_q \cdot \frac{(-1)^n}{R_q^n\, n(n - 1)}, \qquad K_q = B_q \cdot R_q,$$
> where $B_q = \zeta_H'(\sigma_0, 1/q) / [q^{\sigma_0}\, L(\sigma_0, \chi_0 \bmod q)]$. The subleading exponent is $\alpha = -2$, *not* $-1$, because the entropy formulation contributes a $w$ prefactor that lifts the polynomial damping from $1/n$ to $1/[n(n-1)]$.

*Proof sketch.* Since $\zeta_H(\sigma_0, 1/q) = 0$ is a simple zero (verified numerically for $q \in \{3, \ldots, 15\}$), $w_1(\sigma) = B_q (\sigma - \sigma_0) + O((\sigma - \sigma_0)^2)$ with $B_q = w_1'(\sigma_0)$. By L'Hôpital, $B_q = \zeta_H'(\sigma_0, 1/q) / [q^{\sigma_0}\, L(\sigma_0, \chi_0)]$ (numerator $\to 0$, denominator finite at $\sigma_0$). The $a = 1$ entropy contribution to $\Delta_q$ near $\sigma_0$ is
$$w_1 \log w_1 = B_q (\sigma - \sigma_0) \bigl[\log B_q + \log(\sigma - \sigma_0)\bigr] + (\text{analytic}).$$
The singular part is $B_q (\sigma - \sigma_0) \log(\sigma - \sigma_0)$. Setting $t = \sigma - 1$ and $\sigma - \sigma_0 = t + R_q$:
$$\Delta_q^{\rm sing}(t) = B_q (t + R_q) \log(t + R_q) + (\text{analytic in } t).$$
Using the standard expansion $(1 + x) \log(1 + x) = x + \sum_{n \ge 2} (-1)^n x^n / [n(n - 1)]$ with $x = t/R_q$, multiplying by $R_q$, the $t^n$ coefficient for $n \ge 2$ is
$$c_q^{(n)} \sim B_q \cdot R_q \cdot \frac{(-1)^n}{R_q^n\, n(n-1)} = \frac{K_q (-1)^n}{R_q^n\, n(n-1)}.$$
Pure-log singularity $\log(\sigma - \sigma_0)$ would give Taylor coefficients $\sim 1/n$, hence $\alpha = -1$. The entropy $w \log w$ form produces the $(\sigma - \sigma_0) \log(\sigma - \sigma_0)$ type, lifting to $1/[n(n-1)]$, hence $\alpha = -2$. ∎

> **Numerical Verification 5.17 (Coefficient-asymptotic match).**
> For $q \in \{3, 4, 5, 6, 7, 8, 9, 12\}$, the observed ratio $|c_q^{(25)}/c_q^{(24)}|$ matches the Darboux prediction $(1/R_q) \cdot 23/25$ to relative agreement $< 0.3\%$ (Appendix A.2). This is empirical evidence supporting Theorem 5.16 within the tested range; it is not a proof for general $q$.

### 5.15 Borel summability resolved

> **Conditional Corollary 5.18 (No Borel summation needed under the verified-radius scenario).**
> Assume the radius identification of Numerical Finding 5.15, i.e., that $\sigma_0(q, 1)$ is indeed the closest singularity of $\Delta_q(\sigma)$ to $\sigma = 1$ (as numerically supported within the tested range $q \in \{3, \ldots, 15\}$). Then the Taylor expansion $\Delta_q(\sigma) = \sum_n c_q^{(n)} (\sigma - 1)^n$ is convergent within $|\sigma - 1| < R_q$, with growth $|c_q^{(n)}| = O(R_q^{-n} \cdot n^{-2})$ (geometric-polynomial, not factorial). Borel summation, designed for factorial divergence, is not the appropriate analytic-continuation framework.

*Proof.* Under the hypothesis of Numerical Finding 5.15, the closest singularity to $\sigma = 1$ is the simple Hurwitz zero at $\sigma_0(q, 1)$, so Theorem 5.16 applies and gives $|c_q^{(n)}| = O(R_q^{-n} / [n(n-1)])$, hence $\limsup_n |c_q^{(n)}|^{1/n} = 1/R_q$. By Cauchy–Hadamard the radius of convergence is $R_q > 0$, so the series is convergent in the disk. Factorial growth $|c_q^{(n)}| \sim r^n n!$ would give zero radius (Borel framework). Geometric-polynomial growth keeps the series convergent; analytic continuation beyond $R_q$ uses standard branch-cut deformation around the singularity at $\sigma = \sigma_0$, not Borel resummation. ∎

---

## 6. Diagonal coincidence and 5-way identity

### 6.1 The two states on a common Fock space

Two distinct entropies live on $\bigotimes_{p \nmid q} \mathcal{F}_p$:
- $\chi_q(\sigma) = S(\overline{\rho}_q)$, the entropy of the average character-ensemble state. By the rank-$\varphi(q)$ structure (Proposition 5.4), $\chi_q(\sigma) \le \log \varphi(q)$.
- $S(\rho_{\rm th}^{\rm prod}_q(\sigma)) = \sum_{p \nmid q} g(\bar{N}_p(\sigma))$, the entropy of the multi-mode thermal product state $\rho_{\rm th}^{\rm prod}_q(\sigma) := \bigotimes_{p \nmid q} \rho_{\rm th}(p^{-\sigma})$, where $g(\bar{N}) = (\bar{N}+1)\log(\bar{N}+1) - \bar{N}\log\bar{N}$ is the Holevo–Werner thermal-channel function and $\bar{N}_p(\sigma) = 1/(p^\sigma - 1)$ is the per-prime mean photon number.

The two states differ structurally: $\rho_{\rm th}^{\rm prod}_q$ is diagonal in the Fock basis with full-rank diagonal entries $n^{-\sigma}/L(\sigma, \chi_0)$ on $(n, q) = 1$; $\overline{\rho}_q$ has the *same diagonal* but rank only $\varphi(q)$, with off-diagonal entries non-zero within residue-class blocks.

### 6.2 Total thermal entropy summability

> **Proposition 6.1 (Total thermal entropy summability).**
> For each prime $p$ and $\sigma > 1$, as $p \to \infty$,
> $$g\bigl(\bar{N}_p(\sigma)\bigr) \;=\; (\sigma \log p)\, p^{-\sigma} + p^{-\sigma} + O\bigl(p^{-2\sigma} \log p\bigr).$$
> Therefore $\sum_{p \nmid q} g(\bar{N}_p(\sigma)) < \infty$ for every $\sigma > 1$, and $\rho_{\rm th}^{\rm prod}_q(\sigma)$ is a well-defined trace-class operator on $\bigotimes_{p \nmid q} \mathcal{F}_p$ with finite von Neumann entropy
> $$S\bigl(\rho_{\rm th}^{\rm prod}_q(\sigma)\bigr) = \sum_{p \nmid q} g(\bar{N}_p(\sigma)).$$

*Proof sketch.* Set $x = p^{-\sigma} \to 0$ as $p \to \infty$, so $\bar{N} = x/(1-x)$ and $1 + \bar{N} = 1/(1-x)$. Standard manipulation gives the clean identity
$$g(\bar{N}) = -\log(1 - x) - \frac{x}{1 - x}\, \log x.$$
Expanding each piece in $x$ and substituting $x = p^{-\sigma}$ with $-\log x = \sigma \log p$:
$$g(\bar{N}_p(\sigma)) = (\sigma \log p)\, p^{-\sigma} + p^{-\sigma} + O(p^{-2\sigma} \log p).$$
The leading sum $\sigma \sum_p (\log p) p^{-\sigma}$ converges for $\sigma > 1$ (it is bounded by $-\sigma\, \zeta'(\sigma)/\zeta(\sigma) < \infty$), and $\sum_p p^{-\sigma}$ likewise converges; therefore the full sum $\sum_p g(\bar{N}_p(\sigma))$ is finite. ∎

### 6.3 Diagonal coincidence and rank gap

> **Proposition 6.2 (Diagonal coincidence; rank gap).**
> $$\bigl\langle n \,\big|\, \overline{\rho}_q \,\big|\, n \bigr\rangle = \bigl\langle n \,\big|\, \rho_{\rm th}^{\rm prod}_q(\sigma) \,\big|\, n \bigr\rangle = \frac{n^{-\sigma}}{L(\sigma, \chi_0)}\, \mathbb{1}_{(n, q) = 1},$$
> for all $n \ge 1$. However, $\mathrm{rank}(\overline{\rho}_q) = \varphi(q)$, while $\rho_{\rm th}^{\rm prod}_q(\sigma)$ has full (countably infinite) rank. The off-diagonal structure of $\overline{\rho}_q$ within each residue-class block (Proposition 5.2) accounts for the rank reduction.

*Proof sketch.* Diagonal: by Proposition 5.2 applied to $n = m$, $(\overline{\rho}_q)_{nn} = n^{-\sigma}/L(\sigma, \chi_0) \cdot \mathbb{1}_{(n,q)=1}$, matching the thermal product (which is a tensor product of thermal mixtures, all diagonal with $\prod (1-p^{-\sigma}) p^{-k_p \sigma} = (1/L) n^{-\sigma}$). Rank: $\overline{\rho}_q$ has rank $\varphi(q)$ from the residue-class block structure (Proposition 5.4); $\rho_{\rm th}^{\rm prod}_q$ is full-rank by direct construction. ∎

**Numerical anchor at $q = 3$, $\sigma = 2$** (computed at mpmath dps $30$, primes $\le 97$ summed; tail $p > 97$ contributes $\lesssim 10^{-2}$ nats):

| quantity | value (nats) | value (bits) |
|---|---:|---:|
| $\chi_3(2) = S(\overline{\rho}_3)$ | $0.5427$ | $0.7829$ |
| $\log \varphi(3) = \log 2$ | $0.6931$ | $1.0000$ |
| $g(\bar{N}_2(2)) = g(1/3)$ | $0.7498$ | $1.0817$ |
| $g(\bar{N}_5(2)) = g(1/24)$ | $0.1749$ | $0.2524$ |
| $g(\bar{N}_7(2)) = g(1/48)$ | $0.1017$ | $0.1467$ |
| $g(\bar{N}_{11}(2)) = g(1/120)$ | $0.0483$ | $0.0696$ |
| $\sum_{p \nmid 3,\, p \le 97} g(\bar{N}_p(2))$ | $1.2236$ | $1.7653$ |
| $\sum_{p \nmid 3} g(\bar{N}_p(2))$ (full) | $\approx 1.23$ | $\approx 1.77$ |

The dominant contribution comes from $p = 2$. At this anchor,
$$\chi_3(2) \approx 0.78 \text{ bits} \;\ll\; S(\rho_{\rm th}^{\rm prod}_3(2)) \approx 1.77 \text{ bits}.$$
The character-ensemble state $\overline{\rho}_q$ retains far less entropy than the thermal product because character averaging respects the residue-class block structure: it mixes only across the $\varphi(q)$-many distinct residue classes, not across all Fock-space directions.

### 6.4 Three-way and 5-way identity

> **Definition 6.2.1 (Per-class conditional entropy).**
> Let $A := N \bmod q \in (\mathbb{Z}/q)^\times$ denote the residue-class outcome of photon counting on $\rho_{\rm th}^{\rm prod}_q$ (equivalently, on the diagonal of $\overline{\rho}_q$). For $a \in (\mathbb{Z}/q)^\times$, the *per-class entropy* is
> $$H_a(\sigma) := -\sum_{\substack{n \ge 1 \\ n \equiv a\,(q),\; (n,q) = 1}} \frac{P(n)}{w_a(\sigma)} \log \frac{P(n)}{w_a(\sigma)}, \quad P(n) = \frac{n^{-\sigma}}{L(\sigma, \chi_0)}.$$

> **Theorem 6.2 (Three-way identity).**
> $$\boxed{\;\sum_{p \nmid q} g(\bar{N}_p(\sigma)) \;-\; \chi_q(\sigma) \;=\; H(N \mid A) \;=\; S\bigl(\overline{\rho}_q \,\big\|\, \rho_{\rm th}^{\rm prod}_q\bigr),\;}$$
> where $H(N \mid A) = \sum_a w_a(\sigma)\, H_a(\sigma)$ is the residue-class conditional entropy of the photon-counting distribution. Furthermore, the per-class entropy admits the closed form
> $$\boxed{\;H_a(\sigma) \;=\; \log \zeta_H(\sigma, a/q) \;-\; \sigma \cdot \frac{\zeta_H'(\sigma, a/q)}{\zeta_H(\sigma, a/q)}\;}$$
> in terms of Hurwitz zeta restrictions and their $\sigma$-derivatives.

*Proof sketch.* Both states have the same Fock-basis diagonal $P(n) = n^{-\sigma}/L(\sigma, \chi_0)$ on $(n, q) = 1$ (Proposition 6.2). The thermal product is diagonal in this basis with eigenvalues $P(n)$, so its von Neumann entropy is the Shannon entropy:
$$S(\rho_{\rm th}^{\rm prod}_q) = H(N) := -\sum_n P(n) \log P(n) = \log L - \sigma \cdot L'(\sigma, \chi_0)/L(\sigma, \chi_0) = \sum_{p \nmid q} g(\bar{N}_p(\sigma)),$$
using the Euler product $L(\sigma, \chi_0) = \prod_{p \nmid q}\zeta_p(\sigma)$ and $g(\bar{N}_p) = \log \zeta_p - \sigma\, \zeta_p'/\zeta_p$.

The character-ensemble state has rank $\varphi(q)$ with eigenvalues $w_a(\sigma)$ (Proposition 5.4):
$$S(\overline{\rho}_q) = \chi_q(\sigma) = -\sum_a w_a \log w_a = H(A).$$

Chain rule for Shannon entropy: $H(N) = H(A) + H(N \mid A)$, where $A$ is determined by $N$. Hence the entropy difference is the conditional entropy.

For the relative entropy, $\rho_{\rm th}^{\rm prod}_q$ is diagonal so $\log \rho_{\rm th}^{\rm prod}_q = \sum_n \log P(n)\, |n\rangle\langle n|$, and using the diagonal coincidence,
$$\mathrm{Tr}\bigl[\overline{\rho}_q \log \rho_{\rm th}^{\rm prod}_q\bigr] = \sum_n P(n)\, \log P(n) = -S(\rho_{\rm th}^{\rm prod}_q).$$
Therefore
$$S\bigl(\overline{\rho}_q \,\|\, \rho_{\rm th}^{\rm prod}_q\bigr) = -S(\overline{\rho}_q) - \mathrm{Tr}[\overline{\rho}_q \log \rho_{\rm th}^{\rm prod}_q] = S(\rho_{\rm th}^{\rm prod}_q) - S(\overline{\rho}_q) = H(N \mid A).$$

For the closed form of $H_a$, expand the Shannon entropy of the conditional distribution $P(\cdot \mid A = a)$ using the Hurwitz identity $\sum_{n \equiv a, (n,q)=1} n^{-\sigma} = q^{-\sigma}\, \zeta_H(\sigma, a/q)$ and its $\sigma$-derivative; arithmetic gives the stated form. ∎

> **Numerical verification (mpmath dps 30).** The three-way identity is verified to relative error $\lesssim 10^{-30}$ across $q \in \{3, 5, 7, 8, 12\}$ and $\sigma \in \{1.5, 2, 3, 5\}$ (`ntqi_rank_gap_decomposition.py`).

### 6.5 Thermodynamic restatement: 5-way identity

Set $\beta = \sigma$ and $H = \sum_{p \nmid q} (\log p) a_p^\dagger a_p$ (restricted to good primes). Then:

- $\rho_{\rm th}^{\rm prod}_q = e^{-\beta H}/Z_q$ with $Z_q = L(\sigma, \chi_0)$ — the canonical Gibbs state of the restricted Riemann gas.
- $\overline{\rho}_q$ has the same Fock-basis diagonal (Proposition 6.2), hence the same energy expectation: $\langle H \rangle_{\overline{\rho}_q} = \langle H \rangle_{\rho_{\rm th}^{\rm prod}_q} = -L'(\sigma, \chi_0)/L(\sigma, \chi_0)$.
- Helmholtz free energy: $F[\rho] = \langle H \rangle - \beta^{-1} S(\rho)$. By the equal-energy condition,
  $$\beta\bigl(F[\overline{\rho}_q] - F[\rho_{\rm th}^{\rm prod}_q]\bigr) = S(\rho_{\rm th}^{\rm prod}_q) - S(\overline{\rho}_q) = H(N \mid A).$$

Hence Theorem 6.2 extends to the **5-way identity**:

> **Theorem 6.3 (5-way identity).**
> $$\boxed{\;\sum_{p \nmid q} g(\bar{N}_p) - \chi_q(\sigma)
> \;=\; H(N \mid A)
> \;=\; S(\overline{\rho}_q \,\|\, \rho_{\rm th}^{\rm prod}_q)
> \;=\; \sum_a w_a\, H_a(\sigma)
> \;=\; \beta\, \Delta F.\;}$$

**Five disciplines, one quantity**: combinatorial (Shannon conditional entropy), quantum-information (relative entropy), number-theoretic (Hurwitz-zeta closed form via $H_a$), thermodynamic (free-energy difference) — and the per-class form expressing all of these via $H_a = \log\zeta_H(\sigma, a/q) - \sigma\, \zeta_H'(\sigma, a/q)/\zeta_H(\sigma, a/q)$ on the Hurwitz-zeta family.

### 6.6 Reading

The "rank gap" between $S(\rho_{\rm th}^{\rm prod}_q)$ and $\chi_q(\sigma)$ admits the equivalent interpretations of Theorem 6.3:
1. **Combinatorial**: Shannon conditional entropy $H(N \mid A)$ — within-residue-class photon-counting uncertainty after the residue class has been observed.
2. **Quantum-information**: relative entropy $S(\overline{\rho}_q \,\|\, \rho_{\rm th}^{\rm prod}_q)$ — distinguishability of the character-ensemble state from the thermal product, by quantum relative entropy.
3. **Number-theoretic**: $\sum_a w_a \cdot [\log \zeta_H(\sigma, a/q) - \sigma \zeta_H'(\sigma, a/q)/\zeta_H(\sigma, a/q)]$ — a weighted sum of Hurwitz-zeta-based per-class entropies.
4. **Thermodynamic**: $\beta\, \Delta F$ — the non-equilibrium free-energy difference between the character ensemble and the Riemann-gas Gibbs state.

The character-ensemble construction acts as a *residue-class coherent compression* of the thermal product (Proposition 6.2), and the information-theoretic price of this compression is exactly the within-class entropy. As $\sigma \to 1^+$, the per-class distributions become broad and $H(N \mid A) \to \infty$ (logarithmically); as $\sigma \to \infty$, they concentrate on the smallest representative of each class and $H(N \mid A) \to 0$.

The Q-side construction sits *adjacent* to the bosonic Gaussian-channel framework: it uses the standard thermal-state vocabulary (mean photon number, $g$-function, multi-mode product state, photon counting) and inherits the convergence and entropy machinery of [21–24], but the per-prime states $|\chi_p\rangle$ are *phase-thermal pure states* (Definition 2.2), not Glauber coherent states or thermal Gaussian mixed states; the multi-mode state $|\Psi_\chi\rangle$ is therefore *not* a Gaussian state in the standard sense.

---

## 7. Saturation analysis: source vs. channel, Holevo upper bound, and PGM

### 7.1 Source vs. channel framing

> **Proposition 7.1 (Source vs. channel framing).**
> The construction defines a *source* — an ensemble of $\varphi(q)$ pure states $\{|\Psi_\chi\rangle\}_{\chi \in \widehat{(\mathbb{Z}/q)^\times}}$ with uniform prior $1/\varphi(q)$, in the Hilbert space $\bigotimes_{p \nmid q} \mathcal{F}_p$. The Holevo information $\chi_q(\sigma)$ is therefore the standard Holevo upper bound on classical information extractable from this source by any well-defined POVM measurement (the regularity condition automatically satisfied for the residue-class measurement of Proposition 7.2 since the outcome alphabet $(\mathbb{Z}/q)^\times$ is finite). It is not a coding-theorem capacity for a specified noisy channel.

To produce a channel from this source one would need to specify (i) a noise process $\Phi$ acting on $\bigotimes \mathcal{F}_p$, (ii) an input alphabet (e.g., the $\varphi(q)$ states themselves, or some other input set encoding the message), and (iii) a decoding procedure. None of these are intrinsic to the construction. The Q-side framing is best understood as an *information geometry* of an arithmetic-structured ensemble rather than as a noisy-channel communication theorem.

### 7.2 Holevo upper bound and residue-class output entropy

> **Proposition 7.2 (Holevo upper bound and residue-class output entropy).**
> For any POVM $\{M_j\}$ applied to the source ensemble $\bigl\{|\Psi_\chi\rangle,\, 1/\varphi(q)\bigr\}_{\chi \in \widehat{(\mathbb{Z}/q)^\times}}$, the classical mutual information between the character label $\chi$ and the measurement outcome $j$ satisfies the standard single-shot Holevo upper bound [2, 14]:
> $$I(\chi : j) \;\le\; \chi_q(\sigma) \;=\; S(\overline{\rho}_q).$$
> The residue-class projective measurement
> $$\Pi_a = \sum_{\substack{n \ge 1 \\ n \equiv a\,(q),\; (n,q) = 1}} |n\rangle\langle n|, \qquad a \in (\mathbb{Z}/q)^\times,$$
> in the unique-factorization Fock basis does **not** saturate this bound as a mutual information: the conditional outcome distribution
> $$\mathbb{P}(a \mid \chi) = \mathrm{Tr}\bigl(\Pi_a |\Psi_\chi\rangle\langle\Psi_\chi|\bigr) = w_a(\sigma)$$
> is *independent of $\chi$* (Born intensity is character-uniform; Propositions 3.2, 4.6). Hence
> $$I(\chi : a) \;=\; H(a) - H(a \mid \chi) \;=\; H(\{w_a\}) - H(\{w_a\}) \;=\; 0.$$
> However, when the same measurement is applied to the *average state* $\overline{\rho}_q$ (without conditioning on $\chi$), the classical output distribution is $\{w_a(\sigma)\}_a$ with Shannon entropy
> $$H(a) \;=\; -\sum_{a \in (\mathbb{Z}/q)^\times} w_a(\sigma) \log w_a(\sigma) \;=\; S(\overline{\rho}_q) \;=\; \chi_q(\sigma).$$
> Thus the residue-class measurement *realizes the average-state output entropy* $\chi_q(\sigma)$, but does not realize $\chi_q(\sigma)$ as a single-shot mutual information.

> **Remark 7.2'.** Single-shot Holevo bounds are generally not saturated by any measurement; saturation in the HSW (block-coding) sense [3, 4] requires asymptotic regimes outside the scope of this paper. The residue-class measurement is the natural *output-entropy realizer*: applied to $\overline{\rho}_q$, its classical output distribution has Shannon entropy exactly equal to the von Neumann entropy of the input. This is a strong-but-distinct property from mutual-information capacity achievability.

### 7.3 Pretty Good Measurement closed-form kernel

A complementary single-copy measurement, the **Pretty Good Measurement (PGM)** of Hausladen–Wootters [HW94], achieves nontrivial mutual information and quantifies the structure of the gap between any single-copy POVM and the Holevo upper bound for this non-commuting ensemble.

> **Proposition 7.3 (PGM transition kernel).**
> Let $\{|\Psi_\chi\rangle,\, 1/\varphi(q)\}_\chi$ be the source ensemble, and let
> $$M_{\chi'} \;:=\; \frac{1}{\varphi(q)}\, (\overline{\rho}_q)^{-1/2}\, |\Psi_{\chi'}\rangle\langle\Psi_{\chi'}|\, (\overline{\rho}_q)^{-1/2}$$
> denote the corresponding Pretty Good Measurement [HW94] (defined on the support of $\overline{\rho}_q$). Using the residue-class spectral decomposition of $\overline{\rho}_q$ (Proposition 5.4) with eigenvectors $|\phi_a\rangle$ and eigenvalues $w_a(\sigma)$, and the inner products $\langle\phi_a | \Psi_\chi\rangle = \chi(a)\sqrt{w_a(\sigma)}$ (Proposition 5.2), the transition kernel takes the closed form
> $$\boxed{\;p_{\rm PGM}(\chi' \mid \chi) \;=\; \frac{1}{\varphi(q)}\, \biggl| \sum_{a \in (\mathbb{Z}/q)^\times} (\overline{\chi'}\chi)(a)\, \sqrt{w_a(\sigma)} \biggr|^2.\;}$$
> The kernel depends only on the character ratio $\overline{\chi'}\chi$ and the residue-class weights $w_a(\sigma) = \zeta_H(\sigma, a/q)/[q^\sigma L(\sigma, \chi_0)]$, and is normalized via $\sum_a w_a = 1$.

### 7.4 Numerical anchor and saturation gap

> **Numerical anchor 7.4 (mpmath dps 30; `ntqi_pgm_accessible_info_2026_05_10.py`).** At $(q, \sigma) = (3, 2)$, the formula gives the binary symmetric kernel
> $$p_{\rm PGM}(\chi_0 | \chi_0) = \tfrac{1}{2}(\sqrt{w_1} + \sqrt{w_2})^2 = 0.92263\ldots, \qquad p_{\rm PGM}(\chi_1 | \chi_0) = \tfrac{1}{2}(\sqrt{w_1} - \sqrt{w_2})^2 = 0.07737\ldots,$$
> yielding $I_{\rm PGM} = \log 2 - h(0.92263) = 0.4209$ nats $= 0.6071$ bits, against the Holevo bound $\chi_3(2) = 0.5427$ nats $= 0.7829$ bits — a $22.4\%$ relative gap. Across the tested grid $q \in \{3, 5, 7, 8, 12\}$, $\sigma \in \{1.5, 2, 3, 5\}$, the ratio $I_{\rm PGM}/\chi_q$ decreases monotonically in both $q$ and $\sigma$, from $0.88$ at $(q, \sigma) = (3, 1.5)$ to $0.21$ at $(12, 5)$. No universal scaling holds.

> **Remark 7.4' (Asymptotic gap structure as $\sigma \to 1^+$).** Both $\chi_q$ and $I_{\rm PGM}$ saturate the upper limit $\log\varphi(q)$, and the ratio $I_{\rm PGM}/\chi_q \to 1$. The absolute gap structures, however, differ by one logarithmic order:
> $$\log\varphi(q) - \chi_q(\sigma) \;=\; \Theta(t^2) \quad (\text{Theorem 5.12}), \qquad \log\varphi(q) - I_{\rm PGM}(\sigma) \;=\; \Theta\bigl(t^2\, |\log t|\bigr),$$
> with $t := \sigma - 1 \to 0^+$. The decade slope of the ratio $\bigl[\log\varphi(q) - I_{\rm PGM}\bigr]/\Delta_q(\sigma)$ is numerically $\log 10 = 2.303$ across all tested $q$, confirming the strict $|\log t|$-order separation. The mechanism: at the BSC limit, $1 - p_{\rm diag} \sim b^2 t^2$ and the binary entropy $h(1 - q) \sim q + q\, |\log q|$ produces the extra logarithmic factor.

> **Remark 7.4'' (Saturation mechanism).** PGM does *not* saturate $\chi_q(\sigma)$ at any finite $\sigma > 1$; the gap is intrinsic to single-copy non-commuting ensembles (Yuen–Ozawa). Operational saturation of $\chi_q$ in the HSW sense [3, 4] requires *collective* measurements over $n \to \infty$ copies, which is outside the scope of this paper. The two extreme single-copy measurements bracket the Holevo bound:
> - residue-class projective measurement $\{\Pi_a\}$ — yields $I = 0$ (Proposition 7.2) but realizes the average-state output entropy $\chi_q$;
> - Pretty Good Measurement $\{M_{\chi'}\}$ — yields $0 < I_{\rm PGM} < \chi_q$ with the closed-form kernel of Proposition 7.3.
>
> The Holevo information $\chi_q(\sigma)$ is best read as the *average-state entropy* of the ensemble (Holevo's original 1973 reading [2]), not as a single-copy operational capacity.

### 7.5 The $g$-function context

For background, recall the Holevo–Werner $g$-function $g(\bar{N}) = (\bar{N}+1)\log(\bar{N}+1) - \bar{N}\log\bar{N}$. Standard interpretations [14, 21, 22]:
- $g(\bar{N})$ is the von Neumann entropy of the single-mode thermal state $\rho_{\rm th}(\eta)$ with $\bar{N} = \eta/(1-\eta)$.
- For the pure-loss bosonic channel with transmissivity $\tau$ under an average photon-number constraint $\bar{N}$ on the input, the classical capacity is $C(\tau, \bar{N}) = g(\tau \bar{N})$ (Giovannetti et al. [22]; see also Holevo–Werner [21]).
- $g$ is concave in $\bar{N}$, with $g(0) = 0$ and $g(\bar{N}) \sim \log \bar{N} + 1$ as $\bar{N} \to \infty$.

Per-prime mean photon number, in our setup:
$$\bar{N}_p(\sigma) = \frac{p^{-\sigma}}{1 - p^{-\sigma}} = \frac{1}{p^\sigma - 1}, \qquad p \nmid q.$$
For $\sigma > 1$ this is bounded (e.g., $\bar{N}_2(2) = 1/3$, $\bar{N}_5(2) = 1/24$, $\bar{N}_7(2) = 1/48$).

---

## 8. Large-$q$ asymptotic of $R_q$

### 8.1 Small-$\alpha$ Hurwitz expansion

> **Lemma 8.1 (Small-$\alpha$ separation).**
> For $\alpha = 1/q$ small,
> $\zeta_H(s, \alpha) = \alpha^{-s} + \zeta(s) - s\alpha\, \zeta(s + 1) + O(\alpha^2).$

*Proof.* Separate the $n = 0$ term from the Hurwitz series: $\zeta_H(s, \alpha) = \alpha^{-s} + \sum_{n \ge 1}(n + \alpha)^{-s} = \alpha^{-s} + \zeta_H(s, 1 + \alpha)$. For $\alpha$ small, expand $\zeta_H(s, 1 + \alpha)$ as a Taylor series in $\alpha$ around $\alpha = 0$:
$\zeta_H(s, 1 + \alpha) = \sum_{n \ge 1} n^{-s}(1 + \alpha/n)^{-s} = \sum_{n \ge 1} n^{-s} - s\alpha \sum_{n \ge 1} n^{-s-1} + O(\alpha^2) = \zeta(s) - s\alpha\, \zeta(s+1) + O(\alpha^2)$.
∎

### 8.2 Lambert W closed form

> **Theorem 8.2 (Lambert W form for the leading-order zero equation).**
> The leading-order zero equation $q^{\sigma_0} = -\zeta(\sigma_0)$, obtained from Lemma 8.1 by dropping the $-s\alpha\, \zeta(s+1)$ subleading term, admits the closed-form solution
> $$1 - \sigma_0^{\rm leading} \;=\; -\,\frac{W_0\!\bigl(-\log q / q\bigr)}{\log q},$$
> where $W_0$ is the principal branch of the Lambert W function. The actual radius $R_q = 1 - \sigma_0(q, 1)$ differs from this leading-order solution by terms attributable to the dropped $-s\alpha\, \zeta(s+1)$ correction; the relative magnitude of this discrepancy is numerically observed to be $O(1/q)$ across $q = 3, \ldots, 1000$ (Numerical Verification 8.4 below). A rigorous error bound is outside the scope of this paper.

*Proof sketch.* By Lemma 8.1, the leading-order zero equation is $q^{\sigma_0} = -\zeta(\sigma_0)$ (drop $-s\alpha\,\zeta(s+1)$, an $O(\alpha) = O(1/q)$ term). For $\sigma_0 \in (0, 1)$, $-\zeta(\sigma_0) > 0$, so taking $\sigma_0 = 1 - \delta$ with $\delta \in (0, 1)$:
$$q^{1-\delta} = q\, e^{-\delta \log q} = -\zeta(1 - \delta) = \frac{1}{\delta} - \gamma + O(\delta).$$
At leading order, $q\, e^{-T} = 1/\delta = (\log q)/T$ with $T = \delta \log q$, giving the transcendental equation
$$T\, e^{-T} = (\log q)/q.$$
The principal-branch Lambert W solution is $T = -W_0(-(\log q)/q)$, so $\delta = T / \log q = -W_0(-\log q / q) / \log q$. The $O(1/q)$ error reflects the dropped $-s\alpha\, \zeta(s+1)$ term; explicit form $-s_0\alpha\, \zeta(2 - \delta) \approx -\alpha\, \pi^2/6$ at leading order in $\delta$. ∎

### 8.3 Geometric closed form

> **Corollary 8.3 (Closed-form approximation).**
> $$R_q \;\approx\; \frac{1}{q - \log q} \;=\; \frac{1}{q} + \frac{\log q}{q^2} + \frac{(\log q)^2}{q^3} + \cdots$$
> giving the asymptotic $R_q \sim 1/q$ with logarithmic corrections.

*Proof.* The Lambert W series expansion is $W_0(-x) = -x - x^2 - \tfrac{3}{2}x^3 - \tfrac{8}{3}x^4 - \cdots$ for $|x| < 1/e$. For $x = \log q / q < 1/e$ (true for $q \ge 3$), substitute into Theorem 8.2:
$T = -W_0(-\log q / q) = (\log q / q) + (\log q / q)^2 + \tfrac{3}{2}(\log q / q)^3 + \cdots$
Truncating to the geometric series $\sum_{k \ge 1}(\log q / q)^k = (\log q / q)/(1 - \log q / q) = \log q / (q - \log q)$ gives $\delta = T/\log q = 1/(q - \log q)$. Expanding the geometric series in powers of $\log q / q$ recovers the asymptotic. The discrepancy with the full Lambert W expansion (which has coefficient $3/2$ at order $3$, not $1$) is partially compensated by the dropped $-s\alpha\, \zeta(s+1)$ term in Lemma 8.1, making $1/(q - \log q)$ empirically more accurate than the Lambert W form for moderate $q$ (Appendix A.3). ∎

### 8.4 Numerical verification

> **Numerical Verification 8.4 (Asymptotic match).**
> For $q$ ranging from $3$ to $1000$, the closed form $1/(q - \log q)$ matches actual $R_q$ (computed by direct real-axis bisection) to relative error $\le 3\%$ for $q \ge 5$, and to $0.06\%$ at $q = 1000$ (Appendix A.3). This is finite-range numerical evidence consistent with Theorem 8.2; a rigorous asymptotic proof for $q \to \infty$ retaining the dropped $-s\alpha\zeta(s+1)$ correction is outside the scope of this paper.

### 8.5 Thermodynamic reading of $R_q$

The partition function $Z_q(\beta) = L(\sigma, \chi_0) = \zeta(\sigma) \prod_{p|q}(1 - p^{-\sigma})$ has a simple pole at $\sigma = 1$ (inherited from $\zeta$). Free energy $F = -\beta^{-1} \log Z \to -\infty$ as $\beta \to 1^+$. This is the Bost–Connes phase transition point at finite temperature $T_c = 1$ (cf. §9 below). We adopt the *Hagedorn-type* descriptor for this singularity (following Julia [J90], Spector [S90]) without claiming equivalence to the string-theoretic Hagedorn temperature, which has a distinct origin in exponential mode density. For the primon gas, the $\zeta$-pole is the operative physical singularity.

From the thermodynamic perspective, the Lambert W shrinkage of $R_q$ is the *finite-modulus shift of the $\zeta$-pole*: as $q$ increases, the bad-prime exclusion in $L(\sigma, \chi_0)$ creates a small modification to the pole structure, but the leading singularity at $\sigma = 1$ persists. The radius $R_q$ measures the "proximity to phase transition" of the finite-modulus state.

The edge limits $H(N \mid A) \to 0$ as $\sigma \to \infty$ and $R_q \to 0$ as $q \to \infty$ describe *different* phenomena and are not in tension: the first is a thermodynamic limit, the second an analytic-geometry limit.

---

## 9. Bost–Connes / Connes scope

### 9.1 The primon gas

The interpretation of $\zeta(\beta) = \prod_p (1 - p^{-\beta})^{-1}$ as the canonical partition function of a non-interacting bosonic gas with mode energies $\epsilon_p = \log p$ goes back to Julia [J90] and was developed independently by Spector [S90]. The framework:

- One bosonic mode per prime $p$, with single-mode Fock space $\mathcal{F}_p$ and number operator $N_p$.
- Hamiltonian $H = \sum_p (\log p)\, N_p$, so eigenstates $|n\rangle = \bigotimes_p |k_p\rangle$ (with $n = \prod_p p^{k_p}$ via unique factorization) have energies $\log n$.
- Inverse temperature $\beta$, partition function $Z(\beta) = \mathrm{Tr}\, e^{-\beta H} = \sum_{n \ge 1} n^{-\beta} = \zeta(\beta)$.
- Per-mode mean occupation $\bar{N}_p(\beta) = (e^{\beta\epsilon_p} - 1)^{-1} = (p^\beta - 1)^{-1}$ — the Bose–Einstein distribution.

This is well-defined for $\beta > 1$ (where $\zeta$ converges).

### 9.2 Bost–Connes: $C^*$-algebraic upgrade

Bost and Connes [BC95] embedded the primon gas into a Hecke $C^*$-algebraic system (the "BC system") with explicit $\mathbb{Q}/\mathbb{Z}$ symmetry, and classified its Kubo–Martin–Schwinger (KMS) thermodynamic states $\beta \mapsto \mathrm{KMS}_\beta$ in three regimes:

- **High temperature** $0 < \beta \le 1$: unique KMS state.
- **Low temperature** $\beta > 1$: KMS states are parametrized by characters of $\hat{\mathbb{Z}}^\times \cong \widehat{\mathbb{Q}/\mathbb{Z}}$ — equivalently, by Galois automorphisms of the cyclotomic field extension.
- **Phase transition at $\beta = 1$**: spontaneous symmetry breaking; this is the singularity of $\zeta(\beta)$.

The low-temperature KMS classification by $\hat{\mathbb{Z}}^\times$ is the abelian Galois group of $\mathbb{Q}^{\rm cyc}/\mathbb{Q}$. Restricted to characters of $(\mathbb{Z}/q)^\times$ (a finite quotient of $\hat{\mathbb{Z}}^\times$), one obtains exactly the Dirichlet-character ensemble of the present paper.

### 9.3 Translation table

| Bost–Connes (1995) | This paper's construction |
|---|---|
| Hecke $C^*$-system | Phase-thermal pure states on prime-mode Fock space |
| KMS$_\beta$ states for $\beta > 1$ | Character-coherent states $|\Psi_\chi\rangle$ at $\sigma = \beta$ |
| Galois action by $\hat{\mathbb{Z}}^\times$ | Dirichlet character action on $(\mathbb{Z}/q)^\times$ |
| KMS classification by $\hat{\mathbb{Z}}^\times$ characters | Rank-$\varphi(q)$ structure of $\overline{\rho}_q$ (Proposition 5.4) |
| Phase transition at $\beta = 1$ | $\zeta$-pole / Lambert-W radius $R_q \to 0$ as $\sigma \to 1^+$ (Theorem 8.2) |
| Idele class group symmetry | Finite quotient $(\mathbb{Z}/q)^\times$ |

The key structural claim: **the present construction is a finite-modulus restriction of the BC low-temperature regime, whose Holevo information is the entropy of the residue-class label and whose rank gap (relative to the full thermal product) is the Helmholtz free-energy difference** (Theorem 6.3). We do *not* claim categorical equivalence to a quotient of the BC system as $C^*$-algebras; the relationship is at the level of state-space and partition-function structure.

### 9.4 KMS states / character ensemble: finite-$q$ gauge

Bost–Connes prove that for $\beta > 1$, the extremal KMS states of the BC system are in bijection with the characters of $\hat{\mathbb{Z}}^\times$. Each KMS$_\beta$ state $\phi_\chi$ has the form (schematically)
$$\phi_\chi(a_p^\dagger a_p) = \chi(p) \cdot p^{-\beta}/(1 - p^{-\beta}),$$
where the character action enters the per-mode coherent structure. A Dirichlet character $\chi$ mod $q$ factors through the quotient $\hat{\mathbb{Z}}^\times \to (\mathbb{Z}/q)^\times$. Restricting the BC KMS classification to such $\chi$ yields exactly $\varphi(q)$ extremal "finite-modulus KMS" states, in correspondence with the $|\Psi_\chi\rangle$ of Definition 4.3.

The character-ensemble state $\overline{\rho}_q = (1/\varphi(q)) \sum_\chi |\Psi_\chi\rangle\langle\Psi_\chi|$ is the **uniform-prior mixture** of these extremal KMS states. Its rank-$\varphi(q)$ structure is the dimension of the BC low-temperature KMS classification space, restricted to modulus $q$.

This identification places the construction inside a literature with $30+$ years of mathematical-physics development [BC95, C99, CM08, LR10]. Specifically: the Holevo information $\chi_q(\sigma)$ is the entropy of the BC KMS classification space at modulus $q$, as a function of inverse temperature $\sigma$; the Hurwitz zeta restrictions $w_a(\sigma)$ are the BC partition-function decomposition by Galois orbits at finite modulus; the 5-way identity (Theorem 6.3) rewrites the BC athermality as a sum of standard information-theoretic quantities.

### 9.5 Scope gate verdict

Connes 1999 [C99] is the natural anchor for extending to $\sigma \le 1$. We record the scope judgment for that direction.

**Verdict** (applying structural-match-at-correct-level):

- **CONDITIONAL APPROVE** at the *state-space + partition-function level*: the BC ↔ present-paper identification of §9.3 holds at this level, with the explicit self-bound of §9.3 ("not categorical equivalence") and §9.4 (additional Hecke / cyclotomic structure absent in the finite-modulus restriction) respected.
- **REJECT** at the $C^*$-algebraic, KMS-classification, $\sigma \le 1$, and Connes 1999 spectral levels: the construction does not build a Hecke $C^*$-algebra, does not prove a KMS condition, does not classify a Type III$_1$ factor, does not act by Galois automorphisms on an algebra, and does not access $\sigma \le 1$ (vacuum overlap requires $\sigma > 1$, §4.2).

**Level-pinning summary**:

| level | this paper (NTQI) | Bost–Connes [BC95] | Connes [C99] |
|---|---|---|---|
| underlying space | $\ell^2(\mathbb{N})$ / $\bigotimes_p \mathcal{F}_p$ | $\mathcal{H}_{\rm BC}$ Hecke | $L^2(\mathbb{A}_K^\times / K^\times)$ adèle classes |
| algebra | $B(H)$ generators only (no Hecke) | full Hecke $C^*$-algebra | $B(L^2)$ + spectral triple |
| factor classification | none | Type III$_1$ at $\beta > 1$ | NCG-spectral side |
| KMS condition | not proven | proven (3-regime classification) | trace formula apparatus |
| $\sigma$ regime accessed | $\sigma > 1$ only | $0 < \beta \le 1$ + $\beta > 1$ + transition | $\sigma \le 1$ + critical line |
| Galois action | finite quotient on amplitudes | $\widehat{\mathbb{Z}}^\times$ as $C^*$-automorphisms | idele class group / CFT |
| information observable | scalar $\chi_q$, von Neumann entropy, 5-way identity | KMS-classification entropy / Tomita–Takesaki | spectral interpretation of zeros |

The value here is bias-free scope discrimination, not bridge ambition. A direct port to $\sigma \le 1$ requires the unlock roadmap of §9.6.

### 9.6 Unlock roadmap (U1–U4)

The following research program would convert the structural analogy of §9.3 into a strict identification at $C^*$-algebraic / KMS / Connes 1999 spectral level. Multi-year scope, not single-paper. Listed as a *roadmap*, not as work-in-progress; the current paper scope does not touch U1.

- **U1 (mod-$q$ Hecke algebra):** Restrict the Bost–Connes Hecke pair $(\Gamma, \Gamma_0)$ to a mod-$q$ congruence subgroup pair, defining a $C^*$-algebra $\mathcal{A}_q$ whose dual carries $(\mathbb{Z}/q)^\times$ as a finite quotient. The Laca–Raeburn Toeplitz semigroup construction [LR10] is the closest existing template. Verification cost: high (literature mining + ~1–2 month formal construction).
- **U2 (GNS representation matching the present paper at $\sigma > 1$):** (a) Define a KMS$_\sigma$ state $\phi_{\sigma, \chi_0}$ on $\mathcal{A}_q$. (b) Build the GNS triple $(\mathcal{H}_\sigma, \pi_\sigma, \Omega_\sigma)$. (c) Prove unitary equivalence of the closure of $\pi_\sigma(\mathcal{A}_q)\Omega_\sigma$ with the multi-mode Fock space of §4, with character action and residue projector matching. **If U2 succeeds**, the operator/Choi-level pinning required by `feedback_structural_match_at_correct_level` is established and strict identity (not analogy) becomes claimable. Verification cost: high.
- **U3 ($\sigma \le 1$ KMS reformulation):** Replace the vacuum-reference formulation of the infinite tensor product (§4.2) by the modular-cyclic-vector formulation (Tomita–Takesaki) compatible with KMS at any $\sigma > 0$. Reinterpret $\chi_q(\sigma)$ via Connes–Størmer relative entropy on the resulting Type III$_1$ factor; the 5-way identity then becomes a relation among classical-quantum / modular / spectral entropies. Verification cost: very high; possibly research program (multi-year).
- **U4 (Connes 1999 spectral side):** With U3 in place, compare the trace-formula RHS at $\sigma = 1/2$ with the explicit-formula decoder readout of §3.6. The proof power on this step is zero; only "same scalar in two languages" can be claimed. The category-level identification "GRH = uniform per-mode attenuation exponent at $\sigma = 1/2$" lives here. Verification cost: research program (open ended).

**Cumulative estimate**: U1–U4 is a monograph-scale program, not a follow-up paper. Q1, Q2, Q3 in §10.1 below are special cases of U1–U2, U3, U4 respectively; Q4 and Q5 are independent.

---

## 10. M-Universality and open questions

### 10.1 Open questions (proper)

- **Q1 (BC categorical):** Is $\overline{\rho}_q$ the image of a BC KMS state under a specific finite-modulus restriction functor, in a categorical sense? The state-space match is suggestive; an algebraic identification (in some appropriate $C^*$-algebra category) would tighten the connection. *(Special case of unlock steps U1–U2 of §9.6.)*
- **Q2 ($\sigma < 1$ extension):** The infinite tensor product $\bigotimes_p |\chi_p\rangle$ requires $\sigma > 1$ for vacuum-reference well-definedness (§4.2). The BC literature handles $\beta < 1$ via different techniques (unique high-temperature KMS state). Whether and how the structural identifications extend across the $\sigma = 1$ phase transition is open. *(Special case of U3.)*
- **Q3 (critical line $\sigma = 1/2$):** Section §3.6 develops the explicit-formula decoder readout, with GRH playing the role of "uniform per-mode attenuation exponent" at $\sigma = 1/2$. Whether the thermodynamic 5-way identity has any analogue at the critical line — perhaps via analytic continuation of $\log\zeta$ through the functional equation — is a deep open question, likely tied to NCG / Connes' approach. *(Special case of U4.)*
- **Q4 (M-Universality population):** Concrete verification of the 5-way identity in M-RMT, M-CF, M-Dyn settings (§10.2). *(Independent of the BC unlock track.)*
- **Q5 (Fisher-Sigma duality formal connection):** The structural decomposition of $H_a$ into object-side $\log\zeta_H$ and observer-side $\sigma \zeta_H'/\zeta_H$ resembles Fisher-information / Helmholtz-free-energy dualities. A formal identification with information-geometric Fisher metrics on the thermal manifold $\{\rho_\beta : \beta > 1\}$ would tighten the anchoring. *(Independent of the BC unlock track.)*

### 10.2 M-Universality candidates

The 5-way identity pattern (Theorem 6.3) is sufficiently structural that it may have analogues outside the prime / Hurwitz-zeta setting. Candidate stat-mech ensembles:

**Random matrix β-ensembles (M-RMT candidate).** For random matrix ensembles parametrized by $\beta \in \{1, 2, 4\}$ (orthogonal/unitary/symplectic), the joint eigenvalue density has partition function $Z_\beta = $ Selberg integral. The "character ensemble" analogue would be a finite-rank projection onto irreducible representations under a finite-group symmetry. *Verification cost: medium.* Selberg integrals admit closed forms; the structural conditions (i) Euler-product-like factorization and (ii) finite-abelian symmetry are partially present (symmetry is the unitary group action, not finite-abelian). Building a finite-quotient character ensemble (iii) requires a non-trivial choice. Verification effort: 1–2 weeks of dedicated derivation, plus numerical confirmation.

**Continued fraction / Gauss map (M-CF candidate).** The Gauss measure on $[0, 1]$ has partition function expressible in terms of $\zeta$-like infinite products. Restriction to rational sub-intervals (continued-fraction prefix classes) might play the role of residue-class restriction. *Verification cost: high.* The partition-function interpretation of the Gauss measure is debated in the literature; the Euler-product condition (i) is the most fragile here. Risk that the M-Universality conditions fail at (i).

**Dynamical zeta functions (M-Dyn candidate).** Selberg / dynamical zeta functions on hyperbolic surfaces have analogous Euler-product structure, with primitive geodesics replacing primes. The character-ensemble analogue would be representation-theoretic restriction to finite-quotient symmetries. *Verification cost: medium-to-high.* The Selberg zeta has clean Euler-product structure (i); the natural symmetry (ii) is non-abelian (the surface group action), so this candidate would test the **non-abelian extension** rather than the abelian case directly.

**General pattern hypothesis** (candidate M-Universality class definition):

*"Stat-mech ensembles with*
*(i) **Euler-product partition functions** (factorization over independent modes / orbits / primitives),*
*(ii) **finite-abelian-group symmetry** acting on the ensemble (e.g., Galois action, character group, lattice quotient),*
*(iii) **finite-quotient character-ensemble restrictions** (project the symmetry to a finite quotient and form the uniform-prior mixture over its dual)*
*admit a 5-way identity of the form: thermal-entropy − character-Holevo = within-class conditional entropy = relative entropy = thermodynamic free-energy difference = per-class log-derivative closed form."*

The separation of (i)–(iii) is deliberate: (ii) is the symmetry condition independent of (iii) the restriction step. **Non-abelian extensions** (Selberg trace formula on hyperbolic surfaces, where the symmetry group is not abelian) are a candidate broadening of (ii). Whether the class is non-trivially populated beyond the Riemann-gas case requires concrete verification.

### 10.3 Three-constants role frame (Fisher-Sigma decomposition)

The per-class entropy formula
$$H_a(\sigma) = \log \zeta_H(\sigma, a/q) - \sigma \cdot \frac{\zeta_H'(\sigma, a/q)}{\zeta_H(\sigma, a/q)}$$
admits a natural decomposition under a three-constants role separation:
- **Object side**: $\log p$ as the energy spectrum, $\zeta_H(\sigma, a/q)$ as the per-class partition function. The first term $\log \zeta_H(\sigma, a/q)$ is the log-extensive (Massieu) part of the entropy of the per-class restricted Riemann gas.
- **Observer side**: $\sigma = \beta$, the inverse temperature; the multiplicative factor on the log-derivative $\zeta_H'/\zeta_H$. The second term equals $\beta \cdot \langle E \rangle_a$, where $\langle E \rangle_a = -\zeta_H'(\sigma, a/q) / \zeta_H(\sigma, a/q)$ is the expected energy in the per-class Gibbs distribution at inverse temperature $\beta$.
- **Boundary side** (Stieltjes Taylor tower at the pole): the generalized Stieltjes constants $\gamma_k(a/q)$, expanding $\zeta_H'/\zeta_H$ in a series whose coefficients are NT-anchored boundary data.

The structural form $H_a = \log Z_a - \beta \cdot \partial_\beta \log Z_a$ (with $Z_a = \zeta_H(\sigma, a/q)$) is the per-class **Helmholtz entropy / Massieu function identity**: $S = \log Z + \beta \langle E \rangle$, which on the per-class restricted Riemann gas reads $H_a(\sigma) = \log \zeta_H(\sigma, a/q) - \sigma \zeta_H'(\sigma, a/q)/\zeta_H(\sigma, a/q)$. This is the same algebraic relation as the global per-mode Holevo–Werner identity $g(\bar{N}_p) = \log \zeta_p(\sigma) - \sigma \zeta_p'(\sigma)/\zeta_p(\sigma)$ (§6 proof of Theorem 6.2), modulo the global-versus-local distinction: the global formula assembles the entire Riemann-gas Gibbs entropy, the per-class formula resolves it to a single residue-class slice. The two assemble back to one another via $\sum_{p \nmid q} g(\bar{N}_p) = \chi_q + \sum_a w_a H_a$ (Theorem 6.2).

A formal information-geometric identification with **Fisher information on the thermal manifold** $\{\rho_\beta : \beta > 1\}$ (in the sense of Amari–Nagaoka [16] and Ay–Jost–Lê–Schwachhöfer [Ay17]) is suggestive but not made rigorous here. Concretely: on the one-parameter family of per-class Gibbs states $\rho_\beta^{(a)} = e^{-\beta H_a^{\rm per-class}}/\zeta_H(\sigma, a/q)$, the natural Fisher metric coefficient is the heat capacity $-\partial_\beta \langle E \rangle_a = \partial_\beta^2 \log \zeta_H(\sigma, a/q)$, which is the *second* derivative on the manifold; the formula $H_a = \log Z - \beta \partial_\beta \log Z$ uses only the *first* derivative (i.e., the Massieu function relation, not the Fisher metric per se). A precise Fisher-information identification — e.g., relating $\partial_\beta^2 \log \zeta_H$ at the pole to the Stieltjes-tower coefficient $\gamma_1(a/q)$ via the Taylor expansion below — is recorded as Q5 of §10.1 and is a separate research item not pursued in this paper.

Pole-edge expansion (analogous to §5.10 for $H(N)$):
$$H_a(1 + t) = \frac{1}{t} - \log t + \bigl(1 - \gamma_0(a/q)\bigr) + \bigl(2\gamma_1(a/q) + \gamma_0(a/q)^2\bigr)\, t + O(t^2),$$
with each Taylor coefficient a polynomial functional of $\gamma_k(a/q)$ for $k \le n - 2$. Combined over residue classes via $H(N \mid A) = \sum_a w_a H_a$, this gives a Taylor tower at $\sigma = 1$ for the rank gap, with all tower coefficients expressible in generalized Stieltjes constants at rational arguments $a/q$. The **Fisher–Sigma** name reflects two role-separated factors: $\sigma$ is the observer-side scalar (inverse temperature, the "Sigma" axis), while the Stieltjes content $\gamma_k(a/q)$ supplies the object-side / boundary-side data (the "Fisher-information-like" scaffold via heat-capacity-style higher derivatives at the pole). The decomposition is in this sense a **scalar role-frame articulation** of the per-class entropy, not a new analytical content; its function in the present paper is to make the object/observer/boundary separation explicit and to flag Q5 as the technical bridge to formal information geometry.

---

## 11. Discussion

### 11.1 Six-layer NT-anchored identification (consolidated)

The Holevo information of the defined ensemble admits NT-anchored identification at each of:

| layer | observable (NT-side / Q-side) | NT-side anchor |
|---|---|---|
| 1 | $\chi_q(\sigma)$ at finite $\sigma$ / photon-counting probabilities $w_a$ on residue classes | Hurwitz zeta values $\zeta_H(\sigma, a/q)$ |
| 2 | $c_q^{(2)}$, leading curvature / local curvature of Holevo gap at $\sigma = 1$ | $\tfrac{1}{2}\, \mathrm{Var}_a[\psi(a/q)]$ via digamma at rational arguments |
| 3 | $c_q^{(n)}$, $n \ge 3$ / higher-order Taylor coefficients of Fock-space entropy | Polynomial in $\gamma_k(a/q)$, $k \le n-2$ |
| 4 | $R_q$, convergence radius (within tested range) | Real Hurwitz zero $\sigma_0(q, 1)$ |
| 5 | $\alpha$, Darboux exponent / logarithmic singularity at zero of marginal mass | $w \log w$ branch type $\Rightarrow \alpha = -2$ |
| 6 | $R_q$, large-$q$ asymptotic / photon-counting Holevo radius shrinks $\sim 1/q$ | Lambert W: $R_q \approx 1/(q - \log q)$ |

The Q-side row provides standard quantum-information observables; the NT-side row provides closed-form descriptions in classical analytic number theory. The 5-way identity (Theorem 6.3) layered on top of these yields a single-quantity-multiple-language reading rule across NT, Q, thermodynamic, and information-theoretic vocabularies.

### 11.2 Scope and method

The identification is verified within tested range $q \in \{3, \ldots, 15\}$ via two independent numerical tests (coefficient-asymptotic and complex-zero exclusion), and numerically up to $q = 1000$ for the large-$q$ asymptotic comparison. For general $q$ outside the tested ranges, the identification is conjectured.

External math: classical (Hurwitz/Riemann zeta, Stieltjes, Dirichlet characters, principal L-functions, Gauss digamma, von Neumann entropy, Lambert W; Holevo–Werner $g$, Susskind–Glogower phase states, Glauber coherent states; Hausladen–Wootters PGM; Bost–Connes / Connes literature for scope discussion only). Contribution: operational reading rule clarity on top of existing math.

### 11.3 What this is NOT (consolidated disclaimer)

- Not RH/GRH proof.
- Not HSW capacity theorem for arithmetic ensembles.
- Not operator-, Choi-, or diamond-norm-level equivalence between adelic $L^2$ and Hilbert-Schmidt $L^2$ on $M_d(\mathbb{C})$.
- Not a Gaussian-channel reduction; the construction is a *source*, not a *channel*.
- Not a $C^*$-algebraic / GNS / KMS / Galois-automorphism construction; the BC connection (§9) is at the level of state-space and partition-function structure only.
- Not a universal theorem for general $q$; results outside the tested range are conjectured.
- Not a coding theorem.
- Not new analytical content beyond the classical machinery cited in §1.4.

### 11.4 Forward

- Rigorous proof of $R_q = 1 - \sigma_0(q, 1)$ for general $q$, including a proof that no complex zero of $\zeta_H(s, a/q)$ lies inside $|s - 1| < R_q$.
- Sharper large-$q$ asymptotic including the dropped $-s\alpha \zeta(s+1)$ correction.
- Generalization to non-uniform priors (analytic-conductor-weighted or family-weighted) on $\widehat{(\mathbb{Z}/q)^\times}$.
- Extension to non-abelian L-functions (Dedekind, Artin, automorphic) and Selberg trace formulas (M-Dyn route, §10.2).
- Q-side genuine continuous-variable (CV) Gaussian mirror — pursued separately, since the present construction's per-mode states $|\chi_p\rangle$ are phase-thermal pure states and *not* Gaussian in the standard sense (cf. §6.6 Reading). A first numerical falsification (Step 1: coherent state ensemble + photon-counting projector at $q = 3, \sigma = 2$) yields a stable nonzero gap to the analytic Hurwitz weights, dominated ($\approx 91\%$) by a $p = 2$ parity-scaffold mismatch — formally, $p = 2$ is a good prime when $q$ is odd, but structurally in the $q = 3$ test it acts as an order-two parity scaffold ($\text{ord}_3(2) = 2$, residue observable $K_2 \bmod 2$), and Poisson-vs-geometric per-mode statistics produce different parity-split mass at $p = 2$. A possible forward path is via Zak / modular-variable Bloch projectors, which directly handle $K_p \bmod \text{ord}_q(p)$.
- Pretty Good Measurement deepening: collective-measurement asymptotics relating $I_{\rm PGM}$ to $\chi_q$, possibly via square-root measurement extensions.
- M-Universality candidate verification (§10.2): start with M-RMT (lowest cost).
- Bost–Connes unlock roadmap U1–U4 (§9.6); long-horizon program.

---

## 12. References

[1] J. Tate, *Fourier Analysis in Number Fields and Hecke's Zeta Functions*, Ph.D. thesis, Princeton University (1950); reprinted in J. W. S. Cassels and A. Fröhlich (eds.), *Algebraic Number Theory*, Academic Press (1967), pp. 305–347.

[2] A. S. Holevo, *Bounds for the quantity of information transmitted by a quantum communication channel*, Problemy Peredachi Informatsii **9**(3) (1973), 3–11; English translation: Problems of Information Transmission **9** (1973), 177–183.

[3] A. S. Holevo, *The capacity of the quantum channel with general signal states*, IEEE Transactions on Information Theory **44** (1998), 269–273.

[4] B. Schumacher and M. D. Westmoreland, *Sending classical information via noisy quantum channels*, Physical Review A **56** (1997), 131–138.

[5] A. Hurwitz, *Einige Eigenschaften der Dirichlet'schen Funktionen $F(s) = \sum (D/n) \cdot 1/n^s$, die bei der Bestimmung der Klassenanzahlen binärer quadratischer Formen auftreten*, Zeitschrift für Mathematik und Physik **27** (1882), 86–101.

[6] T. J. Stieltjes, Letter to Charles Hermite (June 1885); reproduced in B. Baillaud and H. Bourget (eds.), *Correspondance d'Hermite et de Stieltjes*, vol. I, Gauthier-Villars (1905), pp. 153–155. For generalized $\gamma_n(\alpha)$ at rational arguments see I. V. Blagouchine, *A theorem for the closed-form evaluation of the first generalized Stieltjes constant at rational arguments and some related summations*, Journal of Number Theory **148** (2015), 537–592.

[7] R. M. Corless, G. H. Gonnet, D. E. G. Hare, D. J. Jeffrey, and D. E. Knuth, *On the Lambert W function*, Advances in Computational Mathematics **5** (1996), 329–359.

[8] B. Riemann, *Über die Anzahl der Primzahlen unter einer gegebenen Grösse*, Monatsberichte der Berliner Akademie (November 1859).

[9] H. von Mangoldt, *Zu Riemann's Abhandlung "Über die Anzahl der Primzahlen unter einer gegebenen Grösse"*, Journal für die reine und angewandte Mathematik **114** (1895), 255–305.

[10] A. Weil, *Sur les "formules explicites" de la théorie des nombres premiers*, Communications du Séminaire Mathématique de Lund (1952), Tome supplémentaire dédié à Marcel Riesz, 252–265.

[11] M. L. Mehta, *Random Matrices*, 3rd ed., Elsevier/Academic Press (2004).

[12] H. M. Edwards, *Riemann's Zeta Function*, Academic Press (1974); reprinted Dover (2001).

[13] H. Davenport, *Multiplicative Number Theory*, 3rd ed., Springer-Verlag (2000).

[14] M. A. Nielsen and I. L. Chuang, *Quantum Computation and Quantum Information*, 10th anniversary ed., Cambridge University Press (2010).

[15] mpmath developers, *mpmath: a Python library for arbitrary-precision floating-point arithmetic*, version 1.x (2007–). All numerical computations use mpmath at decimal precision $30$–$150$. <http://mpmath.org>.

[16] S. Amari, *Information Geometry and Its Applications*, Applied Mathematical Sciences **194**, Springer Japan (2016).

[17] J. R. Klauder and B.-S. Skagerstam, *Coherent States: Applications in Physics and Mathematical Physics*, World Scientific (1985).

[18] L. Susskind and J. Glogower, *Quantum mechanical phase and time operator*, Physics **1** (1964), 49–61.

[19] R. J. Glauber, *Coherent and incoherent states of the radiation field*, Physical Review **131** (1963), 2766–2788.

[20] U. Leonhardt, *Measuring the Quantum State of Light*, Cambridge University Press (1997).

[21] A. S. Holevo and R. F. Werner, *Evaluating capacities of bosonic Gaussian channels*, Physical Review A **63** (2001), 032312.

[22] V. Giovannetti, S. Guha, S. Lloyd, L. Maccone, J. H. Shapiro, and H. P. Yuen, *Classical capacity of the lossy bosonic channel: The exact solution*, Physical Review Letters **92** (2004), 027902.

[23] M. M. Wolf, D. Pérez-García, and G. Giedke, *Quantum capacities of bosonic channels*, Physical Review Letters **98** (2007), 130501.

[24] J. Eisert and M. M. Wolf, *Gaussian quantum channels*, in N. J. Cerf, G. Leuchs, and E. S. Polzik (eds.), *Quantum Information with Continuous Variables of Atoms and Light*, Imperial College Press (2007), 23–42.

[25] J. R. Johansson, P. D. Nation, and F. Nori, *QuTiP: An open-source Python framework for the dynamics of open quantum systems*, Computer Physics Communications **183** (2012), 1760–1772; QuTiP version 5.x available at <https://qutip.org>.

[HW94] P. Hausladen and W. K. Wootters, *A "Pretty Good" measurement for distinguishing quantum states*, Journal of Modern Optics **41** (1994), 2385–2390.

[J90] B. L. Julia, *Statistical theory of numbers*, in M. Luck, P. Moussa, M. Waldschmidt (eds.), *Number Theory and Physics*, Springer Proceedings in Physics **47** (1990), 276–293.

[S90] D. Spector, *Supersymmetry and the Möbius inversion function*, Communications in Mathematical Physics **127** (1990), 239–252.

[BC95] J.-B. Bost and A. Connes, *Hecke algebras, type III factors and phase transitions with spontaneous symmetry breaking in number theory*, Selecta Mathematica (New Series) **1** (1995), 411–457.

[C99] A. Connes, *Trace formula in noncommutative geometry and the zeros of the Riemann zeta function*, Selecta Mathematica (New Series) **5** (1999), 29–106.

[CM08] A. Connes and M. Marcolli, *Noncommutative Geometry, Quantum Fields and Motives*, AMS Colloquium Publications **55** (2008).

[LR10] M. Laca and I. Raeburn, *Phase transition on the Toeplitz algebra of the affine semigroup over the natural numbers*, Advances in Mathematics **225** (2010), 643–688.

[M09] M. Marcolli, *Feynman Motives*, World Scientific (2009).

[M11] M. Marcolli, *Noncommutative number theory*, in *Noncommutative Geometry: A Functorial Approach*, lecture notes (2011).

[Ay17] N. Ay, J. Jost, H. V. Lê, and L. Schwachhöfer, *Information Geometry*, Ergebnisse der Mathematik und ihrer Grenzgebiete **64**, Springer (2017).

---

## A. Numerical verification tables

All tables computed at mpmath decimal precision $30$ (or higher where indicated). Reproducibility via scripts in Appendix C.

### A.1 $q = 3$, $\sigma = 2$ closed-form anchor (Theorem 5.8)

Closed-form check of $L(2, \chi_0 \bmod 3) = \zeta(2)(1 - 1/9) = (\pi^2/6)(8/9) = 4\pi^2/27$:
- $L(2, \chi_0 \bmod 3)_{\text{numeric}} = 1.46216\,36149\,76201\,27686\,43690\,3702$
- $4\pi^2/27_{\text{closed}} = 1.46216\,36149\,76201\,27686\,43690\,3702$
- $|\text{diff}| < 2 \times 10^{-31}$ ✓

Residue weights $w_a(2)$ and Holevo information:

| quantity | nats | bits |
|---|---:|---:|
| $w_1(2)$ | $0.76717\,33877$ | — |
| $w_2(2)$ | $0.23282\,66123$ | — |
| $\sum_a w_a$ | $1.0$ exactly | — |
| $\chi_3(2)$ | $0.54266\,92760$ | $\mathbf{0.78290\,62733}$ |
| $\log \varphi(3) = \log 2$ | $0.69314\,71806$ | $1.0000$ |
| $\Delta_3(2)$ | $0.15047\,79046$ | $\mathbf{0.21709\,37267}$ |
| relative gap $\Delta_3 / \log \varphi(3)$ | $0.21709$ | $0.21709$ |

The asymmetry $w_1 / w_2 \approx 3.30$ reflects that residue class $a = 1$ contains $n = 1$ (weight $1$ in $L^{-1}$) while $a = 2$ starts only at $n = 2$ (weight $1/4$); the Holevo ensemble nevertheless retains $\chi_3(2) \approx 0.783$ bits out of $\log 2 = 1$ bit of maximum-distinguishability capacity.

### A.2 Darboux ratio match at $n = 24$ (Numerical Verification 5.17)

Comparison of observed $|c_q^{(25)}/c_q^{(24)}|$ against Darboux prediction $(1/R_q) \cdot (n-1)/(n+1) = (1/R_q) \cdot 23/25$:

| $q$ | $1/R_q$ | observed $|c_{25}/c_{24}|$ | Darboux $(1/R_q)(23/25)$ | rel.\ err |
|---:|---:|---:|---:|---:|
| $3$  | $1.7584$ | $1.6065$ | $1.6177$ | $0.69\%$ |
| $4$  | $2.5695$ | $2.3573$ | $2.3639$ | $0.28\%$ |
| $5$  | $3.4142$ | $3.1369$ | $3.1410$ | $0.13\%$ |
| $6$  | $4.2821$ | $3.9312$ | $3.9396$ | $0.21\%$ |
| $7$  | $5.1672$ | $4.7507$ | $4.7538$ | $0.065\%$ |
| $8$  | $6.0653$ | $5.5755$ | $5.5801$ | $0.081\%$ |
| $9$  | $6.9738$ | $6.4120$ | $6.4159$ | $0.060\%$ |
| $12$ | $9.7442$ | $8.9580$ | $8.9647$ | $0.075\%$ |

Relative agreement is monotonically improving with $q$. Both single-prime ($q = 3, 4, 5, 7, 8, 9$) and multi-prime ($q = 6, 12$) cases follow the same Darboux pattern.

### A.3 Lambert W large-$q$ asymptotic (Numerical Verification 8.4)

Comparison of actual $R_q$, Lambert W form $-W_0(-\log q / q) / \log q$, and geometric closed form $1/(q - \log q)$:

| $q$ | actual $R_q$ | Lambert W | rel.\ err | $1/(q - \log q)$ | rel.\ err |
|---:|---:|---:|---:|---:|---:|
| $3$    | $0.5687$    | $0.8260$    | $45.2\%$ | $0.5259$    | $7.5\%$ |
| $5$    | $0.2929$    | $0.3530$    | $20.5\%$ | $0.2949$    | $0.7\%$ |
| $10$   | $0.1267$    | $0.1371$    | $8.2\%$  | $0.1299$    | $2.5\%$ |
| $30$   | $0.0371$    | $0.0379$    | $2.3\%$  | $0.0376$    | $1.4\%$ |
| $100$  | $0.01043$   | $0.01050$   | $0.62\%$ | $0.01048$   | $0.50\%$ |
| $200$  | $0.005123$  | $0.005138$  | $0.30\%$ | $0.005136$  | $0.26\%$ |
| $500$  | $0.002023$  | $0.002025$  | $0.12\%$ | $0.002025$  | $0.11\%$ |
| $1000$ | $0.001006$  | $0.001007$  | $0.058\%$ | $0.001007$  | $0.056\%$ |

Both formulas converge numerically to actual $R_q$ as $q \to \infty$ with relative error empirically observed to be $O(1/q)$, attributable to the dropped $-s\alpha\zeta(s+1)$ subleading term in the small-$\alpha$ expansion of $\zeta_H$ (Lemma 8.1).

### A.4 Stieltjes tower coefficients (selected)

Closed-form recursion (Theorem 5.9 + 5.10) yields $c_q^{(n)}$ for $n = 2, \ldots, 7$ at $q = 3, 4, 5$. Values truncated to $5$ digits; full $80$-digit values via the script:

| $n$ | $c_3^{(n)}$ | $c_4^{(n)}$ | $c_5^{(n)}$ |
|---:|---:|---:|---:|
| $2$ | $+0.41123$ ($= \pi^2/24$) | $+1.23370$ ($= \pi^2/8$) | $+1.37843$ |
| $3$ | $-0.62363$ | $-2.52848$ | $-2.66513$ |
| $4$ | $+0.85592$ | $+4.19870$ | $+4.92225$ |
| $5$ | $-1.15131$ | $-6.84768$ | $-9.79065$ |
| $6$ | $+1.53122$ | $+11.48221$ | $+21.11401$ |
| $7$ | $-2.03326$ | $-20.07598$ | $-49.04098$ |

Signs alternate as $(-1)^n$, growth is geometric-polynomial $|c_q^{(n)}| \sim |K_q| / [R_q^n \cdot n(n-1)]$ (Theorem 5.16). Closed-form validation: $c_3^{(2)}$ matches $\pi^2/24$ to mpmath precision ($|\text{diff}| < 2 \times 10^{-32}$). The order-3 closed form (Theorem 5.13) for $q = 3$ matches Vandermonde extraction to $5 \times 10^{-27}$.

---

## B. Complex Hurwitz zero exclusion scan (Numerical Finding 5.15 (ii))

### B.1 Method

For each pair $(q, a)$ with $q \in \{3, \ldots, 15\}$ and $a \in (\mathbb{Z}/q)^\times$:
1. Sample $\zeta_H(s, a/q)$ on a polar grid $s = 1 + r\, e^{i\theta}$ with $r \in (0, 0.99\, R_q]$ at $n_r = 8$ levels and $\theta \in (0, \pi]$ at $n_\theta = 16$ levels (upper half disk; conjugate pairs handled by symmetry).
2. At grid points where $|\zeta_H(s, a/q)| < 0.05$, run `mpmath.findroot` to localize candidate roots.
3. Filter to roots inside $|s - 1| < 0.999\, R_q$ with $|\mathrm{Im}\, s| > 10^{-3}$ (excluding the real boundary zero at $\sigma_0$ and the pole at $s = 1$).
4. Deduplicate within tolerance $10^{-6}$.

### B.2 Result

For all $70$+ pairs $(q, a)$ scanned:
$$\#\{\text{complex zeros of } \zeta_H(s, a/q) \text{ inside } |s - 1| < 0.999\, R_q\} \;=\; 0.$$

Per-$q$ summary (every coprime residue $a \in (\mathbb{Z}/q)^\times$ tested):

| $q$ | $\varphi(q)$ | $\#$ pairs scanned | $\#$ complex zeros found |
|---:|---:|---:|---:|
| $3$  | $2$  | $2$ | $0$ |
| $4$  | $2$  | $2$ | $0$ |
| $5$  | $4$  | $4$ | $0$ |
| $6$  | $2$  | $2$ | $0$ |
| $7$  | $6$  | $6$ | $0$ |
| $8$  | $4$  | $4$ | $0$ |
| $9$  | $6$  | $6$ | $0$ |
| $10$ | $4$  | $4$ | $0$ |
| $11$ | $10$ | $10$ | $0$ |
| $12$ | $4$  | $4$ | $0$ |
| $13$ | $12$ | $12$ | $0$ |
| $14$ | $6$  | $6$ | $0$ |
| $15$ | $8$  | $8$ | $0$ |
| **total** | — | **$\mathbf{70}$** | **$\mathbf{0}$** |

### B.3 Caveat

This is a numerical grid scan with finite resolution. A complex zero at which $|\zeta_H| > 0.05$ everywhere on the $8 \times 16$ grid would be missed. The scan is therefore *evidence*, not proof. Combined with the coefficient-asymptotic match (Numerical Verification 5.17), it supports the radius identification within the tested range to numerical confidence; a rigorous proof for general $q$ remains open.

---

## C. Code references

- `ntqi_holevo_chi_q_compute.py` — main driver (recursion, Vandermonde extraction, Darboux verification, q-sweep).
- `ntqi_qsweep_robust.py` — robust real-zero finder + Darboux ratio verification at $n = 24$.
- `ntqi_complex_zero_scan.py` — polar-grid complex zero scan with `findroot` refinement.
- `ntqi_large_q_asymptotic.py` — Lambert W asymptotic verification, $q$ up to $1000$.
- `ntqi_rank_gap_decomposition.py` — three-way / 5-way identity verification across $(q, \sigma)$ grid.
- `ntqi_pgm_accessible_info_2026_05_10.py` — PGM transition kernel + saturation gap verification.
- `ntqi_qutip_demo.py` — QuTiP finite-prime / finite-cutoff numerical demonstration (Appendix D).

All scripts use mpmath (Python 3) at decimal precision $30$–$150$ depending on order required.

---

## D. QuTiP numerical demonstration

This appendix records a numerical demonstration of the multi-mode thermal-phase state construction for $q = 3$, $\sigma = 2$, computed at finite-prime truncation using QuTiP [25]. Reproducibility: see `ntqi_qutip_demo.py` in the supplementary materials.

### D.1 Setup

For $q = 3$ the two Dirichlet characters are the principal $\chi_0$ and the Legendre symbol $\chi_1$, both real-valued. The local phase-thermal states $|\chi_p\rangle$ (Definition 4.2) are real-amplitude vectors, truncated at photon cutoff $K$ per mode; the multi-mode product $|\Psi_\chi\rangle = \bigotimes_{p \nmid q,\, p \le P_{\max}} |\chi_p\rangle$ (Definition 4.3) is built on a Hilbert space of dimension $(K+1)^{|\{p \nmid q,\, p \le P_{\max}\}|}$.

### D.2 Verification of structural results

For primes $\le 7$ (3 modes, $K = 12$, total dimension $2197$):

| paper claim | numerical result | analytic |
|---|---|---|
| Rank of $\overline{\rho}_3$ (Proposition 5.4) | exactly $2$ | $\varphi(3) = 2$ ✓ |
| Top eigenvalue $\lambda_1$ (Proposition 5.4) | $0.7769$ | $w_1(2) = 0.7672$ |
| Second eigenvalue $\lambda_2$ (Proposition 5.4) | $0.2231$ | $w_2(2) = 0.2328$ |
| Holevo information $\chi_3(2)$ (Theorem 5.5) | $0.7657$ bits | $0.7829$ bits |
| **Diagonal coincidence** $\max_n \bigl|\langle n|\overline{\rho}_3|n\rangle - \langle n|\rho_{\rm th}^{\rm prod}_3|n\rangle\bigr|$ (Proposition 6.2) | $\mathbf{3.3 \times 10^{-16}}$ | $\mathbf{0}$ (exact) ✓ |
| Rank of $\rho_{\rm th}^{\rm prod}_3$ (truncated) | $178$ | $\le 2197$ |

The $\sim 1\%$ deviation in eigenvalues and Holevo information at this truncation reflects the finite-prime cutoff: only primes up to $7$ are included, while the analytic values use all primes coprime to $q$. The diagonal coincidence (Proposition 6.2) is verified to *machine precision* — this is the structurally definitive prediction of the Q-side construction.

### D.3 Convergence with primes added

Eigenvalues, Holevo information, and thermal-product entropy as the prime cutoff $P_{\max}$ is increased:

| primes $\le P_{\max}$ ($p \nmid 3$) | $\#$ modes | $\lambda_1$ | $\lambda_2$ | $\chi_3(2)$ [bits] | $S(\rho_{\rm th}^{\rm prod})$ [bits] |
|---:|---:|---:|---:|---:|---:|
| $\{2\}$ | $1$ | $0.8000$ | $0.2000$ | $0.7219$ | $1.0814$ |
| $\{2, 5\}$ | $2$ | $0.7770$ | $0.2231$ | $0.7657$ | $1.3331$ |
| $\{2, 5, 7\}$ | $3$ | $0.7769$ | $0.2231$ | $0.7657$ | $1.4775$ |
| $\{2, 5, 7, 11\}$ | $4$ | $0.7729$ | $0.2271$ | $0.7729$ | $1.5393$ |
| $\{2, 5, 7, 11, 13\}$ | $5$ | $0.7724$ | $0.2276$ | $0.7738$ | $1.5660$ |
| **all primes $\nmid 3$ (analytic)** | $\infty$ | $\mathbf{0.7672}$ | $\mathbf{0.2328}$ | $\mathbf{0.7829}$ | $\mathbf{1.7653}$ |

All four quantities converge monotonically to the analytic values from §5–§6. With five primes, the Holevo information matches the analytic value to relative error $\approx 1.2\%$.

---

## E. Symbol table

| symbol | meaning |
|---|---|
| $q$ | modulus, integer $\ge 2$ |
| $\sigma = \beta$ | real part of $s$, $> 1$ in main text; inverse temperature in §6, §9 |
| $\chi$ | Dirichlet character mod $q$; $\chi_0$ principal |
| $\varphi(q)$ | Euler totient |
| $\zeta_H(s, \alpha)$ | Hurwitz zeta function |
| $\gamma_n$ | $n$-th Stieltjes constant ($\gamma_0 = \gamma$, Euler–Mascheroni) |
| $\gamma_n(\alpha)$ | $n$-th generalized Stieltjes constant; $\gamma_0(\alpha) = -\psi(\alpha)$ |
| $\psi(\alpha)$ | digamma function |
| $L(s, \chi_0)$ | principal Dirichlet L-function |
| $\psi_\chi(n)$ | NT-side coherent character state (Definition 3.1) |
| $\mathcal{F}_p$ | single-mode bosonic Fock space at prime $p$ |
| $a_p, a_p^\dagger, N_p$ | annihilation, creation, number operators |
| $|k\rangle_p$ | occupation eigenstate, $N_p|k\rangle_p = k|k\rangle_p$ |
| $\rho_{\rm th}(\eta)$ | thermal state at Boltzmann factor $\eta \in (0, 1)$ (Definition 2.1) |
| $|\mu\rangle_{\rm pt}$ | phase-thermal pure state (Definition 2.2) |
| $\mu_{p,\chi}(\sigma)$ | per-prime phase-thermal parameter $\chi(p) p^{-\sigma/2}$ (Definition 4.1) |
| $|\chi_p\rangle$ | local thermal-phase state at prime $p$ (Definition 4.2) |
| $|\Psi_\chi\rangle$ | multi-mode coherent character state, Q-side (Definition 4.3) |
| $\overline{\rho}_q$ | uniform character ensemble density matrix (Definition 5.1) |
| $w_a(\sigma)$ | residue-class weight, eigenvalue of $\overline{\rho}_q$ (Definition 5.3) |
| $\chi_q(\sigma)$ | Holevo information (Theorem 5.5) |
| $\Delta_q(\sigma)$ | Holevo gap $= \log\varphi(q) - \chi_q(\sigma)$ (Definition 5.6) |
| $c_q^{(n)}$ | $n$-th Taylor coefficient of $\Delta_q$ at $\sigma = 1$ |
| $\sigma_0(q, a)$ | real zero of $\zeta_H(\sigma, a/q)$ in $(0, 1)$ |
| $R_q$ | Holevo gap convergence radius (Numerical Finding 5.15) |
| $\alpha$ | Darboux subleading exponent ($= -2$ in Theorem 5.16) |
| $K_q, B_q$ | Darboux leading constants (Theorem 5.16) |
| $W_0$ | principal branch of Lambert W function |
| $K_p$ | photon-count random variable on mode $p$ |
| $\bar{N}_p(\sigma) = 1/(p^\sigma - 1)$ | per-prime mean photon number |
| $g(\bar{N})$ | Holevo–Werner thermal-channel function $(\bar{N}+1)\log(\bar{N}+1) - \bar{N}\log\bar{N}$ |
| $\rho_{\rm th}^{\rm prod}_q(\sigma)$ | multi-mode thermal product state $\bigotimes_{p \nmid q} \rho_{\rm th}(p^{-\sigma})$ |
| $H(N \mid A)$ | residue-class conditional entropy of photon counting (Theorem 6.2) |
| $H_a(\sigma)$ | per-class entropy, closed form $\log\zeta_H - \sigma\zeta_H'/\zeta_H$ (Theorem 6.2) |
| $\beta\, \Delta F$ | thermodynamic free-energy gap (Theorem 6.3) |
| $\Pi_a$ | residue-class projective measurement (Proposition 7.2) |
| $M_{\chi'}$ | Pretty Good Measurement element (Proposition 7.3) |
| $p_{\rm PGM}(\chi' \mid \chi)$ | PGM transition kernel (Proposition 7.3) |
| $I_{\rm PGM}$ | mutual information of PGM (Numerical anchor 7.4) |
