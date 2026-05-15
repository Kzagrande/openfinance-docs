# OpenFinance Docs

Documentação técnica consolidada do projeto OpenFinance (WhatsApp bot + admin panel).

## Links

- **Site publicado**: https://kzagrande.github.io/openfinance-docs/
- **Repo backend**: https://github.com/Kzagrande/openfinance
- **Repo admin**: https://github.com/Kzagrande/openfinance-admin

## Desenvolvimento local

```bash
pip install -r requirements.txt
mkdocs serve
```

Acessar http://127.0.0.1:8000

## Atualização

Após deploys em produção, o Tech Lead invoca o subagente `docs-writer` para atualizar a documentação com base nos diffs recentes.

Ver `CLAUDE.md` no workspace para mais detalhes.
