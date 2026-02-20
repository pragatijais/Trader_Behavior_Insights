Trader Performance vs Market Sentiment Analysis

Objective
This project analyzes how market sentiment (Fear/Greed) influences trader performance and behavior.

Methodology
1) Cleaned and merged sentiment and trade datasets
2) Created metrics: PnL, win rate, trade size (risk proxy), trade frequency, long/short distribution, drawdown proxy
3) Segmented traders by risk level, activity, and consistency
4) Built a simple logistic regression model to test predictive relevance

Key Insights
1) Extreme Greed shows highest profitability and win rate
2) Extreme Fear shows highest downside risk
3) Low-risk traders are more consistent than high-risk traders
4) Frequent traders perform slightly better than infrequent traders

Strategy Recommendations
1) Reduce position size during Extreme Fear regimes
2) Maintain disciplined risk exposure for stable performance

Bonus
A simple logistic regression model achieved approximately 63% accuracy in predicting trade profitability using sentiment and behavioral features.
