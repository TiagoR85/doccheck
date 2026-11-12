# AGENTS — doccheck

Regras deste repo (valem para qualquer agente que trabalhe aqui).

## Entrega

- **Docs no mesmo commit**: mudança de regra/comando atualiza README/STATUS/CHANGELOG (STATUS e CHANGELOG com a mesma versão).
- **Card no Hub**: `POST http://127.0.0.1:5002/api/tasks` (`{"project_id": <id>, "title": "...", "status": "todo"}`); mover com `PATCH /api/tasks/<id>`.
- **Semver + tag anotada** a cada entrega relevante (`git tag -a v0.X.Y`).
- **TDD**: regra nova sai com teste em `tests/` (arquivos `test_rules.py`, `test_install.py`, `test_status.py`, `test_review.py`, `test_testes.py`).
- **Zero leak**: credencial de IA só via variável de ambiente (`DOCCHECK_IA_KEY`); nada de chave em doc, teste ou commit.

## Stack (Python / CLI)

- Python ≥ 3.10, **stdlib only** — `dependencies = []` em `pyproject.toml`; qualquer dependência nova é decisão de arquitetura.
- Toda saída do `check` tem que ser determinística e offline — nada de rede no caminho do hook.
- **Falso positivo é bug crítico**: regra que não dá para avaliar é `skipped` (código 0), nunca falha; regra aproximada (contagem de testes) é aviso, nunca bloqueio.
- Mudança de regra exige: teste de fogo nos dois sentidos (pega/pega errado) e validação na frota de repos antes de virar vendor.
- Versionamento sincronizado: tag git, `pyproject.toml` e README na mesma versão (o próprio `doccheck check` cobra isso).
- Vendor: `doccheck install` copia para `.githooks/doccheck/` — commit do vendor sem `.pyc` (`.gitignore` próprio do vendor).
