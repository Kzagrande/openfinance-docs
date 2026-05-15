# Webhook Evolution API + WhatsApp

O bot recebe mensagens WhatsApp através de um webhook exposado via Cloudflared. A Evolution API atua como gateway que emula um aparelho móvel (Baileys wrapper).

## Webhook endpoint

**URL**: `POST /webhook/{token}`

**Arquivo**: `budget_agent/main.py:64-71`

```python
@app.post("/webhook/{token}")
async def webhook_receive(token: str, request: Request, background: BackgroundTasks) -> dict:
    if token != config.EVOLUTION_WEBHOOK_TOKEN:
        raise HTTPException(status_code=401, detail="invalid token")
    
    payload = await request.json()
    background.add_task(_process_payload, payload)
    return {"ok": True}
```

**Autenticação**: Token válido (UUID aleatório em `.env`)

**Resposta**: 200 OK imediato (processamento em background task)

## Estrutura do payload (messages.upsert)

A Evolution envia um JSON com este formato:

```json
{
  "event": "messages.upsert",
  "instance": "yan",
  "data": {
    "key": {
      "remoteJid": "5511996044236@s.whatsapp.net",
      "fromMe": false,
      "id": "3AA12345...B1C"
    },
    "pushName": "John Doe",
    "message": {
      "conversation": "Uber 23"
    },
    "messageType": "conversation",
    "messageTimestamp": 1700000000
  }
}
```

**Campos principais**:
- `key.remoteJid` — JID (Jabber ID) do chat
- `key.fromMe` — boolean (true = enviado pelo bot, false = entrada do usuário)
- `key.id` — ID único da mensagem (wa_message_id)
- `pushName` — Nome do contato
- `message` — Conteúdo (text, image, audio)
- `messageType` — tipo da mensagem (conversation, imageMessage, audioMessage, etc.)

## Tipos de mensagem

### 1. Texto

```json
{
  "message": {
    "conversation": "Uber 23"
  }
}
```

Ou estendido:

```json
{
  "message": {
    "extendedTextMessage": {
      "text": "Gastos do mês"
    }
  }
}
```

**Processamento**: Extração direta do texto via `_extract_text()`

### 2. Imagem

```json
{
  "message": {
    "imageMessage": {
      "caption": "Cupom da padaria",
      "mimeType": "image/jpeg",
      "mediaKey": "...",
      "media": "..."
    }
  }
}
```

**Processamento** (main.py:133-138):
1. Download via Evolution `/chat/getBase64FromMediaMessage`
2. Base64 decodificação → arquivo local (`/media/...jpg`)
3. Inlining em Gemini como `Part.from_bytes()`

### 3. Áudio

```json
{
  "message": {
    "audioMessage": {
      "mimeType": "audio/ogg",
      "mediaKey": "..."
    }
  }
}
```

**Processamento** (main.py:125-131):
- Auto-reply: "Áudio ainda não tá habilitado. Me manda em texto ou foto que eu anoto. 🙏"
- Return (não processa)

## Fluxo de processamento webhook

```python
@app.post("/webhook/{token}")
  ↓ (background task)
_process_payload(payload: dict)
  ↓ (parse messages.upsert)
_handle_message(msg_data: dict)
  ├─ Extrai: remote_jid, from_me, wa_id, message, msg_type
  ├─ JID allowlist check → return se fora
  ├─ Idempotência check (wa_message_id) → return se duplicado
  ├─ Echo cache check → return se eco recente
  ├─ Extract text + media
  ├─ Run agent (executor thread): agent.run_turn()
  ├─ Send reply: whatsapp.send_text()
  │   └─ Mark echo cache
  └─ Log message (direction="out")
```

### Detalhes (main.py:97-180)

**1. Extração de dados**
```python
key = msg_data.get("key") or {}
remote_jid = key.get("remoteJid", "")  # 5511...@s.whatsapp.net
from_me = bool(key.get("fromMe", False))  # True se outbound
wa_id = key.get("id", "")  # UUID do webhook
message = msg_data.get("message") or {}
msg_type = msg_data.get("messageType", "")
```

**2. Validações pré-LLM**
```python
# Completude
if not remote_jid or not wa_id:
    return

# JID allowlist
if remote_jid not in config.ALLOWED_WA_JIDS:
    log.warning("JID não autorizado: %s — skip", remote_jid)
    return

# Idempotência
if db.message_already_processed(wa_id):
    log.info("mensagem %s já processada — skip", wa_id)
    return

# Echo loop
if from_me and whatsapp.is_recent_echo(remote_jid, user_text):
    log.info("ecoando mensagem que o próprio bot enviou — skip")
    return
```

**3. Tipo de mensagem**
```python
if msg_type in ("conversation", "extendedTextMessage"):
    user_text = _extract_text(message)
    handled_type = "text"

elif msg_type == "audioMessage":
    if not from_me:
        await whatsapp.send_text(remote_jid, "Áudio ainda não tá habilitado...")
    return

elif msg_type == "imageMessage":
    image_path = await whatsapp.download_media(msg_data)
    caption = (message.get("imageMessage") or {}).get("caption", "")
    user_text = caption or "Registre o gasto a partir desta imagem..."
    handled_type = "image"

else:
    if not from_me:
        await whatsapp.send_text(remote_jid, "Só consigo processar texto, áudio e imagem...")
    return
```

**4. Log inbound**
```python
db.log_message(
    wa_message_id=wa_id,
    direction="in",
    msg_type=handled_type,
    content=user_text,
    media_path=str(media_path) if media_path else None,
)
```

**5. Agent (executor)**
```python
loop = asyncio.get_running_loop()
reply = await loop.run_in_executor(
    None,
    lambda: agent.run_turn(
        user_text=user_text,
        image_path=image_path,
        source=handled_type,
        raw_input=user_text,
        wa_message_id=wa_id,
        wa_jid=remote_jid,
    ),
)
```

**6. Resposta + log outbound**
```python
sent = await whatsapp.send_text(remote_jid, reply)
reply_id = (((sent.get("key") or {}).get("id")) or f"{wa_id}_reply")
db.log_message(
    wa_message_id=reply_id,
    direction="out",
    msg_type="text",
    content=reply,
)
```

## Envio de mensagens (whatsapp.py)

### send_text()

```python
async def send_text(jid: str, body: str) -> dict:
    """Envia mensagem de texto via Evolution."""
    text = body[:4096]  # Truncar se necessário
    payload = {"number": jid_to_number(jid), "text": text}
    mark_sent(jid, text)  # Mark echo cache
    
    async with httpx.AsyncClient(timeout=30) as cli:
        res = await cli.post(
            _instance_url("/message/sendText"),
            json=payload,
            headers=_headers(),
        )
        res.raise_for_status()
        return res.json()
```

**Retorno** (exemplo):
```json
{
  "key": {
    "id": "3AA54321...Z9Y",
    "remoteJid": "5511996044236@s.whatsapp.net",
    "fromMe": true
  },
  "status": "PENDING"
}
```

### Download de mídia

```python
async def download_media(message_payload: dict) -> Path:
    """Download via /chat/getBase64FromMediaMessage."""
    body = {"message": message_payload, "convertToMp4": False}
    async with httpx.AsyncClient(timeout=60) as cli:
        res = await cli.post(
            _instance_url("/chat/getBase64FromMediaMessage"),
            json=body,
            headers=_headers(),
        )
        res.raise_for_status()
        data = res.json()
    
    b64 = data.get("base64") or data.get("data")
    # Decode → save → return path
```

## Headers e autenticação (Evolution API)

```python
def _headers() -> dict[str, str]:
    return {
        "apikey": config.EVOLUTION_API_KEY,
        "Content-Type": "application/json",
    }

def _instance_url(path: str) -> str:
    return f"{config.EVOLUTION_BASE_URL}{path}/{config.EVOLUTION_INSTANCE}"
```

**Exemplo completo**:
```
POST http://evolution-api:8080/message/sendText/yan
apikey: f0ca343c7222998f5d92f4cc87403541
Content-Type: application/json

{"number": "5511996044236", "text": "Anotado: R$23..."}
```

## Registro do webhook

**Via script** (scripts/setup_evolution.py:59-76):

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
```

**Comando**:
```bash
python -m scripts.setup_evolution --webhook-url https://wildlife-goal-insights-organizer.trycloudflare.com
```

## Fluxo visualmente

```
WhatsApp User (5511...)
    ↓ envia "Uber 23"
Evolution API (8080)
    ↓ (webhook event)
Cloudflared Tunnel
    ↓ (forward HTTPS)
FastAPI /webhook/{token}
    ├─ return 200 OK imediatamente
    └─ background task → _handle_message()
        ├─ JID allowlist check
        ├─ Idempotência check
        ├─ Echo cache check
        └─ agent.run_turn()
            └─ Gemini loop
                └─ tools.dispatch()
                    └─ db.insert_expense()
        └─ whatsapp.send_text("Anotado: R$23...")
            ├─ Evolution API POST /message/sendText
            ├─ Mark echo cache
            └─ db.log_message(direction="out")
        
WhatsApp User recebe
    "Anotado: R$23 em transporte no crédito 🚗\nResta R$420..."
```

## Caveats e armadilhas

1. **URL efêmera**: Cloudflared gera nova URL a cada restart → resgistrar webhook de novo
2. **Duplicação**: Sem idempotência dual-layer, webhook duplicado criar despesa duplicada
3. **Echo loop**: Sem mark_sent/is_recent_echo, agente entra loop infinito
4. **Audio download**: Requer timeout maior (60s vs 30s)
5. **Timeout webhook**: Evolution espera resposta em N segundos — background task garante resposta 200 OK rápida

## Testando webhooks (dev local)

```bash
# Terminal 1: servidor local
python -m uvicorn budget_agent.main:app --reload --port 8000

# Terminal 2: tunnel
cloudflared tunnel --url http://localhost:8000

# Terminal 3: registrar webhook
python -m scripts.setup_evolution --webhook-url <sua-url-cloudflared>

# Terminal 4: testar
curl -X POST http://localhost:8000/webhook/{token} \
  -H "Content-Type: application/json" \
  -d '{
    "event": "messages.upsert",
    "instance": "yan",
    "data": {
      "key": {
        "remoteJid": "5511996044236@s.whatsapp.net",
        "fromMe": false,
        "id": "test_123"
      },
      "message": {
        "conversation": "Teste 10"
      },
      "messageType": "conversation"
    }
  }'
```
