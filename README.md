# Polymarket Options Arbitrage

A cross-market arbitrage scanner that identifies mispricings between equity options markets and Polymarket prediction markets.

Options markets and prediction markets both price the same event, the probability that a stock closes above a given price on a given date. They do so independently, with different participants and different liquidity. When they disagree by enough, a position can be taken.

Deployed and tested live with real capital. 100% return on initial deployment across a small sample of markets.

## How it works

Options prices encode a risk-neutral probability through the **Breeden-Litzenberger bull spread approximation**. This probability is compared against the Polymarket bid/ask for the equivalent binary market. Where the spread exceeds a configurable threshold, a signal is generated.

The full methodology is in the notebook.

![Probability Comparison](images/probability_comparison.png)


## Usage

```bash
pip install yfinance pandas numpy matplotlib seaborn curl_cffi pytz
```

Open `polymarket_arbitrage.ipynb`, set your tickers and threshold, and run. This only produces meaningful output on weekdays during or near US market hours,running on weekends will return no data, which is expected.