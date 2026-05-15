# Docker Compose

Orquestração dos 5 serviços via `docker-compose.yml`.

## Arquivo principal

Localização: `OpenFinance/docker-compose.yml`

## Serviços

### 1. postgres (Evolution DB)

```yaml
postgres:
  image: postgres:16-alpine
  container_name: evolution-postgres
  restart: unless-stopped
  environment:
    POSTGRES_USER: evolution
    POSTGRES_PASSWORD: evolution
    POSTGRES_DB: evolution
  volumes:
    - evolution_postgres:/var/lib/postgresql/data
  healthcheck:
    test: ["CMD-SHELL", "pg_isready -U evolution"]
    interval: 5s
    timeout: 5s
    retries: 10
```

Dados persistidos em volume named `evolution_postgres`.

### 2. evolution-api

Dependência: postgres (healthy)

```yaml
evolution-api:
  image: evoapicloud/evolution-api:latest
  container_name: evolution-api
  depends_on:
    postgres:
      condition: service_healthy
  ports:
    - "8080:8080"
  environment:
    SERVER_TYPE: http
    SERVER_PORT: 8080
    AUTHENTICATION_API_KEY: ${EVOLUTION_API_KEY}
    DATABASE_PROVIDER: postgresql
    DATABASE_CONNECTION_URI: postgresql://evolution:evolution@postgres:5432/evolution?schema=public
    # ... mais 20+ env vars
```

Gateway WhatsApp (Baileys wrapper).

### 3. budget-agent

Dependência: evolution-api

```yaml
budget-agent:
  build: .
  image: openfinance-budget-agent:latest
  container_name: budget-agent
  restart: unless-stopped
  depends_on:
    - evolution-api
  env_file:
    - .env
  ports:
    - "8000:8000"
  environment:
    EVOLUTION_BASE_URL: http://evolution-api:8080
  volumes:
    - ./budget.db:/app/budget.db
    - ./media:/app/media
```

Volumes: bind-mount de DB e mídia.

### 4. admin-panel

Dependência: budget-agent

```yaml
admin-panel:
  build:
    context: ../openfinance-admin
    args:
      NEXT_PUBLIC_AGENT_API: ${NEXT_PUBLIC_AGENT_API:-http://localhost:8000}
      NEXT_PUBLIC_ADMIN_TOKEN: ${ADMIN_API_TOKEN}
  image: openfinance-admin:latest
  container_name: admin-panel
  restart: unless-stopped
  ports:
    - "3000:3000"
  depends_on:
    - budget-agent
```

Build args baked no build.

### 5. cloudflared

```yaml
cloudflared:
  image: cloudflare/cloudflared:latest
  container_name: cloudflared
  restart: unless-stopped
  depends_on:
    - budget-agent
  command: tunnel --no-autoupdate --url http://budget-agent:8000
```

Sem porta expostos — túnel HTTPS.

## Volumes

```yaml
volumes:
  evolution_postgres:
    driver: local
```

Named volume para dados PostgreSQL (persiste entre restarts).

## Networks

Default bridge network — containers se comunicam por hostname (evolution-api, budget-agent, etc.).

## Startup order

1. postgres (healthcheck antes de evolution-api)
2. evolution-api (healthcheck antes de budget-agent)
3. budget-agent
4. admin-panel
5. cloudflared

## Comandos úteis

```bash
docker compose up -d          # Start all
docker compose down           # Stop all
docker compose ps             # Status
docker compose logs -f <svc>  # Logs
docker compose exec <svc> <cmd>  # Exec
docker compose restart <svc>  # Restart one
```

## Healthchecks

Postgres tem healthcheck built-in. Outros dependem de depends_on (não garante app estar pronto, apenas container).
