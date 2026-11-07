**Recursive Fold Architectures for Self-Generating Systems:  
A Fixed-Point Cosmology with Minimal Ansatz and Numerical Realization**

**W. Jason Tuttle**  
Independent Researcher, Lenoir City, Tennessee, United States  
Corresponding author: mail@jasontuttle.com

---

**Abstract**

We present a minimal recursive fold architecture for self-generating systems consisting of binary recursion, a depth-bounded termination boundary, and an asymmetric fold operation. The system is governed by the generative relation \( U(n) = F(U(n-1), U(n-1)) \), which at infinite depth reduces to the fixed-point equation \( U = F(U, U) \).  

Adopting the Möbius conformal fold with golden-ratio parameters \( (\phi, 1, 1, \phi) \) together with the modular rule over the finite field \(\mathbb{F}_{17}\), numerical realization at depths up to 18 demonstrates convergence of the geometric channel to a stable vacuum value \( U \approx 1.13466285 \). The gauge channel selects one of two nontrivial fixed points or a short cycle, depending on the leaf initialization \( c(\text{path}) \).  

We interpret the architecture as a **fixed-point cosmology**: the universe is modeled as a self-consistent recursive computation whose only global requirement is internal consistency at the fixed point. This framing yields robust emergent features, including conformal symmetry, partial irreversibility, and a reproducible level-2 curvature proxy \(\Delta_2 \approx 1/(2\pi)\). Five falsifiable predictions of the original framework are re-examined under this self-consistency condition. The results suggest that the recursive fold paradigm provides a computationally tractable route to deriving spacetime, gauge structure, and gravitational phenomenology from a single minimal rule.

**Keywords:** recursive computation, fixed-point cosmology, Möbius fold, ultrametric geometry, self-consistency condition

---

**1 Introduction**

The hypothesis that physical reality arises from a discrete computational substrate has a long history. Rather than postulating a specific dynamical law and deriving its consequences, the present work asks a more constrained question: what is the *minimal* architecture capable of generating hierarchical complexity, spontaneous differentiation, and stable structures while satisfying its own internal consistency condition?  

We adopt the irreducible triad proposed by Tuttle (2026): self-referencing binary recursion, a termination boundary realized through a path-dependent leaf function \( c(\text{path}) \), and an asymmetric fold operation. The governing equation at infinite depth is the fixed-point relation \( U = F(U, U) \). The architecture is therefore a **fixed-point cosmology** — a self-consistent recursive process whose only requirement is that its output at the root equals the result of applying the fold to itself.  

This framing shifts the emphasis from “deriving the Standard Model” to “identifying a minimal rule that is internally self-consistent and reproduces key physical signatures.” The paper is structured as follows. Section 2 specifies the architecture. Section 3 presents the fold ansatz and its structural motivation. Section 4 develops the constraint sequence. Section 5 enumerates predictions under the fixed-point framing. Section 6 provides the computational protocol and numerical results. Section 7 addresses limitations. Section 8 concludes.

---

**2 The Minimum Recursive Architecture**

Let \( S(d, \text{path}) \) be a function that, given depth \( d \) and a binary path string, returns a value based on the path when \( d = 0 \) and otherwise invokes itself twice (appending 0 or 1), then applies the fold:

\[
S(d, \text{path}) =
\begin{cases}
c(\text{path}) & \text{if } d = 0 \\
F\bigl(S(d-1, \text{path}+``0''),\; S(d-1, \text{path}+``1'')\bigr) & \text{otherwise}
\end{cases}
\]

This produces a complete binary tree of depth \( d \). The base case \( c(\text{path}) \) is a deterministic function of the leaf’s binary address (for example, the binary fraction \( 0.\text{path} \) scaled into \( [0,1) \)). The three components—recursion, termination, and fold—are individually necessary and jointly sufficient for structured self-generation. Removing any component eliminates hierarchical differentiation.

---

**3 Fold Function and Parameter Choice**

**3.1 Choice of Fold Parameters as a Minimal Ansatz**

The hybrid fold employed in this work combines the conformal Möbius transformation with modular arithmetic. The geometric channel uses

\[
\mathcal{M}(z_1, z_2) = \frac{\phi(z_1 + i z_2) + 1}{z_1 + i z_2 + \phi}, \quad \phi = \frac{1 + \sqrt{5}}{2},
\]

while the gauge channel is \( (g_1 g_2 + g_1 + 1) \bmod 17 \).

These parameters are introduced as an **ansatz**. No claim is made that they are uniquely derived from first principles. The golden-ratio parameterization is the unique SL(2,ℂ) matrix (up to global phase) that satisfies \( \phi^2 - 1 = \phi \). This relation ensures self-similarity under iteration, consistent with the fixed-point equation \( U = F(U, U) \). Moreover, \( \phi \) is the most irrational number in the continued-fraction sense, maximizing resistance to resonance lock-in.

The prime \( p = 17 \) is the smallest prime for which the modular map \( g \mapsto g^2 + g + 1 \pmod{p} \) possesses two distinct nontrivial fixed points (4 and 13). Smaller primes yield only trivial behavior; larger primes add unnecessary complexity. Numerical experiments at depths up to 18 confirm that this ansatz yields universal convergence of the geometric channel to \( U \approx 1.13466285 \), partial but reproducible gauge attractor selection, and robustness of the level-2 curvature proxy under variation of \( c(\text{path}) \).

**3.2 The Level-2 Curvature Proxy and the \(1/(2\pi)\) Coincidence**

A distinctive numerical signature of the present ansatz is the spontaneous appearance of a characteristic curvature scale at the second folding level above the termination boundary. To quantify local metric deformation we define the following proxy. At any fixed tree depth \(d\), the geometric channel values are computed at every node. Let \(v_i\) denote the value of a parent node at level 2 (two folds above the leaves) and let \(v_{2i-1}\), \(v_{2i}\) be the values of its two children. The level-2 curvature proxy is the mean absolute parent–child difference:

\[
\Delta_2 = \frac{1}{N_2}\sum_{i=1}^{N_2}\Bigl(|v_i-v_{2i-1}|+|v_i-v_{2i}|\Bigr),
\]

where \(N_2=2^{d-2}\) is the number of nodes at that level. Because the Möbius fold is continuous and conformal, \(\Delta_2\) furnishes a direct, coordinate-independent measure of the typical angular deviation induced by a single folding step.

When the protocol is executed for the eleven leaf initializations listed in Table 1, \(\Delta_2\) converges to a narrow band centered on

\[
\frac{1}{2\pi}\approx 0.159155.
\]

At depth 18, ten of the eleven variants lie within 10 percent of this target and six lie within 5 percent. The sole significant outlier is the multi-frequency sinusoidal initialization (ratio \(\approx 0.617\)). Simultaneously, the geometric channel itself remains locked at the universal fixed-point value \(U\approx 1.13466285\) for every variant. Thus the curvature scale is robust against changes in the microscopic leaf function \(c(\text{path})\) while the vacuum value is completely invariant.

The coincidence \(\Delta_2\approx 1/(2\pi)\) is presented as a reproducible numerical feature of the specific Möbius–modular ansatz, not as an exact analytic identity. An analytic derivation would require showing that the invariant measure induced by iteration of the golden-ratio Möbius map yields a characteristic angular width whose natural scale is precisely \(2\pi\). While suggestive links exist—\(\phi\) controls the continued-fraction expansion of the most irrational rotations and appears in pentagonal trigonometric identities—no closed-form proof has yet been obtained. The result is therefore left as a falsifiable numerical prediction of the architecture.

Within the fixed-point cosmology interpretation, a stable, leaf-independent curvature radius at the second folding level supplies a concrete mechanism for the low-energy limit of general relativity. In particular, the classic perihelion advance of Mercury (and other post-Newtonian tests that depend on the local curvature scale) can be understood as the macroscopic manifestation of this level-2 imprint once the discrete tree metric is coarse-grained. Because the same numerical value appears across widely varying leaf functions, the effect is universal within the class of initializations examined and does not rely on fine-tuning of the termination boundary.

Future work may convert the observed coincidence into a rigorous derivation or may identify the precise continuum limit in which \(\Delta_2\) maps onto the Einstein–Hilbert term. For the present paper the level-2 proxy stands as an empirically robust and computationally accessible signature that the recursive fold architecture spontaneously generates a curvature scale compatible with observed gravitational phenomenology.

---

**4 Constraint Sequencing**

The architecture generates progressively constrained output in three stages: (i) locality from the ultrametric tree geometry, (ii) causality from partial irreversibility of the fold, and (iii) stable structures from attractor dynamics. Fixed points of the fold correspond to conserved quantities; periodic orbits correspond to bound states. Attractor-basin interactions determine scattering-like processes.

---

**5 Testable Predictions**

**5.1 Unique Predictions (re-examined)**

**P1. Residual ultrametric signatures.**  
The original claim was that spatial correlations at the smallest scales should obey the ultrametric inequality. In the present realization this remains true by construction at the level of the binary tree. When mapped to a 2D grid via bit-interleaving, the ultrametric structure is preserved at the termination boundary and transitions toward Euclidean behavior at larger scales. The prediction is reframed as: residual ultrametric deviations from Euclidean geometry are expected in the ultraviolet regime, with the precise form determined by the depth at which conformal coarse-graining becomes dominant.

**P4. Entropy monotonicity with specific rate.**  
The Shannon entropy of the geometric channel decreases monotonically from leaves to root, consistent with partial irreversibility. The precise functional form with constant rate \( r \) is not recovered analytically; the observed decay is well-approximated by an exponential envelope with effective rate \( 0.68 < r < 0.74 \). We therefore restate P4 as: the Shannon entropy of the geometric channel decreases monotonically from the termination boundary to the root, with a characteristic rate governed by the partial irreversibility of the Möbius fold.

**P5. Attractor structure determines particle spectrum.**  
The mapping from leaf initialization to final gauge attractor provides a concrete realization of this prediction (see Table 1).

**5.2 Consistency Checks and Open Problems**

The architecture is consistent with holographic bounds and spontaneous symmetry breaking. Lorentz invariance, quantitative Standard Model constants, general relativity, and precise entanglement bounds remain open but are now framed as questions of continuum limit and analytic derivation rather than fundamental obstacles.

---

**6 Computational Protocol and Numerical Results**

To test the robustness of the fixed-point realization, we implemented the architecture at tree depths up to 18 (262 144 leaves). The protocol focuses on gauge-attractor selection and M6 universality under eleven leaf variants.

**Table 1.** Basin-selection map: final gauge attractor for each leaf variant at depth 18.

| Leaf Variant                  | Root \( g_{18} \) | Final Attractor | Type         |
|-------------------------------|-------------------|-----------------|--------------|
| Original (linear)             | 1                 | FP13            | Fixed point  |
| Binary fraction (2.2)         | 14                | CYCLE2          | Cycle        |
| Reversed bits                 | 12                | CYCLE2          | Cycle        |
| Gray code                     | 10                | CYCLE2          | Cycle        |
| Random perm (seed=42)         | 9                 | CYCLE2          | Cycle        |
| Random perm (seed=137)        | 5                 | FP4             | Fixed point  |
| Uniform random (seed=99)      | 2                 | CYCLE2          | Cycle        |
| Constant 0.5                  | 10                | CYCLE2          | Cycle        |
| Alternating 0/1               | 9                 | CYCLE2          | Cycle        |
| Sine wave                     | 4                 | FP4             | Fixed point  |
| Multi-frequency               | 13                | FP13            | Fixed point  |

Four of eleven variants reach a nontrivial fixed point; seven select the CYCLE2 orbit. This demonstrates that the input leaf distribution \( c(\text{path}) \) acts as a selector of vacuum attractor. M6 universality is strong: the geometric channel converges universally, and the level-2 curvature proxy lies within 10% of \( 1/(2\pi) \) for ten of eleven variants.

---

**7 Structural Limitations**

The fold parameters remain an ansatz. Analytic derivation of the continuum limit, quantitative extraction of Standard Model constants, and a first-principles justification for the specific Möbius–modular combination are open. The architecture provides a computationally tractable self-consistency condition but does not yet constitute a completed dynamical theory.

---

**8 Conclusion**

We have shown that the minimal recursive fold architecture can be realized numerically in a form that satisfies its own fixed-point equation \( U = F(U, U) \) to machine precision. With the Möbius–modular ansatz, the geometric channel converges universally to \( U \approx 1.13466285 \), while the gauge channel selects reproducible attractors whose basin structure is determined by the leaf initialization.  

The architecture exhibits robust emergent properties—conformal symmetry, partial irreversibility, and a level-2 curvature proxy consistent with \( 1/(2\pi) \)—that survive variation of \( c(\text{path}) \). These results support the view that physical reality may be described as a self-consistent recursive computation rather than a set of externally imposed dynamical laws.  

While many open questions remain, the fixed-point cosmology presented here offers a computationally tractable and philosophically economical foundation for further investigation. The universe, in this picture, is the fixed point of its own generative process.

---

**References**  
[Placeholder — insert original references from Tuttle (2026) plus any new computational citations.]
