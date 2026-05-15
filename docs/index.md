# OpenFinance

Bem-vindo à documentação técnica consolidada do OpenFinance — um bot de finanças pessoais via WhatsApp com painel administrativo Next.js.

## Visão Geral

O OpenFinance é um sistema composto por três pilares:

1. **Backend** — FastAPI + Gemini agent, processa mensagens WhatsApp
2. **Frontend** — Admin panel em Next.js 16 para visualizar e gerenciar despesas
3. **Infra** — 5 containers Docker no VPS Hostinger com CloudFlared túnel efêmero

A documentação está organizada em seções que cobrem arquitetura, invariantes operacionais, guias de deploy e referência de API.

## Próximos passos

- [Arquitetura macro](visao-geral/arquitetura.md) — fluxo de mensagens WhatsApp até resposta
- [Stack técnico](visao-geral/stack.md) — tecnologias por serviço
- [Backend](backend/index.md) — FastAPI, agent loop, banco de dados
- [Frontend](frontend/index.md) — rotas, componentes, estilo
- [Infra & Deploy](infra/index.md) — containers, scripts, GCP/CloudFlared
- [Operação](operacao/runbooks.md) — troubleshooting e runbooks
- [API REST](referencia/api-rest.md) — endpoints `/api/v1/*`

## Changelog

Ver [CHANGELOG.md](CHANGELOG.md) para histórico de atualizações da documentação.
