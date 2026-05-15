# Infraestrutura

Deploy e operação da stack Docker no VPS Hostinger.

## Visão geral

```
Servidor: root@2.24.98.144 (Hostinger VPS, 4 GB RAM)
OS: Ubuntu, SSH, Docker Compose
5 serviços: postgres, evolution-api, budget-agent, admin-panel, cloudflared
Deploy: Build local → docker save → scp → docker load
```

## Serviços

| Container | Image | Porta | Função |
|-----------|-------|-------|--------|
| postgres | postgres:16-alpine | 5432 | Evolution DB |
| evolution-api | evoapicloud/evolution-api:latest | 8080 | WhatsApp gateway |
| budget-agent | python:3.11-slim | 8000 | FastAPI app |
| admin-panel | node:20-alpine | 3000 | Next.js panel |
| cloudflared | cloudflare/cloudflared:latest | — | HTTPS tunnel |

## Próximas páginas

- **[deploy.md](deploy.md)** — Deploy process
- **[cloudflared.md](cloudflared.md)** — Tunnel setup
- **[docker-compose.md](docker-compose.md)** — Services detail
- **[variaveis-ambiente.md](variaveis-ambiente.md)** — .env vars
