# Stack Técnico

Visão consolidada das tecnologias em cada camada do OpenFinance.

## Por Serviço

| Serviço | Stack | Versão | Função |
|---------|-------|--------|--------|
| **budget-agent** | Python | 3.11 | FastAPI webhook + Gemini agent |
| **admin-panel** | Next.js | 16.2.6 | Dashboard admin (CRUD despesas) |
| **evolution-api** | Node.js | latest | WhatsApp gateway (Baileys) |
| **evolution-postgres** | PostgreSQL | 16-alpine | Estado da sessão Evolution |
| **cloudflared** | Cloudflare | latest | Tunnel HTTPS (webhook público) |

## Backend (Python 3.11)

### Frameworks e libs
- **FastAPI** — framework web async, CORS middleware, dependency injection
- **Uvicorn** — ASGI server na porta 8000
- **google-genai** ≥ 0.3.0 — SDK Gemini (models.generate_content, tool-use)
- **httpx** — cliente async para Evolution API (sendText, getBase64FromMediaMessage)
- **python-dotenv** — carregamento de `.env`
- **requests** — cliente HTTP síncrono (compatibilidade)

### Persistência
- **SQLite 3** — banco de dados `budget.db` (bind-mounted no container)
- Mode **WAL** (Write-Ahead Logging) — padrão moderno, permite leituras paralelas
- Acesso via `sqlite3` nativo (sem ORM) com `Row` factory

### Estrutura
```
budget_agent/
├── main.py          # FastAPI app, webhook handler
├── agent.py         # Loop Gemini (max 6 iterações)
├── prompts.py       # System prompt PT-BR + TOOLS schemas (formato Anthropic)
├── tools.py         # Implementações das ferramentas (register_expense, etc.)
├── whatsapp.py      # Evolution API client + echo cache
├── db.py            # Layer de persistência (singleton connection)
├── api.py           # REST endpoints /api/v1/*
├── config.py        # Carregamento de env vars
└── schema.sql       # Schema SQLite (5 tabelas)

scripts/
├── init_db.py       # Seed categorias padrão + ciclos de pagamento
└── setup_evolution.py  # Create instance, QR code, register webhook
```

## Frontend (Next.js 16)

### Framework e linguagem
- **React** 19.2.4 — componentes, hooks (useState, useEffect)
- **TypeScript** 5 — type checking
- **Next.js** 16 App Router — SSR quando necessário, SSG para pages estáticas

### UI/Styling
- **Tailwind CSS** 4 — utility-first CSS com `@theme inline {}` (PostCSS plugin)
- **shadcn/ui** — primitivos acessíveis (Button, Input, Dialog, Card, etc.)
- **Lucide React** 1.14.0 — ícones (24 estilos, importados sob demanda)
- **next-themes** — light/dark mode via `enableSystem`
- **Sonner** 2.0.7 — toast notifications

### Data fetching
- **fetch nativo** (não TanStack Query, não SWR) — `apiFetch<T>()` helper em `lib/api.ts`
- **Cache policy**: `cache: "no-store"` — sempre busca dados frescos
- **Error handling**: Classe `ApiError` com status + message

### Estrutura
```
app/
├── layout.tsx       # Root layout, ThemeProvider + Toaster
├── page.tsx         # Dashboard (GET /budget)
├── expenses/page.tsx # Listagem + CRUD despesas
├── categories/page.tsx  # Gerenciamento de categorias
└── settings/page.tsx    # Ciclos de pagamento

components/
├── app-shell.tsx        # AppShell (sidebar + main content)
├── sidebar.tsx          # Navegação
├── dashboard-tabs.tsx   # Abas do dashboard
├── expense-form.tsx     # Form para criar/editar despesas
├── page-header.tsx      # Título + ações da página
└── ui/                  # Primitivos shadcn (button, input, dialog, etc.)

lib/
├── api.ts           # Funções fetch para cada endpoint
├── types.ts         # Types TypeScript (Expense, Category, PaymentMethod, etc.)
├── format.ts        # Formatação BRL (brl(), brlPlain())
└── utils.ts         # Utilitários (cn, etc.)
```

### Dependências de desenvolvimento
- **ESLint** 9 — linter
- **@tailwindcss/postcss** 4 — PostCSS plugin para Tailwind 4
- **@types/react**, **@types/node** — tipos TypeScript

## Infraestrutura (Docker + Cloud)

### Containers

| Container | Base | Porta | Propósito |
|-----------|------|-------|-----------|
| postgres | postgres:16-alpine | 5432 | Estado Evolution (persistência) |
| evolution-api | evoapicloud/evolution-api:latest | 8080 | WhatsApp gateway (Baileys) |
| budget-agent | python:3.11-slim | 8000 | FastAPI app (webhook + REST API) |
| admin-panel | node:20-alpine (Next.js) | 3000 | Dashboard admin panel |
| cloudflared | cloudflare/cloudflared:latest | — | HTTPS tunnel (expose 8000) |

### Orquestração
- **Docker Compose** — 5 serviços, healthchecks, volumes, networks
- **Volumes**: `evolution_postgres` (named), `./budget.db` (bind), `./media` (bind)
- **Networks**: bridge default (comunicação entre containers via hostname)

### VPS Hostinger
- **IP**: 2.24.98.144
- **SSH User**: root
- **OS**: Ubuntu (OpenSSH 9.6p1)
- **RAM**: 4 GB (2 GB swap configurado pelo deploy script)
- **Armazenamento**: SSD suficiente para SQLite + logs + media (imagens)

### Cloudflared Tunnel
- **Tipo**: quick tunnel (URL efêmera, sem conta Cloudflare)
- **URL exemplo**: `https://wildlife-goal-insights-organizer.trycloudflare.com`
- **Expõe**: `http://budget-agent:8000`
- **Caveat**: URL muda a cada restart → precisa re-registrar webhook

### Build e Deploy
- **Build**: Local (Windows Docker Desktop) → docker save → scp com compressão → docker load
- **Por quê**: VPS original OOMou durante build Next.js (1 GB insuficiente)
- **Deploy script**: `scripts/deploy-localbuild.ps1` (PowerShell 5.1)

## Versões fixadas

| Artefato | Versão |
|----------|--------|
| Python | 3.11 (official base image) |
| Node.js | 20 (via Next.js oficial) |
| PostgreSQL | 16-alpine |
| Tailwind CSS | 4 (com `@tailwindcss/postcss`) |
| React | 19.2.4 |
| TypeScript | 5 |

## Decisões de stack

### Por que FastAPI?
- Async nativo para I/O bound tasks (webhook + Gemini API)
- Type hints + Pydantic (validação automática)
- Documentação OpenAPI built-in
- Lightweight, adequado para serverless/VPS pequeno

### Por que Gemini (google-genai)?
- tool-use loop nativo (melhor que REST API Vision/Text)
- Modelo flash rápido e barato
- Integração direta com imagens base64
- Suporte de system prompt flexível

### Por que Next.js 16 (não 15)?
- App Router maduro (SSR + streaming)
- React 19 estável
- Build otimizado para deploy

### Por que Tailwind 4?
- PostCSS plugins (melhor suporte a themes)
- `@theme` directive para design tokens inline
- Economia de bundle (utility-first)

### Por que SQLite (não PostgreSQL)?
- Single-user, single-machine — não precisa ACID distribuído
- Performance adequada para 1 usuário
- Backup simples (apenas copia arquivo)
- Sem overhead de server externo

### Por que cloudflared quick tunnel?
- Grátis, sem conta Cloudflare
- Setup zero (apenas `tunnel --url`)
- Trade-off: URL efêmera (aceitável, re-registro manual se reiniciar)
