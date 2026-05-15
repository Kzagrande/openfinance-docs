# API Client

Cliente HTTP para consumir REST API do backend (`/api/v1/*`).

## Helper genérico (`lib/api.ts`)

```typescript
const BASE = process.env.NEXT_PUBLIC_AGENT_API ?? "http://localhost:8000";
const TOKEN = process.env.NEXT_PUBLIC_ADMIN_TOKEN ?? "";

class ApiError extends Error {
  status: number;
  constructor(status: number, message: string) {
    super(message);
    this.status = status;
  }
}

async function apiFetch<T>(path: string, init?: RequestInit): Promise<T> {
  const res = await fetch(`${BASE}/api/v1${path}`, {
    ...init,
    headers: {
      "Content-Type": "application/json",
      "X-Admin-Token": TOKEN,
      ...(init?.headers ?? {}),
    },
    cache: "no-store",
  });
  
  if (res.status === 204) return undefined as T;
  
  const text = await res.text();
  const data = text ? JSON.parse(text) : null;
  
  if (!res.ok) {
    const detail = data?.detail ?? res.statusText;
    throw new ApiError(res.status, typeof detail === "string" ? detail : JSON.stringify(detail));
  }
  
  return data as T;
}
```

**Features**:
- Prepend BASE URL
- Injetar X-Admin-Token automaticamente
- `cache: "no-store"` — sempre dados frescos
- Parse JSON + erro handling
- ApiError customizado (status + message)

## Funções de API

### Budget

```typescript
export function getBudgetGeneral(): Promise<BudgetGeneralSummary> {
  return apiFetch<BudgetGeneralSummary>(`/budget`);
}

export function getBudgetByMethod(method: PaymentMethod): Promise<BudgetMethodSummary> {
  return apiFetch<BudgetMethodSummary>(`/budget?method=${encodeURIComponent(method)}`);
}
```

**GET /budget** — Resumo geral (todos os métodos agregados)
**GET /budget?method={method}** — Resumo de um método específico

### Despesas

```typescript
export function listExpenses(
  month?: string,
  category?: string,
  method?: PaymentMethod,
): Promise<ExpensesPage> {
  const params = new URLSearchParams();
  if (month) params.set("month", month);
  if (category) params.set("category", category);
  if (method) params.set("method", method);
  const qs = params.toString() ? `?${params.toString()}` : "";
  return apiFetch<ExpensesPage>(`/expenses${qs}`);
}

export function createExpense(body: ExpenseInput): Promise<Expense> {
  return apiFetch<Expense>("/expenses", {
    method: "POST",
    body: JSON.stringify(body),
  });
}

export function updateExpense(id: number, body: ExpenseInput): Promise<Expense> {
  return apiFetch<Expense>(`/expenses/${id}`, {
    method: "PATCH",
    body: JSON.stringify(body),
  });
}

export function deleteExpense(id: number): Promise<void> {
  return apiFetch<void>(`/expenses/${id}`, {
    method: "DELETE",
  });
}
```

**GET /expenses** — Listar (com filtros month/category/method)
**GET /expenses/{id}** — Detalhe
**POST /expenses** — Criar (201)
**PATCH /expenses/{id}** — Atualizar (200)
**DELETE /expenses/{id}** — Deletar (204)

### Categorias

```typescript
export function listCategories(): Promise<CategoriesPage> {
  return apiFetch<CategoriesPage>("/categories");
}

export function createCategory(body: CategoryInput): Promise<{ id: number; ... }> {
  return apiFetch<...>("/categories", {
    method: "POST",
    body: JSON.stringify(body),
  });
}

export function patchCategory(name: string, body: CategoryPatch): Promise<Category> {
  return apiFetch<Category>(`/categories/${encodeURIComponent(name)}`, {
    method: "PATCH",
    body: JSON.stringify(body),
  });
}
```

**GET /categories** — Listar todas
**POST /categories** — Criar (201)
**PATCH /categories/{name}** — Atualizar (200)

### Payment Methods / Ciclos

```typescript
export function listPaymentMethodCycles(): Promise<PaymentMethodCyclesPage> {
  return apiFetch<PaymentMethodCyclesPage>("/payment-methods/cycles");
}

export function getPaymentMethodCycle(method: PaymentMethod): Promise<PaymentMethodCycle> {
  return apiFetch<PaymentMethodCycle>(
    `/payment-methods/cycles/${encodeURIComponent(method)}`,
  );
}

export function setPaymentMethodCycle(
  method: PaymentMethod,
  body: { limit_amount: number; cycle_end_date: string },
): Promise<PaymentMethodCycle> {
  return apiFetch<PaymentMethodCycle>(
    `/payment-methods/cycles/${encodeURIComponent(method)}`,
    {
      method: "PUT",
      body: JSON.stringify(body),
    },
  );
}

export function resetPaymentMethod(
  method: PaymentMethod,
): Promise<{ method: PaymentMethod; deleted: number }> {
  return apiFetch<...>(
    `/payment-methods/${encodeURIComponent(method)}/reset`,
    { method: "POST" },
  );
}
```

**GET /payment-methods/cycles** — Listar todos os ciclos
**GET /payment-methods/cycles/{method}** — Detalhe
**PUT /payment-methods/cycles/{method}** — Atualizar (200)
**POST /payment-methods/{method}/reset** — Reset (200)

## Tipos (`lib/types.ts`)

```typescript
export type PaymentMethod = "credit" | "vr" | "va";

export interface Expense {
  id: number;
  amount: number;
  category: string;
  payment_method: PaymentMethod;
  description: string | null;
  occurred_at: string;
  source: string | null;
  created_at: string;
}

export interface ExpenseInput {
  amount: number;
  category: string;
  payment_method: PaymentMethod;
  description?: string;
  occurred_at?: string;
}

export interface Category {
  id: number;
  name: string;
  monthly_limit: number;
  emoji: string | null;
}

export interface CategoryInput {
  name: string;
  monthly_limit: number;
  emoji?: string | null;
}

export interface BudgetCategory {
  category: string;
  limit: number;
  spent: number;
  remaining: number;
}

export interface BudgetMethod {
  method: PaymentMethod;
  limit: number;
  spent: number;
  remaining: number;
  cycle_start_date: string;
  cycle_end_date: string;
  days_left: number;
  daily_remaining: number;
  status: "active" | "closed";
}

export interface BudgetGeneralSummary {
  total_limit: number;
  spent: number;
  remaining: number;
  days_left: number;
  days_left_note: string;
  daily_remaining: number;
  by_method: BudgetMethod[];
  by_category: BudgetCategory[];
}

export interface BudgetMethodSummary {
  method: PaymentMethod;
  limit: number;
  spent: number;
  remaining: number;
  cycle_start_date: string | null;
  cycle_end_date: string | null;
  days_left: number;
  daily_remaining: number;
  status: "active" | "closed";
  by_category: BudgetCategory[];
}

export interface PaymentMethodCycle {
  method: PaymentMethod;
  limit_amount: number;
  cycle_start_date: string;
  cycle_end_date: string;
  created_at: string;
  updated_at: string;
}

// Page wrappers
export interface ExpensesPage {
  year_month: string;
  items: Expense[];
}

export interface CategoriesPage {
  items: Category[];
}

export interface PaymentMethodCyclesPage {
  items: PaymentMethodCycle[];
}
```

## Tratamento de erros

```typescript
try {
  const expense = await createExpense({ amount: 50, category: "food", ... });
} catch (error) {
  if (error instanceof ApiError) {
    if (error.status === 401) {
      // Token inválido
      toast.error("Token expirou. Reconfigure.");
    } else if (error.status === 404) {
      toast.error("Recurso não encontrado.");
    } else {
      toast.error(`Erro ${error.status}: ${error.message}`);
    }
  }
}
```

## Constants

```typescript
// lib/format.ts
export const PAYMENT_METHODS: PaymentMethod[] = ["credit", "vr", "va"];
export const PAYMENT_METHOD_LABELS: Record<PaymentMethod, string> = {
  credit: "Crédito",
  vr: "VR",
  va: "VA",
};
```

## Padrão de uso em componentes

```typescript
"use client";
import { useEffect, useState } from "react";
import { listExpenses, type Expense } from "@/lib/api";
import { toast } from "sonner";

export function ExpenseList() {
  const [expenses, setExpenses] = useState<Expense[]>([]);
  const [isLoading, setIsLoading] = useState(true);
  
  useEffect(() => {
    const load = async () => {
      try {
        const data = await listExpenses();
        setExpenses(data.items);
      } catch (error) {
        toast.error("Erro ao carregar despesas");
      } finally {
        setIsLoading(false);
      }
    };
    load();
  }, []);
  
  if (isLoading) return <div>Carregando...</div>;
  
  return (
    <table>
      <tbody>
        {expenses.map(exp => (
          <tr key={exp.id}>
            <td>{exp.description}</td>
            <td>{brl(exp.amount)}</td>
          </tr>
        ))}
      </tbody>
    </table>
  );
}
```

## Autenticação

X-Admin-Token é injetado automaticamente em toda requisição via `apiFetch()`:

```typescript
headers: {
  "X-Admin-Token": TOKEN,  // process.env.NEXT_PUBLIC_ADMIN_TOKEN
  ...
}
```

Token é baked na build Next.js — se mudar `.env`, é necessário rebuildar.
