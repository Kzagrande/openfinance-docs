# Changelog

Histórico de atualizações da documentação técnica.

## 2026-05-19

- **Backend**: `set_payment_method_cycle` preserva `cycle_start_date` em UPDATE (UPSERT só reescreve `limit_amount`, `cycle_end_date`, `updated_at`). Antes, todo `PUT /api/v1/payment-methods/cycles/{method}` rebobinava o início para `today`, zerando a barra "Gasto no ciclo" do admin. `reset_expenses_by_method` documentado como atuando sobre a janela real do ciclo. Arquivos: `OpenFinance/budget_agent/db.py:117-126`, `OpenFinance/budget_agent/api.py:172`.
- **Páginas atualizadas**: `referencia/api-rest.md` (PUT/POST payment-methods/cycles), `frontend/rotas.md` (Settings), `backend/banco-de-dados.md` (helpers de ciclos).

---

## 2026-05-15

- **Bootstrap inicial** — 22 páginas documentando arquitetura, backend, frontend, infra, operação e referência API.
- **Subagente `docs-writer` criado** — responsável por manter docs atualizadas pós-deploy.

---

**Nota para `docs-writer`**: Adicione novas entradas aqui sempre que atualizar a documentação. Formato:

```
## YYYY-MM-DD

- **Backend**: descrição breve
- **Frontend**: descrição breve  
- **Infra**: descrição breve
Commits considerados: abc1234 def5678 ...
```
