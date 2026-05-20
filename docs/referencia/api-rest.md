# Referência REST API

Todos os endpoints `GET /api/v1/*` com exemplos curl, payloads, e status codes.

**Base URL**: `http://localhost:8000/api/v1` (ou IP servidor)

**Auth**: Toda requisição requer header `X-Admin-Token: {ADMIN_API_TOKEN}`

## Expenses (Despesas)

### GET /expenses

Lista despesas com filtros opcionais.

**Parâmetros**:
- `month` (query, string, opt.) — YYYY-MM (default: mês atual)
- `category` (query, string, opt.) — Filtro por categoria
- `method` (query, string, opt.) — credit | vr | va

**Response** (200):
```json
{
  "year_month": "2026-05",
  "items": [
    {
      "id": 1,
      "amount": 23.00,
      "category": "transporte",
      "payment_method": "credit",
      "description": "Uber",
      "occurred_at": "2026-05-15",
      "source": "whatsapp",
      "created_at": "2026-05-15T10:30:00"
    }
  ]
}
```

**Exemplo curl**:
```bash
curl -H "X-Admin-Token: {token}" \
  "http://localhost:8000/api/v1/expenses?month=2026-05&category=transporte"
```

---

### GET /expenses/{id}

Detalhe de uma despesa.

**Response** (200):
```json
{
  "id": 1,
  "amount": 23.00,
  ...
}
```

**Status codes**: 200 OK, 404 Not Found, 401 Unauthorized

---

### POST /expenses

Cria nova despesa.

**Request body** (ExpenseCreate):
```json
{
  "amount": 50.00,
  "category": "mercado",
  "payment_method": "vr",
  "description": "Supermercado Zona Leste",
  "occurred_at": "2026-05-14"
}
```

**Response** (201):
```json
{
  "id": 2,
  "amount": 50.00,
  "category": "mercado",
  "payment_method": "vr",
  "description": "Supermercado Zona Leste",
  "occurred_at": "2026-05-14",
  "source": "web",
  "created_at": "2026-05-15T14:00:00"
}
```

**Exemplo curl**:
```bash
curl -X POST http://localhost:8000/api/v1/expenses \
  -H "X-Admin-Token: {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "amount": 50.00,
    "category": "mercado",
    "payment_method": "vr",
    "description": "Supermercado"
  }'
```

---

### PATCH /expenses/{id}

Atualiza despesa (campos opcionais).

**Request body** (ExpensePatch):
```json
{
  "amount": 55.00,
  "description": "Supermercado (atualizado)"
}
```

**Response** (200): Expense atualizada

**Status codes**: 200 OK, 404 Not Found, 401 Unauthorized

---

### DELETE /expenses/{id}

Deleta despesa.

**Response** (204): Sem conteúdo

**Status codes**: 204 No Content, 404 Not Found, 401 Unauthorized

**Exemplo curl**:
```bash
curl -X DELETE http://localhost:8000/api/v1/expenses/1 \
  -H "X-Admin-Token: {token}"
```

---

## Categories (Categorias)

### GET /categories

Lista todas as categorias.

**Response** (200):
```json
{
  "items": [
    {
      "id": 1,
      "name": "alimentacao",
      "monthly_limit": 600.00,
      "emoji": "🍽️"
    },
    {
      "id": 2,
      "name": "transporte",
      "monthly_limit": 300.00,
      "emoji": "🚗"
    }
  ]
}
```

---

### POST /categories

Cria categoria.

**Request body** (CategoryCreate):
```json
{
  "name": "viagens",
  "monthly_limit": 1000.00,
  "emoji": "✈️"
}
```

**Response** (201): Category criada

---

### PATCH /categories/{name}

Atualiza categoria (nome em URL é PK).

**Request body** (CategoryPatch):
```json
{
  "monthly_limit": 700.00,
  "emoji": "🍕"
}
```

**Response** (200): Category atualizada

**Exemplo curl**:
```bash
curl -X PATCH "http://localhost:8000/api/v1/categories/alimentacao" \
  -H "X-Admin-Token: {token}" \
  -H "Content-Type: application/json" \
  -d '{"monthly_limit": 700}'
```

---

## Budget (Orçamento)

### GET /budget

Resumo geral do orçamento (todos os métodos).

**Parâmetros**:
- `method` (query, string, opt.) — credit | vr | va (filtrar um método)

**Response** (200):
```json
{
  "total_limit": 3000.00,
  "spent": 150.00,
  "remaining": 2850.00,
  "days_left": 15,
  "days_left_note": "até 30/05",
  "daily_remaining": 190.00,
  "by_method": [
    {
      "method": "credit",
      "limit": 3000.00,
      "spent": 100.00,
      "remaining": 2900.00,
      "cycle_start_date": "2026-05-15",
      "cycle_end_date": "2026-06-14",
      "days_left": 15,
      "daily_remaining": 193.33,
      "status": "active"
    }
  ],
  "by_category": [
    {
      "category": "transporte",
      "limit": 300.00,
      "spent": 50.00,
      "remaining": 250.00
    }
  ]
}
```

**Exemplo curl**:
```bash
curl -H "X-Admin-Token: {token}" \
  "http://localhost:8000/api/v1/budget?method=credit"
```

---

## Payment Method Cycles (Ciclos)

### GET /payment-methods/cycles

Lista todos os ciclos (credit, vr, va).

**Response** (200):
```json
{
  "items": [
    {
      "method": "credit",
      "limit_amount": 3000.00,
      "cycle_start_date": "2026-05-15",
      "cycle_end_date": "2026-06-14",
      "created_at": "2026-05-15T10:00:00",
      "updated_at": "2026-05-15T10:00:00"
    }
  ]
}
```

---

### GET /payment-methods/cycles/{method}

Detalhe de um ciclo.

**Response** (200): PaymentMethodCycle

**Status codes**: 200 OK, 404 Not Found, 401 Unauthorized

---

### PUT /payment-methods/cycles/{method}

Atualiza `limit_amount` e `cycle_end_date` de um ciclo existente. **`cycle_start_date` é preservado** — só é definido como `today` no INSERT inicial (criado por `ensure_default_cycles()` ou primeira chamada). UPDATEs subsequentes não rebobinam o início.

**Request body** (PaymentCycleBody):
```json
{
  "limit_amount": 4000.00,
  "cycle_end_date": "2026-07-15"
}
```

**Response** (200): Cycle atualizado (com `cycle_start_date` inalterado).

!!! warning "Janela do ciclo é estável"
    `GET /budget?method=...` agrega despesas no intervalo `[cycle_start_date, cycle_end_date]`. Como o `start` agora persiste, editar limite ou data-fim **não** descarta despesas anteriores que já caíam dentro do ciclo. Antes do fix de 2026-05-19, cada PUT reescrevia `cycle_start_date = today`, zerando a barra "Gasto no ciclo" no admin embora as despesas continuassem em `GET /expenses`.

**Exemplo curl**:
```bash
curl -X PUT "http://localhost:8000/api/v1/payment-methods/cycles/credit" \
  -H "X-Admin-Token: {token}" \
  -H "Content-Type: application/json" \
  -d '{
    "limit_amount": 4000,
    "cycle_end_date": "2026-07-15"
  }'
```

---

### POST /payment-methods/{method}/reset

Deleta lançamentos do método dentro da janela `[cycle_start_date, cycle_end_date]` do ciclo atual (reset do ciclo). Despesas fora dessa janela permanecem.

**Response** (200):
```json
{
  "method": "credit",
  "deleted": 5
}
```

**Status codes**: 200 OK, 401 Unauthorized

---

## Status Codes Globais

| Code | Significado |
|------|-----------|
| 200 | OK |
| 201 | Created (POST bem-sucedido) |
| 204 | No Content (DELETE bem-sucedido) |
| 400 | Bad Request (validação falhou) |
| 401 | Unauthorized (X-Admin-Token inválido) |
| 404 | Not Found (recurso não existe) |
| 500 | Internal Server Error |

---

## Autenticação

Toda requisição requer:
```
X-Admin-Token: {ADMIN_API_TOKEN}
```

Se faltar ou inválido: 401 Unauthorized

---

## Exemplos completos

### Criar e deletar despesa

```bash
# Criar
RESP=$(curl -X POST http://localhost:8000/api/v1/expenses \
  -H "X-Admin-Token: token123" \
  -H "Content-Type: application/json" \
  -d '{"amount": 100, "category": "outros", "payment_method": "credit", "description": "teste"}')

ID=$(echo $RESP | jq '.id')

# Deletar
curl -X DELETE "http://localhost:8000/api/v1/expenses/$ID" \
  -H "X-Admin-Token: token123"
```

### Listar e filtrar

```bash
# Tudo de maio
curl -H "X-Admin-Token: token123" \
  "http://localhost:8000/api/v1/expenses?month=2026-05"

# Apenas transporte em maio
curl -H "X-Admin-Token: token123" \
  "http://localhost:8000/api/v1/expenses?month=2026-05&category=transporte&method=credit"
```

### Atualizar ciclo

```bash
curl -X PUT "http://localhost:8000/api/v1/payment-methods/cycles/vr" \
  -H "X-Admin-Token: token123" \
  -H "Content-Type: application/json" \
  -d '{"limit_amount": 500, "cycle_end_date": "2026-05-31"}'
```
