# Guía de Despliegue - Lucien Bot

> **Estado actual (2026-12-19):** el despliegue de producción es **Docker Compose** en `/home/ubuntu/stacks/lucienbot/` (fuente de verdad: `compose.yaml`). La operación diaria, el despliegue versionado, el autodeploy por push, los respaldos y las reglas de seguridad están en [`docs/CONTENEDORES.md`](docs/CONTENEDORES.md) y en `/home/ubuntu/stacks/AGENTS.md`.
>
> **Railway está detenido** como respaldo frío y sin auto-deploy desde el 2026-12-15. Las secciones de Railway y systemd de este documento son **históricas/legado** y no deben usarse como guía del entorno actual. El rollback de emergencia a Railway solo se ejecuta con aprobación explícita y está documentado en `/home/ubuntu/repos/MIGRACION_RAILWAY_RUNBOOK.md`.

---

## Despliegue actual: Docker Compose

El stack de producción corre en `/home/ubuntu/stacks/lucienbot/` y el código vive en `/home/ubuntu/repos/lucienbot` (rama `main`). La documentación completa está en [`docs/CONTENEDORES.md`](docs/CONTENEDORES.md).

- **Contenedores:** `lucienbot-bot` (Python/aiogram, `python bot.py`, polling, healthcheck interno en `http://127.0.0.1:8080/health`, sin puertos publicados), `lucienbot-postgres`, `lucienbot-redis` y `lucienbot-migrate` (one-shot, `alembic upgrade head`).
- **Red:** `lucienbot_net` (privada). Nada del stack está en la red `edge`.
- **Imagen:** `lucienbot-bot:${IMAGE_TAG:-local}`, construida con `/home/ubuntu/stacks/lucienbot/Dockerfile` (base Python 3.12 fijada por digest en `/home/ubuntu/stacks/base-images.txt`).
- **Secretos:** `/home/ubuntu/stacks/lucienbot/secrets/` (`700`/`600`) montados en `/run/secrets`; `entrypoint.sh` los exporta. `.env` y `app.env` solo contienen configuración no sensible. Nunca leas, imprimas ni cites sus valores.
- **Datos:** volúmenes `pgdata` y `redisdata`. Las migraciones las aplica `lucienbot-migrate`; las migraciones Alembic son one-way.
- **Respaldos:** `bot-backups.timer` diario 03:30 UTC y `bot-restore-test.timer` semanal domingo 04:30 UTC; dumps en `/home/ubuntu/backups/scheduled/`. Antes de cambios manuales, genera respaldo `pre-ajuste` en `/home/ubuntu/backups/pre-ajuste-<fecha>/lucienbot/`.
- **Validaciones:** `/home/ubuntu/stacks/scripts/check-all.sh`.

### Revisar y operar

```bash
stackctl list
stackctl ps lucienbot
stackctl health lucienbot
stackctl logs lucienbot bot
```

En sesiones sin el grupo `docker` activo, usa `sg docker -c '...'` o el wrapper `stackctl`. Las operaciones mutantes (`restart`, `up`, `stop`, `deploy.sh`) requieren aprobación explícita. Está prohibido `docker compose down`, `down -v`, `docker volume rm`, `docker rm -f` y `prune`.

### Despliegue versionado y autodeploy

```bash
/home/ubuntu/stacks/scripts/deploy.sh lucienbot [--tag <version>] [--skip-build] [--dry-run]
```

- Requiere aprobación explícita antes de ejecutarlo contra producción.
- Respalda la base de datos, construye con tag `YYYYMMDD-<shortsha>` (o el tag indicado), levanta con `up -d` (nunca `down`/`down -v`), espera `healthy` y `lucienbot-migrate` con exit 0, corre smoke tests y hace rollback automático a `.last_successful_tag` si falla. El rollback restaura la imagen, no el esquema ni los datos migrados.
- Un push a `main` dispara el webhook de GitHub → Komodo Action `autodeploy` → `autodeploy.sh lucienbot` → `git fetch` + `merge --ff-only` → `deploy.sh`. Si hay cambios locales sin commit en archivos versionados (`ALLOW_DIRTY=""`), autodeploy aborta sin tocar producción y avisa por Telegram. Para pausar, edita `ENABLED_STACKS` en `/home/ubuntu/stacks/scripts/autodeploy.conf`.
- Los cambios entran por PR a `dev` y llegan a `main` con el PR de release `dev` → `main` (ver «Flujo de ramas»); ese merge dispara el autodeploy en producción, así que deja el repo limpio antes de empujar y no reescribas historia publicada.

---

## Histórico: despliegue en Railway (detenido)

> Esta sección conserva el procedimiento anterior a la migración a contenedores (2026-12-14). **No ejecutes estos pasos para operar producción.** Railway está detenido como respaldo frío; `railway.toml`, `Procfile` y `.railwayignore` quedan como legado. Para un rollback de emergencia a Railway, consulta `/home/ubuntu/repos/MIGRACION_RAILWAY_RUNBOOK.md` y pide aprobación explícita.

### Requisitos previos (histórico)

1. Cuenta en [Railway](https://railway.app)
2. Cuenta en [GitHub](https://github.com)
3. Bot de Telegram creado con [@BotFather](https://t.me/BotFather)
4. IDs de administradores (obtener con [@userinfobot](https://t.me/userinfobot))

### Paso 1: Preparar el repositorio

```bash
# 1. Crear repositorio en GitHub
git init
git add .
git commit -m "Initial commit"
git branch -M main
git remote add origin https://github.com/TU_USUARIO/lucienbot.git
git push -u origin main
```

### Paso 2: Configurar Railway

1. Ve a [Railway Dashboard](https://railway.app/dashboard)
2. Click en **"New Project"**
3. Selecciona **"Deploy from GitHub repo"**
4. Autoriza Railway y selecciona tu repositorio
5. Railway detectará automáticamente la configuración

### Paso 3: Configurar variables de entorno

En el dashboard de Railway, ve a tu proyecto → **Variables**:

```bash
# OBLIGATORIAS
BOT_TOKEN=tu_token_de_botfather
ADMIN_IDS=tu_id,otro_admin_id

# BASE DE DATOS (Railway proporciona PostgreSQL automáticamente)
# Si usas PostgreSQL de Railway, la variable DATABASE_URL se crea sola
# Si usas SQLite:
DATABASE_URL=sqlite:///lucien_bot.db

# OPCIONALES
TIMEZONE=America/Mexico_City
CREATOR_USERNAME=dianita
VIP_CHANNEL_ID=@tu_canal_vip
FREE_CHANNEL_ID=@tu_canal_gratuito
```

### Paso 4: Deploy

1. Railway hará deploy automático al detectar cambios
2. Ve a la pestaña **"Deployments"** para ver el estado
3. Los logs aparecen en **"Logs"**

### Paso 5: Verificar

```bash
# En Telegram, envía /start a tu bot
# Deberías recibir el mensaje de bienvenida de Lucien
```

---

## Histórico: VPS / systemd (no usado por producción actual)

> Referencia histórica de instalación manual en un servidor propio con `systemd`. El runtime actual no usa systemd.

### Requisitos del servidor

- Ubuntu 20.04+ / Debian 11+
- Python 3.11+
- 512MB RAM mínimo
- 1GB espacio en disco

### Instalación

```bash
# 1. Conectar al servidor
ssh usuario@tu-servidor.com

# 2. Actualizar sistema
sudo apt update && sudo apt upgrade -y

# 3. Instalar Python 3.11
sudo apt install python3.11 python3.11-venv python3-pip -y

# 4. Clonar repositorio
git clone https://github.com/carlostoek/lucienbot.git
cd lucienbot

# 5. Crear entorno virtual
python3.11 -m venv venv
source venv/bin/activate

# 6. Instalar dependencias
pip install -r requirements.txt

# 7. Configurar variables de entorno
cp .env.example .env
nano .env  # Editar con tus valores

# 8. Ejecutar bot
python bot.py
```

### Ejecutar como servicio (systemd)

```bash
# Crear archivo de servicio
sudo nano /etc/systemd/system/lucienbot.service
```

Contenido:

```ini
[Unit]
Description=Lucien Bot - Telegram Bot
After=network.target

[Service]
Type=simple
User=tu_usuario
WorkingDirectory=/home/tu_usuario/lucienbot
Environment=PATH=/home/tu_usuario/lucienbot/venv/bin
ExecStart=/home/tu_usuario/lucienbot/venv/bin/python bot.py
Restart=always
RestartSec=10

[Install]
WantedBy=multi-user.target
```

Activar:

```bash
sudo systemctl daemon-reload
sudo systemctl enable lucienbot
sudo systemctl start lucienbot

# Ver estado
sudo systemctl status lucienbot

# Ver logs
sudo journalctl -u lucienbot -f
```

---

## Histórico: ejemplo genérico de Docker (obsoleto)

La versión anterior de esta guía mostraba un `Dockerfile` genérico basado en `python:3.11-slim` y un `docker-compose.yml` con credenciales escritas en variables. No uses ese ejemplo como guía de producción: el stack real está en `/home/ubuntu/stacks/lucienbot/` y usa:

- `Dockerfile` con `python:3.12-slim` fijada por digest, usuario no root `app` y dependencias instaladas desde `requirements.txt`.
- `compose.yaml` con `postgres`, `redis`, `migrate` (one-shot) y `bot`, límites de recursos, healthchecks, `no-new-privileges`, red privada `lucienbot_net` y secretos montados desde `/run/secrets`.
- Imagen `lucienbot-bot:${IMAGE_TAG:-local}` y despliegue versionado con `deploy.sh`.

Consulta [`docs/CONTENEDORES.md`](docs/CONTENEDORES.md) para el detalle actual.

---

## Monitoreo

### Actual (contenedores)

```bash
stackctl list
stackctl ps lucienbot
stackctl health lucienbot
stackctl logs lucienbot bot
```

El bot expone `/health` interno en `127.0.0.1:8080` dentro del contenedor para el healthcheck de Docker; no necesitas agregar un comando `/health` en Telegram.

### Histórico: logs en Railway

```bash
# Ver logs en tiempo real (solo referencia histórica)
railway logs -f
```

---

## Troubleshooting

### Actual (contenedores)

- **El bot no responde:** revisa `stackctl health lucienbot` y `stackctl logs lucienbot bot`. Confirma que `lucienbot-bot` esté `running`/`healthy`, que `lucienbot-migrate` haya terminado con exit 0 y que no haya otra instancia haciendo polling.
- **Error de base de datos:** verifica `stackctl health lucienbot`, los logs de `lucienbot-postgres` y que `lucienbot-migrate` haya aplicado las migraciones. No borres volúmenes ni ejecutes `down -v`.
- **Variables o secretos:** los secretos se montan desde `/home/ubuntu/stacks/lucienbot/secrets/` y los exporta `entrypoint.sh`; `.env`/`app.env` solo contienen configuración no sensible. No imprimas sus valores. Si cambias configuración, el reinicio o redespliegue requiere aprobación explícita.
- **Ruido de APScheduler:** al reiniciar sobre el jobstore restaurado puede aparecer `duplicate key ... apscheduler_jobs_pkey`; es ruido no fatal y el scheduler actualiza los 17 jobs.
- **Rollback:** `deploy.sh` restaura automáticamente la última imagen sana; recuerda que las migraciones son one-way y no se revierten con el rollback de imagen. Para un rollback de emergencia a Railway, usa `/home/ubuntu/repos/MIGRACION_RAILWAY_RUNBOOK.md` solo con aprobación explícita.

### Histórico: troubleshooting en Railway

```bash
# Verificar logs (referencia histórica)
railway logs

# Verificar variables (referencia histórica)
railway variables
```

- **Bot no responde:** verifica el token y que no haya dos instancias del bot.
- **Error de base de datos:** si usas SQLite, confirma permisos de escritura; la opción recomendada históricamente era PostgreSQL.
- **Variables o deploy:** en Railway se reiniciaba con `railway up`; en el entorno actual usa `deploy.sh` con aprobación.

---

## Costos (referencia histórica)

> Esta tabla refleja la comparación de la guía anterior y no aplica al servidor local en contenedores.

| Plataforma | Costo | Recomendación histórica |
|------------|-------|-------------------------|
| Railway | $5/mes (starter) | Referencia histórica |
| Railway (free) | $0 (límites) | Para pruebas |
| VPS (DigitalOcean) | $6/mes | Alternativa |
| VPS (AWS/GCP) | Variable | Enterprise |

---

## Soporte

- Issues: [GitHub Issues](https://github.com/carlostoek/lucienbot/issues)
- Telegram: Contactar a desarrollador

---

**¡Lucien está listo para servir a Diana!**
