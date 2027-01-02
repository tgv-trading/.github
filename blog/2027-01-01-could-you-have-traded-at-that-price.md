# Could you have traded at that price?

*2027-01-01 · Terminal Gravity*

Most 0DTE options backtests fail before strategy logic even enters the picture. They fail at the fill model.

When a contract expires in a few hours, the bid-ask spread, quote staleness, timestamp alignment, and per-contract fees are not rounding errors. On a $1.00 option, a $0.05 spread and $0.65 per-side commission consume more than six dollars per contract on every round trip. A backtest that enters at mid-price, ignores fees, or allows features timestamped after the decision will look profitable on paper and bleed in practice.

On 2026-12-30 we published six small, standalone research previews under [Terminal Gravity](https://github.com/tgv-trading). Each isolates one piece of the question in our profile header: *could you actually have traded at that price?*

---

## 1. Catching lookahead and optimistic fills first

Before optimizing a signal, verify that the trade log could have happened in causal order at displayed quotes.

In [backtest-audit](https://github.com/tgv-trading/backtest-audit), a single JSON record exposes two classic backtest bugs:

```sh
echo '[{"feature_ms":12,"signal_ms":10,"fill_ms":11,"bid":90,"ask":100,"price":95,"side":"buy","fee":1}]' | python audit.py
```

Look closely at the timestamps and prices (all in integer milliseconds on one clock, and integer cents):

- `feature_ms: 12` arrives **after** `signal_ms: 10` — the decision used future information.
- `price: 95` buys **below** `ask: 100` — assuming passive price improvement without modeling queue priority.

`audit.py` exits with status `1` and lists both findings. Better-than-touch fills are occasionally possible in live markets, so the tool flags them for review rather than claiming certainty, and it cannot prove a strategy is free of overfitting. What it does is stop broken logs from reaching the next stage of a study.

---

## 2. Mid-price vs. executable ask-to-bid net of fees

Even when timestamps are causal, pricing trades at the midpoint flatters short-dated options. Consider the synthetic example in [zero-dte](https://github.com/tgv-trading/zero-dte):

```python
from zero_dte import simulate

quotes = [
    ("2026-01-02T10:00:00-05:00", 95, 100),
    ("2026-01-02T10:01:00-05:00", 120, 125),
]
print(simulate("2026-01-02", quotes, [(0, 1)], 65))  # [1870]
```

Both quotes have a tight $0.05 spread on a single long contract (multiplier 100) with $0.65 per-side fees:

| Assumption | Entry | Exit | Fees | Net P&L (cents) | Net P&L (USD) |
|---|---:|---:|---:|---:|---:|
| Naive mid-price, no fees | 97.5 | 122.5 | 0 | +2,500 | +$25.00 |
| Executable ask -> bid, net of fees (`zero-dte`) | 100 | 120 | 130 | +1,870 | +$18.70 |

Even on a winning $0.25 mid-price move, crossing the touch and paying fees removes **630 cents ($6.30)** — over a quarter of the naive gross gain. On smaller intraday targets, that gap routinely flips the sign of expected return. `zero-dte` also checks the New York expiry date and blocks overlapping positions so two simulated trades cannot reuse the same single-contract slot.

---

## 3. Refusing to fill on stale quotes

Option quotes go quiet quickly, especially on out-of-the-money strikes or between underlying ticks. A simulator that carries forward the last observed quote indefinitely will happily fill an order against a price that vanished seconds ago.

[market-replay](https://github.com/tgv-trading/market-replay) models quote freshness and adverse slippage explicitly:

```python
from replay import fills

print(list(fills([(10, "A", 90, 100)], [(11, "A", "buy"), (20, "A", "sell")], 2, 1)))
# [101, None]
```

With a 2 ms freshness limit and 1 cent of adverse slippage:

- The buy at `ms=11` sees a 1 ms old quote (`ask=100`) and fills at `101` cents.
- The sell at `ms=20` sees a 10 ms old quote — past the freshness limit — and returns `None` rather than inventing a fill.

Pair that with [risk-gate](https://github.com/tgv-trading/risk-gate), which checks quote age (rejecting quotes older than one second) and total long-option premium exposure against a caller-supplied limit before a simulated order passes:

```sh
echo '{"enabled":true,"age_ms":1,"qty":2,"ask_cents":100,"open_cents":50,"limit_cents":20050}' | python gate.py
```

Two contracts at 100 cents (`20,000` cents) plus `50` cents of existing exposure equals `20,050` cents, right at the cap. Anything stale, malformed, or over limit fails closed.

---

## 4. Disciplined workflows around the code

Code-level checks only help if the research process around them stays honest. Two final previews support that workflow:

- **[quant-skills](https://github.com/tgv-trading/quant-skills)** packages three agent skills — `freeze-study`, `audit-fills`, and `report-holdout` — so assumptions and cost models are locked *before* opening data, simulated trades are audited before summary stats are trusted, and holdout results are reported cleanly.
- **[ibkr-mcp](https://github.com/tgv-trading/ibkr-mcp)** provides a read-only MCP server over an offline Flex positions CSV (just `Symbol,Position`), with no gateway, credentials, or order routing.

---

## What shipped in public repos (2026-12-30)

All six standalone research previews were published with synthetic test suites (`python test.py`, Python 3.11+):

- [backtest-audit](https://github.com/tgv-trading/backtest-audit) — Flag future information, early fills, favorable prices and missing costs in trade logs.
- [zero-dte](https://github.com/tgv-trading/zero-dte) — Simulate single-contract 0DTE round trips at the ask and bid, net of fees.
- [market-replay](https://github.com/tgv-trading/market-replay) — Replay quote ticks by contract with freshness limits and adverse slippage.
- [risk-gate](https://github.com/tgv-trading/risk-gate) — Check quote age and long-option premium exposure before a simulated order.
- [ibkr-mcp](https://github.com/tgv-trading/ibkr-mcp) — Query an offline IBKR positions CSV through a read-only MCP server.
- [quant-skills](https://github.com/tgv-trading/quant-skills) — Three agent skills for study design, fill audits and holdout reporting.

---

*All examples above use synthetic data. None of these previews connects to a broker or places orders. Research notes only, not trading advice.*
