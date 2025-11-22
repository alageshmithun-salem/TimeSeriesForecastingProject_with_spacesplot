      Advanced Time Series Forecasting using State Space Models and the Kalman Filter vs ARIMA
***Project Summary

This project investigates how State Space Models (SSMs) paired with the Kalman Filter compare against traditional ARIMA/SARIMA models when forecasting complex time series. The aim is to move beyond purely observational models and evaluate whether representing hidden dynamics—trends, seasonal cycles, and latent factors—improves prediction accuracy.

To test this, a multivariate synthetic time series is generated programmatically using NumPy/SciPy. The dataset incorporates trend, multi-frequency seasonality, and measurement noise, closely resembling real-world operational data. Students then implement a working Kalman Filter, estimate model parameters using Maximum Likelihood Estimation (MLE) via the Expectation–Maximization (EM) algorithm, and benchmark performance against a classical ARIMA model.

The analysis focuses on forecasting accuracy (RMSE, MAE), computational efficiency, and interpretability to determine whether the Kalman filtering approach meaningfully outperforms ARIMA in this setting.

***What This Repository Delivers

This repository includes everything needed to understand, run, and evaluate the full workflow:

Complete Python implementation of

Synthetic dataset generation

SARIMA benchmark model

Manual Kalman Filter implementation

RTS Smoother

EM-based parameter estimation

One-step and multi-step forecasting

Visualizations of:

Generated multivariate series

One-step-ahead rolling predictions

Multi-step direct forecasts

A text-based project report summarizing results

Tables of accuracy metrics and estimated parameters

Outputs and plots saved as reproducible artifacts

A clear comparison of modeling approaches

Everything is packaged to be fully reproducible and easy to extend.

****Tasks Completed — Alignment With Project Brief

All tasks from the project brief have been completed and documented:

✔ Programmatically generated a multivariate time series

Includes trend, seasonal patterns, and structural variability.

Created using NumPy/SciPy with controlled noise processes.

✔ Implemented a Kalman Filter from scratch

Includes prediction and update equations.

Supports multivariate observations and latent state vectors.

✔ Added an RTS Smoother

Refines state estimates using future information.

Essential for the E-step of EM.

✔ Implemented parameter estimation through EM

Estimates process noise (Q), measurement noise (R), and initial state distributions.

Uses smoothed expectations of latent states.

✔ Built a benchmark ARIMA/SARIMA model

Fits the same series under identical train/test splits.

Produces one-step and multi-step forecasts.

✔ Compared the two approaches

RMSE, MAE, MAPE metrics

Rolling one-step analysis

Multi-step direct forecast comparison

Discussion of interpretability and computational demands

Everything is aligned with the original brief and its academic requirements.

*** Dataset: Generation & Characteristics

The dataset is entirely synthetic and designed to mimic real-world forecasting challenges.

Key properties:

Length: 800 observations

Variables: Two observable series

Latent State Vector:

Level

Slope

Seasonal sine component

Seasonal cosine component

Noise:

Gaussian process noise

Correlated measurement noise

Seasonality: 12-step harmonic seasonal cycle

Trend: Slowly increasing linear trend

Structure: Allows controlled testing of SSM and ARIMA behavior

The dataset ensures full transparency of the true underlying dynamics, making it ideal for evaluating forecasting models.

*** Model Implementation (State Space Model + Kalman Filter)

The SSM is defined using:

Transition Matrix (F) — controls how latent states evolve

Observation Matrix (H) — defines how states generate observed data

Process Noise (Q) — captures state evolution uncertainty

Measurement Noise (R) — models observation errors

A full Kalman Filter is implemented, including:

🔹 Prediction step

State forecast

Covariance propagation

🔹 Update step

Innovation

Kalman gain

State correction

🔹 RTS Smoother

Backward pass refining estimates

Essential for latent structure interpretation

Required for EM parameter re-estimation

This implementation is transparent, mathematically grounded, and modifiable for experiments.

*** Parameter Estimation (MLE via EM Algorithm)

The project uses the EM algorithm to estimate:

Q — process noise covariance

R — measurement noise covariance

x₀ — initial state

P₀ — initial state covariance

EM Workflow
E-Step

Run Kalman Filter

Apply RTS Smoother

Compute smoothed state expectations

Calculate cross-covariances

M-Step

Update Q using smoothed state residuals

Update R using observation residuals

Update initial state distribution

This iterative loop continues until convergence, producing well-calibrated model parameters.

*** Benchmark Models & Evaluation Protocol (ARIMA/SARIMA)

A SARIMA model is trained on the primary observed series:

Seasonal order: (1,1,1,12)

Non-seasonal order: (1,1,1)

Fitted using statsmodels

Used for:

One-step-ahead rolling evaluation

Multi-step direct forecasting

Evaluation Protocol

80% training, 20% test split

Forecast horizons: up to 24 steps

Metrics used:

RMSE

MAE

MAPE

This ensures a fair and transparent comparison with the SSM.

*** Interpretability & Computational Analysis
Interpretability Advantages of SSM

Decomposes series into trend, slope, and seasonal components

Exposes latent state evolution explicitly

Allows inspection of filtered vs smoothed states

Noise covariances (Q, R) reveal system dynamics

Computational Notes

Kalman Filter is linear time: O(T × state_dim³)

EM adds multiple filter/smoother passes

SARIMA fitting is comparatively faster but offers less structural insight

The analysis highlights exactly where Kalman filtering earns its advantage — especially when hidden structure drives observable behavior.
