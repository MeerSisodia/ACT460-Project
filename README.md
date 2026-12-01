# Exotic Option Pricing Using Monte Carlo Simulation and Stochastic Differential Equations

ACT460 mathematical finance course project exploring numerical and analytical pricing of path-dependent derivatives under geometric Brownian motion.

## Methods

- Arithmetic and geometric Asian call options.
- Exact GBM simulation, Euler–Maruyama, Milstein and a higher-order numerical scheme.
- Forward and central finite differences and pathwise sensitivity estimation.
- Down-and-out put options: Monte Carlo simulation and comparison with Hull's analytical formula.
- Parameter sensitivity, monitoring frequency, simulation size and Monte Carlo standard error analysis.

## Run locally

```bash
python -m pip install -r requirements.txt
jupyter notebook ACT460_Project.ipynb
```

The notebook includes original saved outputs and figures. Run cells in order in a fresh Python kernel; some experiments can take substantial time and memory. The original academic implementation is preserved and has not been independently validated. In particular, the first GBM pricing function uses a global time increment rather than recomputing it from its arguments, which can affect monitoring-frequency and maturity sensitivity results. Discrete barrier monitoring can also introduce bias relative to continuous-monitoring formulas.
