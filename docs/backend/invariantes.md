# Invariantes Operacionais

Estas invariantes são **críticas para a segurança e funcionamento correto** do agente. Devem ser respeitadas em qualquer mudança de código.

## 1. Echo Loop Prevention

### O problema
Quando o bot envia uma resposta via WhatsApp, a Evolution API dispara um webhook `messages.upsert` **do mesmo chat** com `fromMe=true`. Sem prevenção:
```
Bot envia "Anotado: R$23" → Evolution webhook dispara → agente processa como mensagem nova
→ Gemini lê "Anotado: R$23" → emite nova resposta → loop infinito
```

### Solução implementada (whatsapp.py:19-45)
```python
_recently_sent: dict[str, float] = {}  # Cache em memória

def mark_sent(jid: str, text: str) -> None:
    """Marca texto como enviado, com TTL 60s."""
    _evict_old()
    _recently_sent[_echo_key(jid, text)] = _now()

def is_recent_echo(jid: str, text: str) -> bool:
    """Checa se é eco recente."""
    _evict_old()
    return _echo_key(jid, text) in _recently_sent

def _echo_key(jid: str, text: str) -> str:
    return f"{jid}::{text.strip()[:200]}"
```

**Implementação**:
- Cache: dict Python com timestamp
- Chave: `"{jid}::{text[:200]}"` (JID + primeiros 200 chars do texto)
- TTL: 60 segundos (automático via `_evict_old()`)
- Cleanup: Executado ao chamar `mark_sent()` / `is_recent_echo()`

### Uso obrigatório (main.py:145-147)
```python
# Antes de processar webhook:
if from_me and whatsapp.is_recent_echo(remote_jid, user_text):
    log.info("ecoando mensagem que o próprio bot enviou — skip")
    return

# Após enviar resposta:
sent = await whatsapp.send_text(remote_jid, reply)  # Marca no cache automaticamente
```

### Crítico
**TODA saída de texto DEVE usar `whatsapp.send_text()`**, senão o cache diverge. Se adicionar envio direto via Evolution API, adicione `mark_sent()` manual.

---

## 2. Idempotência Dual-Layer

### O problema
Webhooks podem chegar duplicados:
- Timeout na resposta do webhook → Evolution retenta
- Problemas de rede → múltiplos deliveries

Sem idempotência: mesma despesa registrada múltiplas vezes.

### Camada 1: Webhook (messages.wa_message_id UNIQUE)
**Arquivo**: `budget_agent/schema.sql:36`
```sql
CREATE TABLE IF NOT EXISTS messages (
  id INTEGER PRIMARY KEY,
  wa_message_id TEXT UNIQUE,
  ...
);
```

**Lógica**: `main.py:112-114` + `db.py:243`
```python
# main.py:
if db.message_already_processed(wa_id):
    log.info("mensagem %s já processada — skip", wa_id)
    return

# db.py:
def message_already_processed(wa_id: str) -> bool:
    with get_conn() as conn:
        row = conn.execute("SELECT 1 FROM messages WHERE wa_message_id=?", (wa_id,)).fetchone()
        return bool(row)
```

**Efeito**: Se webhook for entregue 2x, a 2ª chamada é descartada **antes de chamar Gemini**.

### Camada 2: Expense (expenses.wa_message_id UNIQUE)
**Arquivo**: `budget_agent/schema.sql:30`
```sql
CREATE UNIQUE INDEX IF NOT EXISTS idx_expenses_wa_msg ON expenses(wa_message_id);
```

**Lógica**: `db.py:205-209`
```python
def insert_expense(...) -> int:
    try:
        cur = conn.execute(
            "INSERT INTO expenses (..., wa_message_id) VALUES (..., ?)",
            (..., wa_message_id)
        )
        return cur.lastrowid
    except sqlite3.IntegrityError:
        # wa_message_id já existe — retorna ID existente
        existing = conn.execute(
            "SELECT id FROM expenses WHERE wa_message_id=?", (wa_message_id,)
        ).fetchone()
        return existing["id"]
```

**Efeito**: Se tool `register_expense` for chamada múltiplas vezes com o mesmo `wa_message_id`, retorna a mesma despesa. Não duplica INSERT.

### Por que dual-layer?
- **Camada 1** previne LLM desnecessário (proteção econômica)
- **Camada 2** garante zero duplicatas no DB mesmo se tool for chamada de forma inesperada

---

## 3. JID Allowlist (Pré-LLM)

### O problema
O webhook está exposto na internet via cloudflared. Sem proteção, **qualquer WhatsApp** poderia chamar o agente Gemini (custoso, exposição de dados).

### Solução (config.py + main.py:108-110)
```python
# config.py:
OWN_WA_JID = os.getenv("OWN_WA_JID", "").strip()
_extra = os.getenv("ALLOWED_WA_JIDS", "")
ALLOWED_WA_JIDS: set[str] = {j.strip() for j in _extra.split(",") if j.strip()}
if OWN_WA_JID:
    ALLOWED_WA_JIDS.add(OWN_WA_JID)

# main.py:
if remote_jid not in config.ALLOWED_WA_JIDS:
    log.warning("JID não autorizado: %s — skip", remote_jid)
    return  # Drop silenciosamente, antes de chamar Gemini
```

### Crítico: **PRÉ-LLM**
Checagem happens **antes de qualquer chamada a Gemini**. Não é tratamento de erro — é barreira de segurança.

### Configuração
```env
OWN_WA_JID=5511996044236@s.whatsapp.net              # Obrigatório
ALLOWED_WA_JIDS=55119...@s.whatsapp.net,55119...@... # Opcional, comma-separated
```

---

## 4. Tool Schemas: Formato Anthropic, Runtime Gemini

### Convenção
`prompts.TOOLS` define schemas com convenção Anthropic:
```python
{
    "name": "register_expense",
    "description": "...",
    "input_schema": {
        "type": "object",
        "properties": {...},
        "required": [...]
    }
}
```

### Bridge (agent.py:35-46)
```python
def _to_gemini_tools() -> list[types.Tool]:
    """Traduz Anthropic → Gemini FunctionDeclaration."""
    declarations = []
    for t in prompts.TOOLS:
        declarations.append(
            types.FunctionDeclaration(
                name=t["name"],
                description=t["description"],
                parameters=t["input_schema"],  # input_schema → parameters
            )
        )
    return [types.Tool(function_declarations=declarations)]
```

### Por quê não usar Gemini nativo?
- Convenção Anthropic é mais documentada
- Facilita code review e migração para outros modelos
- O bridge é intencional, não um hack

### Consequência
Ao adicionar ou modificar tool:
1. Editar schema em `prompts.TOOLS`
2. Editar handler em `tools.py:dispatch()`
3. **Não** alterar formato do schema para "parecer mais Gemini"

---

## 5. Audio não suportado

### Implementação (main.py:125-131)
```python
elif msg_type == "audioMessage" or "audioMessage" in message:
    if not from_me:
        await whatsapp.send_text(
            remote_jid,
            "Áudio ainda não tá habilitado. Me manda em texto ou foto que eu anoto. 🙏",
        )
    return  # Drop, não processa agente
```

### Imagens são suportadas (main.py:133-138)
```python
elif msg_type == "imageMessage" or "imageMessage" in message:
    image_path = await whatsapp.download_media(msg_data)
    media_path = image_path
    caption = (message.get("imageMessage") or {}).get("caption", "")
    user_text = caption or "Registre o gasto a partir desta imagem (cupom/print de Pix)."
    handled_type = "image"
```

### Por quê?
- Audio requer transcription (custo adicional)
- Imagens inline são suportadas nativamente por Gemini
- Decisão pragmática para fase 1

---

## 6. Agent Loop Ceiling = 6 iterações

### Proteção (agent.py:132-170)
```python
for _ in range(max_iterations):  # max_iterations=6
    response = client.models.generate_content(...)
    
    # ... processing ...
    
    if not function_calls:
        return "\n".join(text_parts).strip() or "Ok."

# Se saiu do loop sem retornar:
return "Não consegui concluir. Tenta de novo daqui a pouco."
```

### Por quê?
- Proteção contra loops infinitos (tool causa erro → agente tenta de novo indefinidamente)
- Economia de tokens (Gemini bills por token)
- Limite realista: maioria dos gastos são resolvidos em 1-2 iterações

### Comportamento esperado
- "Uber 23": 1 iteração (tool + return)
- "R$50 no mercado": 2 iterações (ask → return)
- "Quer registrar R$100? Confirma sim ou não?": fallback "Tenta de novo"

---

## 7. Pending Expense State

### Fluxo (tools.py + agent.py)
```
Usuário: "R$50 no mercado"
→ Gemini: payment_method incerto
→ Chama ask_payment_method(amount=50, category="mercado", ...)
→ Salva em pending_expenses (PK=wa_jid)
→ Retorna: "Crédito, VR ou VA?"

Usuário: "Crédito"
→ Gemini vê pending context injetado
→ Chama complete_pending_expense(payment_method="credit")
→ Finaliza lançamento
```

### Storage (schema.sql:44-53)
```sql
CREATE TABLE IF NOT EXISTS pending_expenses (
  wa_jid TEXT PRIMARY KEY,
  amount REAL NOT NULL,
  category TEXT NOT NULL,
  description TEXT,
  occurred_at TEXT,
  raw_input TEXT,
  wa_message_id TEXT,
  created_at TEXT NOT NULL
);
```

**Ponto crítico**: PK é `wa_jid` — apenas 1 pending por chat. Se usuário pedir 2 coisas simultaneamente sem terminar a primeira, a segunda sobrescreve.

### Context injection (agent.py:75-94)
```python
def _pending_context_block(wa_jid: str | None) -> str:
    """Se houver despesa pendente para o JID, retorna trecho a prepender no system."""
    if not wa_jid:
        return ""
    pending = db.get_pending_expense(wa_jid)
    if not pending:
        return ""
    
    return (
        "\n\nCONTEXTO DE DESPESA PENDENTE:\n"
        f"Existe uma despesa parcial salva aguardando o meio de pagamento:\n"
        f"  amount=R${float(pending['amount']):.2f}, category={pending['category']}, "
        ...
    )
```

Injetado **dinamicamente** a cada turno.

---

## 8. SQLite UNIQUE NULL Behavior

### Caveat SQLite
```sql
CREATE UNIQUE INDEX idx_expenses_wa_msg ON expenses(wa_message_id);
```

**Comportamento**: NULLs são **DISTINCT** em UNIQUE — múltiplos NULLs são permitidos.

### Implicação
Web-created expenses (via admin panel) têm `wa_message_id=NULL` → vários podem coexistir sem violar UNIQUE.
```python
# api.py:82-92
db.insert_expense(
    ...
    source="web",
    raw_input=None,
    wa_message_id=None,  # ← Propositalmente NULL
)
```

### Por quê?
- Despesas criadas via admin não têm JID de origem
- UNIQUE NULL permite múltiplas criações sem erro
- Não interfere com idempotência de whatsapp (wa_message_id nunca é NULL lá)

---

## Resumo: Defesas em Profundidade

| Invariante | Camada | Mecanismo | Resultado |
|-----------|--------|-----------|-----------|
| Echo loop | Runtime | Cache 60s em memória | Dropout pré-LLM |
| Idempotência webhook | DB + App | messages.wa_message_id UNIQUE | Dropout pré-LLM |
| Idempotência expense | DB | expenses.wa_message_id UNIQUE | Retorna existing |
| JID allowlist | App | Pre-LLM check | Dropout pré-LLM |
| Tool schema format | Convention | Anthropic → Gemini bridge | Auditable, portable |
| Audio block | App | Auto-reply + return | Canned message |
| Loop ceiling | Runtime | `range(6)` + fallback | Bounded execution |
| Pending state | DB | Per-chat, overwrite | Multi-turn conversation |
| NULL in UNIQUE | DB | SQLite semantics | Web expenses viable |

Toda mudança no código deve preservar estas invariantes.
