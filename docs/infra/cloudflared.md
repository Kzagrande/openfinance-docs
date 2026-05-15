# Cloudflared Tunnel

HTTPS ephemeral tunnel gratuito para expor FastAPI (porta 8000) publicamente.

## O que é

Cloudflared roda como container Docker, conecta ao Cloudflare, gera URL HTTPS efêmera (muda a cada restart).

**Vantagem**: Grátis, sem conta Cloudflare, sem DNS setup
**Desvantagem**: URL muda toda restart

## Configuração (docker-compose.yml)

```yaml
cloudflared:
  image: cloudflare/cloudflared:latest
  command: tunnel --no-autoupdate --url http://budget-agent:8000
```

## Exemplo de URL

```
https://wildlife-goal-insights-organizer.trycloudflare.com
```

(Muda cada restart)

## Webhook URL

```
{cloudflared-url}/webhook/{EVOLUTION_WEBHOOK_TOKEN}
```

## Detecting nova URL

```bash
docker logs cloudflared 2>&1 | grep -E 'https://.*trycloudflare' | tail -1
```

## Re-registrando webhook

```bash
CF_URL=$(docker logs cloudflared 2>&1 | grep -oE 'https://[a-z0-9-]+\.trycloudflare\.com' | tail -1)
docker exec budget-agent python -m scripts.setup_evolution --webhook-url $CF_URL
```

## Testing tunnel

```bash
curl -v https://wildlife-goal-insights-organizer.trycloudflare.com/health
# Deve retornar {"ok": true}
```
