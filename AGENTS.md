# AGENTS.md — `strategy_src` (`ps-portfolio-strategies-worker`)

## Overview
- **Role**: Python portfolio/strategy runner (`staging` branch) executing modular strategies under `strategies/` with shared spot & futures exchange APIs, MySQL (`database_mm.py`), and JSON strategy configs.

## Repository Layout
- `strategy_runner.py` — Main CLI runner (`load_config`, `find_strategy_directory`, executes strategies under `strategies/`).
- `strategies/` — Strategy implementations loaded dynamically by `strategy_runner.py`.
- `exchange_api_spot/`, `exchange_api_future/` — Exchange REST/WS client wrappers.
- `handler/`, `init/`, `result/`, `utils/` — Execution handlers, initialization, result formatting, shared utilities.
- `config.py`, `constants.py`, `database_mm.py`, `logger.py` — Configuration, runtime constants, MySQL persistence, logging.
- `deploy.sh` — `bash deploy.sh -s <server> [-m copy|move]`, deploys to `/var/www/strategies-src`.

## Run & Test
```bash
pip install -r requirements.txt
python3 strategy_runner.py --help
# Note: test_binance.py, test_binance_future.py, test_poloniex.py, test_config.json are ad-hoc scripts
```

## Conventions & Gotchas
- **Dynamic loading**: `strategy_runner.py` resolves strategy folders inside `strategies/` by exact/partial name match; keep strategy directory & entrypoint names consistent.
- **Secrets**: Never commit `.env`, real `accounts*.json`, or production API keys.
- **Clean before deploy**: `deploy.sh` deletes `*.db` and `*.log` locally before syncing to `/var/www/strategies-src`.
