# Stock Prediction Models - Variables Documentation

This document contains all mathematical variables, parameters, and coefficients found across the stock prediction model documentation in the Monies Trading workspace.

## Table of Contents
1. [ARIMA Model Variables](#arima-model-variables)
2. [Black-Scholes Model Variables](#black-scholes-model-variables)
3. [Linear Regression Variables](#linear-regression-variables)
4. [Geometric Brownian Motion Variables](#geometric-brownian-motion-variables)
5. [General Mathematical Notation](#general-mathematical-notation)

---

## ARIMA Model Variables

### Core Parameters
- **p** - Order (number of time lags) of the autoregressive model
- **d** - Degree of differencing (number of times data have had past values subtracted)
- **q** - Order of the moving-average model
- **P, D, Q** - Seasonal autoregressive, differencing, and moving average terms (uppercase for seasonal component)
- **m** - Number of periods in each season

### Time Series Variables
- **X_t** - Time series data where t is an integer index and X_t are real numbers
- **t** - Integer time index
- **L** - Lag operator
- **α_i** - Parameters of the autoregressive part of the model
- **θ_i** - Parameters of the moving average part
- **ε_t** - Error terms (generally independent, identically distributed from normal distribution with zero mean)
- **φ_i** - Autoregressive parameters in ARIMA formulation
- **δ** - Drift parameter in ARIMA model

### Differencing Variables
- **y_t'** - First-order differenced data: y_t - y_{t-1}
- **y_t***  - Second-order differenced data
- **Y_t** - Non-stationary component in ARIMA cascade

---

## Black-Scholes Model Variables

### General and Market Variables
- **t** - Time in years (t = 0 represents present year)
- **T** - Time of option expiration
- **τ** - Time until maturity: τ = T - t
- **r** - Annualized risk-free interest rate, continuously compounded

### Asset Variables
- **S_t** - Current price of underlying asset at time t
- **S_0** - Initial price of underlying asset
- **μ** - Drift rate of S, annualized
- **σ** - Volatility of the underlying asset's returns (annualized)
- **q** - Continuous dividend yield rate

### Option Variables
- **C** - Call option value
- **P** - Put option value
- **K** - Strike price of the option (exercise price)
- **V** - Generic option value

### Black-Scholes Formula Variables
- **N(x)** - Standard normal cumulative distribution function
- **N'(x)** - Standard normal probability density function
- **d_+, d_-** - Auxiliary variables in Black-Scholes formula
- **F** - Forward price: F = S_t * e^{r(T-t)}
- **D** - Discount factor: D = e^{-r(T-t)}

### The Greeks (Sensitivity Measures)
- **Delta (Δ)** - ∂V/∂S - Sensitivity to underlying price changes
- **Gamma (Γ)** - ∂²V/∂S² - Rate of change of delta
- **Theta (Θ)** - ∂V/∂t - Time decay sensitivity
- **Vega (ν)** - ∂V/∂σ - Volatility sensitivity
- **Rho (ρ)** - ∂V/∂r - Interest rate sensitivity

---

## Linear Regression Variables

### Core Regression Variables
- **y** - Dependent variable (response variable)
- **y_i** - i-th observation of dependent variable
- **X** - Design matrix of independent variables
- **x_i** - Vector of independent variables for i-th observation
- **x_{ij}** - j-th independent variable for i-th observation
- **β** - Parameter vector (coefficients)
- **β_0** - Intercept term
- **β_j** - Coefficient for j-th independent variable
- **ε** - Error term vector
- **ε_i** - Error term for i-th observation

### Matrix Notation
- **n** - Number of observations
- **p** - Number of independent variables
- **m** - Number of dependent variables (multivariate case)
- **X^T** - Transpose of matrix X
- **β̂** - Estimated parameter vector (least squares estimator)

### Estimation Variables
- **L(D,β)** - Loss function for parameter estimation
- **σ²** - Error variance
- **σ̂²** - Estimated error variance

### Group Effects Variables
- **q** - Number of variables in a group
- **w** - Weight vector: w = (w_1, w_2, ..., w_q)
- **ξ(w)** - Group effect as linear combination of parameters
- **ξ_A** - Average group effect
- **β'_j** - Standardized parameters
- **x'_j** - Standardized variables

---

## Geometric Brownian Motion Variables

### Basic GBM Variables
- **S_t** - Asset price at time t following geometric Brownian motion
- **S_0** - Initial asset price
- **μ** - Drift parameter (expected return)
- **σ** - Volatility parameter
- **W_t** - Wiener process (Brownian motion)
- **dt** - Infinitesimal time increment
- **dW_t** - Infinitesimal Wiener process increment

### Multivariate GBM Variables
- **S_t^i** - i-th asset price at time t
- **S_0^i** - Initial price of i-th asset
- **μ_i** - Drift rate for i-th asset
- **σ_i** - Volatility for i-th asset
- **W_t^i** - i-th independent Brownian motion
- **ρ_{i,j}** - Correlation between assets i and j
- **σ_{i,j}** - Covariance term: ρ_{i,j} * σ_i * σ_j
- **Cov(S_t^i, S_t^j)** - Covariance between asset prices

---

## General Mathematical Notation

### Statistical Functions
- **E[·]** - Expected value operator
- **Var[·]** - Variance operator
- **Cov[·,·]** - Covariance operator
- **Pr(·)** - Probability function
- **log(·)** - Natural logarithm
- **exp(·)** - Exponential function
- **∂/∂x** - Partial derivative with respect to x

### Common Indices and Subscripts
- **i** - Observation index (i = 1, 2, ..., n)
- **j** - Variable index (j = 1, 2, ..., p)
- **t** - Time index
- **T** - Terminal time or total time periods

### Greek Letters in Finance/Statistics
- **α (alpha)** - Autoregressive parameters, significance level
- **β (beta)** - Regression coefficients, systematic risk measure
- **γ (gamma)** - Rate of change parameter
- **δ (delta)** - Price sensitivity, drift parameter
- **ε (epsilon)** - Error terms, residuals
- **θ (theta)** - Moving average parameters, time decay
- **λ (lambda)** - Eigenvalue, intensity parameter
- **μ (mu)** - Mean, drift rate, expected return
- **ρ (rho)** - Correlation coefficient, interest rate sensitivity
- **σ (sigma)** - Standard deviation, volatility
- **τ (tau)** - Time to expiration
- **φ (phi)** - Autoregressive parameters
- **ψ (psi)** - Various model parameters

---

## Function Descriptions by Model

### ARIMA Functions
- **Autoregressive Function**: Models current value as linear combination of past values
- **Moving Average Function**: Models error as linear combination of current and past error terms
- **Differencing Function**: Removes trend to achieve stationarity
- **Forecasting Function**: Predicts future values based on historical patterns

### Black-Scholes Functions
- **Option Pricing Function**: Calculates theoretical option value
- **Risk-Neutral Valuation**: Uses risk-neutral probabilities for pricing
- **Delta Hedging Function**: Determines hedge ratios for risk management
- **Greeks Calculation**: Measures various risk sensitivities

### Linear Regression Functions
- **Least Squares Estimation**: Minimizes sum of squared residuals
- **Maximum Likelihood Estimation**: Maximizes probability of observed data
- **Prediction Function**: Estimates dependent variable from independent variables
- **Group Effect Function**: Measures combined effect of correlated variables

### Geometric Brownian Motion Functions
- **Price Evolution Function**: Models asset price dynamics over time
- **Volatility Function**: Captures random price fluctuations
- **Correlation Function**: Models relationships between multiple assets
- **Risk Simulation Function**: Generates possible price paths for risk analysis

---

*Generated on: August 5, 2025*   
*Total Variables Documented: 80+*

## Notes
- Variables with subscripts (e.g., x_i, β_j) represent indexed elements
- Greek letters are commonly used for parameters in financial mathematics
- Matrix notation uses bold letters (e.g., **X**, **β**) for vectors and matrices
- Time-dependent variables use subscript t (e.g., S_t, X_t)
- Estimated parameters are often denoted with hat notation (β̂)
