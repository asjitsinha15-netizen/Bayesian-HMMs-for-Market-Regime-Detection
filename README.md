Bayesian Hidden Markov Models (HMMs) for Market Regime Detection
Overview

This project implements a Bayesian Hidden Markov Model (HMM) to identify and analyse market regimes (bull, bear, and neutral phases) in the S&P 500 index.
By leveraging Bayesian inference and MCMC sampling, the model captures uncertainty in regime transitions and validates results using traditional technical indicators like SMA-50/200 crossovers.

Key Features

3-State Market Regime Modelling – Classified market states into bull, bear, and neutral using a Hidden Markov Model trained on historical returns.

Variance-Based Regime Differentiation – Identified a 6.5× variance increase in bear markets compared to bull phases.

Transition Probability Estimation – Revealed high regime persistence (~88–92%), supporting robust multi-day forecasting.

Bayesian Inference via MCMC – Quantified posterior uncertainty in regime detection for probabilistic decision-making.

Validation Against SMA-50/200 Signals – Ensured reliability by cross-verifying inferred regimes with traditional trend signals.

Tech Stack

Languages & Libraries: Python, NumPy, Pandas, Matplotlib, Seaborn

Statistical Modelling: hmmlearn, PyMC3 / PyMC

Techniques: Hidden Markov Models (HMMs), Bayesian Inference, Markov Chain Monte Carlo (MCMC), Time-Series Analysis

Project Workflow

Data Collection & Preprocessing

Collected daily closing prices of the S&P 500 and computed log-returns.

Hidden Markov Model Implementation

Built a 3-state Gaussian HMM to infer market regimes.

Bayesian Extension & Inference

Applied MCMC sampling to estimate posterior distributions of parameters.

Validation & Visualization

Compared inferred regimes with SMA-50/200 crossovers and visualised state sequences.

Results

Detected distinct market regimes with 6.5× higher volatility in bear phases.

Achieved high persistence in detected states (88–92% self-transition probabilities).

Provided credible intervals for regime forecasts, enhancing interpretability and robustness.
