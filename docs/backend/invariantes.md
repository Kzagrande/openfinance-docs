# Invariantes Operacionais

> Esta página será preenchida pelo `docs-writer` na primeira invocação (bootstrap).

Documentará os princípios críticos:
- **Echo Loop Prevention** — cache de 60s em memória
- **Idempotência Dual-Layer** — messages.wa_message_id + expenses.wa_message_id UNIQUE
- **JID Allowlist** — whitelist pré-webhook
- **Tool Schemas** — formato Anthropic, bridge para Gemini
- **Audio não suportado**
- **Agent Loop Ceiling = 6 iterações**
- **Pending Expense State**
- **SQLite UNIQUE NULL behavior**
