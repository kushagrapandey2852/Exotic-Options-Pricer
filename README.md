<div align="center">

# 🏦 Exotic Options Pricer

### Pricing Complex Derivatives with Monte Carlo & PDE Methods

<p align="center">
  <img src="https://img.shields.io/badge/Python-3.10+-3776AB?style=for-the-badge&logo=python&logoColor=white">
  <img src="https://img.shields.io/badge/QuantLib-Quantitative_Finance-009688?style=for-the-badge">
  <img src="https://img.shields.io/badge/Monte_Carlo-Simulation-orange?style=for-the-badge">
  <img src="https://img.shields.io/badge/PDE-Finite_Difference-blue?style=for-the-badge">
</p>

<p align="center">
  Barrier • Asian • Lookback • Digital Options
</p>

</div>

---

## ✨ Project Snapshot

<table>
<tr>
<td width="50%">

### 🎯 Goal

Build an institutional-grade exotic derivatives pricing engine capable of valuing path-dependent contracts using advanced numerical methods.

</td>

<td width="50%">

### 🏦 Industry Use

- Investment Banks
- Structuring Desks
- Quant Research Teams
- Derivatives Trading Desks

</td>
</tr>
</table>

---

# 🧩 Supported Products

<div align="center">

```text
                    EXOTIC OPTIONS
                           │
      ┌────────────────────┼────────────────────┐
      │                    │                    │
      ▼                    ▼                    ▼

  Barrier             Asian              Lookback
  Options            Options             Options

      │                    │                    │
      └────────────┬───────┴────────────┬───────┘
                   │                    │
                   ▼                    ▼

              Digital Options     Structured Products
```

</div>

---

# ⚙️ Pricing Architecture

<div align="center">

```text
┌──────────────────────────────────────────┐
│           MARKET PARAMETERS              │
│    Spot • Strike • Vol • Rate • Time     │
└────────────────────┬─────────────────────┘
                     │
                     ▼

┌──────────────────────────────────────────┐
│         STOCHASTIC PRICE MODEL           │
│      Geometric Brownian Motion           │
└────────────────────┬─────────────────────┘
                     │
       ┌─────────────┴─────────────┐
       │                           │
       ▼                           ▼

┌───────────────┐         ┌────────────────┐
│ Monte Carlo   │         │ PDE Solver     │
│ Simulation    │         │ FDM Engine     │
└───────┬───────┘         └───────┬────────┘
        │                         │
        └───────────┬─────────────┘
                    ▼

      ┌──────────────────────────┐
      │ Greeks & Risk Analytics  │
      └─────────────┬────────────┘
                    ▼

      ┌──────────────────────────┐
      │    Final Option Value    │
      └──────────────────────────┘
```

</div>

---

# 🎲 Monte Carlo Engine

<table>
<tr>
<td width="60%">

```text
Generate Random Paths
          │
          ▼
   Simulate Payoffs
          │
          ▼
 Variance Reduction
          │
          ▼
 Discount Payoffs
          │
          ▼
 Expected Value
```

</td>

<td width="40%">

### Implemented

✅ Antithetic Variates

✅ Control Variates

✅ Importance Sampling

✅ Convergence Analysis

✅ Confidence Intervals

</td>
</tr>
</table>

---

# 📉 PDE Pricing Engine

<div align="center">

```text
          Black-Scholes PDE
                    │
                    ▼

      Finite Difference Grid

                    │

    ┌────────┬─────────┬─────────┐
    │        │         │         │
    ▼        ▼         ▼         ▼

 Explicit  Implicit  Crank-Nicolson

                    │
                    ▼

           Numerical Price
```

</div>

---

# 📊 Quantitative Models

| Category | Models |
|-----------|---------|
| Stochastic Processes | Geometric Brownian Motion |
| Pricing Framework | Risk-Neutral Valuation |
| Numerical Methods | Monte Carlo, PDE |
| Variance Reduction | Control Variates, Antithetic |
| Risk Metrics | Delta, Gamma, Vega, Theta, Rho |
| Libraries | QuantLib, NumPy, SciPy |

---

# 📈 Convergence Analysis

<div align="center">

```text
Increasing Simulations
          │
          ▼
 Lower Estimation Error
          │
          ▼
 Confidence Interval Shrinks
          │
          ▼
 Price Converges
```

</div>

The platform automatically evaluates:

- Pricing Accuracy
- Simulation Stability
- Variance Reduction Efficiency
- Computational Performance

---

# 🧠 Mathematical Foundation

<div align="center">

```text
             STOCHASTIC CALCULUS
                      │
                      ▼

                Ito's Lemma
                      │
                      ▼

         Geometric Brownian Motion
                      │
                      ▼

        Risk-Neutral Pricing Measure
                      │
        ┌─────────────┴─────────────┐
        │                           │
        ▼                           ▼

  Monte Carlo                 PDE Methods

        │                           │
        └─────────────┬─────────────┘
                      ▼

            Exotic Option Pricing
```

</div>

---

# 🎓 DCU Financial Mathematics Alignment

This project directly reflects concepts taught in the Financial Mathematics programme at Dublin City University.

### Core Topics

| Module Area | Implementation |
|-------------|---------------|
| Stochastic Calculus | GBM Simulation |
| Computational Finance | Monte Carlo Engine |
| PDE Methods | Finite Difference Solver |
| Derivatives Pricing | Exotic Contracts |
| Financial Engineering | Structured Products |

---

# 🏦 Real-World Applications

```text
Investment Banks
       │
       ▼
Structuring Desks
       │
       ▼
Bespoke Derivatives
       │
       ▼
Exotic Option Pricing
       │
       ▼
Risk Management
```

Used for pricing:

- Barrier Options
- Commodity Asian Options
- Structured Products
- FX Exotics
- Digital Derivatives

---

# 🛠 Tech Stack

```text
Python
 ├── NumPy
 ├── SciPy
 ├── QuantLib
 ├── Pandas
 └── Matplotlib
```

---

# 🚀 Future Roadmap

```text
Current Engine
      │
      ▼
Local Volatility
      │
      ▼
Heston Model
      │
      ▼
Jump Diffusion
      │
      ▼
Multi-Asset Exotics
      │
      ▼
GPU Acceleration
```

---

<div align="center">

### 📚 Quantitative Finance • Financial Engineering • Computational Mathematics

⭐ If you find this project useful, consider starring the repository.

</div>
