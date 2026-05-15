# Estilo e Tema

Tailwind CSS 4 com design tokens OKLch e dark mode via next-themes.

## Globals CSS (`app/globals.css`)

```css
@import "tailwindcss";
@import "tw-animate-css";
@import "shadcn/tailwind.css";

@custom-variant dark (&:is(.dark *));

@theme inline {
  --color-primary: var(--primary);
  --color-chart-1: var(--chart-1);
  --color-chart-2: var(--chart-2);
  --color-chart-3: var(--chart-3);
}

:root {
  --primary: oklch(0.62 0.16 158);
  --chart-1: oklch(0.62 0.16 158);
  --chart-2: oklch(0.7 0.14 200);
  --chart-3: oklch(0.78 0.16 75);
  --success: oklch(0.62 0.16 158);
  --warning: oklch(0.78 0.16 75);
  --destructive: oklch(0.58 0.22 27);
}

.dark {
  --primary: oklch(0.75 0.15 158);
  --background: oklch(0.20 0.01 150);
}
```

## Design Tokens

| Token | Light | Uso |
|-------|-------|-----|
| `--primary` | 0.62 0.16 158 (azul) | Botões, links |
| `--chart-1` | 0.62 0.16 158 (azul) | Crédito |
| `--chart-2` | 0.7 0.14 200 (ciano) | VR |
| `--chart-3` | 0.78 0.16 75 (amarelo) | VA |
| `--success` | verde | Sucesso |
| `--warning` | amarelo | Alertas |
| `--destructive` | vermelho | Delete |

OKLch: `oklch(L C H)` onde L=lightness, C=chroma, H=hue.

## Dark Mode (`next-themes`)

```typescript
<ThemeProvider attribute="class" defaultTheme="system" enableSystem>
  {children}
</ThemeProvider>
```

Toggle:
```typescript
const { theme, setTheme } = useTheme();
setTheme(theme === "dark" ? "light" : "dark");
```

## Tailwind Utilities

```html
<div className="flex items-center justify-between gap-4">
  <p className="text-sm text-muted-foreground">
  <div className="bg-card border border-border rounded-lg p-4">
  <button className="px-4 py-2 bg-primary text-primary-foreground">
  <div className="dark:bg-slate-900 dark:text-white">
```

## BRL Formatting

```typescript
export function brl(value: number): string {
  return value.toLocaleString('pt-BR', {
    style: 'currency',
    currency: 'BRL',
  });
}

// Exemplo: 1234.56 → "R$ 1.234,56"
```

## Componentes estilizados

Button, Input, Card, Badge — todos via shadcn + Tailwind.

Exemplo:
```typescript
<Card className="border border-border p-4 hover:shadow-md">
  <h3 className="font-semibold text-foreground">{title}</h3>
  <p className="text-primary font-bold">{brl(amount)}</p>
</Card>
```
