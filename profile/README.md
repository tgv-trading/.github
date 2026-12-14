![Terminal Gravity — 0DTE options research](https://raw.githubusercontent.com/tgv-trading/.github/main/profile/terminal-gravity.jpg)

## From signal to fill

We test strategies for **SPX, SPY, and QQQ** options that expire the same day. Could we have traded at the price the backtest assumes? We build the tools to find out.

- **Replay the contract.** Match the strike and expiry to the bid and ask at the moment the signal fired.
- **Check the risk.** The Risk Gate blocks orders when quotes are stale, limits are breached, or required checks can’t run.
- **Verify the fill.** Count a trade only when the broker confirms the fill. Keep simulation, paper trading, and live results separate.

[Public repositories](https://github.com/orgs/tgv-trading/repositories?type=public) · [Contributing](https://github.com/tgv-trading/.github/blob/main/CONTRIBUTING.md) · [Security policy](https://github.com/tgv-trading/.github/blob/main/SECURITY.md)
