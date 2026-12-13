---
description: Corre pytest en local con DATABASE_URL y flags correctos (suite completa o filtrada)
argument-hint: "[ruta de tests o filtro -k 'expr']"
---

Corre la suite de tests de Lucien Bot en local.

Reglas:

- Exporta siempre `DATABASE_URL="sqlite:///lucien_bot.db"` en la misma línea del comando. El `.env` local trae la variable vacía y un valor vacío *presente* gana sobre el default de `config/settings.py`, así que sin esto pytest muere al importar `tests/conftest.py`.
- Usa el Python del venv: `.venv/bin/python -m pytest`.
- Incluye siempre `-q --tb=line -p no:cov --override-ini="addopts="` (el override quita el `--cov-fail-under=70` para corridas locales).
- Si `$ARGUMENTS` viene vacío, corre la suite completa como CI: `tests/ -m "not telegram_live" --ignore=tests/e2e`.
- Si `$ARGUMENTS` trae ruta(s) de tests o un filtro (`-k "..."`), úsalo tal cual en lugar de `tests/`.
- Reporta el tail del resultado (passed/failed) y, si hay fallos, los nombres de los tests.

Suite completa:

```bash
DATABASE_URL="sqlite:///lucien_bot.db" timeout 500 .venv/bin/python -m pytest tests/ -q --tb=line -p no:cov --override-ini="addopts=" -m "not telegram_live" --ignore=tests/e2e
```

Corrida filtrada:

```bash
DATABASE_URL="sqlite:///lucien_bot.db" .venv/bin/python -m pytest tests/unit/test_broadcast_text_format.py -q --tb=line -p no:cov --override-ini="addopts="
```
