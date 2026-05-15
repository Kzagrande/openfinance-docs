# Monitoramento

Procedimentos de observação contínua do sistema.

## Logs em tempo real

### Budget Agent
```bash
docker logs -f budget-agent
```

Sinais de normalidade:
```
INFO  budget_agent: DB inicializado
INFO  uvicorn.access: GET /health HTTP/1.1 200
```

### Evolution API
```bash
docker logs -f evolution-api
```

Sinais de normalidade:
```
WhatsApp conectado
Instance "yan" ready
```

### Admin Panel
```bash
docker logs -f admin-panel
```

Sinais de normalidade:
```
ready - started server on 0.0.0.0:3000
```

### Cloudflared
```bash
docker logs -f cloudflared
```

Sinais de normalidade:
```
tunnel registered
https://wildlife-goal-...trycloudflare.com
```

## Health checks

### FastAPI
```bash
curl http://localhost:8000/health
# {"ok": true}
```

### Admin Panel
```bash
curl http://localhost:3000
```

### Cloudflared
```bash
curl https://wildlife-goal-...trycloudflare.com/health
```

## Verificar containers

```bash
docker ps --format 'table {{.Names}}\t{{.Status}}\t{{.Ports}}'
```

Esperado:
- 5 containers UP
- Nenhum RESTARTING

## Monitorar processamento

```bash
docker logs budget-agent | grep -E 'register_expense|function_call'
```

## Checklist diário

- [ ] `docker ps` mostra 5 UP
- [ ] `/health` retorna {"ok": true}
- [ ] Cloudflared URL válida
- [ ] Webhook recebeu mensagens
- [ ] Admin panel responde
- [ ] Nenhum container RESTARTING
