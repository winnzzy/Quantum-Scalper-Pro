# Roadmap

Quantum Scalper Pro is an early-stage, risk-first research and validation
platform for two markets only: `BTC/USDT` and `XAU/USD`. This roadmap is a
statement of priorities, not a release promise.

## Current priorities

1. **Validation before live execution**
   - Strengthen walk-forward testing with venue-matched historical data,
     spreads, fees and slippage assumptions.
   - Make dataset qualification and paper-trading burn-in evidence easier to
     inspect.
   - Keep live execution disabled until launch-readiness checks pass.

2. **Risk and execution safety**
   - Expand tests around position sizing, mandatory stop losses, daily and
     weekly loss limits, drawdown pauses and emergency stop behaviour.
   - Improve stale-market-data, spread and volatility protections.
   - Audit order idempotency and recovery after process or venue interruptions.

3. **Security and operations**
   - Review authentication, session handling, secret storage and audit logs.
   - Improve deployment documentation, backups, monitoring and alerting.
   - Keep exchange and broker credentials least-privilege and outside source
     control.

4. **Contributor experience**
   - Improve local setup and test documentation.
   - Add small, well-scoped starter issues.
   - Document strategy assumptions so research baselines are not mistaken for
     proven trading systems.

## Out of scope for now

- Adding more trading pairs before BTC/USDT and XAU/USD validation is mature.
- Promising win rates or returns.
- Removing safety gates to make live trading easier to enable.
- Treating backtest results as evidence of future performance.

## How to influence the roadmap

Open an issue with the problem you want solved, the evidence behind it, and
the safety or validation impact. Pull requests that improve tests,
documentation, reproducibility or risk controls are especially welcome.
