# Banco de Dados SQLite

Banco de dados local em `budget.db` (bind-mounted no container). Acesso centralizado via `db.py` (sem ORM).

## Características

- **Engine**: SQLite 3 (arquivo local)
- **Modo**: WAL (Write-Ahead Logging) — padrão moderno
- **Concorrência**: Single writer, multiple readers
- **Foreign keys**: Ativadas (`PRAGMA foreign_keys = ON`)
- **Acesso**: `sqlite3` nativo + Row factory
- **Isolamento**: `get_conn()` context manager com commit/rollback automático

## Schema

### 1. categories (Categorias de gasto)

```sql
CREATE TABLE IF NOT EXISTS categories (
  id INTEGER PRIMARY KEY,
  name TEXT NOT NULL UNIQUE,
  monthly_limit REAL NOT NULL DEFAULT 0,
  emoji TEXT
);
```

**Propósito**: Classificação de gastos.

| Campo | Tipo | Restrição | Descrição |
|-------|------|-----------|-----------|
| `id` | INTEGER | PK, auto | ID da categoria |
| `name` | TEXT | UNIQUE | Nome lowercase (alimentação, transporte, etc.) |
| `monthly_limit` | REAL | NOT NULL | Limite mensal em R$ (pode ser 0) |
| `emoji` | TEXT | - | Ícone para UI (opcional) |

**Exemplos**:
```
(1, "alimentação", 600, "🍽️")
(2, "transporte", 300, "🚗")
(3, "mercado", 800, "🛒")
```

**Índices**: Apenas PK (name é UNIQUE).

---

### 2. payment_method_cycles (Ciclos de pagamento)

```sql
CREATE TABLE IF NOT EXISTS payment_method_cycles (
  method TEXT PRIMARY KEY CHECK (method IN ('credit','vr','va')),
  limit_amount REAL NOT NULL DEFAULT 0,
  cycle_start_date TEXT NOT NULL,
  cycle_end_date TEXT NOT NULL,
  created_at TEXT NOT NULL,
  updated_at TEXT NOT NULL
);
```

**Propósito**: Limite e período válido de cada meio de pagamento.

| Campo | Tipo | Restrição | Descrição |
|-------|------|-----------|-----------|
| `method` | TEXT | PK, CHECK | "credit", "vr" ou "va" |
| `limit_amount` | REAL | NOT NULL | Limite em R$ (0 = ilimitado) |
| `cycle_start_date` | TEXT | NOT NULL | Data ISO início (YYYY-MM-DD) |
| `cycle_end_date` | TEXT | NOT NULL | Data ISO término (YYYY-MM-DD) |
| `created_at` | TEXT | NOT NULL | Timestamp ISO criação |
| `updated_at` | TEXT | NOT NULL | Timestamp ISO última atualização |

**Exemplos**:
```
("credit", 3000, "2026-05-15", "2026-06-14", ...)
("vr", 500, "2026-05-01", "2026-05-31", ...)
("va", 300, "2026-05-01", "2026-05-31", ...)
```

---

### 3. expenses (Lançamentos)

```sql
CREATE TABLE IF NOT EXISTS expenses (
  id INTEGER PRIMARY KEY,
  amount REAL NOT NULL,
  category_id INTEGER REFERENCES categories(id),
  payment_method TEXT NOT NULL CHECK (payment_method IN ('credit','vr','va')),
  description TEXT,
  occurred_at TEXT NOT NULL,
  source TEXT,
  raw_input TEXT,
  wa_message_id TEXT,
  created_at TEXT NOT NULL
);

CREATE UNIQUE INDEX IF NOT EXISTS idx_expenses_wa_msg ON expenses(wa_message_id);
CREATE INDEX IF NOT EXISTS idx_expenses_date ON expenses(occurred_at);
CREATE INDEX IF NOT EXISTS idx_expenses_method_date ON expenses(payment_method, occurred_at);
```

**Propósito**: Registro de cada gasto.

| Campo | Tipo | Restrição | Descrição |
|-------|------|-----------|-----------|
| `id` | INTEGER | PK, auto | ID do lançamento |
| `amount` | REAL | NOT NULL | Valor em R$ (sempre positivo) |
| `category_id` | INTEGER | FK | Referência categories(id) |
| `payment_method` | TEXT | NOT NULL, CHECK | credit, vr, ou va |
| `description` | TEXT | - | Descrição (ex: "Uber", "Padaria") |
| `occurred_at` | TEXT | NOT NULL | Data ISO (YYYY-MM-DD) |
| `source` | TEXT | - | "whatsapp" ou "web" (auditoria) |
| `raw_input` | TEXT | - | Texto original do webhook (ex: "Uber 23") |
| `wa_message_id` | TEXT | UNIQUE | ID do webhook (idempotência) |
| `created_at` | TEXT | NOT NULL | Timestamp ISO criação |

**Índices críticos**:
- `idx_expenses_wa_msg` (UNIQUE) — idempotência
- `idx_expenses_date` — filtro por mês
- `idx_expenses_method_date` — agregações por método + data

**Exemplos**:
```
(1, 23.00, 2, "credit", "Uber", "2026-05-15", "whatsapp", "Uber 23", "msg_123", "2026-05-15T10:30:00")
(2, 50.00, 3, "vr", "Supermercado", "2026-05-14", "web", NULL, NULL, "2026-05-14T15:20:00")
```

---

### 4. messages (Log de mensagens WhatsApp)

```sql
CREATE TABLE IF NOT EXISTS messages (
  id INTEGER PRIMARY KEY,
  wa_message_id TEXT UNIQUE,
  direction TEXT,
  msg_type TEXT,
  content TEXT,
  media_path TEXT,
  received_at TEXT NOT NULL
);
```

**Propósito**: Auditoria de mensagens (inbound/outbound).

| Campo | Tipo | Restrição | Descrição |
|-------|------|-----------|-----------|
| `id` | INTEGER | PK, auto | ID da linha |
| `wa_message_id` | TEXT | UNIQUE | ID webhook (idempotência) |
| `direction` | TEXT | - | "in" ou "out" |
| `msg_type` | TEXT | - | "text", "image", "audio" |
| `content` | TEXT | - | Texto ou descrição |
| `media_path` | TEXT | - | Caminho local se há mídia (opt.) |
| `received_at` | TEXT | NOT NULL | Timestamp ISO |

**Notas**:
- Desacoplado de expenses — registra **toda** mensagem
- Permite auditoria: quem enviou, quando, o quê

**Exemplos**:
```
(1, "msg_123", "in", "text", "Uber 23", NULL, "2026-05-15T10:20:00")
(2, "msg_124", "out", "text", "Anotado: R$23 em transporte...", NULL, "2026-05-15T10:21:00")
(3, "msg_125", "in", "image", "Registre o gasto...", "/app/media/abc_receipt.jpg", "2026-05-15T10:25:00")
```

---

### 5. pending_expenses (Despesas parciais)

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

**Propósito**: Estado parcial aguardando `payment_method` (multi-turn conversation).

| Campo | Tipo | Restrição | Descrição |
|-------|------|-----------|-----------|
| `wa_jid` | TEXT | PK | JID do chat (apenas 1 pending por JID) |
| `amount` | REAL | NOT NULL | Valor em R$ |
| `category` | TEXT | NOT NULL | Categoria (string, pode não existir em categories ainda) |
| `description` | TEXT | - | Descrição |
| `occurred_at` | TEXT | - | Data ISO (opt.) |
| `raw_input` | TEXT | - | Texto original |
| `wa_message_id` | TEXT | - | ID webhook (opt.) |
| `created_at` | TEXT | NOT NULL | Timestamp ISO |

**Semântica**: PK é `wa_jid` — apenas 1 pending por JID. Se usuário enviar nova requisição antes de responder, sobrescreve.

**Exemplo**:
```
Usuário: "R$50 no mercado"
→ Salva: ("5511...@s.whatsapp.net", 50, "mercado", NULL, "2026-05-15", "R$50 no mercado", "msg_126", "2026-05-15T10:30:00")
→ Agente pergunta: "Crédito, VR ou VA?"

Usuário: "Crédito"
→ Carrega pending, chama complete_pending_expense(payment_method="credit")
→ INSERT em expenses com wa_message_id="msg_126"
→ DELETE de pending_expenses onde wa_jid=...
```

---

## Diagrama ER

```
┌─────────────────┐
│   categories    │
├─────────────────┤
│ id [PK]         │
│ name [UNIQUE]   │
│ monthly_limit   │
│ emoji           │
└────────┬────────┘
         │
         │ (1:N)
         │
         ├──────────────────┐
         │                  │
┌────────▼────────┐  ┌──────▼──────────────┐
│   expenses      │  │ pending_expenses    │
├─────────────────┤  ├─────────────────────┤
│ id [PK]         │  │ wa_jid [PK]         │
│ amount          │  │ amount              │
│ category_id [FK]│  │ category            │
│ payment_method  │  │ description         │
│ description     │  │ occurred_at         │
│ occurred_at     │  │ raw_input           │
│ source          │  │ wa_message_id       │
│ raw_input       │  │ created_at          │
│ wa_message_id   │  └─────────────────────┘
│ created_at      │
└─────────────────┘

┌────────────────────────────┐
│ payment_method_cycles      │
├────────────────────────────┤
│ method [PK]                │
│ limit_amount               │
│ cycle_start_date           │
│ cycle_end_date             │
│ created_at                 │
│ updated_at                 │
└────────────────────────────┘

┌────────────────────────┐
│ messages               │
├────────────────────────┤
│ id [PK]                │
│ wa_message_id [UNIQUE] │
│ direction              │
│ msg_type               │
│ content                │
│ media_path             │
│ received_at            │
└────────────────────────┘
```

---

## Operações principais (db.py)

### Categorias
- `upsert_category(name, monthly_limit, emoji)` — inserir ou atualizar
- `get_or_create_category(name)` — get ou criar com limit=0
- `list_categories()` — todas
- `update_category_limit(name, new_limit)` — atualizar limite

### Expenses
- `insert_expense(amount, category_name, payment_method, ...)` → int (id)
  - Detecta `IntegrityError` se `wa_message_id` duplicado (retorna existing)
- `get_expense(id)` → Row
- `update_expense(id, amount, category_name, ...)` → bool
- `delete_expense(id)` → bool
- `list_expenses_by_month(year_month, category, method)` → [Row]

### Ciclos
- `set_payment_method_cycle(method, limit_amount, cycle_end_date, cycle_start_date=None)` → dict
  - UPSERT em `payment_method_cycles`. No INSERT inicial, `cycle_start_date` recebe `today` se não vier no argumento. No `ON CONFLICT DO UPDATE`, apenas `limit_amount`, `cycle_end_date` e `updated_at` são reescritos — `cycle_start_date` é **preservado** intencionalmente (fix 2026-05-19) para não invalidar a janela do ciclo já em curso.
- `get_payment_method_cycle(method)` → dict | None
- `list_payment_method_cycles()` → [dict]
- `reset_expenses_by_method(method)` → int
  - Deleta `expenses` do meio dentro de `[cycle_start_date, cycle_end_date]` do ciclo atual. Retorna o número de linhas deletadas. Despesas fora da janela permanecem.

### Totalizações
- `month_summary(method)` → dict (remaining, limit, by_category, etc.)

---

## Concorrência

**SQLite WAL mode** (padrão moderno):
- 1 writer (FastAPI) bloqueia brevemente
- Múltiplos readers (admin panel) podem ler em paralelo
- Sem explicit locks no código — SQLite gerencia

**Em produção**:
- FastAPI é o único writer (via `db.py`)
- Admin panel lê via REST API (usa `get_conn()` também)
- Se admin panel quiser acesso direto ao DB, pode ler mas não escrever

**Timeouts**:
- Timeout padrão: 5 segundos (sqlite3 default)
- Não configurado explicitamente — usar defaults

---

## Inicialização

```python
# main.py:_startup():
db.init_schema()           # Cria schema SQL
db.ensure_default_cycles() # Cria 3 ciclos com limit=0

# Depois, via script:
python -m scripts.init_db  # Seed categorias + atualiza limites
```

---

## Backup e recuperação

**Arquivo**: `./budget.db` (bind-mounted)

**Backup simples**:
```bash
cp budget.db budget.db.bak
```

**Restauração**:
```bash
cp budget.db.bak budget.db
```

SQLite é um arquivo único — backup é trivial.

---

## Consultas úteis (debug)

```python
from budget_agent import db

# Listar categorias
for cat in db.list_categories():
    print(dict(cat))

# Listar despesas do mês
month = "2026-05"
for exp in db.list_expenses_by_month(month):
    print(dict(exp))

# Status do ciclo
summary = db.month_summary(method="credit")
print(summary)
```
