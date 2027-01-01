# day-trader/: what to read for each job

Each skill is a folder in `skills/`: read its `SKILL.md`, then its one script. Its tests are in `tests/`.

| Job | Read |
|---|---|
| Find setups | `skills/scanner/scripts/scan.py` |
| Breaking news | `skills/news/scripts/news.py` |
| When to enter | `skills/entry/scripts/entry.py` |
| Stop, target, time stop | `skills/exit/scripts/exit_plan.py` |
| Replay the outcomes | `skills/time-machine/scripts/time_machine.py` |
| Position size, settings | `skills/risk/scripts/risk.py` |
| Daily loss limits | `skills/budget/scripts/budget.py` |
| Paper tickets and trades | `skills/broker/scripts/broker.py` |
| Alerts | `skills/alerts/scripts/alerts.py` |
| Brief and journal review | `skills/analyst/scripts/analyst.py` |
| Congress filings | `skills/pelosi/scripts/pelosi.py` |
| Prices, markets, exchanges, sizing, saved state (shared by all) | `shared/trader_common.py`: search the function, it is long |
| A batch of ideas: numbers, then the decision | `tools/desk_check.py`, `tools/desk_decide.py`, `docs/agents/news-agent.md` |
| The pre-market study | `tools/premarket.py`, `docs/agents/` |
| Paper trades without a question each time | `tools/paper_autotrade.py` |
| The dashboard's data and the backups | `tools/desk_snapshot.py`, `tools/desk_backup.py`, `tools/desk_restore.py` |
| Run the bot, or take it over | the numbered section in `docs/RUNBOOK.md` |
| How the code fits together, the state files | `docs/ARCHITECTURE.md` |
| Why something is as it is | `docs/HISTORY.md`: search the word |
| Install, limits, what users read | `README.md`: the heading you need |

- **Never edit `skills/*/scripts/trader_common.py`.** They are copies: edit `shared/trader_common.py`, then run
  `python3 tools/sync_common.py`.
- Before a commit, in this folder: `python3 tools/sync_common.py --check`, `python3 -m unittest discover -s tests`,
  `python3 tools/package_skills.py --check`. While working, run one module: `python3 -m unittest discover -s tests -p 'test_exit.py'`.
