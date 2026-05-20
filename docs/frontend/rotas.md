# Rotas

Estrutura de navegação Next.js 16 App Router.

## Arvore de rotas

```
app/
├── layout.tsx              # Root (Providers, ThemeProvider, Toaster)
├── page.tsx                # / (Dashboard)
├── expenses/
│   └── page.tsx            # /expenses
├── categories/
│   └── page.tsx            # /categories
└── settings/
    └── page.tsx            # /settings
```

## 1. Root Layout (`app/layout.tsx`)

```typescript
export default function RootLayout({ children }: { children: React.ReactNode }) {
  return (
    <html lang="pt-BR" suppressHydrationWarning>
      <body>
        <ThemeProvider attribute="class" defaultTheme="system" enableSystem>
          <AppShell>
            {children}
          </AppShell>
          <Toaster richColors position="top-right" />
        </ThemeProvider>
      </body>
    </html>
  );
}
```

- **ThemeProvider**: next-themes (light/dark mode)
- **AppShell**: Layout principal (sidebar + main)
- **Toaster**: Sonner notifications

## 2. Dashboard (`app/page.tsx`)

**Rota**: `/` (Server Component)

```typescript
export default async function DashboardPage() {
  const [general, budgets] = await Promise.all([
    getBudgetGeneral(),
    getBudgetByMethod(...),  // para cada método
  ]);
  
  return (
    <DashboardTabs
      general={general}
      byMethod={budgets}
      categoriesMap={categoriesMap}
    />
  );
}
```

**Conteúdo**:
- Resumo geral (total, spent, remaining)
- Abas: General, Credit, VR, VA
- Breakdown por categoria
- Progress bars

**Fallback**: Error card se API falhar

## 3. Despesas (`app/expenses/page.tsx`)

**Rota**: `/expenses` (Client Component)

Estado local:
- `month` — filtro por mês (default: atual)
- `category` — filtro por categoria
- `method` — filtro por payment method
- `expenses` — lista de lançamentos
- `isLoading` — carregamento
- `editingId` — ID selecionado para edição

Ações:
- **Criar**: ExpenseForm modal (POST)
- **Editar**: ExpenseForm modal (PATCH)
- **Deletar**: Confirmar + DELETE (204)

**Componentes**:
- PageHeader (título + botão Create)
- Table (filtros + rows)
- ExpenseForm dialog
- Toasts (sucesso/erro)

## 4. Categorias (`app/categories/page.tsx`)

**Rota**: `/categories` (Client Component)

Funcionalidades:
- Listar todas as categorias
- Editar `monthly_limit` de cada uma
- Criar nova categoria
- Exibir emoji + nome

Estado local:
- `categories` — lista
- `isLoading`
- `editing` — categoria em edição

Ações:
- **Editar limite**: Inline input + PATCH
- **Criar**: Dialog form (POST)

## 5. Settings (`app/settings/page.tsx`)

**Rota**: `/settings` (Client Component)

Configuração de ciclos de pagamento:

Funcionalidades:
- Listar 3 métodos (credit, vr, va)
- Editar `limit_amount` e `cycle_end_date`
- Reset (DELETE todos lançamentos, recalcular ciclo)

Campos por método:
- `limit_amount` — Limite em R$
- `cycle_start_date` — Início (readonly, definido no primeiro INSERT e preservado em todos os UPDATEs subsequentes)
- `cycle_end_date` — Fim (editável)
- Status — active/closed

Ações:
- **Save**: PUT `/payment-methods/cycles/{method}` (atualiza apenas `limit_amount` e `cycle_end_date`)
- **Reset**: POST `/payment-methods/{method}/reset`

!!! note "Por que `cycle_start_date` é readonly"
    O backend nunca reescreve `cycle_start_date` em UPDATE. Editar o limite ou a data-fim **preserva** o início, então a barra "Gasto no ciclo" no Dashboard continua refletindo todas as despesas já lançadas dentro da janela. Sem essa garantia, qualquer Save aqui zerava o agregado de gasto exibido no admin (fix 2026-05-19).

!!! warning "Reset é destrutivo"
    Reset apaga os lançamentos do método dentro da janela `[cycle_start_date, cycle_end_date]`. Despesas fora dessa janela permanecem intactas.

## Sidebar Navigation

**Componente**: `components/sidebar.tsx` (Client Component)

Links:
```
Dashboard    (/)
Despesas     (/expenses)
Categorias   (/categories)
Settings     (/settings)
```

Ativo (underline) baseado em `usePathname()`.

## PageHeader

**Componente**: `components/page-header.tsx`

Props:
```typescript
{
  title: string;
  description?: string;
  action?: React.ReactNode;  // botão Create, etc.
}
```

Uso em `/expenses`, `/categories`, `/settings`.

## Error Boundaries

Dashboard tem error boundary customizado:
```typescript
return (
  <Card className="border-destructive/30 bg-destructive/5">
    <CardContent>
      <ServerOff className="..." />
      <div>
        <p>Nao consegui buscar o resumo...</p>
        <pre>{String(error)}</pre>
      </div>
    </CardContent>
  </Card>
);
```

Outras páginas usam try/catch + toast de erro.

## Metadata

Root layout:
```typescript
export const metadata: Metadata = {
  title: "OpenFinance Admin",
  description: "Painel de controle de gastos.",
};
```

Páginas derivam title automaticamente (Next.js).

## Navegacao programática

Usando `useRouter()`:
```typescript
const router = useRouter();
router.push('/expenses');
router.refresh();  // Revalidate data
```

## Revalidacao de dados

Server Components: `revalidateTag()` após mutations
```typescript
revalidateTag('expenses');  // Revalida GET /expenses
```

Client Components: `router.refresh()` após POST/PATCH/DELETE.
