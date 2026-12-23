# Operación en contenedores — Lucien Bot

**Estado verificado:** 2026-12-19

**Stack:** `/home/ubuntu/stacks/lucienbot/` (fuente de verdad: `compose.yaml`)

**Repositorio:** `/home/ubuntu/repos/lucienbot` (rama `main`)

**Runtime actual:** Docker Compose en el host local. Railway está detenido como respaldo frío y systemd no se usa para el bot actual.

---

## 1. Estado actual

Al 2026-12-19, el stack corre con los siguientes contenedores:

- `lucienbot-bot`: `running`, `healthy`.
- `lucienbot-postgres`: `running`, `healthy`.
- `lucienbot-redis`: `running`, `healthy`.
- `lucienbot-migrate`: `exited (0)` (servicio one-shot; haber terminado bien es lo esperado).

La imagen en uso es `lucienbot-bot:20261215-c438b65` y la última versión sana registrada en `/home/ubuntu/stacks/lucienbot/.last_successful_tag` es `20261215-c438b65`.

---

## 2. Servicios, contenedores, límites y healthchecks

Todos los servicios usan `security_opt: no-new-privileges:true` y logging `json-file` con rotación `max-size: 10m` y `max-file: 3`.

| Servicio | Contenedor | Imagen | Límites (mem/swap, CPU, pids) | Reinicio | Healthcheck | Notas |
| --- | --- | --- | --- | --- | --- | --- |
| `postgres` | `lucienbot-postgres` | `ghcr.io/railwayapp-templates/postgres-ssl` fijada por digest (ver `/home/ubuntu/stacks/base-images.txt`) | `256m`/`256m`, `0.5` CPU, `128` pids | `unless-stopped` | `pg_isready -U $$POSTGRES_USER -d $$POSTGRES_DB`, cada 10 s (timeout 5 s, 10 reintentos, `start_period` 20 s) | Volumen `pgdata` en `/var/lib/postgresql/data` (`PGDATA=/var/lib/postgresql/data/pgdata`); parámetros `shared_buffers=64MB`, `work_mem=4MB`, `max_connections=40`; secreto `postgres_password` vía `POSTGRES_PASSWORD_FILE` |
| `redis` | `lucienbot-redis` | `redis` fijada por digest (ver `/home/ubuntu/stacks/base-images.txt`) | `96m`/`96m`, `0.25` CPU, `128` pids | `unless-stopped` | `redis-cli ping` autenticado con `/run/secrets/redis_password`, cada 10 s (timeout 5 s, 10 reintentos, `start_period` 10 s) | Volumen `redisdata` en `/data`; arranca con `redis-server /run/secrets/redis.conf`; secretos `redis.conf` y `redis_password` |
| `migrate` | `lucienbot-migrate` | `lucienbot-bot:${IMAGE_TAG:-local}` | `256m`/`256m`, `0.5` CPU, `128` pids | `"no"` (one-shot) | Sin healthcheck; se espera `exited (0)` | Ejecuta `alembic upgrade head`; depende de `postgres` y `redis` en `service_healthy`; secreto `database_url`; `env_file: app.env` |
| `bot` | `lucienbot-bot` | `lucienbot-bot:${IMAGE_TAG:-local}` (se construye con `/home/ubuntu/stacks/lucienbot/Dockerfile`) | `384m`/`384m`, `0.5` CPU, `256` pids | `unless-stopped`, `init: true` | `python -c` con `urllib.request.urlopen('http://127.0.0.1:8080/health')`, cada 30 s (timeout 10 s, 3 reintentos, `start_period` 20 s) | Ejecuta `python bot.py`; depende de `postgres` y `redis` healthy y de `migrate` en `service_completed_successfully`; secretos `bot_token`, `database_url` y `redis_url`; `env_file: app.env` |

### Red y puertos

- Red propia `lucienbot_net` (driver `bridge`). Nada del stack está en la red `edge`.
- No hay puertos publicados en el host: el bot usa **polling** (no webhook). El endpoint interno `/health` escucha en `127.0.0.1:8080` dentro del contenedor y solo lo usa el healthcheck.
- PostgreSQL y Redis solo son alcanzables dentro de `lucienbot_net`.

---

## 3. Imagen, secretos y configuración

- **Imagen:** `lucienbot-bot:${IMAGE_TAG:-local}`. El `Dockerfile` vive en `/home/ubuntu/stacks/lucienbot/Dockerfile`, usa `python:3.12-slim` fijada por digest y ejecuta la app como usuario no root `app` (uid 1000). Las imágenes base están fijadas por digest en `/home/ubuntu/stacks/base-images.txt`; nunca se usa `:latest`.
- **Contexto de build:** `/home/ubuntu/repos/lucienbot`, con `.dockerignore` que excluye tests, secretos, `.env*`, caches y metadatos de herramientas.
- **Secretos:** viven en `/home/ubuntu/stacks/lucienbot/secrets/` (directorio `700`, archivos `600`) y se montan como Docker Compose secrets en `/run/secrets`:
  - `postgres_password` → `lucienbot-postgres` (`POSTGRES_PASSWORD_FILE`).
  - `redis.conf` y `redis_password` → `lucienbot-redis`.
  - `database_url` → `lucienbot-migrate` y `lucienbot-bot`.
  - `bot_token`, `redis_url` → `lucienbot-bot`.
  - `entrypoint.sh` está montado en `/usr/local/bin/lucienbot-entrypoint.sh` (solo lectura) en `migrate` y `bot`; exporta `BOT_TOKEN`, `DATABASE_URL` y `REDIS_URL` desde `/run/secrets` y luego ejecuta el comando (`exec "$@"`). Los archivos de secreto no deben llevar salto de línea final.
- **Configuración no sensible:** `.env` y `app.env` del stack contienen solo configuración no sensible (por ejemplo `POSTGRES_USER`, `POSTGRES_DB`, `IMAGE_TAG` y ajustes de la app). Están con permisos `600`.
- **Regla:** nunca leas, imprimas, copies, registres ni cites valores de `secrets/`, `.env` o `app.env`; no los pases por argumentos de `docker`/`docker compose` ni los incluyas en reportes, commits, issues o prompts a servicios externos.

---

## 4. Datos, volúmenes y migraciones

- **Volúmenes:** `pgdata` (PostgreSQL) y `redisdata` (Redis), definidos en `compose.yaml`. Persisten entre despliegues y reinicios.
- **Datos restaurados desde Railway el 2026-12-14:** 58 tablas, 175,444 filas y 677 tokens. `alembic_version` quedó en `20261029_free_inactivity_reminder` (head).
- **Dump y manifiesto del corte:** `/home/ubuntu/backups/railway-2026-12-14/` (`lucienbot-final.sql` y `lucienbot-final-manifest.json`). Esos conteos describen el punto de restauración, no el estado en tiempo real.
- **Migraciones:** las aplica el servicio one-shot `lucienbot-migrate` con `alembic upgrade head` antes de arrancar `bot` (dependencia `service_completed_successfully`). Las migraciones Alembic son **one-way**: un rollback de imagen no revierte el esquema ni los datos ya migrados.
- **APScheduler:** al reiniciar el bot sobre un jobstore restaurado, es normal ver en los logs `duplicate key ... apscheduler_jobs_pkey` como ruido no fatal; el scheduler actualiza los 17 jobs. No lo trates como fallo crítico por sí solo.

---

## 5. Operación diaria

Usa el wrapper `/home/ubuntu/stacks/scripts/stackctl`. En sesiones sin el grupo `docker` activo, usa `sg docker -c '...'` o el propio `stackctl` (que lo resuelve internamente).

```bash
# Ver estado general y del stack (solo lectura)
stackctl list
stackctl ps lucienbot
stackctl health lucienbot
stackctl logs lucienbot bot
stackctl logs lucienbot postgres
stackctl logs lucienbot redis
stackctl logs lucienbot migrate
```

- `stackctl health lucienbot` acepta `lucienbot-migrate` como `exited (0)` y valida el resto como running/healthy.
- `stackctl logs` muestra las últimas 200 líneas; revisa los logs sin volcar secretos.
- **Reinicios y paradas:** `stackctl restart lucienbot bot --yes`, `stackctl stop ...` y `stackctl up ...` son operaciones mutantes y requieren **aprobación explícita** del usuario. Primero inspecciona y propón el cambio; después ejecuta y verifica salud con `stackctl ps` y `stackctl health`.
- No ejecutes nunca `docker compose down`, `docker compose down -v`, `docker volume rm`, `docker rm -f` ni `prune`. No dejes dos instancias del bot haciendo polling a la vez.

---

## 6. Despliegue versionado, autodeploy y rollback

### Despliegue manual versionado

```bash
/home/ubuntu/stacks/scripts/deploy.sh lucienbot [--tag <version>] [--skip-build] [--dry-run]
```

Requiere aprobación explícita antes de ejecutarlo contra producción.

Flujo del script:

1. Verifica salud previa del stack.
2. Respalda solo la base de datos de `lucienbot` con `backup-databases.sh --stack lucienbot`.
3. Construye la imagen con `IMAGE_TAG=<tag>`. Si no pasas `--tag`, el tag por defecto es `YYYYMMDD-<shortsha>` (fecha UTC + `git rev-parse --short HEAD` del repo).
4. Levanta con `IMAGE_TAG=<tag> docker compose up -d` (nunca `down`/`down -v`); la migración one-shot se ejecuta por `depends_on: service_completed_successfully`.
5. Espera `healthy` y el one-shot con exit 0 (timeout configurable `DEPLOY_TIMEOUT`, default 180 s).
6. Corre smoke tests: contenedor `lucienbot-bot` en `running`/`healthy`, 0 reinicios y sin coincidencias recientes de `traceback`, `critical` o `fatal` en los logs de los últimos 10 minutos. No usa `/health` interno como único gate.
7. Si todo pasa, actualiza `:local` a la última versión sana y guarda el tag en `/home/ubuntu/stacks/lucienbot/.last_successful_tag` (`600`). Los logs sin secretos quedan en `/home/ubuntu/backups/deploy/deploy-lucienbot-*.log` (directorio `700`, archivo `600`).

`--dry-run` solo muestra el plan; `--skip-build` exige que la imagen `<repo>:<tag>` ya exista.

**Rollback automático:** si falla build, `up`, health o smoke, `deploy.sh` restaura la imagen de `.last_successful_tag` con `IMAGE_TAG=<tag_anterior> docker compose up -d` y verifica salud/smoke. Recuerda que **las migraciones son one-way**: el rollback restaura la imagen, no el esquema ni los datos. La retención conserva las últimas 3 etiquetas versionadas del repo, `:local`, `:latest` y la última sana; nunca ejecuta `docker image prune -a` global.

### Auto-deploy en push

Un push a `main` dispara este flujo:

1. GitHub envía el webhook a Komodo.
2. Komodo ejecuta la Action `autodeploy`.
3. `autodeploy.sh lucienbot` toma un candado global (`flock`), verifica rama y que no haya cambios locales sin commit en archivos versionados del repo.
4. Con `ALLOW_DIRTY=""` (configuración actual), si hay cambios locales sin commit en archivos versionados, **aborta sin tocar producción** y avisa por Telegram.
5. Hace `git fetch` + `git merge --ff-only` (nunca `reset --hard` ni `force`). Si el `HEAD` ya fue desplegado por una corrida anterior del mismo webhook, omite el build duplicado.
6. Ejecuta `deploy.sh lucienbot` y notifica el resultado (OK o fallo con rollback) por Telegram.

Para pausar el auto-deploy de un stack, edita `ENABLED_STACKS` en `/home/ubuntu/stacks/scripts/autodeploy.conf`.

**Importante:** los cambios llegan a `main` por el PR de release `dev` → `main` (ver `/home/ubuntu/stacks/FLUJO_RAMAS.md`), y ese merge despliega en producción. Deja el repo limpio antes de empujar y no reescribas historia publicada. El workflow de CI de GitHub corre en push/PR de `main` y `dev`.

---

## 7. Respaldos y restauración

- **Respaldos programados:** `bot-backups.timer` ejecuta `bot-backups.service` todos los días a las **03:30 UTC** (`Persistent=true`, `RandomizedDelaySec=5m`). Genera dumps comprimidos en `/home/ubuntu/backups/scheduled/lucienbot-YYYYmmddTHHMMSSZ.sql.gz` (`600`), con retención por defecto de 14 días. Log en `/home/ubuntu/backups/scheduled/backup.log` (`600`).
- **Prueba de restauración:** `bot-restore-test.timer` ejecuta `bot-restore-test.service` los domingos a las **04:30 UTC** (`Persistent=true`, `RandomizedDelaySec=10m`). Usa `/home/ubuntu/stacks/scripts/restore-test.sh`, que levanta un PostgreSQL temporal aislado (`--network none`, volumen temporal), restaura el dump más reciente y valida tablas y filas sin imprimir secretos.
- **Revisión:** `systemctl --user list-timers` y `journalctl --user -u bot-backups.service` / `-u bot-restore-test.service`.
- **Antes de cambios manuales:** genera un respaldo `pre-ajuste` en `/home/ubuntu/backups/pre-ajuste-<fecha>/lucienbot/` (respaldo previo de la migración: `/home/ubuntu/backups/pre-ajuste-2026-12-15/`). Verifica que el respaldo terminó correctamente y no lo borres ni muevas sin aprobación.
- **Restauración manual de un stack real:** es destructiva y requiere aprobación explícita. Detén primero solo el servicio de aplicación (`stackctl stop lucienbot bot --yes`), no `postgres`; conserva un respaldo previo; restaura el dump con `psql` dentro del contenedor leyendo la contraseña desde `/run/secrets/postgres_password`; después levanta `bot` y verifica salud. No uses `down -v` ni borres volúmenes.
- **Restauración de emergencia desde Railway:** ver `/home/ubuntu/repos/MIGRACION_RAILWAY_RUNBOOK.md`; solo con aprobación explícita.

---

## 8. Validaciones y tests

### Validación del host

```bash
/home/ubuntu/stacks/scripts/check-all.sh
```

Para `lucienbot`, `check-all.sh`:

- Valida `docker compose config -q` y permisos de `secrets/` (`700`/`600`).
- Ejecuta `ruff check`, `ruff format --check`, `mypy` y `bandit` si están instalados en el host o en el venv del repo (`.venv`). Si no están instalados, reporta `SKIP` con el comando sugerido; nunca marca `PASS` falso.
- Ejecuta `pytest` + cobertura con umbral **70%** en un contenedor efímero aislado con la imagen `lucienbot-bot:local` (si no existe, intenta el venv del host; si tampoco está, `SKIP`). El contenedor usa `--rm --network none`, monta los tests en solo lectura y define `BOT_TOKEN=ci-dummy-token`, `DATABASE_URL=sqlite:////tmp/ci_test.db`, `CI=true`. La selección es tipo CI: `-m "not telegram_live"` e ignora `tests/e2e` y `tests/integration/test_alembic_heads.py`.
- No toca contenedores en ejecución, no lee `.env`/`secrets/` y no ejecuta `docker compose down`.
- `CHECK_PYTEST_TIMEOUT` (segundos, default `600`) controla el timeout de pytest.
- La salida es `[PASS|FAIL|SKIP]` por check y resumen por proyecto; código de salida `0` si no hay `FAIL`, `1` si alguno falla.

Nota: el CI de GitHub usa `--cov-fail-under=30` con deselects concretos, por lo que sus resultados pueden diferir de `check-all.sh` (que aplica el umbral 70% de `pyproject.toml`).

### Desarrollo local vs producción en contenedores

El desarrollo local sigue siendo con venv/Make y no usa el stack de contenedores:

```bash
make install       # dependencias + pre-commit
make test          # pytest tests/ -v
make lint          # ruff check + ruff format --check
make format
make typecheck
make security
make ci            # lint + security + typecheck + test
make run           # python bot.py
make check-db
make verify
```

- Python `>= 3.12`; dependencias en `requirements.txt` y `requirements-dev.txt`.
- Para ejecutar local, copia `.env.example` a `.env` y configura al menos `BOT_TOKEN`; `DATABASE_URL` por defecto es SQLite (`sqlite:///lucien_bot.db`). Redis es opcional: si no responde, el FSM cae a `MemoryStorage`.
- Antes de correr local por primera vez, aplica migraciones con `alembic upgrade head`.
- Nota: algunos targets del `Makefile` (`lint`, `format`, `typecheck`, `security`) apuntan a `bot/`, que no existe; el código real está en `bot.py`, `handlers/`, `services/` y `models/` (así lo ejecuta el CI). Usa las rutas correctas si corres esas herramientas directo.
- No ejecutes el bot local con el `BOT_TOKEN` de producción mientras el contenedor `lucienbot-bot` está activo: dos pollers simultáneos provocan conflictos.

---

## 9. Railway (detenido) y archivos legado

- Railway **no es el entorno actual**. El deployment original está detenido como respaldo frío y el auto-deploy quedó desactivado el 2026-12-15.
- Los archivos `railway.toml`, `Procfile` y `.railwayignore` permanecen en el repo como legado.
- No uses el MCP de Railway para operar el runtime actual.
- El rollback de emergencia a Railway está documentado en `/home/ubuntu/repos/MIGRACION_RAILWAY_RUNBOOK.md` y solo se ejecuta con aprobación explícita del usuario. Confirma que Railway esté activo antes de detener el bot local.

---

## 10. Reglas de seguridad y prohibiciones

1. **Secretos:** nunca leas, imprimas, copies, registres ni cites valores de `secrets/`, `.env` o `app.env`. No pases secretos por argumentos de `docker`/`docker compose`.
2. **Datos y contenedores:** prohibido `docker compose down`, `docker compose down -v`, `docker volume rm`, `docker rm -f`, `docker system prune`, borrar volúmenes, bases, respaldos o archivos de datos. Detener, reiniciar, reconstruir, migrar o desplegar es mutante y requiere aprobación explícita.
3. **Alcance:** no toques `cloudflared-edge` ni el stack `edge` (solo `list`/`ps` de solo lectura) ni otros stacks fuera de la tarea.
4. **Producción:** no despliegues, reconstruyas, migres, reinicies ni detengas producción sin aprobación explícita. Primero inspecciona y propón.
5. **Git:** cada cambio se commitea en su propia rama desde `dev` y entra por PR a `dev` (Conventional Commits); el merge del PR de release `dev` → `main` dispara el auto-deploy de producción; deja el repo limpio antes de empujar.
6. **Docker y privilegios:** usa `sg docker -c "..."` o `stackctl`. No concedas acceso a `/var/run/docker.sock` a agentes fuera del host, no montes el socket en contenedores y no uses contenedores privilegiados.
7. **Comandos destructivos:** no ejecutes `rm -rf`, `chmod`/`chown` masivos, `kill`, `docker exec` arbitrario ni scripts descargados sin revisión.
8. **Validaciones:** no instales paquetes pesados ni modifiques lockfiles para correr checks; usa las herramientas existentes o los contenedores efímeros aislados de `check-all.sh`.

---

## 11. Referencias

- `/home/ubuntu/stacks/AGENTS.md` — reglas operativas y de seguridad del host.
- `/home/ubuntu/stacks/scripts/README.md` — uso de `check-all.sh`, `stackctl`, `deploy.sh`, `backup-databases.sh` y `restore-test.sh`.
- `/home/ubuntu/stacks/komodo/README.md` — panel Komodo, Action `autodeploy`, webhooks y alertas por Telegram.
- `/home/ubuntu/stacks/base-images.txt` — imágenes base fijadas por digest.
- `/home/ubuntu/repos/MIGRACION_RAILWAY_RUNBOOK.md` — corte Railway → Docker, backups y rollback de emergencia (solo con aprobación).
- `/home/ubuntu/repos/MIGRACION_SEGUNDA_OLA_RUNBOOK.md` — contexto de la segunda ola de stacks (no incluye `lucienbot`).
- `MIGRATION_NOTES.md`: `lucienbot` no tiene un `MIGRATION_NOTES.md` propio; el detalle del corte está en `MIGRACION_RAILWAY_RUNBOOK.md`. Los stacks de la segunda ola sí tienen el suyo en `/home/ubuntu/stacks/<stack>/MIGRATION_NOTES.md`.
