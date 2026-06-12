# Black-Scholes Option Pricing with Greeks: Manual Implementation, Library Validation, and Monte Carlo Convergence

## Overview

This project implements the Black-Scholes option pricing model from first principles in Python, then validates the implementation through two independent methods: cross-checking against the industry-standard `py_vollib` library, and confirming convergence via Monte Carlo simulation.

## What's Included

**Closed-form Black-Scholes pricing**
Manual calculation of European call and put option prices using the Black-Scholes formula, given:
- Underlying price (S) = $42
- Strike price (K) = $40
- Time to expiration (T) = 0.5 years
- Risk-free rate (r) = 10%
- Volatility (σ) = 20%

Result: Call = $4.76, Put = $0.81

**The Greeks**
Manual derivation and calculation of all five major risk sensitivities:
- Delta (call and put)
- Gamma
- Vega
- Theta (call and put)
- Rho (call and put)

**Library validation**
Every manually calculated price and Greek is cross-checked against `py_vollib`'s analytical functions. All values match to multiple decimal places, confirming the manual implementation is correct.

**Monte Carlo simulation and convergence**
The option is independently priced via Monte Carlo simulation of terminal stock prices under geometric Brownian motion. A convergence analysis across simulation sizes (100 to 500,000 paths) shows the Monte Carlo estimate converging to the closed-form Black-Scholes price, with a 95% confidence interval confirming statistical agreement between methods.

## Key Result

Three independent pricing methods (manual Black-Scholes, py_vollib, Monte Carlo simulation) all agree on a call price of approximately $4.76 and a put price of approximately $0.81, demonstrating a correct and validated implementation.

## Tools and Libraries

- Python
- NumPy
- SciPy (`scipy.stats.norm`)
- `py_vollib`
- Matplotlib (convergence visualization)

## Why This Project

This project demonstrates the core discipline of model implementation testing: building a model, validating its outputs against a trusted reference implementation, and stress-testing it through simulation to confirm the results hold under repeated sampling. The same approach (define expected output, implement, validate against an independent reference, document agreement) applies directly to validating pricing and risk models in a financial context.
