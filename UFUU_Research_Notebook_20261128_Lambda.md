# UFUU Research Notebook — 2026-11-28
## The Cosmological Constant: Corrections, Tests, Mechanism, and the Pentagram Conjecture

**Author:** W. Jason Tuttle (ORCID 0009-0003-3830-0551), working session with Claude; adversarial cross-checks by Grok
**Supporting files:** `20261128/` (see the manifest at the end)
**Status in one line:** UFUU has a credible mechanism for a tiny Λ and a pinned-down target. The one remaining number (the Planck-scale coupling) has a geometric candidate, the pentagram stroke, that was found *after* the target was known and still needs an independent derivation.

---

## 0. How this session started
Mister Knauf (@daniel_knauf) posted on X, Nov 28 2026, a formula Grok had produced as "the formula that unifies QM and GR":

𝒵[g,ψ] = ∫𝒟g 𝒟ψ exp( (i/ħ) ∫√−g [ c⁴R/16πG + ℒ_matter + (ħ/2) Tr log Δ_g ] d⁴x )

It is the standard formal path integral for gravity plus matter, and it has the following problems:
- ∫𝒟g is undefined. Gravity is non-renormalizable, so this is the genuinely open problem.
- The one-loop Tr log term is placed inside the integrand, which double-counts it.
- The notation 𝒵[g,ψ] uses integrated variables as arguments.
- **There is no cosmological-constant term.**

UFUU's natural move is to replace ∫𝒟g with a sum over fold histories truncated at finite depth. The rest of this session went after the missing Λ.

---

## 1. Corrections to the Plasma Fold Letter (April 2026)
The revised letter is `20261128/plasma_fold_letter_rev_202611.docx`. The original is unchanged.
1. **Exponent.** (ℓ_Pl/L_H)⁴ gives ~10⁻²⁴⁴. The correct relation is ρ_Λ ~ M_Pl²/L_H² = (ℓ_Pl/L_H)² M_Pl⁴ ~ 10⁻¹²² M_Pl⁴, which follows from the letter's own CKN inequality.
2. **Exact relation added:** Λℓ_Pl² = 3Ω_Λ(ℓ_Pl/L_H)², with 3Ω_Λ ≈ 2.05 (Planck 2018).
3. **Circularity flagged.** The (ℓ_Pl/L_H)² scaling holds for any universe dominated by vacuum energy. Only the O(1) prefactor carries content.
4. **Infrared scale.** The letter's equation uses the Hubble radius, not the 147 Mpc sound horizon. Using r_s would overshoot by ~450×. The ratio r_s/L_H ≈ 0.033 is what the fold must eventually connect.
5. **Citation.** Blinov & Draper (2021) propose depleted densities of states as an *alternative* to CKN; they do not confirm that CKN predicts Λ.
6. **Symbol clash.** The letter's α, β (entanglement-response coefficients) are not the Triad's α, β.

---

## 2. A firm structural result: which F
- **Möbius fold** F(a,b) = |(φz+1)/(z+φ)|, z = a+ib. Across depths 10–18 and three leaf initializations (binary fraction, uniform random, constant), every root lies in **1.1346617 – 1.1346628**. It has a leaf-independent vacuum.
- **Triad sine fold** F(a,b) = ½(a+b) + ε(a−b) + α sin(φab + a² − b²). Its roots scatter from **−4.51 to +2.13**. It has no universal vacuum. Its diagonal fixed point √(π/φ) = 1.393 is never reached, because the two children are never equal.
- **Reading.** The Triad (non-commutativity, nonlinearity, partial irreversibility) is the list of *required properties*. The Möbius fold is the realization that has a universal vacuum. ε = 0.618, α = 0.420, β = 0.037 are parameters of the illustrative fold, not physical constants.
- **The vacuum is exact.** U* = 1.1346628498… is the unique positive root of **2U⁴ + 2φU³ − φ²U² − 2φU − 1 = 0**.
- **Contraction.** ∂F/∂a = 0.104 and ∂F/∂b = 0.150 at U*. The diagonal multiplier is λ = 0.253951543…, a root of a quartic over ℚ(√5); it is *not* 1/4. The root's distance from U* shrinks by λ per level.

---

## 3. Tests run (each rule written down before evaluation unless marked otherwise)

| # | Hypothesis | Result | Verdict |
|---|---|---|---|
| T1 | Retrofit search: ~410k expressions in φ, α, β, π, 2, 3, 17, e, 2^(1/12), U* against Ω_Λ | Hits at every complexity level equal the chance expectation | Numerology carries **no evidential weight** |
| T2 | Ω_Λ = U*⁻³ = 0.684541 (exponent from r_eff = 2³, May 2026 qubit note) | −0.02σ vs Planck, −2.1σ vs DESI BAO. But a constant conformal factor is pure gauge and cannot produce an energy ratio (Grok and Claude agree) | **Withdrawn** from the letter; kept as a recorded coincidence |
| T3 | Ω_Λ = P(gauge-channel root lands on a fixed point), mod-17 channel, exact | 0.4997 vs 0.6847 (−25σ) | **FAIL** |
| T4 | Λ = vacuum residual at a finite fold depth N (needs N ≈ 204) | A uniformly contracting fold has no intrinsic stopping depth (Grok agrees) | **FAIL as stated** |
| T5 | Marginal φ⁴ ingredient via Dyson hierarchical model | φ⁴ is infrared-free, the wrong sign (Grok agrees). The D_eff = 0.41 mapping is invalid | **Dropped** |
| T6 | Asymptotically free, non-abelian ingredient (Migdal–Kadanoff, 4D SU(2), b = 2) | AF appears with no tuning: Δβ = 0.2503 per doubling vs 0.2575 continuum one-loop | **Mechanism confirmed** |
| T7 | Blind Grok coupling for the golden generator (new chat, target not shown) | Rapidity (3/2)ln φ = 0.7218 (verified). Rule 1 gives 1/α = 6.03; Rule 2 gives 24.1. Target 82.5–85.7 | **FAIL (both)** |

**Lesson from T1–T3.** Ω_Λ is epoch-dependent: it was ≈ 0 at recombination and tends to 1 in the far future. A timeless fixed point can't predict it without also fixing "now". **The well-posed target is Λ itself.**

---

## 4. The mechanism (what holds up)
- **Asymptotic freedom from non-commutativity.** A non-abelian (non-commuting) block-doubling recursion in 4D generates an exponentially small infrared scale from an O(1/100) coupling. This is dimensional transmutation, the same reason Λ_QCD ≪ M_Pl. UFUU's first Triad property supplies the non-abelian structure.
- **Condensate reading (standard).** ρ_Λ ≈ κ·Λ_c⁴. From the Planck scale, ρ_Λ^(1/4) = 2.24 meV takes ~102 doublings, to L_c ≈ 0.088 mm.
- **Not new by itself.** Dark energy from a hidden confining SU(N) sector is in the literature (e.g. arXiv:1602.06557, 1410.6620, 2104.12798). UFUU's addition would be: *the fold tree is the block-doubling recursion, and non-commutativity supplies the asymptotic freedom.*
- **Limit.** This explains the size of one contribution. The cancellation of everything else (SM loops, phase transitions) is the "old" cosmological constant problem. UFUU's answer to that ("the vacuum is not a mode sum") remains a separate, contestable claim.

---

## 5. Locked target (two-loop, SU(2) / SU(3), κ ∈ [0.1, 10], μ ∈ {M_P, reduced M_P})
Fixed before any candidate coupling was evaluated (sha256 7781d82c…; `20261128/LOCK_TARGET_20261128.md`).
- **SU(2): 1/α ∈ [82.5, 85.7]** at the Planck scale (g² ∈ [0.1466, 0.1523]).
- **SU(3): 1/α ∈ [123.7, 128.6]**.
- **Trials budget.** A random guess hits the SU(2) window with p ≈ 0.8%. At most 3 rules may be evaluated per target.
- **What the backwards analysis showed.** The golden generator is too large a step (strong coupling at the Planck scale, so no hierarchy). A Λ-sized hierarchy needs the elementary step near the identity: rapidity ≈ 0.19, not 0.72.

---

## 6. The pentagram-stroke conjecture (found AFTER the target was known)
- **The observation.** A search over simple fractions k·ln φ (94 rules) found one hit: **rapidity = (2/5)·ln φ = 0.19248**. With g = 2α (Grok's blind convention), g² = 0.14820 and **1/α = 84.79**, in the middle of the SU(2) window. One hit in 94 tries at p ≈ 0.8% is roughly what chance gives, so the match alone is not evidence.
- **Geometric meaning.** A pentagram inscribed in a pentagon leaves an inner pentagon scaled by **1/φ²** (sin 18°/sin 54° = 0.382, verified). One full pentagram, five strokes, has rapidity 2·ln φ. **One stroke is (2/5)·ln φ.**

**Independent support (predates today):**
- April 11, 2026 log: "Quasicrystalline spatial order emerges from golden ratio recursion" (Penrose / five-fold).
- OP7 notebook: Mackay icosahedra and Shechtman quasicrystals as anchors.
- Five-fold symmetry lives in **SU(2)**: the binary icosahedral group, built from φ, is a finite subgroup of SU(2). The rule hits the SU(2) window, not SU(3), so the group selection is consistent.

**Second consequence (a commitment).** Two-loop running of the pentagram coupling gives a confinement scale of **2.8 meV from the full Planck mass**, which matches the observed 2.24 meV with κ ≈ 0.4. From the reduced Planck mass it gives 0.56 meV, which would need κ ≈ 260. The conjecture therefore commits to the **full Planck mass** as the fold's elementary scale.

**What is still chosen, not derived:**
1. One fold step = one pentagram stroke. Alternatives include one step per pentagram (1/α ≈ 3.4, fail) and one step per vertex.
2. The rapidity-to-coupling convention g = 2α (Grok's committed choice; the runner-up was g = α).

**What makes it airtight.** Show that the non-commuting fold must advance one pentagram stroke per level, for example that its generator must lie in the binary icosahedral group or that the quasicrystal order forces it, *without reference to Λ*. Then 2/5, SU(2), and 1/α ≈ 85 follow from geometry, and Λ becomes a prediction.

---

## 7. Falsifiable commitments if the conjecture is adopted
- **w = −1 exactly** at all epochs (Λ from a confined vacuum condensate). DESI DR2 currently prefers w₀ > −1 at ≲ 3σ in some combinations, so evolving dark energy would kill this.
- **Hidden sector is SU(2)**, pure Yang–Mills, confining at ~meV (L_c ~ 0.1 mm).
- **Elementary scale = full Planck mass** (not reduced).

---

## 8. Rules for continuing this work (so we don't forget)
1. **Write it down first.** Any rule meant to *predict* a number is written into a dated file before it is evaluated. Post-hoc finds are allowed, but they are labeled "found after the target was known".
2. **Declare the trials budget.** Before searching, compute the window's chance-hit rate and cap the number of rules.
3. **Blind proposals.** When Claude has already seen the target, get candidate rules from a source that hasn't (a fresh Grok chat), and evaluate them exactly as stated.
4. **One success needs two checks.** A post-hoc rule becomes evidence only with an independent derivation *or* a second, unfitted prediction.
5. **Ω_Λ is not a target.** Use Λ (or ρ_Λ) in Planck units.
6. **Adversarial review.** Prompt Grok to attack, not encourage. Record its objections whether or not they are welcome.

---

## 9. Next steps (in order)
1. **Pentagram derivation.** Build the non-commuting fold with SU(2) link variables. Test whether requiring the generator to lie in (or be generated by) the binary icosahedral group forces a step of (2/5)·ln φ per level. Write the rule first.
2. **Stroke-vs-vertex question.** Decide from the fold's tree structure, not from Λ, what one "level" corresponds to in the pentagram.
3. **Continuum limit.** Show that the fold sum reproduces √−g R with the correct G (Emergent GR paper).
4. **Riemann hypothesis watch.** Levent Alpöge (Anthropic) announced a Claude-assisted proof, validated by outside experts within a day (Scientific American, Nov 25 2026). Its techniques are not yet human-readable. If the eventual exposition gives the zeros as a spectrum (Hilbert–Pólya), test whether a UFUU tree operator reproduces it. Do not mine its constants for Λ.
5. **Letter.** Commit the revised plasma letter. Add the pentagram conjecture to the letter only after step 1 succeeds.

---

## 10. Grok chats (private, on Jason's X account)
- **"Physics Tree Fixed Point to OmegaLambda Check"** — adversarial reviews of T2, T4, T5, T6.
- **"Lattice Fold Gauge Coupling Definition"** — blind coupling proposal (T7).

## 11. Manifest of `20261128/`
| File | Contents |
|---|---|
| plasma_fold_letter_rev_202611.docx | Corrected letter (Section 1) |
| PREREGISTRATION_20261128.md | T3 rule + result |
| PREREG_DEPTH_20261128.md | T4 rule + result, closed form of λ |
| PREREG_MARGINAL_20261128.md | T5/T6 rule, MK results, Grok review |
| LOCK_TARGET_20261128.md | Locked target, trials budget, T7 blind results |
| search.py | T1 retrofit search with chance baseline |
| native.py | U* quartic, entropy-rate check |
| reconcile.py | Möbius vs Triad partials and roots |
| gauge_omega_test.py | T3 exact gauge-channel calculation |
| fold_depth_test.py | Root-residual scaling λ per level |
| migdal_kadanoff_su2.py | T6 SU(2) MK recursion |
| target.py | Two-loop target window |
| pentagram_check.py | Pentagram ratio, (2/5)·ln φ coupling, predicted Λ_c |
