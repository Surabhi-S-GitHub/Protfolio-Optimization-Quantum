# Quantum-Inspired Portfolio Optimization using Dynex

## Overview

This project demonstrates portfolio optimization using the Dynex Neuromorphic Computing Platform and QUBO (Quadratic Unconstrained Binary Optimization) formulation.

The application:

- Fetches historical stock market data.
- Calculates annualized returns and risk metrics.
- Visualizes stock correlations and performance.
- Formulates portfolio selection as a QUBO optimization problem.
- Solves the optimization using Dynex.
- Evaluates the optimized portfolio using return, risk, and Sharpe ratio.
- Visualizes portfolio allocation and performance.

---

## Features

### Data Collection
- Downloads historical stock prices using Stooq via Pandas DataReader.
- Uses approximately two years of historical market data.

### Financial Analysis
- Daily return calculation.
- Annualized expected return estimation.
- Covariance matrix generation.
- Correlation heatmap visualization.

### Portfolio Optimization
- QUBO-based portfolio optimization.
- Binary stock selection.
- Risk-return tradeoff control through risk aversion parameter.
- Exact stock count constraint.

### Dynex Integration
- Converts optimization problem into Binary Quadratic Model (BQM).
- Executes optimization on Dynex Neuromorphic Computing Platform.
- Retrieves optimal stock selection.

### Visualization
- Correlation matrix heatmap.
- Normalized stock price comparison.
- Portfolio allocation chart.
- Risk vs Return scatter plot.
- Portfolio performance tracking.

---

## Technologies Used

- Python
- NumPy
- Pandas
- Matplotlib
- Seaborn
- Pandas DataReader
- PyQUBO
- Dynex SDK

---

## Installation

### Clone Repository

```bash
git clone https://github.com/yourusername/dynex-portfolio-optimization.git
cd dynex-portfolio-optimization
