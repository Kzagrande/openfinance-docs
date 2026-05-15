# Scripts de Setup

Dois scripts automatizam o setup inicial do agente: criação de banco de dados e configuração Evolution API.

## init_db.py — Inicialização do banco

**Localização**: `scripts/init_db.py`

**Função**: Cria schema SQLite, semeia categorias padrão e ciclos de pagamento.

### Uso

```bash
# 1. Criar schema + categorias padrão (limite por categoria)
python -m scripts.init_db

# 2. Recriar com novos limites de categorias
python -m scripts.init_db --reset-cats

# 3. Em produção (via docker):
docker exec budget-agent python -m scripts.init_db
docker exec budget-agent python -m scripts.init_db --reset-cats
```

### Fluxo (init_db.py:37-68)

```python
def main() -> None:
    parser = argparse.ArgumentParser()
    parser.add_argument(
        "--reset-cats", action="store_true",
        help="Sobrescreve limites das categorias padrão",
    )
    args = parser.parse_args()

    db.init_schema()  # Cria tabelas
    print(f"[ok] schema aplicado em {db.config.DATABASE_PATH}")

    existing = {c["name"] for c in db.list_categories()}
    for name, limit, emoji in DEFAULT_CATEGORIES:
        if name not in existing or args.reset_cats:
            db.upsert_category(name, monthly_limit=limit, emoji=emoji)
            print(f"[cat] {name:14s}  limite R${limit:.2f}  {emoji}")

    db.ensure_default_cycles()  # Cria 3 ciclos (credit, vr, va)
    cycles = db.list_payment_method_cycles()
    for c in cycles:
        print(
            f"[cycle] {c['method']:6s}  limit R${float(c['limit_amount']):.2f}  "
            f"start={c['cycle_start_date']}  end={c['cycle_end_date']}"
        )
    print(
        "[aviso] limites dos ciclos começam em R$0. Ajuste no admin via "
        "PUT /api/v1/payment-methods/cycles/{method}."
    )
```

### Categorias padrão (DEFAULT_CATEGORIES)

```python
DEFAULT_CATEGORIES = [
    ("alimentação", 600, "🍽️"),
    ("transporte", 300, "🚗"),
    ("mercado", 800, "🛒"),
    ("lazer", 400, "🎬"),
    ("saúde", 200, "💊"),
    ("casa", 500, "🏠"),
    ("assinaturas", 150, "📺"),
    ("outros", 200, "💸"),
]
```

**Total**: 8 categorias com limites mensais somando R$ 3.350.

### Ciclos padrão

Via `db.ensure_default_cycles()`:
- `credit` — Limite R$0 (deve ser configurado via API)
- `vr` — Limite R$0
- `va` — Limite R$0

**Nota**: Limites começam em R$0. Após rodar `init_db`, ajustar via admin:
```bash
curl -X PUT http://localhost:8000/api/v1/payment-methods/cycles/credit \
  -H "X-Admin-Token: ..." \
  -H "Content-Type: application/json" \
  -d '{"limit_amount": 3000, "cycle_end_date": "2026-06-14"}'
```

### Saída esperada

```
[ok] schema aplicado em ./budget.db
[cat] alimentação     limite R$600.00  🍽️
[cat] transporte      limite R$300.00  🚗
[cat] mercado         limite R$800.00  🛒
[cat] lazer           limite R$400.00  🎬
[cat] saúde           limite R$200.00  💊
[cat] casa            limite R$500.00  🏠
[cat] assinaturas     limite R$150.00  📺
[cat] outros          limite R$200.00  💸
[cycle] credit  limit R$0.00   start=2026-05-15  end=2026-06-14
[cycle] vr      limit R$0.00   start=2026-05-15  end=2026-05-31
[cycle] va      limit R$0.00   start=2026-05-15  end=2026-05-31
[aviso] limites dos ciclos começam em R$0. Ajuste no admin...
```

---

## setup_evolution.py — Configuração WhatsApp

**Localização**: `scripts/setup_evolution.py`

**Função**: Criar/conectar instância Evolution, registrar webhook.

### Uso

```bash
# 1. Criar nova instância (gera QR code)
python -m scripts.setup_evolution --create

# 2. Gerar QR novamente (se desconectou)
python -m scripts.setup_evolution --connect

# 3. Registrar webhook (após escanear QR e conectar)
python -m scripts.setup_evolution --webhook-url https://wildlife-goal-insights-organizer.trycloudflare.com

# 4. Verificar status
python -m scripts.setup_evolution --status

# Em produção:
docker exec budget-agent python -m scripts.setup_evolution --webhook-url <url>
```

### Subcomandos

#### --create

```python
def create_instance() -> None:
    payload = {
        "instanceName": config.EVOLUTION_INSTANCE,
        "qrcode": True,
        "integration": "WHATSAPP-BAILEYS",
    }
    res = httpx.post(
        f"{_base()}/instance/create",
        json=payload,
        headers=_headers(),
        timeout=30,
    )
    _print("POST /instance/create", res)
```

**Efeito**: Cria nova instância no Evolution (ex: "yan")

**Resposta**:
```json
{
  "status": "success",
  "instance": {
    "instanceName": "yan",
    "integration": "WHATSAPP-BAILEYS"
  }
}
```

#### --connect

```python
def connect_instance() -> None:
    res = httpx.get(
        f"{_base()}/instance/connect/{config.EVOLUTION_INSTANCE}",
        headers=_headers(),
        timeout=30,
    )
    _print("GET /instance/connect (QR Code no campo 'base64' OU veja docker logs)", res)
```

**Efeito**: Gera QR code para scannear

**Resposta**:
```json
{
  "status": "success",
  "qrCode": {
    "base64": "data:image/png;base64,iVBORw0KG...",
    "code": "1234567890"
  }
}
```

**Próximo passo**: Abrir QR code em navegador ou imprimir/scanear com seu smartphone.

#### --webhook-url

```python
def set_webhook(webhook_url: str) -> None:
    full = f"{webhook_url.rstrip('/')}/webhook/{config.EVOLUTION_WEBHOOK_TOKEN}"
    payload = {
        "webhook": {
            "enabled": True,
            "url": full,
            "byEvents": False,
            "base64": False,
            "events": ["MESSAGES_UPSERT"],
        }
    }
    res = httpx.post(
        f"{_base()}/webhook/set/{config.EVOLUTION_INSTANCE}",
        json=payload,
        headers=_headers(),
        timeout=30,
    )
    _print("POST /webhook/set", res)
```

**Efeito**: Registra webhook no Evolution API

**URL completa**: `{webhook_url}/webhook/{EVOLUTION_WEBHOOK_TOKEN}`

**Exemplo**: `https://wildlife-goal-insights-organizer.trycloudflare.com/webhook/7e92404c2cdc7652adc6dbca0dea3475`

#### --status

```python
def status() -> None:
    res = httpx.get(
        f"{_base()}/instance/fetchInstances",
        headers=_headers(),
        timeout=30,
    )
    _print("GET /instance/fetchInstances", res)
```

**Efeito**: Lista todas as instâncias e seu status (connectada, QR pendente, etc.)

---

## Workflow completo (primeira vez)

```bash
# Terminal 1: Docker
docker compose up -d

# Aguardar Evolution saudável
docker compose logs evolution-api | grep "WhatsApp conectado" (ou similar)

# Terminal 2: Inicializar BD
docker exec budget-agent python -m scripts.init_db

# Terminal 3: Criar instância
docker exec budget-agent python -m scripts.setup_evolution --create
# Resposta: {status: success, instance: {instanceName: "yan"}}

# Terminal 3: Gerar QR
docker exec budget-agent python -m scripts.setup_evolution --connect
# Resposta: QR code em base64 (ou check docker logs evolution-api)

# [SCANNER] Abrir base64 em navegador e escanear com smartphone

# Terminal 3: Verificar status (aguardar conectado)
docker exec budget-agent python -m scripts.setup_evolution --status

# Terminal 3: Registrar webhook
docker exec budget-agent python -m scripts.setup_evolution --webhook-url https://wildlife-goal-insights-organizer.trycloudflare.com
# Resposta: {status: success, webhook: {enabled: true, url: "..."}}

# Terminal 4: Testar
# Mandar mensagem no WhatsApp pessoal: "Teste 10"
# Agente deve responder: "Não entendi bem..."
```

---

## Troubleshooting

### "Evolution não retornou base64" (ao baixar imagem)

**Causa**: Instância não conectada, ou problema com Media API.

**Fix**:
```bash
docker exec budget-agent python -m scripts.setup_evolution --status
# Se desconectada, re-conectar com --connect
```

### "webhook não está recebendo mensagens"

**Causas comuns**:
1. URL do cloudflared mudou (restart) → re-registrar
2. `EVOLUTION_WEBHOOK_TOKEN` errado
3. Instância desconectada

**Check**:
```bash
docker logs evolution-api | tail -20
docker logs budget-agent | tail -20
docker exec budget-agent python -m scripts.setup_evolution --status
```

### "Limite mensal é R$0"

**Causa**: `init_db` cria ciclos com limit=0 (seguro por padrão)

**Fix**:
```bash
curl -X PUT http://localhost:8000/api/v1/payment-methods/cycles/credit \
  -H "X-Admin-Token: {seu-token}" \
  -H "Content-Type: application/json" \
  -d '{"limit_amount": 3000, "cycle_end_date": "2026-06-14"}'
```

### "Qual meu EVOLUTION_WEBHOOK_TOKEN?"

Qualquer UUID aleatório funciona (deve estar em `.env`):
```bash
python -c "import secrets; print(secrets.token_hex(32))"
# Saída: 7e92404c2cdc7652adc6dbca0dea3475
```

Copie para `.env`:
```env
EVOLUTION_WEBHOOK_TOKEN=7e92404c2cdc7652adc6dbca0dea3475
```

---

## Estrutura do código

### Funções reutilizáveis (setup_evolution.py)

```python
def _headers() -> dict
def _base() -> str
def _print(label: str, res: httpx.Response) -> None
def create_instance() -> None
def connect_instance() -> None
def set_webhook(webhook_url: str) -> None
def status() -> None
```

### Entrada (setup_evolution.py:~100)

```python
if __name__ == "__main__":
    parser = argparse.ArgumentParser()
    parser.add_argument("--create", action="store_true")
    parser.add_argument("--connect", action="store_true")
    parser.add_argument("--webhook-url", type=str)
    parser.add_argument("--status", action="store_true")
    
    args = parser.parse_args()
    
    if args.create:
        create_instance()
    elif args.connect:
        connect_instance()
    elif args.webhook_url:
        set_webhook(args.webhook_url)
    elif args.status:
        status()
    else:
        parser.print_help()
```

---

## Notas operacionais

- **Idempotência**: Rodar `init_db` múltiplas vezes é seguro (upsert nas categorias)
- **Webhook resgistro**: Deve ser feito **após** instância estar conectada
- **URL efêmera**: `set_webhook` aceita qualquer URL — use a URL cloudflared atual
- **Sem rollback**: Se setup falhar parcialmente, corrigir manualmente (ou dropar DB e começar)
