# Backend

Backend do OpenFinance é uma aplicação FastAPI (Python 3.11) que expõe dois tipos de interface:

1. **Webhook Evolution** (`POST /webhook/{token}`) — recebe mensagens WhatsApp, processa via Gemini agent, envia resposta
2. **REST API Admin** (`/api/v1/*`) — CRUD de despesas, categorias e ciclos de pagamento para o painel admin

## Visão geral

```
Aplicação: budget_agent (FastAPI)
Porta: 8000
DB: SQLite (budget.db)
Dependências: Evolution API (8080), Gemini API (cloud)
```

### Fluxo de execução webhook
```
POST /webhook/{token}
  ↓ (validação de token)
_process_payload() [async, background task]
  ↓ (parse messages.upsert)
_handle_message() [async]
  ├─ JID allowlist check
  ├─ Idempotência (wa_message_id)
  ├─ Echo cache check
  └─ agent.run_turn() [sync, executor]
      ├─ Contexto temporal
      ├─ Pending expense context
      ├─ Gemini loop (max 6 iterações)
      │  └─ tool_use dispatch
      └─ Retorna reply string
  ├─ whatsapp.send_text() [async]
  └─ Marca em echo cache
```

### Fluxo de REST API
```
GET /api/v1/expenses
  ├─ require_admin_token [X-Admin-Token header]
  └─ db.list_expenses_by_month() → JSON

POST /api/v1/expenses
  ├─ ExpenseCreate schema validation (Pydantic)
  ├─ db.insert_expense() [source="web", wa_message_id=NULL]
  └─ Retorna Expense JSON (201 Created)

(patches, deletes, budget queries, etc.)
```

## Arquivos principais

- **`main.py`** — FastAPI app, webhook handler, healthcheck
- **`agent.py`** — Loop Gemini (tool-use)
- **`prompts.py`** — System prompt PT-BR, TOOLS schemas (formato Anthropic)
- **`tools.py`** — Implementações das ferramentas
- **`whatsapp.py`** — Evolution API client, echo cache
- **`db.py`** — Camada SQLite (única escrita ao DB)
- **`api.py`** — REST endpoints
- **`config.py`** — Carregamento env vars
- **`schema.sql`** — DDL SQLite

## Invariantes críticas

Veja [../visao-geral/arquitetura.md](../visao-geral/arquitetura.md#invariantes-críticas) para detalhes completos:

1. **Echo loop prevention** — cache 60s, marcar all outbound via `whatsapp.send_text()`
2. **Idempotência dual-layer** — `messages.wa_message_id` UNIQUE, `expenses.wa_message_id` UNIQUE
3. **JID allowlist pre-LLM** — rejeita antes de chamar Gemini
4. **Tool schemas Anthropic, runtime Gemini** — bridge intencional
5. **Audio não suportado** — resposta automática
6. **Agent loop ceiling = 6** — fallback canned message
7. **Pending expense state** — save/complete em múltiplos turnos

## Configuração via .env

Variáveis obrigatórias (verificadas em `config.assert_runtime_env()`):

| Var | Tipo | Descrição |
|-----|------|-----------|
| `EVOLUTION_API_KEY` | string | Chave API do Evolution |
| `EVOLUTION_INSTANCE` | string | Nome da instância WhatsApp (ex.: "yan") |
| `EVOLUTION_WEBHOOK_TOKEN` | string | Token webhook (qualquer UUID) |
| `OWN_WA_JID` | string | Seu JID WhatsApp (ex.: `5511...@s.whatsapp.net`) |
| `GEMINI_API_KEY` | string | Chave API Google Gemini |
| `ADMIN_API_TOKEN` | string | Token para `/api/v1/*` |

Opcionais:

| Var | Default | Descrição |
|-----|---------|-----------|
| `EVOLUTION_BASE_URL` | `http://localhost:8080` | URL da Evolution API |
| `GEMINI_MODEL` | `gemini-2.5-flash` | Modelo LLM |
| `DATABASE_PATH` | `./budget.db` | Caminho SQLite |
| `MEDIA_DIR` | `./media` | Diretório de mídia (imagens) |
| `ADMIN_CORS_ORIGINS` | `http://localhost:3000` | Origins CORS (comma-separated) |
| `ALLOWED_WA_JIDS` | (vazio) | JIDs extras permitidos (comma-separated) |

## Inicialização

### Startup (`main.py:_startup()`)
1. Valida env vars obrigatórias
2. Cria schema SQLite (`db.init_schema()`)
3. Garante ciclos padrão (credit, vr, va com limite 0)
4. Log do estado

### Setup inicial (scripts)
1. `scripts/init_db.py` — seed categorias padrão + limites mensais
2. `scripts/setup_evolution.py --webhook-url <URL>` — registra webhook no Evolution

## Próximas páginas

- **[arquitetura-agente.md](arquitetura-agente.md)** — Deep dive no loop Gemini
- **[invariantes.md](invariantes.md)** — Echo loop, idempotência, JID allowlist (detalhado)
- **[banco-de-dados.md](banco-de-dados.md)** — Schema SQLite, índices, queries
- **[webhook-whatsapp.md](webhook-whatsapp.md)** — Evolution API integration
- **[scripts.md](scripts.md)** — Init DB, setup Evolution
