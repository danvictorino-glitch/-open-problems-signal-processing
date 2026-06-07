# Essential Technical Background for Problem

## 1. Sobolev Spaces (Functional Analysis)

**Definition:**
```
H^k(Ω) = {f ∈ L² : D^α f ∈ L² for all |α| ≤ k}

Norm: ||f||_H^k = √(∑_{|α|≤k} ∫|D^α f|² dx)
```

Signals in your problem belong to H^k(M), the Sobolev space on manifold M.

**Why needed:** Ensures signals are smooth enough (have derivatives in Hilbert space sense).

---

## 2. Manifold & Riemannian Geometry

**Manifold M:**
- Smooth topological space locally like ℝⁿ
- Has tangent space T_p(M) at each point p
- Can measure distances along manifold (geodesics)

**Laplace-Beltrami Operator on M:**
```
Δf = -trace(Hess(f))
```
Measures smoothness of functions on M.

---

## 3. Non-Orientable Manifolds

**Orientable:** Has consistent normal vector field everywhere (e.g., sphere, torus)

**Non-Orientable:** Cannot define consistent orientation globally (e.g., Möbius strip, Klein bottle)

**Möbius Strip Property:**
```
After one loop around: spatial direction reverses
Mathematically: antipodal map τ(p) = -p on parametrization

Consequence: f(t+T) ≈ τ(f(t)) = -f(t)
```

**Why it matters for your problem:**
- Standard orientable manifold methods don't apply
- Period appears doubled in embedded space
- Need special handling for topology

---

## 4. Shannon-Nyquist Sampling Theorem

**Theorem:**
```
Bandlimited signal with max frequency f_max can be perfectly
recovered from samples at rate f_s ≥ 2f_max
```

**At Nyquist Limit (f_s = 2f_max):**
- Zero margin for error
- Frequency f aliases to 2f_max - f
- Cannot distinguish them from samples alone

**Aliasing Formula:**
```
If true signal is: f(t) = sin(2πf₀·t)
Sampled at f_s = 2f_max with f_max < f₀ + ε:
  Appears as: sin(2π(2f_max - f₀)·t)
  
So: f₀ = 10 Hz looks identical to 2f_max - 10 Hz
```

---

## 5. Signal-to-Noise Ratio (SNR)

**Definition:**
```
SNR = P_signal / P_noise = E[||f||²] / E[||η||²]

For your problem: SNR ≈ 1 (signal and noise equal power)
```

**Information Capacity:**
```
C = log₂(1 + SNR) bits/sample

With SNR ≈ 1:
  C ≈ log₂(2) = 1 bit/sample (MINIMUM)
  
For N = 2^17 samples:
  Total information ≈ 131,072 bits
```

**Why SNR ≈ 1 is hard:**
- Signal barely distinguishable from noise
- Cannot waste any processing
- Tight information budget

---

## 6. Causality

**Definition:**
```
Causal process: f(t) depends only on {y(s) : s ≤ t}

Not allowed: f(t) = g(y(t+1), y(t+2), ...) [uses future!]
```

**Why it matters:**
- Real-time processing requires causality
- Acausal methods (Wiener filter, etc.) use future data
- Removing future data degrades performance significantly

**Mathematical form:**
```
Causal filtering: f̂(t) = h₀·y(t) + h₁·y(t-Δt) + h₂·y(t-2Δt) + ...

No h_k for k < 0 (no future terms)
```

---

## 7. Manifold Learning (Data Perspective)

**Assumption:** High-dimensional data lies on lower-dimensional manifold M.

**Key methods:**
- **Locally Linear Embedding (LLE):** Local reconstruction
- **Isomap:** Geodesic distances on manifold
- **Laplacian Eigenmaps:** Graph Laplacian captures geometry
- **t-SNE:** Preserves local structure

**For your problem:**
- Data lies on 7D Möbius strip (non-orientable)
- Most methods assume orientable manifolds
- SNR ≈ 1 breaks assumption of most methods (need SNR > 3)

---

## 8. Graph Laplacian (Discrete Manifold Approximation)

**Definition:**
```
L = D - W

where:
  D = degree matrix: D_ii = ∑_j W_ij
  W = affinity matrix: W_ij = exp(-||x_i - x_j||²/σ²)
```

**Eigenvalue Properties:**
- Smallest eigenvalue λ₀ = 0 (constant function)
- Eigenvectors capture manifold structure
- Laplacian smooths functions on manifold

**Application to your problem:**
- Approximate manifold Laplacian from point cloud
- Use for manifold-aware filtering
- Eigenstructure reveals topology

---

## 9. Optimization Basics

**Convex vs Non-Convex:**
```
Convex: One global minimum (easy)
Non-convex: Multiple local minima (hard)

Your problem: Non-convex (manifold constraint)
```

**Gradient Descent:**
```
θ^(k+1) = θ^(k) - α_k ∇J(θ^(k))

For convergence: α_k → 0 appropriately
```

**Regularization:**
```
J(f) = ||y - f||² + λR(f)

λ balances:
  • Small λ: overfitting (fits noise)
  • Large λ: underfitting (ignores data)
  • Optimal λ: cross-validation
```

---

## 10. Periodic Signals

**Periodic with period T:**
```
f(t + T) = f(t) for all t

Fourier series:
  f(t) = ∑_{k=-∞}^{∞} c_k exp(2πikt/T)
  
  where c_k = (1/T)∫_0^T f(t)exp(-2πikt/T)dt
```

**Finding period from data:**
- Autocorrelation: ρ(τ) = E[f(t)f(t+τ)]
- First maximum → estimated period
- With noise: ambiguous

**Your challenge:**
- Period is UNKNOWN and HIDDEN by noise
- SNR ≈ 1 makes period undetectable
- Möbius topology complicates period (appears doubled)

---

## 11. Information Theory Bounds

**Shannon Capacity:**
```
C = log₂(1 + SNR) bits/channel use
```

**Your case:**
```
SNR ≈ 1
C ≈ 1 bit/sample

Total information available:
  N samples × 1 bit/sample = 2^17 bits ≈ 131 kbits
  
This is MINIMAL information regime!
```

**Fundamental Limit:**
- Cannot extract more information than available
- Cannot exceed C bits per sample
- Period recovery is fundamentally limited

---

## 12. Continuous vs Discrete

**Your problem:**
- Continuous time signal: f(t) for t ∈ ℝ
- Discrete samples: {y_n : n = 1,...,2^17}
- Sampling interval: Δt = 1/(2f_max)

**Discretization:**
```
Continuous time t → Discrete time t_n = n·Δt

Integrals → Sums: ∫ → (Δt)∑

Derivatives → Differences: ∂f/∂t ≈ (f_n+1 - f_n)/Δt
```

---

## 13. Key Mathematical Objects

**Hilbert Space:**
- Vector space with inner product
- Complete (Cauchy sequences converge)
- Orthogonal projections possible
- Your signals: elements of H^k(M^7, ℝ)

**Banach Space:**
- Vector space with norm
- Complete but no inner product
- More general than Hilbert

**Metric Space:**
- Points with distance d(x,y)
- Manifold M is Riemannian (metric from geometry)

---

## 14. Common Notations

```
||·||   - norm (size of vector)
⟨·,·⟩  - inner product
∇f     - gradient of f
Δf     - Laplacian of f
∂f/∂t  - time derivative
D^α    - partial derivative (multi-index)
ℝⁿ     - n-dimensional real vector space
L²     - space of square-integrable functions
H^k    - Sobolev space (functions + derivatives)
M      - manifold
SNR    - signal-to-noise ratio
f̂      - estimate of f
η      - noise
```

---

**This background is essential to understand the problem.**

**Last Updated:** June 7, 2026
