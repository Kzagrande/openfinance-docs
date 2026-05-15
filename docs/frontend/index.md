# Frontend

Admin panel em Next.js 16 que oferece interface web para CRUD de despesas, categorias e configuração de ciclos de pagamento.

## Visão geral

```
Aplicação: openfinance-admin (Next.js 16)
Porta: 3000
Stack: React 19, TypeScript 5, Tailwind CSS 4, shadcn/ui, plain fetch
Auth: X-Admin-Token (header)
API Backend: http://localhost:8000/api/v1/*
```

## Arquitetura

### App Router (Next.js 16)

Rotas em `app/`:
- `page.tsx` — Dashboard (GET /budget)
- `expenses/page.tsx` — Listagem + CRUD despesas
- `categories/page.tsx` — Gerenciamento categorias
- `settings/page.tsx` — Ciclos de pagamento
- `layout.tsx` — Root layout (Providers, ThemeProvider, Toaster)

### Server Components + Client Components

- **Server Components**: `app/page.tsx` (data fetching estático)
- **Client Components**: Tudo que é interativo (`"use client"`)

### Data fetching

- Sem TanStack Query, sem SWR — plain `fetch()` + React hooks
- Helper `apiFetch<T>()` em `lib/api.ts` injeta X-Admin-Token + BASE URL
- `cache: "no-store"` — sempre dados frescos
- Erro handling em componentes (try/catch, ErrorBoundary)

## Páginas principais

### 1. Dashboard (`app/page.tsx`)

Visão geral do orçamento:
- Resumo geral: total limit, spent, remaining, daily remaining
- Abas: General + por payment method (credit, vr, va)
- Breakdown por categoria + progress bars

**Data**: `getBudgetGeneral()` + `getBudgetByMethod()` para cada método

### 2. Despesas (`app/expenses/page.tsx`)

CRUD de lançamentos:
- Tabela filtrada por mês/categoria/método
- Botões: Create, Edit, Delete
- Modais para form (ExpenseForm component)

**Dados**: `listExpenses()`, `createExpense()`, `updateExpense()`, `deleteExpense()`

### 3. Categorias (`app/categories/page.tsx`)

Gerenciamento de categorias:
- Listar todas
- Editar limite mensal
- Criar nova categoria

**Dados**: `listCategories()`, `patchCategory()`

### 4. Settings (`app/settings/page.tsx`)

Configuração de ciclos:
- Listar credit/vr/va
- Editar limite + data fim
- Reset (apagar todos lançamentos do método)

**Dados**: `listPaymentMethodCycles()`, `setPaymentMethodCycle()`, `resetPaymentMethod()`

## Componentes reutilizáveis

### Custom

- **AppShell** — layout principal (sidebar + main content)
- **Sidebar** — navegação rail
- **PageHeader** — título + ações da página
- **DashboardTabs** — abas (General, Credit, VR, VA)
- **ExpenseForm** — form para criar/editar despesa
- **PaymentMethodBadge** — badge colorido por método

### shadcn/ui

- Button, Input, Label
- Select, Dialog, Tabs, Table
- Card, Badge, Progress
- Sonner (toast)

## Estilo e tema

### Tailwind CSS 4

- Utility-first + design tokens inline (`@theme` directive)
- Cores OKLch: primary (azul), chart-1..5 (por método), success, warning, destructive
- Dark mode via `next-themes` (enableSystem)

### Variáveis CSS (globals.css)

```css
:root {
  --primary: oklch(0.62 0.16 158);        /* Azul */
  --chart-1: oklch(0.62 0.16 158);        /* Credit (azul) */
  --chart-2: oklch(0.7 0.14 200);         /* VR (ciano) */
  --chart-3: oklch(0.78 0.16 75);         /* VA (amarelo) */
  --success: oklch(0.62 0.16 158);
  --warning: oklch(0.78 0.16 75);
  --destructive: oklch(0.58 0.22 27);     /* Vermelho */
}
```

### BRL formatting

`lib/format.ts`:
```typescript
export function brl(value: number): string {
  return value.toLocaleString('pt-BR', {
    style: 'currency',
    currency: 'BRL',
  });
}
```

## Tipos TypeScript (lib/types.ts)

```typescript
type PaymentMethod = "credit" | "vr" | "va";

interface Expense {
  id: number;
  amount: number;
  category: string;
  payment_method: PaymentMethod;
  description: string | null;
  occurred_at: string;
  source: string | null;
  created_at: string;
}

interface BudgetGeneralSummary {
  total_limit: number;
  spent: number;
  remaining: number;
  days_left: number;
  daily_remaining: number;
  by_method: BudgetMethod[];
  by_category: BudgetCategory[];
}
```

## API Client (lib/api.ts)

```typescript
const BASE = process.env.NEXT_PUBLIC_AGENT_API ?? "http://localhost:8000";
const TOKEN = process.env.NEXT_PUBLIC_ADMIN_TOKEN ?? "";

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
}
```

## Variáveis de ambiente

Build-time (baked na build Next.js):

| Var | Default | Descrição |
|-----|---------|-----------|
| `NEXT_PUBLIC_AGENT_API` | `http://localhost:8000` | URL do backend |
| `NEXT_PUBLIC_ADMIN_TOKEN` | `""` | Token admin |

## Dev local

```bash
cd openfinance-admin
npm install
npm run dev
```

Pré-requisitos:
- Backend em `http://localhost:8000`
- `.env.local` com variáveis

## Próximas páginas

- **[rotas.md](rotas.md)** — Detalhe de cada rota
- **[componentes.md](componentes.md)** — Custom + shadcn/ui
- **[api-client.md](api-client.md)** — lib/api.ts + tipos
- **[estilo.md](estilo.md)** — Tailwind + tema
