# Componentes

Visão geral dos componentes custom e shadcn/ui.

## Componentes Custom

### AppShell (`components/app-shell.tsx`)

Layout principal: Sidebar + conteúdo.

```typescript
export function AppShell({ children }: { children: React.ReactNode }) {
  return (
    <div className="flex h-screen">
      <Sidebar />
      <main className="flex-1 overflow-auto">
        {children}
      </main>
    </div>
  );
}
```

### Sidebar (`components/sidebar.tsx`)

Navegação vertical (Client Component).

```typescript
"use client";
export function Sidebar() {
  const pathname = usePathname();
  return (
    <nav className="w-64 bg-sidebar border-r">
      <NavLink href="/" label="Dashboard" active={pathname === "/"} />
      <NavLink href="/expenses" label="Despesas" active={pathname.startsWith("/expenses")} />
      <NavLink href="/categories" label="Categorias" active={pathname.startsWith("/categories")} />
      <NavLink href="/settings" label="Settings" active={pathname.startsWith("/settings")} />
      <ThemeToggle />
    </nav>
  );
}
```

### PageHeader (`components/page-header.tsx`)

Cabeçalho de página com título + ação.

```typescript
export function PageHeader({
  title,
  description,
  action,
}: {
  title: string;
  description?: string;
  action?: React.ReactNode;
}) {
  return (
    <div className="flex items-center justify-between mb-6">
      <div>
        <h1 className="text-2xl font-bold">{title}</h1>
        {description && <p className="text-muted-foreground">{description}</p>}
      </div>
      {action && <div>{action}</div>}
    </div>
  );
}
```

Uso:
```typescript
<PageHeader
  title="Despesas"
  description="Gerenciamento de lançamentos"
  action={<Button onClick={() => setOpen(true)}>Criar</Button>}
/>
```

### DashboardTabs (`components/dashboard-tabs.tsx`)

Abas de resumo orçamentário (Client Component).

```typescript
"use client";
export function DashboardTabs({ general, byMethod, categoriesMap }) {
  const [tab, setTab] = useState("general");
  
  return (
    <Tabs value={tab} onValueChange={setTab}>
      <TabsList>
        <TabsTrigger value="general">Geral</TabsTrigger>
        {PAYMENT_METHODS.map(m => (
          <TabsTrigger key={m} value={m}>{m}</TabsTrigger>
        ))}
      </TabsList>
      
      <TabsContent value="general">
        <GeneralPanel data={general} />
      </TabsContent>
      
      {PAYMENT_METHODS.map(m => (
        <TabsContent key={m} value={m}>
          <MethodPanel method={m} data={byMethod[m]} />
        </TabsContent>
      ))}
    </Tabs>
  );
}
```

**Abas**: General, Credit, VR, VA

**Conteúdo**:
- Limit, Spent, Remaining
- Days left, Daily remaining
- By category breakdown
- Progress bars

### ExpenseForm (`components/expense-form.tsx`)

Form para criar/editar despesa (Client Component).

```typescript
"use client";
export function ExpenseForm({
  expense,
  onSubmit,
  isLoading,
}: {
  expense?: Expense;
  onSubmit: (data: ExpenseInput) => Promise<void>;
  isLoading: boolean;
}) {
  const [form, setForm] = useState<ExpenseInput>(expense ?? {});
  
  return (
    <form onSubmit={async (e) => {
      e.preventDefault();
      await onSubmit(form);
    }}>
      <div className="space-y-4">
        <div>
          <Label>Valor (R$)</Label>
          <Input
            type="number"
            step="0.01"
            value={form.amount}
            onChange={(e) => setForm({ ...form, amount: parseFloat(e.target.value) })}
          />
        </div>
        
        <div>
          <Label>Categoria</Label>
          <Select value={form.category} onValueChange={(v) => setForm({ ...form, category: v })}>
            <SelectTrigger />
            <SelectContent>
              {/* render categories */}
            </SelectContent>
          </Select>
        </div>
        
        <div>
          <Label>Meio de pagamento</Label>
          <Select value={form.payment_method} onValueChange={(v) => setForm({ ...form, payment_method: v })}>
            <SelectTrigger />
            <SelectContent>
              <SelectItem value="credit">Crédito</SelectItem>
              <SelectItem value="vr">VR</SelectItem>
              <SelectItem value="va">VA</SelectItem>
            </SelectContent>
          </Select>
        </div>
        
        <div>
          <Label>Descrição</Label>
          <Input
            value={form.description}
            onChange={(e) => setForm({ ...form, description: e.target.value })}
          />
        </div>
        
        <div>
          <Label>Data</Label>
          <Input
            type="date"
            value={form.occurred_at}
            onChange={(e) => setForm({ ...form, occurred_at: e.target.value })}
          />
        </div>
      </div>
      
      <Button type="submit" disabled={isLoading}>
        {isLoading ? "Salvando..." : "Salvar"}
      </Button>
    </form>
  );
}
```

### PaymentMethodBadge (`components/payment-method-badge.tsx`)

Badge colorido por método.

```typescript
export function PaymentMethodBadge({ method }: { method: PaymentMethod }) {
  const colors = {
    credit: "bg-chart-1 text-white",
    vr: "bg-chart-2 text-white",
    va: "bg-chart-3 text-white",
  };
  
  const labels = {
    credit: "Crédito",
    vr: "VR",
    va: "VA",
  };
  
  return <Badge className={colors[method]}>{labels[method]}</Badge>;
}
```

### ThemeToggle (`components/theme-toggle.tsx`)

Toggle light/dark mode (Client Component).

```typescript
"use client";
export function ThemeToggle() {
  const { theme, setTheme } = useTheme();
  
  return (
    <Button
      variant="ghost"
      size="icon"
      onClick={() => setTheme(theme === "dark" ? "light" : "dark")}
    >
      {theme === "dark" ? <Sun /> : <Moon />}
    </Button>
  );
}
```

## Componentes shadcn/ui

Primitivos reutilizáveis da biblioteca shadcn/ui:

| Componente | Uso |
|-----------|-----|
| `Button` | Botões (Create, Save, Delete, etc.) |
| `Input` | Campos texto (Valor, Descrição, Data) |
| `Label` | Labels de form |
| `Select` | Dropdowns (Categoria, Método) |
| `Dialog` | Modais (ExpenseForm, Confirmação) |
| `Tabs` | Abas (Dashboard) |
| `Table` | Tabela de despesas (header, body, células) |
| `Card` | Cartões (Summaries, Error states) |
| `Badge` | Badges (PaymentMethod, Status) |
| `Progress` | Barras de progresso (Budget usado %) |
| `Sonner.Toaster` | Toast notifications (Sucesso/erro) |

Todos em `components/ui/` — shadcn boilerplate.

## Padrão de uso

### Client Component com form

```typescript
"use client";
import { useState } from "react";
import { createExpense } from "@/lib/api";
import { ExpenseForm } from "@/components/expense-form";
import { toast } from "sonner";

export default function ExpensesPage() {
  const [isOpen, setIsOpen] = useState(false);
  const [isLoading, setIsLoading] = useState(false);
  
  const handleSubmit = async (data: ExpenseInput) => {
    try {
      setIsLoading(true);
      await createExpense(data);
      setIsOpen(false);
      toast.success("Despesa criada!");
    } catch (error) {
      toast.error("Erro ao criar");
    } finally {
      setIsLoading(false);
    }
  };
  
  return (
    <>
      <PageHeader
        title="Despesas"
        action={<Button onClick={() => setIsOpen(true)}>Criar</Button>}
      />
      
      <Dialog open={isOpen} onOpenChange={setIsOpen}>
        <DialogContent>
          <ExpenseForm onSubmit={handleSubmit} isLoading={isLoading} />
        </DialogContent>
      </Dialog>
      
      {/* Table, etc. */}
    </>
  );
}
```

## Estrutura de pastas

```
components/
├── ui/                      # shadcn (não editar direto)
│   ├── button.tsx
│   ├── input.tsx
│   ├── dialog.tsx
│   └── ... (10+ mais)
├── app-shell.tsx            # Custom
├── sidebar.tsx
├── page-header.tsx
├── dashboard-tabs.tsx
├── expense-form.tsx
├── payment-method-badge.tsx
├── theme-provider.tsx
└── theme-toggle.tsx
```
