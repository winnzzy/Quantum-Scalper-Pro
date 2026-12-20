# Contributing to Quantum Scalper Pro

Thank you for helping improve Quantum Scalper Pro. This is an early-stage,
risk-first trading research project, so correctness, safety and clear tests
matter more than adding new strategies quickly.

## Before you start

- Search the existing issues before opening a new one.
- For a large change, open an issue first and describe the problem, the
  proposed approach, and how it will be tested.
- Never commit real credentials, account identifiers, private keys, `.env`
  files, trade exports containing personal data, or screenshots that reveal
  account information.
- Do not weaken a risk control, stop-loss rule, loss limit, launch gate or
  emergency-stop check without explaining the safety impact in the pull
  request.

## Development setup

Prerequisites:

- Git
- Docker with Docker Compose
- Python 3.12 for backend work
- Node.js for frontend work

Clone the repository and create a local environment file:

```bash
git clone https://github.com/winnzzy/Quantum-Scalper-Pro.git
cd Quantum-Scalper-Pro
cp .env.example .env
```

Keep `LIVE_TRADING_ENABLED=false` and `BINANCE_TESTNET=true` while developing.
Use demo or paper accounts only.

## Running checks

Backend:

```bash
cd backend
python -m compileall -q app migrations
pytest -v
```

Frontend:

```bash
cd frontend
npm install
npm run typecheck
npm run build
```

Some backend tests need PostgreSQL and Redis. Docker Compose can provide the
local services used by the project.

## Pull requests

1. Create a focused branch from `main`.
2. Keep the change limited to one problem where practical.
3. Add or update tests for behaviour changes, especially around risk limits,
   order handling, accounting, authentication and launch-readiness checks.
4. Update the README or documentation when setup, configuration or user-facing
   behaviour changes.
5. Describe what changed, why it changed, and the exact checks you ran.
6. Call out any change that could affect live orders, position sizing,
   stop losses, data freshness or credential handling.

## Reporting bugs

Use the bug-report template and include:

- what you expected to happen;
- what happened instead;
- steps to reproduce the problem;
- the relevant market (`BTC/USDT` or `XAU/USD`), mode (backtest, paper or
  demo), operating system and deployment method;
- sanitized logs with credentials and account identifiers removed.

## Security issues

Do not open a public issue for a vulnerability. Follow
[SECURITY.md](SECURITY.md).

## Code of conduct

Participation in this project is covered by
[CODE_OF_CONDUCT.md](CODE_OF_CONDUCT.md).
