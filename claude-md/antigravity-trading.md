# Antigravity Trading

Professional personal trading desk for IBKR — stocks & options, dual-market HK + US.

## Stack

- **Python 3.11+** with strict type hints
- **ib_async** — async IBKR API client
- **FastAPI + Uvicorn** — REST API & WebSocket dashboard
- **SQLAlchemy 2.0 async + aiosqlite** — persistence (SQLite for portability)
- **Pydantic v2** — config validation (all models frozen)
- **pytest + pytest-asyncio** — TDD, 80%+ coverage required
- **ruff** — linting (line-length 100, target py311)

## Critical Rules

1. **All dataclasses MUST be `frozen=True`** — immutability is non-negotiable
2. **All Pydantic models MUST use `model_config = {"frozen": True}`**
3. **Never mutate objects** — create new instances instead
4. **TDD workflow**: write tests RED → implement GREEN → refactor
5. **Pure functions first** — no IBKR/network dependency in logic modules
6. **UTC timestamps everywhere** — `datetime.now(tz=timezone.utc)`
7. **Safe IBKR data parsing** — always use `_safe_float()`/`_safe_int()` for IBKR values (returns "N/A", None, NaN)
8. **No naked short options** — small capital, debit-only strategies
9. **Config via YAML** — `config/config.yaml`, never hardcode values
10. **ruff line-length = 100** — enforced in CI

## Project Structure

```
antigravity-trading/
├── config/
│   ├── settings.py          # Pydantic frozen config models + loaders
│   └── config.yaml          # Main YAML config (IBKR, risk, watchlists)
├── events/
│   ├── bus.py               # Pub/sub event system (EventBus)
│   └── types.py             # Frozen event dataclasses
├── data/
│   ├── db.py                # SQLAlchemy async engine + session factory
│   ├── engine.py            # DataEngine: market data cache + snapshots
│   └── models.py            # SQLAlchemy ORM models (TradeRecord, TradeIdeaRecord)
├── risk/
│   ├── validator.py         # Pre-trade validation gate
│   ├── monitor.py           # Real-time risk monitor
│   ├── rules.py             # Configurable risk rules engine
│   ├── greeks.py            # Portfolio Greeks aggregation
│   └── correlation.py       # 60-day rolling correlation analysis
├── execution/
│   ├── sizing.py            # Kelly/fixed-fraction position sizing
│   └── journal.py           # Trade journal enforcement
├── intelligence/
│   ├── briefing.py          # Nightly briefing generator
│   ├── iv_rank.py           # IV Rank calculator (percentile)
│   ├── volume_profile.py    # Volume Profile (VAH/VAL/POC)
│   ├── delta_estimator.py   # Delta estimation from prices
│   ├── sc_importer.py       # Sierra Chart data importer
│   └── sources/             # ** Idea Generation Module **
│       ├── scanner.py       # IBKR scanner configs + result parser
│       ├── screener.py      # Multi-factor scoring engine (6 factors)
│       ├── catalyst.py      # Catalyst classifier (15 types, HK+US)
│       ├── idea_pipeline.py # Orchestrator: scan → filter → score → rank
│       ├── level_watcher.py # Price level monitor + Telegram formatting
│       └── runner.py        # Runtime orchestrator (IBKR → pipeline → alerts)
├── gateway/
│   ├── bridge.py            # IBKR connection bridge (BridgeConfig)
│   ├── ibkr_client.py       # IBKR client protocol + mock for testing
│   ├── pricing.py           # Options pricing (Black-Scholes)
│   └── reconnect.py         # Auto-reconnect with backoff
├── analytics/
│   ├── performance.py       # Sharpe, Sortino, drawdown, win rate, profit factor
│   ├── attribution.py       # Greek P&L attribution (delta, gamma, theta, vega)
│   ├── journal_stats.py     # Win rate by strategy, process adherence, planned vs unplanned
│   └── queries.py           # DuckDB reads SQLite via ATTACH pattern
├── alerts/
│   ├── manager.py           # Alert throttling + dispatch
│   └── telegram.py          # Telegram sender (real + mock)
├── dashboard/
│   ├── app.py               # FastAPI app — 9 route modules + WebSocket
│   ├── websocket.py         # ConnectionManager — broadcast to connected clients
│   ├── templates/index.html # 9-tab dark-mode trading desk (Plotly.js charts)
│   └── routes/
│       ├── portfolio.py     # Positions + NAV series
│       ├── risk.py          # Greek dollars + margin gauge + concentration
│       ├── analytics.py     # Performance metrics
│       ├── journal.py       # Trade history
│       ├── pretrade.py      # Position sizer + risk validation gate
│       ├── watchlist.py     # Watchlist symbols + nightly briefings
│       └── signals.py       # Intelligence signals with tier badges
├── scheduler.py             # HK morning + US evening session timing
├── tests/                   # 450+ tests, 97%+ coverage
├── main.py                  # Entry point — wires all subsystems
└── pyproject.toml
```

## Dual-Flow Architecture

**HK Flow** (daytime, macro-driven):
- 15-min morning scan → phone alerts during work hours
- Inputs: HSI futures levels, PBOC policy, A-share sentiment, HKEX announcements
- Instruments: HK stocks (max 8), HSI/HSCEI futures, HSI options (debit only)

**US Flow** (evening, systematic):
- 60-90 min routine → GTC orders → sleep
- Pipeline: IBKR scanner → watchlist match → IV rank → catalyst → score → rank
- Instruments: US stocks, US options (debit spreads only)

## Scoring Engine (screener.py)

6 weighted factors producing 0-100 score:
| Factor | Weight | Logic |
|--------|--------|-------|
| RVOL | 25% | Linear: 0→0, 5→100 |
| IV Rank | 20% | Inverted: 100 - ivr (low IV = better for debit) |
| Catalyst | 20% | quality_score * 20 |
| Technical | 15% | Price vs value area position |
| Risk/Reward | 15% | Gap-to-ATR ratio |
| Sector | 5% | Reserved for sector rotation |

Grades: A (>=80), B (>=60), C (>=40), D (<40)

## Key Patterns

### Frozen Everything
```python
@dataclass(frozen=True)
class ScanResult:
    symbol: str
    market: str  # "HK" or "US"
    ...
```

### Pure Functions (No Side Effects)
```python
def check_levels(levels: list[WatchLevel], current_prices: dict[str, float]) -> list[LevelAlert]:
    """Pure — no network calls, no state mutation."""
```

### Safe IBKR Parsing
```python
def _safe_float(value: object, default: float = 0.0) -> float:
    """Handles None, 'N/A', NaN from IBKR."""
```

### Pipeline Flow
```
ScanResult[] → ScreenInput[] → score_candidate() → ScoredIdea[] → rank_ideas() → PipelineResult
```

## Commands

```bash
# Run tests
pytest tests/ -v --tb=short

# Run tests with coverage
pytest tests/ --cov --cov-report=term-missing

# Lint
ruff check .

# Type check
mypy . --ignore-missing-imports

# Run system
python main.py
python main.py --config path/to/config.yaml
```

## Environment / Config

All config lives in `config/config.yaml`:
- `ibkr.port`: 4001 (TWS), 4002 (Gateway live), 7497 (TWS paper)
- `alerts.telegram.bot_token` / `chat_id`: Telegram push alerts
- `idea_generation.hk_watchlist` / `us_watchlist`: Watched symbols
- `idea_generation.min_score`: Minimum score threshold (default 50)
- `idea_generation.hsi_key_levels`: Manual HSI support/resistance levels

## Testing Strategy

- **450+ tests**, **97%+ coverage**
- TDD mandatory: RED → GREEN → REFACTOR
- `pytest-asyncio` with `asyncio_mode = "auto"`
- `hypothesis` for property-based testing
- Test files mirror source: `intelligence/sources/catalyst.py` → `tests/test_catalyst.py`
- All tests must pass before any commit

## Git Workflow

- Conventional commits: `feat:`, `fix:`, `refactor:`, `test:`, `docs:`
- No force push to main
- Run `pytest` + `ruff check` before committing
