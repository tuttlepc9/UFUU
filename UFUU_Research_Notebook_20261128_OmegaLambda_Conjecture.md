# UFUU Research Notebook — 2026-11-28
## Conjecture: Ω_Λ = U*⁻³ (status: open, failed first adversarial review)

### Result worth keeping
- The Möbius fold F(a,b) = |(φz + 1)/(z + φ)|, z = a + ib, has a leaf-independent vacuum. Across depths 10–18 and three leaf initializations (binary fraction, uniform random, constant 0.5), every root lies between 1.1346617 and 1.1346628.
- The illustrative triad fold F(a,b) = ½(a+b) + ε(a−b) + α sin(φab + a² − b²) does not. Its roots scatter between −4.51 and +2.13. Its diagonal fixed point √(π/φ) = 1.393 is never reached by a real tree, because the two children are never equal.
- Reading: the triad (non-commutativity, nonlinearity, partial irreversibility) is the list of required properties, and the Möbius fold is the realization that has a universal vacuum.
- U* is the unique positive root of 2U⁴ + 2φU³ − φ²U² − 2φU − 1 = 0, so U* = 1.1346628498…
- Contraction near the fixed point: ∂F/∂a = 0.104 and ∂F/∂b = 0.150, for a diagonal multiplier of 0.254. With random leaves, the per-level spread ratio settles near 0.18.

### The conjecture
Ω_Λ = U*⁻³ = 0.684541. Equivalently, Λℓ_Pl² = 3U*⁻³(ℓ_Pl/L_H)², with w = −1.
- Planck 2018: Ω_Λ = 0.6847 ± 0.0073, a difference of −0.02σ.
- DESI DR2 BAO alone (ΛCDM): Ω_Λ = 0.7025 ± 0.0086, a difference of −2.1σ.
- The exponent 3 = log₂ r_eff, with r_eff = 8 taken from the May 2026 Qubit Ceiling note. The ternary-α variant (r_eff = 12) gives 0.636, which is 6.7σ below Planck.

### Why it stays out of the letter for now
- **Retrofit statistics.** A search of about 410k expressions built from φ, α, β, π, 2, 3, 17, e, 2^(1/12) and U* found exactly the number of 1σ hits expected by chance at every complexity level. Under a flat prior on [0.5, 0.9], a single number lands within 1σ of Planck about 4% of the time.
- **Two postulates, not one.** First, the three binary distinctions per layer must be identified with spatial axes. Second, the fold value U* must be identified with a length scale. Nothing in the recursion supplies either step. The address space scales by ½ per split, and the value space contracts by 0.254 per level, which gives a similarity dimension of log 8 / log(1/0.254) = 1.52, not 3.
- **Gauge objection (decisive as framed).** The candidate map takes U as a conformal factor, g_ij = U²δ_ij, so √g = U³. But at the vacuum U = U* everywhere, which makes it a constant conformal factor. A constant conformal factor is a choice of units: it is unobservable and sources no energy density. Ω_Λ = ρ_Λ/ρ_crit is a ratio of two energy densities. A uniform rescaling cannot produce it.
- **External review.** Grok, prompted adversarially on 2026-11-28, independently reached both of these objections.

### What would revive it
Ω_Λ needs a ratio of two physically different contents, vacuum versus matter plus radiation. A derivation therefore has to show the fold producing a non-vacuum component, such as the gauge channel's FP4/FP13/CYCLE2 basins, and fixing its weight relative to the vacuum. The only acceptable form is a pre-registered calculation: define the ratio from the fold first, then compare it to 0.685.
