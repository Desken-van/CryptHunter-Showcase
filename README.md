# CryptHunter

CryptHunter is a portfolio research project for replaying historical crypto markets and evaluating strategy behaviour in simulation. The project combines market observations, hypothetical fills, holdings and performance. Two research tracks, **P3** and **ABC**, were tested on historical data with separate execution assumptions. A paper-account example below shows how the same types of records can be reconciled.

[Production screenshots](#production-screenshots) · [Historical results](#historical-results-for-p3-and-abc) · [Dashboard](#dashboard) · [Sample run](#walkthrough-explain-a-paper-run) · [Comparison](#compare-runs-with-the-same-inputs) · [Data quality](#data-readiness-and-incomplete-runs)

## Production screenshots

### Strategy analytics and calculator

The public production calculator shows the early ABC simulation month by month. The selected year is 2025, the simulated starting balance is $1,000 and monthly contributions are zero. The page identifies the original fill assumptions and the limits of the data.

[![CryptHunter production analytics with the ABC calculator and complete monthly results](screenshots/production-analytics.jpg)](screenshots/production-analytics.jpg)

[Open the calculator on CryptHunter](https://crypt-hunter.com/en/analytics)

### Public product overview

The production overview demonstrates the signal card, candle chart, market context and liquidity heatmap in the product's public preview.

[View the full-resolution production overview](screenshots/production-overview.jpg) · [Open CryptHunter](https://crypt-hunter.com/en)

## Historical results for P3 and ABC

The historical research has several distinct windows. An early monthly ABC series covers **2019–2026**. It used an optimistic fill assumption, so its purpose here is to show the history of the research. The later studies below have documented execution assumptions, cutoffs and accounting. The earliest decision window in these worked examples begins in **July 2020 for ABC V2** and **September 2022 for P3**.

### Aligned historical comparison

The September 8, 2026 capital-protection study compared P3 and ABC on **September 1, 2022 to August 1, 2026**, with **$1,000 in simulated starting equity** per account. The dates and starting capital match across the rows. The algorithms retain their own trading universes and execution assumptions.

| Algorithm / configuration | Closing equity | Cumulative return | Maximum drawdown |
| --- | ---: | ---: | --- |
| P3 control | $2,606.15 | **+160.62%** | 35.47%, minute mark-to-market |
| P3 with Balanced C2 protection | $2,400.58 | **+140.06%** | 24.19%, minute mark-to-market |
| ABC Risk025 | $1,222.41 | **+22.24%** | 5.39% realised, 5.63% diagnostic mark-to-market |
| ABC Risk100 | $2,150.72 | **+115.07%** | 19.86% realised, 20.67% diagnostic mark-to-market |
| ABC Risk125 | $2,638.47 | **+163.85%** | 23.09% realised, 24.05% diagnostic mark-to-market |

The higher-allocation ABC variants modelled cash-constrained exposure and did not model borrowed leverage or funding. Both failed two robustness gates in the full ABC study. Risk125's worst month on that full window was **−20.95%**. Diagnostic mark-to-market drawdown reflects the price of open positions under a later valuation overlay. Realised drawdown is based on booked outcomes.

### P3 across rolling entry dates

The full P3 replay ran through **August 19, 2026**. P3 control ended at **+167.70%** cumulative return with **35.47%** maximum drawdown. The exploratory Balanced C2 variant ended at **+146.72%** with **24.19%** maximum drawdown. The rolling-start test shows why the maximum drawdown and the worst start window are worth reading separately.

| P3 variant | Profitable 12-month starts | Median 12-month return | Worst 12-month return | Median maximum drawdown |
| --- | ---: | ---: | ---: | ---: |
| Control | 32/36 | +19.47% | −14.83% | 27.62% |
| Balanced C2 | 32/36 | +15.00% | −19.36% | 19.97% |

The 12-month windows overlap. Balanced C2 was selected after an exploratory sweep, so these figures describe historical sensitivity to the entry date and protection configuration.

### ABC by period and execution assumption

The separate ABC V2 historical replay used **January 2022 through July 2026**. Its baseline marked **+$358.14** on **$1,000** initial equity, across **549 trades**, with a **40.8%** win rate and **5.57%** drawdown on four-hour closes. The marked result includes a position open at the cutoff. The study reports modelled fees, entry slippage and funding, and reruns the result under higher costs.

| ABC V2 baseline result by close date | Trades in report | Net simulated P&L |
| --- | ---: | ---: |
| 2022 | 141 | −$5.73 |
| 2023 | 108 | +$102.95 |
| 2024 | 141 | +$83.56 |
| 2025 | 116 | +$188.73 |
| January–July 2026 | 43 | −$11.26 |

An earlier out-of-sample ABC date window, **July 2020 through December 2021**, recorded **+$642.58 net over 399 trades** in a fixed-size uncoupled ledger. With the full detector warm-up requirement the result changed to **−$127.29 over 142 trades**. The two totals reflect different eligibility conditions. A positive sample outcome here is evidence about that replay configuration and window. The account comparisons above use historical market data and simulated execution.

## Dashboard

The dashboard answers three related questions. **What data was available?** The run depends on observations and their timestamps. **What happened to the portfolio?** Paper fills explain changes to holdings and cash. **How did it perform over time?** The equity series gives the final balance context, including declines that the closing value alone can hide.

| View | Typical evidence | What it helps explain |
| --- | --- | --- |
| Observations | Timestamps, available prices and readiness | Whether the requested period is covered by usable input |
| Paper executions | Asset, side, size and fill status | Why a position or cash balance changed |
| Holdings | Quantity, valuation and allocation | Where the simulated equity is concentrated |
| Performance | Equity history, cash and drawdown | How the path to the final balance changed over time |
| Run summary | Starting assumptions and run status | Whether another result can be compared on similar inputs |

## Walkthrough: explain a paper run

The sample paper account starts with **$10,000** in cash and ends with **$10,340** in equity. A closing value is only the start of the analysis. A reviewer can reconstruct the balance from individual holdings and cash, then go back to the paper-execution records when an allocation changes unexpectedly.

| Closing component | Hypothetical value |
| --- | ---: |
| Sample asset A | $3,560 |
| Sample asset B | $2,640 |
| Sample asset C | $1,340 |
| Cash | $2,800 |
| **Total equity** | **$10,340** |

The three positions add up to **$7,540**. Adding cash gives **$10,340**, a simple gain of **3.4%** on the starting value in this example, which assumes no external cash movements. For this fictional account, assume a maximum drawdown of **3.2%**. Drawdown measures a decline from an earlier equity peak during the run, so it describes a different part of the path than the change from opening balance to closing balance.

A planned adjustment and a completed paper fill are separate events. For example, the strategy can record a plan to change an allocation when an observation is missing. A pending plan should remain visible for review while the ledger reflects only completed activity. When a simulated fill is recorded, its change to cash and quantity can be reconciled against the next portfolio snapshot.

## Compare runs with the same inputs

An experiment is easiest to interpret when the runs share the same observation window, opening balance and valuation conventions. A comparison can then isolate a rule or assumption, such as how often the portfolio evaluates allocation. If a second run starts with different data coverage, that difference belongs beside the performance figures because it can change which actions were even possible.

| Comparison dimension | What to hold constant or disclose |
| --- | --- |
| Observation window | First and last usable timestamps, including any gaps |
| Opening portfolio | Starting cash and positions |
| Execution assumptions | How and when a paper fill is represented |
| Valuation | Which observations are used to mark portfolio equity |
| Cash movements | Whether distributions stay in cash or are reinvested |
| Outcome | Closing equity, drawdown and the sequence of portfolio changes |

A useful comparison can explain the result as a sequence of events. Look at the first point where the equity paths diverge. Check the corresponding observations and paper fills. If two runs hold the same assets at that point, compare their cash balances and valuation timestamps. That usually narrows the explanation faster than reading the run summary in isolation.

## Data readiness and incomplete runs

Data readiness is part of the result. A missing price can affect whether the simulation can value a position. A late observation can change the ordering of events. A run with incomplete coverage may still be useful for diagnosing those issues, provided the affected interval is visible and the comparison acknowledges it.

| Review situation | Evidence worth opening |
| --- | --- |
| The cash balance declines | The paper fills and any documented cash adjustments |
| The value of a holding jumps | Prices and timestamps around the valuation change |
| Allocation differs from the plan | Pending plans and the fills actually recorded |
| Two runs diverge late | Their first differing fill, valuation or cash entry |
| A summary figure looks surprising | The underlying timeline and the definition of the metric |

## Portfolio scope

The screenshots were captured from the public production site. The historical tables summarize recorded backtests. The sample paper-account reconciliation uses fictional figures. This showcase documents the research workflow and how to read its outputs. Application source, strategy internals and development history are private.
