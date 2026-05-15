# Variáveis de Ambiente

Catalog completo de env vars em `.env` (não commitado).

## Backend (budget-agent)

### Obrigatórias

| Var | Descrição | Exemplo |
|-----|-----------|---------|
| `EVOLUTION_API_KEY` | Chave API Evolution | `f0ca343c7222998f5d92f4cc87403541` |
| `EVOLUTION_INSTANCE` | Nome da instância | `yan` |
| `EVOLUTION_WEBHOOK_TOKEN` | Token webhook | `7e92404c2cdc7652adc6dbca0dea3475` |
| `OWN_WA_JID` | Seu JID WhatsApp | `5511996044236@s.whatsapp.net` |
| `GEMINI_API_KEY` | Chave Google Gemini | `AIzaSy...` |
| `ADMIN_API_TOKEN` | Token admin | `e50392dd...` |

### Opcionais

| Var | Default | Descrição |
|-----|---------|-----------|
| `EVOLUTION_BASE_URL` | `http://localhost:8080` | URL Evolution |
| `GEMINI_MODEL` | `gemini-2.5-flash` | Modelo LLM |
| `DATABASE_PATH` | `./budget.db` | Caminho SQLite |
| `MEDIA_DIR` | `./media` | Diretório mídia |
| `ADMIN_CORS_ORIGINS` | `http://localhost:3000` | CORS origins |
| `ALLOWED_WA_JIDS` | `` | JIDs extras |

## Frontend (openfinance-admin)

Build-time vars (NEXT_PUBLIC_*):

| Var | Default | Descrição |
|-----|---------|-----------|
| `NEXT_PUBLIC_AGENT_API` | `http://localhost:8000` | URL backend |
| `NEXT_PUBLIC_ADMIN_TOKEN` | `""` | Token admin |

**Nota**: Injetadas na build — mudar requer rebuild.

## Geração de tokens

```bash
python -c "import secrets; print(secrets.token_hex(32))"
```

## Segurança

- Nunca commitar `.env`
- Usar `.gitignore`: `.env`, `*.key`
- Gerar tokens seguros (256-bit)
- ALLOWED_WA_JIDS — whitelist de JIDs
