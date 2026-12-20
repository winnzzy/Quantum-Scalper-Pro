# Quantum Scalper Pro

[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](LICENSE)
[![Python 3.12](https://img.shields.io/badge/Python-3.12-blue.svg)](backend/pyproject.toml)
[![Status: early stage](https://img.shields.io/badge/status-early%20stage-orange.svg)](ROADMAP.md)

**Open-source, risk-first Bitcoin and gold trading research and validation**

Quantum Scalper Pro is an MIT-licensed automated trading research and
validation platform focused exclusively on `BTC/USDT` and `XAU/USD`. It
combines venue-specific market data, regime-aware signals, conservative risk
controls, walk-forward testing, paper execution, and broker adapters.

> **Project status:** early stage and under active development. Live execution
> is disabled by default. Validate every strategy on historical data, then in
> paper trading, before considering live use. Nothing here is financial advice
> or a promise of profit.

See [BTC and Gold Focus](docs/FOCUSED_MARKETS.md) before configuring a
strategy, [ROADMAP.md](ROADMAP.md) for current priorities, and
[CONTRIBUTING.md](CONTRIBUTING.md) if you would like to help.

## Features

### Trading
- **Gold Trading** via MetaTrader 5 using a configurable broker symbol
- **Bitcoin Trading** via Binance (Futures and Testnet)
- **Paper Trading** for strategy testing
- **Live Trading** with real capital
- **Asset-specific strategy profiles** for Bitcoin and gold

### Strategies
1. **Dual Market Regime** - Separate BTC/gold trend, momentum, volatility, volume, and exit profiles
2. **EMA Scalper** - EMA crossover research baseline
3. **VWAP Scalper** - VWAP pullback research baseline
4. **Breakout Scalper** - Support/resistance research baseline
5. **Mean Reversion** - Bollinger-band research baseline

The built-in parameters are hypotheses, not proven optimization. Use the
walk-forward screen with venue-matched historical data and costs before paper
trading. No result in this repository establishes a future win rate.

### Risk Management (Highest Priority)
- Maximum risk per trade capped at 0.50% (0.25% default)
- Daily/Weekly/Monthly loss limits
- Maximum drawdown protection (auto-pause)
- Consecutive loss protection
- Spread protection
- Volatility protection
- Weekend protection
- Mandatory stop loss
- Position sizing algorithms

### Trade-Quality Filter
- XGBoost/LightGBM-based trade quality scoring
- Filters bad trades (does not generate them)
- Inputs: Volatility, Spread, Indicator Strength, Session, Volume
- Output: Quality Score (0-1), Confidence Score (0-1)

### News Filter
- Economic calendar integration
- Avoids trading during NFP, CPI, FOMC, Interest Rate decisions
- Configurable buffer periods

### Security
- JWT Authentication with refresh tokens
- Role-based access control (Admin, Trader, Viewer, Affiliate)
- Rate limiting
- Encrypted secrets
- Audit logs
- Two-factor authentication support

### Notifications
- Telegram bot integration
- Email notifications (SMTP)
- Web notifications
- Trade open/close alerts
- Stop loss / Take profit hits
- Daily/Weekly summaries
- Critical error alerts

### Analytics
- Performance reports (Win Rate, Profit Factor, Sharpe Ratio, Sortino Ratio)
- Drawdown analysis
- Trade journal
- Strategy comparison
- Time/Day analysis
- Equity curve visualization

### Commercial Features
- License key system
- Subscription plans (Free, Basic, Pro, Enterprise)
- User management
- Admin dashboard
- Affiliate tracking
- Usage analytics

## Tech Stack

### Backend
- Python 3.12
- FastAPI (async web framework)
- SQLAlchemy + asyncpg (PostgreSQL)
- Redis (caching, pub/sub)
- WebSockets (real-time data)
- CCXT (exchange integration)
- MetaTrader5 (broker-specific gold integration)
- scikit-learn, XGBoost, LightGBM

### Frontend
- React 18 + TypeScript
- Tailwind CSS
- Zustand (state management)
- React Query (data fetching)
- Recharts (charts)
- Lucide React (icons)

### Infrastructure
- Docker + Docker Compose
- Nginx (reverse proxy, SSL)
- Prometheus + Grafana (monitoring)
- PostgreSQL 15
- Redis 7

## Quick Start

Live execution defaults to disabled and cannot start without paper burn-in and dataset qualification evidence. The safety checks behind that gate are documented in [docs/PRIVATE_LAUNCH_DECEMBER_2026.md](docs/PRIVATE_LAUNCH_DECEMBER_2026.md).

### Prerequisites
- Docker & Docker Compose
- Git

### Installation

1. **Clone the repository**
   ```bash
   git clone https://github.com/winnzzy/Quantum-Scalper-Pro.git
   cd Quantum-Scalper-Pro
   ```

2. **Configure environment**
   ```bash
   cp .env.example .env
   # Edit .env with your settings
   ```

3. **Start the platform**
   ```bash
   docker compose up -d
   ```

4. **Access the dashboard**
   - Web Dashboard: http://localhost
   - API Docs: http://localhost/docs
   - Prometheus: http://localhost:9090
   - Grafana: http://localhost:3001

### First account

There is no default password. Set `OWNER_EMAIL` in `.env` to your own email
address, start the platform, then register with that address. Public
registration is disabled by default in private mode.

## Configuration

### Environment Variables

| Variable | Description | Default |
|----------|-------------|---------|
| `DATABASE_URL` | PostgreSQL connection string | `postgresql+asyncpg://...` |
| `REDIS_URL` | Redis connection string | `redis://localhost:6379/0` |
| `SECRET_KEY` | JWT signing secret; required, use a random value of at least 32 characters | - |
| `BINANCE_API_KEY` | Binance API key | - |
| `BINANCE_SECRET_KEY` | Binance secret key | - |
| `BINANCE_TESTNET` | Use testnet | `true` |
| `MT5_SERVER` | MT5 broker server | - |
| `MT5_PATH` | MT5 terminal executable path | - |
| `MT5_XAU_SYMBOL` | Exact gold symbol exposed by the broker | `XAUUSD` |
| `TELEGRAM_BOT_TOKEN` | Telegram bot token | - |
| `SMTP_HOST` | SMTP server | - |

### Broker Setup

#### Binance
1. Create API keys at [Binance](https://www.binance.com/en/my/settings/api-management)
2. Set `BINANCE_API_KEY` and `BINANCE_SECRET_KEY`
3. Use `BINANCE_TESTNET=true` for testing
4. This build accepts only `BTC/USDT` on Binance

#### MetaTrader 5
1. Install MT5 on your VPS
2. Set `MT5_SERVER`, `MT5_LOGIN`, `MT5_PASSWORD`
3. Set `MT5_PATH` and the exact broker symbol in `MT5_XAU_SYMBOL`
4. Use an MT5 demo account and ensure the terminal is running before connecting

## API Documentation

The API is documented using OpenAPI/Swagger. Access it at `/docs` when running in development mode.

### Key Endpoints

| Endpoint | Method | Description |
|----------|--------|-------------|
| `/api/v1/auth/login` | POST | User login |
| `/api/v1/auth/register` | POST | User registration |
| `/api/v1/trading/trades` | GET | List trades |
| `/api/v1/trading/markets` | GET | List the two supported markets and broker constraints |
| `/api/v1/trading/start` | POST | Start trading engine |
| `/api/v1/trading/stop` | POST | Stop trading engine |
| `/api/v1/risk/profile` | GET/PUT | Risk profile |
| `/api/v1/analytics/performance` | GET | Performance metrics |
| `/api/v1/strategies/list` | GET | List strategies |

## Testing

```bash
# Run all tests
cd backend
pytest -v --cov=app

# Run specific test file
pytest tests/test_trading.py -v

# Run with coverage report
pytest --cov=app --cov-report=html
```

## Deployment

### Docker Compose (Recommended)
```bash
docker compose up -d
```

### VPS Deployment
1. Provision a Linux VPS (Ubuntu 22.04 recommended)
2. Install Docker and Docker Compose
3. Clone the repository
4. Configure `.env`
5. Run `docker-compose up -d`
6. Configure Nginx with SSL (Let's Encrypt)

### Cloud Deployment
Supports AWS, GCP, Azure, DigitalOcean, and any Docker-compatible platform.

## Monitoring

- **Prometheus**: Metrics collection at `:9090`
- **Grafana**: Dashboards at `:3001` (password set through `GRAFANA_PASSWORD` in `.env`; no default password)
- **Application Logs**: `./logs/`
- **Trade Logs**: `./logs/trades.log`

## Backup & Restore

```bash
# Backup database
docker exec qsp-postgres pg_dump -U qsp_admin quantum_scalper_pro > backup.sql

# Restore database
docker exec -i qsp-postgres psql -U qsp_admin quantum_scalper_pro < backup.sql
```

## Security Considerations

1. **Never commit `.env` files** with real credentials
2. **Use strong `SECRET_KEY`** (min 32 chars in production)
3. **Enable 2FA** for admin accounts
4. **Use SSL/TLS** in production
5. **Restrict API access** with IP whitelisting
6. **Regular security audits** recommended
7. **Keep dependencies updated**

## Contributing

Bug reports, documentation fixes, tests and carefully scoped pull requests are
welcome. Start with [CONTRIBUTING.md](CONTRIBUTING.md), and please read
[SECURITY.md](SECURITY.md) before reporting a vulnerability. Never include
real exchange, broker, email or server credentials in an issue or pull request.

## License

MIT License. See [LICENSE](LICENSE) for details.

## Support

- Bugs and feature requests: [GitHub Issues](https://github.com/winnzzy/Quantum-Scalper-Pro/issues)
- Project documentation: the [docs](docs/) directory in this repository

## Disclaimer

Trading involves substantial risk of loss. Past performance is not indicative of future results. Always use paper trading to validate strategies before live trading. Quantum Scalper Pro is a tool to assist traders, not a guarantee of profits.

---

Maintained by [Winner Nnamuah](https://github.com/winnzzy).
