# Arquitetura end-to-end

O OpenFinance é um agente pessoal de finanças que roda pelo WhatsApp. A arquitetura integra o gateway WhatsApp (Evolution API/Baileys), um backend LLM (Gemini com tool-use), um banco de dados local (SQLite) e um painel admin (Next.js).

## Fluxo de mensagem

```
Usuário (WhatsApp)
        ↓
Evolution API (Baileys wrapper)
        ↓ POST /webhook/token
FastAPI Webhook Receiver (budget_agent/main.py)
        ↓ (background task)
Gemini Agent Loop (agent.py: max 6 iterações)
        ↓ (tool-use dispatch)
SQLite DB + WhatsApp API Calls (tools.py)
        ↓
Resposta enviada de volta via Evolution
        ↓
Usuário recebe no WhatsApp
```

## Diagrama de componentes

```mermaid
graph TB
    subgraph WhatsApp
        USER["👤 Usuário (smartphone)"]
    end
    
    subgraph Internet
        EVO["Evolution API:8080<br/>(Baileys wrapper)"]
        CF["Cloudflared<br/>(ephemeral tunnel)"]
    end
    
    subgraph VPS
        WH["FastAPI:8000<br/>(webhook receiver)"]
        AG["Gemini Agent<br/>(tool-use loop)"]
        DB["SQLite<br/>(budget.db)"]
        ADMIN["Next.js:3000<br/>(admin panel)"]
        POSTGRES["PostgreSQL<br/>(Evolution DB)"]
    end
    
    USER -->|messages.upsert| EVO
    EVO -->|webhook POST| CF
    CF -->|forward| WH
    WH -->|run_turn| AG
    AG -->|dispatch tools| DB
    AG -->|sendText API| EVO
    EVO -->|reply| USER
    WH -->|REST /api/v1/*| ADMIN
    EVO -->|save data| POSTGRES
```

## Componentes principais

### 1. Evolution API (Baileys)
- **Porta**: 8080 (Docker interno)
- **Função**: Gateway WhatsApp — emula um aparelho móvel (Baileys)
- **Webhook**: Envia `messages.upsert` para o FastAPI sempre que uma mensagem chega
- **Dependência**: PostgreSQL 16-alpine para armazenar estado da sessão

### 2. FastAPI Budget Agent
- **Porta**: 8000
- **Responsabilidade**: 
  - Recebe webhook `POST /webhook/{token}` da Evolution
  - Valida JID allowlist antes de chamar LLM
  - Verifica idempotência (wa_message_id)
  - Executa `agent.run_turn()` em background task
  - Envia resposta de volta via Evolution `/message/sendText`
- **Invariante crítica**: Echo loop prevention — cache em memória dos últimos textos enviados

### 3. Gemini Agent
- **Modelo**: `gemini-2.5-flash` (configurável)
- **Comportamento**:
  - Recebe: texto do usuário + imagem (opcional) + contexto temporal + pending expense (se houver)
  - Loop de tool-use: até 6 iterações máximo
  - Tools disponíveis: register_expense, ask_payment_method, complete_pending_expense, get_budget_status, list_recent_expenses, update_category_limit, delete_expense, project_budget
  - Retorna: mensagem em português (PT-BR) pronta para enviar

### 4. SQLite Database
- **Arquivo**: `budget.db` (bind-mounted no container)
- **Tabelas principais**:
  - `categories` — categorias de gasto (name UNIQUE, monthly_limit, emoji)
  - `expenses` — lançamentos (amount, category_id, payment_method, occurred_at, wa_message_id UNIQUE)
  - `payment_method_cycles` — limites por meio (credit/vr/va)
  - `messages` — log de mensagens WhatsApp (direction, msg_type, content)
  - `pending_expenses` — despesas parciais (aguardando payment_method)

### 5. Admin Panel (Next.js)
- **Porta**: 3000
- **Função**: Dashboard CRUD — listar, criar, editar, deletar despesas
- **Auth**: `X-Admin-Token` header (token enviado na build do Next.js)
- **Dados**: Lê/escreve via REST API do backend (`/api/v1/*`)

### 6. Cloudflared Tunnel
- **Função**: Expor o FastAPI (porta 8000) para a internet via URL HTTPS efêmera
- **Formato URL**: `https://wildlife-goal-insights-organizer.trycloudflare.com` (exemplo — muda a cada restart)
- **Webhook URL**: `{cloudflared-url}/webhook/{EVOLUTION_WEBHOOK_TOKEN}`
- **Caveat**: URL efêmera — se o container reiniciar, precisa re-registrar webhook

## Invariantes críticas

### 1. Echo Loop Prevention
Quando o bot envia uma resposta via WhatsApp, o próprio Evolution dispara um webhook `messages.upsert` com `fromMe=true` para o mesmo chat. Sem prevenção, o agente entraria em loop infinito.

**Solução**: `whatsapp.py` mantém cache em memória (`_recently_sent`) com TTL de 60 segundos. Chave é `"{jid}::{text[:200]}"`. `main.py` checa `is_recent_echo()` antes de processar.

**Crítico**: Todo envio de texto DEVE usar `whatsapp.send_text()` para manter o cache sincronizado.

### 2. Idempotência Dual-Layer
Webhooks podem chegar duplicados (timeout + retry). Sem idempotência, despesas seriam registradas múltiplas vezes.

**Solução**:
- `messages.wa_message_id` é UNIQUE na tabela `messages` → `db.message_already_processed(wa_id)` aborta antes de chamar LLM
- `expenses.wa_message_id` é UNIQUE na tabela `expenses` → `insert_expense()` captura `IntegrityError` e retorna id existente

### 3. JID Allowlist Pre-LLM
O webhook está exposto na internet via cloudflared. Sem filtro, qualquer WhatsApp poderia chamar o agente.

**Solução**: `config.ALLOWED_WA_JIDS` (union de `OWN_WA_JID` + extras do .env) é verificado em `_handle_message()` **antes de qualquer chamada ao Gemini**. JIDs fora da lista são dropados silenciosamente.

### 4. Tool Schemas Anthropic Format, Runtime Gemini
`prompts.py` define `TOOLS` com schema no formato Anthropic (`input_schema` field). `agent.py` traduz para `types.FunctionDeclaration` do google-genai no voo.

**Por quê**: Facilita auditar/documentar com convenção conhecida. Não "fixar" para formato nativo Gemini — o bridge é intencional.

### 5. Audio não suportado
Audio messages recebem auto-reply "não tá habilitado". Imagens são downloaded via Evolution e inlined como base64 `Part` para o Gemini.

### 6. Agent Loop Ceiling = 6
Se Gemini continuar emitindo `function_call` além de 6 iterações, usuário recebe "Não consegui concluir. Tenta de novo daqui a pouco." — sem exception.

### 7. Pending Expense State
Quando payment_method é incerto, `ask_payment_method` salva estado pendente em `pending_expenses` (keyed por `wa_jid`). Próxima mensagem pode chamar `complete_pending_expense`. Contexto é injetado per-turn via `_pending_context_block()` no system prompt.

## Fluxo de um gasto típico

1. **Usuário envia**: "Uber 23" (no WhatsApp pessoal)
2. **Evolution webhook**: POST com `messages.upsert`, `remoteJid=seu_jid`, texto="Uber 23"
3. **main.py `_handle_message()`**:
   - Valida JID (deve estar em ALLOWED_WA_JIDS)
   - Checa idempotência (wa_message_id já processado?)
   - Checa echo cache (é uma resposta recente do bot?)
   - Chama `agent.run_turn(user_text="Uber 23", ...)`
4. **Gemini Loop**:
   - System prompt injeta data de hoje + pending context
   - Gemini lê "Uber 23" → extrai R$23, categoria=transporte, payment_method=credit (inferido ou pergunta)
   - Emite `function_call` para `register_expense(amount=23, category="transporte", payment_method="credit", description="Uber", occurred_at="2026-05-15")`
5. **tools.dispatch()**:
   - Executa `register_expense()` → INSERT em `expenses` + atualiza `categories` limit
   - Retorna resumo: "Anotado: R$23 em transporte no crédito. Saldo: R$420."
6. **Gemini recebe response**, formata reply em PT-BR, retorna para `run_turn()`
7. **main.py envia reply**: `await whatsapp.send_text(jid, reply)` → marca em echo cache
8. **Usuário recebe no WhatsApp**: "Anotado: R$23 em transporte no crédito. Saldo: R$420."

## Segurança e isolamento

- **Webhook token**: `EVOLUTION_WEBHOOK_TOKEN` é um UUID gerado no .env — qualquer POST sem token correto é rejeitado (401)
- **Admin token**: `ADMIN_API_TOKEN` é verificado em todo `/api/v1/*` via header `X-Admin-Token`
- **JID allowlist**: Múltiplas camadas (config + pre-LLM check)
- **CORS**: Hardcoded em `ADMIN_CORS_ORIGINS` (não aceita `*`)
- **SQLite**: Single-writer (apenas FastAPI), multi-reader (admin panel pode ler direto em dev, mas deve usar API em produção)

## Performance e escalabilidade

- **Webhook processing**: Background task (não bloqueia resposta 200 OK imediatamente)
- **Gemini timeout**: ~30s por chamada (default httpx)
- **Evolution API timeout**: ~30s
- **Echo cache cleanup**: Evict automático ao chamar `mark_sent()` / `is_recent_echo()`
- **SQLite WAL mode**: Padrão moderno — permite leituras paralelas enquanto writer está ativo

O sistema é projetado para um único usuário (bot roda no número pessoal) com alta disponibilidade local e fallback manual.
