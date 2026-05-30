# Black–Scholes and Merton Models

This project studies two fundamental models in quantitative finance used for option pricing and risk management:

- The **Black–Scholes model**, based on continuous diffusion dynamics.
- The **Merton jump-diffusion model**, which extends Black–Scholes by incorporating random jumps in asset prices.

The objective is to calibrate both models on market data, analyze implied volatility patterns, and compare their ability to reproduce observed option prices.

---

## Model Overview

### Black–Scholes Model

Under the risk-neutral measure, the asset price follows the stochastic differential equation

$$
dS_t = rS_t\,dt + \sigma S_t\,dW_t,
$$

where:

- $S_t$ is the asset price,
- $r$ is the risk-free rate,
- $\sigma$ is the volatility,
- $W_t$ is a standard Brownian motion.

The explicit solution is

$$
S_t = S_0
\exp\left[
\left(r-\frac{\sigma^2}{2}\right)t
+\sigma W_t
\right].
$$

The corresponding European call option price is given by the Black–Scholes formula:

$$
C(S_0,K,T)= S_0N(d_1)-Ke^{-rT}N(d_2),
$$

with

$$
d_1=
\frac{
\ln(S_0/K)
+
\left(r+\frac{\sigma^2}{2}\right)T
}{
\sigma\sqrt{T}
},
\qquad
d_2=d_1-\sigma\sqrt{T}.
$$

---

### Merton Jump-Diffusion Model

To capture large market movements and volatility smiles, Merton introduces jumps into the asset dynamics:

$$
\frac{dS_t}{S_t}=(r-\lambda k)\,dt
+
\sigma\,dW_t
+
(J-1)\,dN_t,
$$

where:

- $N_t$ is a Poisson process with intensity $\lambda$,
- $J$ denotes the jump size,
- $k=\mathbb E[J-1]$.

The logarithm of the asset price becomes

$$
\ln S_t=
\ln S_0
+
\left(r-\frac{\sigma^2}{2}-\lambda k\right)t
+
\sigma W_t
+
\sum_{i=1}^{N_t}\ln(J_i).
$$

This extension allows the model to generate:

- heavier tails,
- skewness,
- volatility smiles,
- extreme market moves.

---

## Project Content

The notebook includes:

### Market Data Analysis

- Historical NDX data
- Log-return analysis
- Estimation of drift and volatility

### Black–Scholes Calibration

- Parameter estimation
- European option pricing
- Implied volatility extraction

### Monte Carlo Simulation

- Path generation under Black–Scholes
- Statistical analysis of trajectories
- Convergence study

### Merton Model

- Jump process simulation
- Calibration of jump parameters
- Option pricing under jump-diffusion dynamics

### Variance Reduction

- Control variates
- Efficiency comparison
- Monte Carlo acceleration techniques

### Model Comparison

- Black–Scholes vs Merton
- Option price comparison
- Implied volatility surface analysis

---

## Main Results

The notebook illustrates several well-known facts:

- Black–Scholes provides analytical tractability but struggles to reproduce market smiles.
- Merton's jump-diffusion model captures extreme movements more realistically.
- Variance reduction techniques significantly improve Monte Carlo efficiency.
- Jump models offer a better fit to observed implied volatility structures.

---

## Technologies

- Python
- NumPy
- SciPy
- Pandas
- Matplotlib
- Jupyter Notebook

