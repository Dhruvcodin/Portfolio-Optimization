# Portfolio Optimization & International Diversification

## Overview

A Python-based portfolio optimization project applying Modern Portfolio Theory to construct and compare domestic and international portfolios using three years of historical market data.

## Scope of Analysis

- **Asset Selection:** Eight Indian equities, S&P 500 and Gold.
- **Risk Modeling:** Single Index Model for expected returns and covariance estimation.
- **Portfolio Optimization:** Efficient frontier, minimum variance and tangency portfolios using SLSQP.
- **Performance Analysis:** Sharpe Ratio, Treynor Ratio, Jensen's Alpha, Beta and Maximum Drawdown.
- **Validation:** Out-of-sample testing and benchmarking against NIFTY 50.

## Key Findings

| Metric | Domestic | International | NIFTY 50 |
|---|---:|---:|---:|
| Annualized Return | 26.69% | 28.54% | 6.55% |
| Volatility | 17.32% | 12.15% | 13.42% |
| Sharpe Ratio | 1.210 | 1.877 | 0.061 |
| Beta | 0.995 | 0.440 | 1.000 |
| Maximum Drawdown | -19.30% | -9.56% | -15.77% |
| Out-of-Sample Return | -2.75% | 8.94% | -9.97% |

International diversification improved risk-adjusted returns and reduced portfolio volatility and drawdown over the study period.

## Tools & Methodology

- **Tools:** Python, Jupyter Notebook.
- **Techniques:** Markowitz Portfolio Theory, Single Index Model, SLSQP Optimization and Portfolio Backtesting.
- **Data Sources:** Historical market prices and RBI Treasury Bill rates.

## Limitations

Full-sample results are in-sample estimates, and transaction costs are excluded from the analysis.

## *This project is intended for academic and educational purposes.*
