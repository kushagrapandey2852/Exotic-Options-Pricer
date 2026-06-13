<div align="center">

# 🏦 Exotic Options Pricer

### Advanced Derivatives Pricing & Quantitative Analytics Engine

Pricing barrier, Asian, lookback, and digital options using Monte Carlo simulation, finite difference PDE methods, and variance reduction techniques.

![Python](https://img.shields.io/badge/Python-3.10+-blue?style=for-the-badge&logo=python)
![QuantLib](https://img.shields.io/badge/QuantLib-Finance-green?style=for-the-badge)
![NumPy](https://img.shields.io/badge/NumPy-Numerical_Computing-orange?style=for-the-badge)
![SciPy](https://img.shields.io/badge/SciPy-Scientific_Computing-blue?style=for-the-badge)
![Finance](https://img.shields.io/badge/Quantitative-Finance-gold?style=for-the-badge)

</div>

---

## 🎯 Overview

Exotic Options Pricer is a quantitative finance platform designed to value complex derivative contracts beyond standard European options. The system implements advanced numerical pricing techniques including Monte Carlo simulation, finite difference PDE solvers, and variance reduction methods to accurately price exotic options used by investment banks and structured product desks.

The project reflects the practical application of stochastic calculus, computational finance, derivatives pricing theory, and numerical methods commonly used in quantitative finance roles.

---

## ✨ Key Features

### 📈 Barrier Options

- Up-and-In Options
- Up-and-Out Options
- Down-and-In Options
- Down-and-Out Options
- Knock-In/Knock-Out Monitoring

### 📊 Asian Options

- Arithmetic Average Options
- Geometric Average Options
- Average Price Contracts
- Average Strike Contracts

### 🔍 Lookback Options

- Fixed Strike Lookback
- Floating Strike Lookback
- Maximum Price Tracking
- Minimum Price Tracking

### 💵 Digital Options

- Cash-or-Nothing Options
- Asset-or-Nothing Options
- Binary Payoff Structures

### 🎲 Monte Carlo Simulation Engine

- Path Generation
- Risk-Neutral Valuation
- Multi-Step Simulation
- Confidence Interval Estimation

### ⚡ Variance Reduction Techniques

- Antithetic Variates
- Control Variates
- Importance Sampling
- Stratified Sampling

### 📉 PDE Pricing Framework

- Finite Difference Methods
- Explicit Schemes
- Implicit Schemes
- Crank-Nicolson Method

### 📊 Convergence Analysis

- Pricing Error Estimation
- Simulation Stability Analysis
- Grid Refinement Studies
- Performance Benchmarking

---

## 🏗️ System Architecture

```text
┌─────────────────────────────┐
│   Market Parameters Input   │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│   Stochastic Process Model  │
│   (Geometric Brownian)      │
└──────────────┬──────────────┘
               │
               ▼
┌────────────────────────────────────┐
│      Pricing Engine                │
│                                    │
│ • Monte Carlo Simulator            │
│ • PDE Solver                       │
│ • Variance Reduction Module        │
│ • Convergence Analysis Engine      │
└──────────────┬─────────────────────┘
               │
               ▼
┌─────────────────────────────┐
│     Risk & Sensitivity      │
│       Calculations          │
└──────────────┬──────────────┘
               │
               ▼
┌─────────────────────────────┐
│   Visualization Dashboard   │
└─────────────────────────────┘
```

---

## 🛠️ Technology Stack

### Core Development

- Python
- NumPy
- SciPy
- QuantLib

### Numerical Methods

- Monte Carlo Simulation
- Finite Difference PDE Methods
- Stochastic Differential Equations

### Data Analysis

- Pandas
- Statistical Analysis
- Sensitivity Testing

### Visualization

- Matplotlib
- Financial Charts
- Convergence Graphs

---

## 💡 Pricing Models Implemented

### Monte Carlo Simulation

- Geometric Brownian Motion
- Pathwise Simulation
- Risk-Neutral Valuation
- Multi-Path Pricing

### Finite Difference PDE Methods

- Explicit Method
- Implicit Method
- Crank-Nicolson Scheme

### Variance Reduction

- Antithetic Variates
- Control Variates
- Importance Sampling

### Sensitivity Analysis

- Delta
- Gamma
- Vega
- Theta
- Rho

---

## 📊 Dashboard Modules

| Module | Description |
|----------|------------|
| Barrier Option Pricer | Knock-In/Out contract valuation |
| Asian Option Pricer | Average-based option pricing |
| Lookback Option Pricer | Path-dependent payoff valuation |
| Digital Option Pricer | Binary option valuation |
| Monte Carlo Engine | Simulation control and results |
| PDE Solver | Numerical pricing framework |
| Convergence Dashboard | Error and stability analysis |
| Greeks Calculator | Risk sensitivity analysis |

---

## 🚀 Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/exotic-options-pricer.git

cd exotic-options-pricer
```

### Create Environment

```bash
python -m venv venv
```

### Activate Environment

```bash
source venv/bin/activate
```

### Install Dependencies

```bash
pip install -r requirements.txt
```

### Run Application

```bash
python main.py
```

---

## 📈 Example Workflow

```text
Input Market Parameters
            │
            ▼
Select Exotic Option Type
            │
            ▼
Choose Pricing Method
(Monte Carlo / PDE)
            │
            ▼
Run Simulations
            │
            ▼
Apply Variance Reduction
            │
            ▼
Compute Option Value
            │
            ▼
Perform Convergence Analysis
            │
            ▼
Visualize Results
```

---

## 🧠 Mathematical Foundations

### Stochastic Calculus

- Brownian Motion
- Ito's Lemma
- Stochastic Differential Equations
- Risk-Neutral Pricing Theory

### Partial Differential Equations

- Black-Scholes PDE
- Boundary Conditions
- Numerical Stability
- Finite Difference Approximation

### Computational Finance

- Monte Carlo Methods
- Numerical Optimization
- Statistical Estimation
- Error Analysis

---

## 🎓 DCU Financial Mathematics Alignment

This project directly aligns with topics taught in the Master's programme in Financial Mathematics at
:contentReference[oaicite:0]{index=0}.

### Relevant Academic Modules

✅ Stochastic Calculus

✅ Derivatives Pricing

✅ Computational Finance

✅ Numerical Methods

✅ Financial Engineering

✅ Partial Differential Equations

✅ Risk-Neutral Valuation

✅ Monte Carlo Methods

The project demonstrates practical implementation of advanced quantitative finance concepts frequently used in coursework and industry.

---

## 🏦 Real-World Applications

### Investment Banks

- Structured Products Pricing
- Bespoke Derivative Valuation
- Exotic Contract Design

### Quantitative Trading Desks

- Volatility Trading
- Risk Analysis
- Model Validation

### Risk Management Teams

- Exposure Analysis
- Sensitivity Testing
- Stress Testing

### Financial Engineering Teams

- Product Structuring
- Pricing Model Development
- Quantitative Research

---

## 🔮 Future Enhancements

- Heston Stochastic Volatility Model
- Local Volatility Framework
- Jump Diffusion Models
- American Exotic Options
- GPU Accelerated Monte Carlo
- Multi-Asset Exotic Derivatives
- Interest Rate Derivatives
- XVA Adjustments

---

## 📚 Skills Demonstrated

✅ Quantitative Finance

✅ Financial Engineering

✅ Stochastic Calculus

✅ Computational Finance

✅ Monte Carlo Simulation

✅ Numerical PDE Methods

✅ Derivatives Pricing

✅ QuantLib

✅ Python Development

✅ Scientific Computing

✅ Risk Analytics

---

## 👨‍💻 Author

**Kushagra Pandey**

Aspiring Quantitative Researcher | Financial Engineer

---

<div align="center">

### ⭐ If you found this project interesting, consider giving it a star!

"Transforming advanced mathematics into institutional-grade derivatives pricing."

</div>
