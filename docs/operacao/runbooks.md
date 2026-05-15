# Runbooks

Procedimentos operacionais para cenários comuns.

## Bot offline (não responde)

1. Verificar containers:
```bash
docker ps --format 'table {{.Names}}\t{{.Status}}'
```

2. Verificar logs:
```bash
docker logs budget-agent | tail -50
docker logs evolution-api | tail -50
docker logs cloudflared | tail -50
```

3. Solução:
```bash
docker restart budget-agent
docker restart evolution-api
```

## Webhook órfão (cloudflared reiniciou)

1. Detectar nova URL:
```bash
docker logs cloudflared 2>&1 | grep 'https://' | tail -1
```

2. Re-registrar webhook:
```bash
docker exec budget-agent python -m scripts.setup_evolution --webhook-url <nova-url>
```

## Limite mensal é R$0

1. Inicializar ciclos:
```bash
docker exec budget-agent python -m scripts.init_db
```

2. Configurar limite:
```bash
curl -X PUT http://localhost:8000/api/v1/payment-methods/cycles/credit \
  -H "X-Admin-Token: {seu-token}" \
  -d '{"limit_amount": 3000, "cycle_end_date": "2026-06-14"}'
```

## Admin panel erro 401

1. Verificar token em `.env`
2. Rebuild:
```bash
pwsh scripts/deploy-localbuild.ps1 -ServerIP 2.24.98.144 -SSHUser root
```

## SQLite locked

1. Cause: Escritor travado
2. Solução: restart
```bash
docker restart budget-agent
```

## Backup manual do BD

```bash
docker exec budget-agent cp /app/budget.db /tmp/budget.db.bak
```

## Full restart

```bash
docker compose down
docker compose up -d
```

## Re-conectar WhatsApp (novo QR)

```bash
docker exec budget-agent python -m scripts.setup_evolution --connect
docker logs evolution-api | grep -i 'qrcode' | tail -1
```
