# CryptHunter

CryptHunter is a portfolio research project for examining strategy behaviour in simulation. It brings market observations, paper fills, holdings and performance together so a researcher can explain how a simulated portfolio reached its final state. The public example follows a fictional allocation experiment from data readiness to reconciliation.

[Dashboard](#dashboard) · [Sample run](#walkthrough-explain-a-paper-run) · [Comparison](#compare-runs-with-the-same-inputs) · [Data quality](#data-readiness-and-incomplete-runs)

## Dashboard

![Illustrated CryptHunter dashboard with a synthetic equity curve and example cash, drawdown and run status](demo.png)

*Portfolio illustration. The positions, balances and performance shown here are synthetic.*

The dashboard answers three related questions. **What data was available?** The run depends on observations and their timestamps. **What happened to the portfolio?** Paper fills explain changes to holdings and cash. **How did it perform over time?** The equity series gives the final balance context, including declines that the closing value alone can hide.

| View | Typical evidence | What it helps explain |
| --- | --- | --- |
| Observations | Timestamps, available prices and readiness | Whether the requested period is covered by usable input |
| Paper executions | Asset, side, size and fill status | Why a position or cash balance changed |
| Holdings | Quantity, valuation and allocation | Where the simulated equity is concentrated |
| Performance | Equity history, cash and drawdown | How the path to the final balance changed over time |
| Run summary | Starting assumptions and run status | Whether another result can be compared on similar inputs |

## Walkthrough: explain a paper run

The illustrated run starts with **$10,000** in cash and ends with **$10,340** in equity. A closing value is only the start of the analysis. A reviewer can reconstruct the balance from individual holdings and cash, then go back to the paper-execution records when an allocation changes unexpectedly.

| Closing component | Hypothetical value |
| --- | ---: |
| Sample asset A | $3,560 |
| Sample asset B | $2,640 |
| Sample asset C | $1,340 |
| Cash | $2,800 |
| **Total equity** | **$10,340** |

![Illustrated position ledger with three holdings, $2,800 cash and $10,340 total equity](walkthrough.png)

*Illustrated reconciliation of the sample closing balance. Cash plus the marked value of the three positions equals total equity.*

The three positions add up to **$7,540**. Adding cash gives **$10,340**, a simple gain of **3.4%** on the starting value in this example, which assumes no external cash movements. The dashboard also shows a fictional maximum drawdown of **3.2%**. Drawdown measures a decline from an earlier equity peak during the run, so it describes a different part of the path than the change from opening balance to closing balance.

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

The examples are paper simulations using fictional figures. This showcase documents the research workflow and how to read its outputs. Application source, strategy internals and development history are private.
