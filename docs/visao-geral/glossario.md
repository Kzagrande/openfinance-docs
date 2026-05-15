# Glossário

Definições de termos técnicos e de negócio usados na documentação OpenFinance.

## Termos WhatsApp / Evolution API

**JID** (Jabber ID)
: Identificador único de um chat no WhatsApp. Formato: `{numero}@s.whatsapp.net` (ex.: `5511996044236@s.whatsapp.net`). Armazenado no webhook como `key.remoteJid`. Usado em allowlists de segurança (`OWN_WA_JID`, `ALLOWED_WA_JIDS`).

**wa_message_id**
: Identificador único de uma mensagem WhatsApp, gerado pela Evolution API. Valor string (UUID-like). Criticalmente importante para idempotência — se um webhook for entregue múltiplas vezes, a mesma `wa_message_id` não criará despesas duplicadas.

**wa_jid**
: Sinônimo de JID (remoteJid do webhook). Qual chat a mensagem pertence.

**fromMe**
: Flag booleana do webhook indicando se a mensagem foi enviada pelo próprio bot (`true`) ou é uma entrada do usuário (`false`). Usado para detecção de echo.

**Evolution API**
: Gateway WhatsApp que emula um aparelho móvel via biblioteca Baileys. Não é oficial — é um wrapper que implementa o protocolo WhatsApp Web. Hospedado em container Docker na porta 8080. Expõe REST API e webhook para envio/recepção de mensagens.

**messages.upsert**
: Tipo de evento webhook disparado pela Evolution quando uma mensagem chega ou é enviada. Estrutura: `{event, instance, data}` onde `data` contém `key`, `pushName`, `message`, `messageType`, `messageTimestamp`.

## Termos de Banco de Dados

**expense** (despesa)
: Lançamento registrado de um gasto. Tabela `expenses` contém: `id` (PK), `amount` (valor em R$), `category_id` (FK), `payment_method` (credit/vr/va), `description`, `occurred_at` (data ISO), `source` (whatsapp/web), `raw_input` (texto original), `wa_message_id` (UNIQUE), `created_at`.

**payment_method** (meio de pagamento)
: Um dos 3 meios válidos:
- `credit` — Cartão de crédito, débito, Pix do cartão, qualquer bandeira (Visa, Master, Amex, Elo)
- `vr` — Vale refeição (VR, Alelo Refeição, Sodexo Refeição, Ticket Refeição)
- `va` — Vale alimentação (VA, Alelo Alimentação, Sodexo Alimentação)

**payment_method_cycle** (ciclo de pagamento)
: Período de validade de um meio de pagamento. Tabela `payment_method_cycles`: `method` (PK), `limit_amount` (limite em R$), `cycle_start_date`, `cycle_end_date`, timestamps. Exemplos: cartão de crédito do dia 15 ao 14, vale refeição mês corrente, vale alimentação mês corrente.

**category** (categoria)
: Classificação de um gasto (alimentação, transporte, mercado, lazer, saúde, casa, assinaturas, outros). Tabela `categories`: `id` (PK), `name` (UNIQUE), `monthly_limit`, `emoji`. Limites são **por categoria**, não por meio.

**pending_expense** (despesa pendente)
: Quando o usuário descreve um gasto mas não especifica o meio de pagamento, a ferramenta `ask_payment_method` salva um estado parcial em `pending_expenses` (PK `wa_jid`). Na próxima mensagem, se o usuário responder o meio, `complete_pending_expense` finaliza o lançamento.

**idempotência**
: Propriedade de que chamar uma operação múltiplas vezes com os mesmos dados produz o mesmo resultado. OpenFinance implementa em 2 níveis:
1. Webhook: `messages.wa_message_id` UNIQUE previne processamento duplicado do mesmo webhook
2. Expense: `expenses.wa_message_id` UNIQUE previne duplicação de lançamentos (captura `IntegrityError` em retry)

## Termos de Agente LLM

**Gemini agent** (agente Gemini)
: Loop de execução que roda em `agent.py:run_turn()`. Fluxo: modelo Gemini 2.5 Flash gera tool calls → dispatch para handlers em `tools.py` → resultados volta como `function_response` → modelo gera novo content ou texto final. Máximo 6 iterações.

**tool-use** (uso de ferramentas)
: Capacidade do modelo LLM emitir chamadas de função (function_calls) com argumentos estruturados, que são executadas pelo agente, e os resultados são injetados de volta no contexto. Ferramenta padrão: `register_expense`, `ask_payment_method`, `complete_pending_expense`, `get_budget_status`, `list_recent_expenses`, `update_category_limit`, `delete_expense`, `project_budget`.

**system prompt** (instrução de sistema)
: Bloco de instruções injetado no começo da conversa Gemini (campo `system_instruction`). Contém regras de comportamento (PT-BR, sem julgamento, 2-4 linhas max), definições de tools, mapeamento de payment_methods, etc. Inclui contexto temporal (_today_context_block) e pending expense context (_pending_context_block) dinamicamente.

**context block** (bloco de contexto)
: Seção de texto concatenada ao system prompt antes de cada turno do agente. Exemplos:
- `[CONTEXTO TEMPORAL]` — data/hora de hoje em PT-BR, ajuda Gemini resolver "dia 15" → ISO date
- `CONTEXTO DE DESPESA PENDENTE` — hints sobre partial expense aguardando payment_method

## Termos de Webhook e Rede

**webhook**
: Endpoint HTTP que recebe POST de um serviço externo (Evolution API) quando um evento ocorre (mensagem WhatsApp). Em OpenFinance: `POST /webhook/{token}` em `budget_agent/main.py:webhook_receive()`. Token valida origem.

**cloudflared**
: Ferramenta Cloudflare que expõe um servidor local (FastAPI na porta 8000) para a internet via HTTPS túnel. Tipo quick tunnel gera URL efêmera (sem conta). Necessário porque webhook deve ser público (Evolution API chama de fora).

**ephemeral URL** (URL efêmera)
: URL gerada por cloudflared que muda toda vez que o container reinicia. Formato: `https://wildlife-goal-insights-organizer.trycloudflare.com`. Requer re-registro do webhook no Evolution API após cada reinício.

**CORS** (Cross-Origin Resource Sharing)
: Política de segurança do navegador. Frontend (Next.js) pode chamar backend apenas se CORS permitir a origem. Configurado em `ADMIN_CORS_ORIGINS` (default: `http://localhost:3000`).

**X-Admin-Token**
: Header HTTP customizado que carrega o token de autenticação admin (`ADMIN_API_TOKEN`). Toda requisição `/api/v1/*` DEVE incluir este header.

## Termos de Echo Loop

**echo loop** (loop de eco)
: Quando o bot envia uma resposta via WhatsApp, a Evolution webhook dispara um `messages.upsert` com `fromMe=true` para o MESMO chat. Sem prevenção, agente processaria sua própria resposta → geraria nova resposta → loop infinito.

**echo cache**
: Cache em memória (em `whatsapp.py`) que armazena chaves de mensagens recentemente enviadas: `"{jid}::{text[:200]}"`. TTL: 60 segundos. Usado para detectar e descartar echos antes de chamar Gemini.

**is_recent_echo()**
: Função que checa se uma mensagem é eco recente (presente no cache). Chamada em `main.py` para decidir se descarta webhook ou processa.

## Termos Operacionais

**allowlist** (lista de permissão)
: Conjunto de JIDs permitidos a usar o agente. Definido por `OWN_WA_JID` (bot roda no número próprio) + extras em `ALLOWED_WA_JIDS` env var. Aplicado **antes de chamar Gemini** — defesa em profundidade contra exposição de webhook público.

**.env**
: Arquivo (não commitado) que carrega variáveis de ambiente: `EVOLUTION_API_KEY`, `EVOLUTION_INSTANCE`, `OWN_WA_JID`, `GEMINI_API_KEY`, `ADMIN_API_TOKEN`, etc. Carregado via `python-dotenv`.

**source** (origem da despesa)
: Campo em `expenses.source`: `"whatsapp"` (via bot) ou `"web"` (via admin panel). Ajuda auditoria (quem registrou).

**received_at / created_at**
: Timestamps ISO. `messages.received_at` marca quando webhook chegou. `expenses.created_at` marca quando lançamento foi criado.

## Termos Frontend

**shadcn/ui**
: Biblioteca de componentes React acessíveis (Button, Input, Dialog, Card, Select, etc.) construída sobre `@base-ui/react`. Totalmente customizável via CSS.

**Tailwind CSS**
: Framework CSS utility-first. OpenFinance usa v4 com `@theme` directive para design tokens OKLch (primary, chart-1..5, success, warning, destructive).

**Server Component / Client Component**
: Distinção do Next.js 16 App Router. Pages são Server por padrão (SSR). Seções interativas usam `"use client"` (Client Component).

**next-themes**
: Biblioteca para light/dark mode. Suporta `"system"` (segue preferência do SO), `"light"`, `"dark"`.

## Termos de Deploy

**docker-compose.yml**
: Arquivo de orquestração que define 5 serviços: postgres, evolution-api, budget-agent, admin-panel, cloudflared. Healthchecks, volumes, variables de ambiente.

**docker load**
: Comando para importar imagens Docker de arquivo tarball (gerado por `docker save`). Usado em deploy quando build é feito localmente e enviado para servidor.

**PowerShell 5.1**
: Versão do PowerShell instalada no Windows 10 Pro. Deploy script é escrito em PS5.1 (não PS7) para compatibilidade.

**git archive**
: Comando Git que exporta commit HEAD (ou branch) para tarball sem histórico. Usado em deploy para transferir código limpo sem `.git` directory.
