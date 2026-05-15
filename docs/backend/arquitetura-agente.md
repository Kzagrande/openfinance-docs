# Arquitetura do Agente Gemini

O agente roda em `agent.py:run_turn()` — um loop de execução que processa mensagens WhatsApp via Gemini 2.5 Flash com suporte a tool-use (function calls).

## Entrada e saída

### Entrada: `run_turn()`
```python
run_turn(
    user_text: str,                    # "Uber 23"
    image_path: Path | None = None,    # /path/to/receipt.jpg (opt.)
    source: str,                       # "whatsapp" ou "web"
    raw_input: str | None,             # texto original (opt.)
    wa_message_id: str | None,         # ID webhook (opt.)
    wa_jid: str | None = None,         # JID do chat (opt.)
    max_iterations: int = 6,           # limit de loops
) -> str:                              # Reply em PT-BR
```

### Saída
String em português pronta para enviar:
```
"Anotado: R$23 em transporte no crédito 🚗\nResta R$420 no ciclo do cartão."
```

## Loop principal (agent.py:97-170)

```python
for _ in range(max_iterations):
    # 1. Chamar Gemini com tools disponíveis
    response = client.models.generate_content(
        model="gemini-2.5-flash",
        contents=contents,
        config=GenerateContentConfig(
            system_instruction=system_prompt_completo,
            tools=gemini_tools,
            temperature=0.3,
        ),
    )
    
    # 2. Analisar resposta
    candidate = response.candidates[0]
    parts = candidate.content.parts
    
    # 3. Separar function_calls de text_parts
    for part in parts:
        if part.function_call:
            function_calls.append(part.function_call)
        elif part.text:
            text_parts.append(part.text)
    
    # 4. Se não há function calls, retornar resposta textual
    if not function_calls:
        return "\n".join(text_parts).strip() or "Ok."
    
    # 5. Ecoar resposta do modelo no histórico
    contents.append(candidate.content)
    
    # 6. Executar tools e coletar responses
    response_parts = []
    for fc in function_calls:
        args = dict(fc.args) if fc.args else {}
        result = tools.dispatch(fc.name, args, **tool_ctx)
        response_parts.append(
            types.Part.from_function_response(
                name=fc.name,
                response={"result": result}
            )
        )
    
    # 7. Injetar function_responses de volta
    contents.append(types.Content(role="user", parts=response_parts))
    
    # Próxima iteração com novo contexto

# Se chegou a 6 iterações sem resposta textual:
return "Não consegui concluir. Tenta de novo daqui a pouco."
```

## Construção do sistema prompt

Sistema é montado **dinamicamente** a cada turno, concatenando 3 blocos:

### 1. Contexto temporal (`_today_context_block()`)
```
[CONTEXTO TEMPORAL]
Hoje é 2026-05-15 (quarta-feira).
Quando o usuário mencionar "dia 15", "no dia 20", etc., expanda para
o formato ISO YYYY-MM-DD usando este mês/ano como referência.
Se o dia mencionado já passou neste mês, assuma o próximo mês.
```

**Por quê**: Gemini não sabe data/hora exata — sem isso não consegue resolver "dia 15" para a data ISO correta.

### 2. System prompt principal (`prompts.SYSTEM_PROMPT`)
~200 linhas de instruções em PT-BR:
- Regras de comportamento (responde em português, R$ com vírgula, 2-4 linhas max, sem julgamento)
- Definição das 8 tools (name, description, input_schema)
- Mapeamento de payment_methods (credit/vr/va)
- Regras de registro de despesa (quando chamar register_expense vs. ask_payment_method)
- Exemplos de resposta boa

### 3. Contexto de despesa pendente (`_pending_context_block(wa_jid)`)
Se o usuário tem uma despesa parcial aguardando payment_method:
```
CONTEXTO DE DESPESA PENDENTE:
Existe uma despesa parcial salva aguardando o meio de pagamento:
  amount=R$50.00, category=mercado, description=Supermercado, occurred_at=2026-05-15.
Se a mensagem ATUAL do usuário responde com o meio (credit/cartão/crédito; vr/vale refeição; va/vale alimentação),
chame `complete_pending_expense` com o payment_method correto.
```

**Por quê**: Permite conversa multi-turno ("R$50 no mercado" → agente pergunta meio → usuário "crédito" → completa).

## Bridge Anthropic → Gemini

`prompts.TOOLS` define schemas no **formato Anthropic** (convenção bem conhecida):
```python
{
    "name": "register_expense",
    "description": "...",
    "input_schema": {
        "type": "object",
        "properties": {...},
        "required": [...]
    }
}
```

`agent.py:_to_gemini_tools()` traduz para `types.FunctionDeclaration` do google-genai:
```python
declarations.append(
    types.FunctionDeclaration(
        name=t["name"],
        description=t["description"],
        parameters=t["input_schema"],  # input_schema → parameters
    )
)
return [types.Tool(function_declarations=declarations)]
```

**Por quê não usar formato nativo Gemini?**
- Convenção Anthropic é mais documentada
- Facilita auditoria (padrão transferível)
- O bridge é intencional, não um hack

## Tools disponíveis

8 ferramentas registradas em `prompts.TOOLS`:

| Ferramenta | Input | Output | Descrição |
|-----------|-------|--------|-----------|
| `register_expense` | amount, category, payment_method, description, occurred_at | id, registered, method_remaining, etc. | Registra gasto com método definido |
| `ask_payment_method` | amount, category, description, occurred_at | pending_id, message | Salva parcial, pergunta meio |
| `complete_pending_expense` | payment_method | id, registered, summary | Finaliza despesa pendente |
| `get_budget_status` | method (opt.) | summary geral ou por método | Status de limite e dias |
| `list_recent_expenses` | days, method (opt.) | array de despesas | Últimas N dias |
| `update_category_limit` | category, new_limit | success | Ajusta limite mensal da categoria |
| `delete_expense` | expense_id | success | Remove lançamento |
| `project_budget` | method, day_overrides | remaining, budget_per_free_day | Simula gasto futuro |

Implementações estão em `tools.py:dispatch()` — cada função mapeia para `db.py`.

## Dispatch de tools (tools.py)

```python
def dispatch(
    name: str,
    args: dict,
    *,
    source: str,
    raw_input: str | None,
    wa_message_id: str | None,
    wa_jid: str | None = None,
) -> dict:
    """Executa tool pelo nome, retorna resultado estruturado."""
    
    handlers = {
        "register_expense": _register_expense,
        "ask_payment_method": _ask_payment_method,
        "complete_pending_expense": _complete_pending_expense,
        ...
    }
    
    handler = handlers.get(name)
    if not handler:
        return {"error": f"tool desconhecida: {name}"}
    
    try:
        return handler(args, source=source, raw_input=raw_input, ...)
    except Exception as e:
        log.exception(f"erro em {name}")
        return {"error": str(e)}
```

Cada handler:
1. Valida args
2. Chama funções em `db.py`
3. Retorna dict estruturado (sucesso ou erro)

## Contexto persistido entre turnos

`Contents` é uma lista que cresce ao longo do loop:

```python
contents = [
    Content(role="user", parts=[Part(text="Uber 23")]),  # Turno 1: entrada
]

# Iteração 1:
# → Gemini responde: function_call register_expense
contents.append(candidate.content)  # Ecoar resposta
contents.append(Content(role="user", parts=[function_response]))  # Resultado

# Iteração 2:
# → Gemini vê histórico completo: [entrada, seu_response_1, resultado_1, novo_response]
# → Emite texto final
```

**Vantagem**: Gemini vê histórico, pode se corrigir se tool retornar erro.
**Caveat**: Max 6 iterações para evitar token explosion.

## Tratamento de falhas

### Se resposta for nula
```python
if candidate is None or candidate.content is None:
    return "Não consegui processar. Tenta de novo."
```

### Se atingir limite de iterações
```python
return "Não consegui concluir. Tenta de novo daqui a pouco."
```

### Se tool falhar
```python
try:
    result = handler(args, ...)
except Exception as e:
    return {"error": str(e)}
```
Resultado volta como `function_response` — Gemini pode tentar diferente.

## Performance e otimizações

- **Temperature 0.3** — respostas mais determinísticas (boa para CRUD)
- **Timeout 30s** — por chamada Gemini (default httpx)
- **No streaming** — tudo feito síncrono em executor (background task do webhook)
- **No retry automático** — Gemini já tem retry nativo
- **Max 6 iterações** — proteção contra loop infinito

## Exemplo completo: "Uber 23"

```
1. Entrada: user_text="Uber 23", wa_jid="55119...", wa_message_id="msg_123"

2. System prompt:
   [CONTEXTO TEMPORAL] Hoje é 2026-05-15...
   Você é um assessor financeiro...
   [TOOLS]
   (sem pending context, pois não há despesa pendente)

3. Gemini vê: "Uber 23" → extrai R$23, categoria=transporte, payment_method=credit (inferido)
   Emite: function_call register_expense(
     amount=23,
     category="transporte",
     payment_method="credit",
     description="Uber",
     occurred_at="2026-05-15"
   )

4. Dispatch: tools.register_expense(...)
   → db.insert_expense(...) → expense_id=42
   → Calcula remaining, status
   → Retorna: {id: 42, registered: {...}, method_remaining: 420, ...}

5. Echo function_response de volta: function_response(register_expense, {...})

6. Gemini vê resposta, formata reply: "Anotado: R$23 em transporte no crédito\nResta R$420 no ciclo."

7. Sem mais function_calls → return reply

8. main.py envia: whatsapp.send_text(jid, "Anotado: R$23...")
```

## Extensão: adicionar nova tool

1. Definir schema em `prompts.TOOLS`
2. Implementar função em `tools.py`
3. Registrar em `tools.dispatch()` → handlers dict
4. Testar com exemplo no system prompt
