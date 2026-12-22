# <img src="https://images.mindcloud.co/apps/icons/88x88_1776273153668.png" alt="Portfolio Optimizer logo" width="28" height="28"> Portfolio Optimizer: Universal API

Portfolio Optimizer is a portfolio analytics and optimization API for returns, covariance, correlation, and allocation analysis.

- **Interactive docs:** https://mindcloud.co/docs/universal/rest/portfolioOptimizer/latest
- **Category:** Business Intelligence / Analytics & BI
- **Actions:** 30
- **OpenAPI specification:** [openapi.json](openapi.json)
- **Vendor website:** https://portfoliooptimizer.io/
- **Vendor API docs:** https://docs.portfoliooptimizer.io/

## Quickstart

Every action below is called with `POST` through one REST interface, authenticated with a MindCloud API key and a `connectionId`.

Read more in [authentication.md](authentication.md).

For example, to [Asset Correlation Matrix](actions/asset-correlation-matrix.md):

```bash
curl -X POST "https://connect.mindcloud.co/v2/universal/apps/portfolioOptimizer/actions/asset-correlation-matrix/run" \
  -H "Authorization: Bearer $MINDCLOUD_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{
  "connectionId": "'"$CONNECTION_ID"'",
  "arguments": {}
}'
```

## Actions (30)

### Asset Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Asset Mean Returns](actions/asset-mean-returns.md) | read |  |
| [Asset Return Standard Deviation](actions/asset-return-standard-deviation.md) | read |  |
| [Asset Return Variance](actions/asset-return-variance.md) | read |  |
| [Asset Returns](actions/asset-returns.md) | read |  |
| [Logarithmic Asset Returns](actions/logarithmic-asset-returns.md) | read |  |

### Asset Matrix Analytics

| Action | Operation | Description |
| --- | --- | --- |
| [Asset Correlation Matrix](actions/asset-correlation-matrix.md) | read |  |
| [Asset Covariance Matrix](actions/asset-covariance-matrix.md) | read |  |
| [Distance Covariance Matrix](actions/distance-covariance-matrix.md) | read |  |
| [Empirical Correlation Matrix](actions/empirical-correlation-matrix.md) | read |  |
| [Empirical Covariance Matrix](actions/empirical-covariance-matrix.md) | read |  |
| [EWMA Correlation Forecast](actions/ewma-correlation-forecast.md) | read |  |
| [EWMA Covariance Forecast](actions/ewma-covariance-forecast.md) | read |  |
| [Exponentially Weighted Correlation Matrix](actions/exponentially-weighted-correlation-matrix.md) | read |  |
| [Exponentially Weighted Covariance Matrix](actions/exponentially-weighted-covariance-matrix.md) | read |  |
| [Nearest Correlation Matrix](actions/nearest-correlation-matrix.md) | read |  |
| [Perturbed Correlation Matrix](actions/perturbed-correlation-matrix.md) | read |  |
| [Shrunk Correlation Matrix](actions/shrunk-correlation-matrix.md) | read |  |
| [Shrunk Covariance Matrix](actions/shrunk-covariance-matrix.md) | read |  |

### Portfolio Analysis

| Action | Operation | Description |
| --- | --- | --- |
| [Efficient Frontier](actions/efficient-frontier.md) | read |  |
| [Portfolio Sharpe Ratio](actions/portfolio-sharpe-ratio.md) | read |  |

### Portfolio Optimization

| Action | Operation | Description |
| --- | --- | --- |
| [Diversified Mean-Variance Efficient Portfolio](actions/diversified-mean-variance-efficient-portfolio.md) | read |  |
| [Equal Risk Contributions Portfolio](actions/equal-risk-contributions-portfolio.md) | read |  |
| [Index Tracking Portfolio](actions/index-tracking-portfolio.md) | read |  |
| [Maximum Return Portfolio](actions/maximum-return-portfolio.md) | read |  |
| [Maximum Sharpe Ratio](actions/maximum-sharpe-ratio.md) | read |  |
| [Mean-Variance Efficient Portfolio](actions/mean-variance-efficient-portfolio.md) | read |  |
| [Minimum Correlation Portfolio](actions/minimum-correlation-portfolio.md) | read |  |
| [Minimum Variance Portfolio](actions/minimum-variance-portfolio.md) | read |  |
| [Most Diversified Portfolio](actions/most-diversified-portfolio.md) | read |  |
| [Risk Budgeting Portfolio](actions/risk-budgeting-portfolio.md) | read |  |

