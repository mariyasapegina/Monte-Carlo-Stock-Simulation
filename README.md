# Monte Carlo Simulation of Stock Prices

**Author:** Mariya Sapegina  
**Financial Quants & Engineers (FQE)**  
**Fall 2026 Project Showcase**

## Project Overview

This project explores how Monte Carlo simulation can be used to quantify uncertainty in financial markets. Rather than predicting a single future stock price, the objective is to generate multiple possible stock price trajectories and analyze their potential financial outcomes.

## Methodology

### 1. Initial Simulation

The initial model was developed to understand the fundamental mechanics of Monte Carlo simulation.

- Initial stock price: $100
- Trading period: 10 days
- Number of simulations: 3
- Daily returns: -10% to +10%
- Distribution: Uniform

NumPy matrices and cumulative multiplication were used to calculate possible stock price trajectories.

### 2. Geometric Brownian Motion (GBM)

The advanced simulation incorporates Geometric Brownian Motion, a stochastic model that combines expected growth and random fluctuations to describe stock price movements.

$$
S_{t+\Delta t}=S_t e^{(\mu-\frac{\sigma^2}{2})\Delta t+\sigma\sqrt{\Delta t}Z}
$$

### Model Parameters

| Parameter | Value |
|---|---:|
| Initial stock price | $100 |
| Annual drift | 7% |
| Annual volatility | 20% |
| Trading days | 252 |
| Number of simulations | 1,000 |
| Time increment | 1/252 |
| Random variable Z | N(0,1) |

The model generates 252,000 standard normally distributed random shocks. For visual clarity, only 30 trajectories are displayed, while all 1,000 simulations are included in the statistical analysis.

## Key Results

The following results were obtained from a representative simulation run.

| Statistic | Result |
|---|---:|
| Simulated mean | $107.83 |
| Theoretical mean | $107.25 |
| Highest final price | $203.87 |
| Lowest final price | $59.31 |
| Standard deviation | $22.69 |
| Estimated probability of profit | 59.3% |
| Estimated probability of loss | 40.7% |

The simulated mean closely approximates the theoretical expected stock price. However, the variation in final prices demonstrates that positive expected growth does not eliminate financial risk.

The histogram exhibits a right-skewed distribution, consistent with the lognormal distribution of stock prices under GBM.

## Simulation Visualizations

### Initial Monte Carlo Simulation

![Initial Simulation](results/initial_simulation.png)

### Geometric Brownian Motion Simulation

![GBM Stock Price Trajectories](results/gbm_paths.png)

### Distribution of Final Stock Prices

![Final Stock Price Distribution](results/final_prices.png)


## Technologies Used

- Python 3.13
- NumPy
- Matplotlib
- Jupyter Notebook
- Visual Studio Code

## Instructions for Running the Code

1. Install Python and Visual Studio Code.
2. Install the Python and Jupyter extensions in VS Code.
3. Install the required libraries in the terminal:

```bash
pip install numpy matplotlib ipykernel
```

4. Open `monte_carlo.ipynb`.
5. Select the Python environment containing the required libraries.
6. Click **Run All** to execute the notebook.

The notebook generates stock price trajectories, statistical results, and a histogram of final stock prices.

Results may vary between executions due to random sampling.

## Limitations

- Hypothetical initial stock price, drift, and volatility.
- No historical market data.
- Constant drift and volatility.
- Normally distributed logarithmic returns.
- Limited representation of extreme market events.

## Future Applications

- Incorporating historical stock market data.
- Estimating drift and volatility.
- Value at Risk (VaR).
- Monte Carlo option pricing.
- Portfolio risk analysis.

## Conclusion

This project demonstrates the intersection of financial mathematics, probability, statistics, and computational finance.

The objective is to quantify uncertainty rather than predict certainty.
