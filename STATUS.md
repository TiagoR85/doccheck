# Status do Projeto — v0.5.1 (2026-11-26)

## Estado Atual

Ferramenta CLI (Python, stdlib-only) que verifica se a **documentação e o código dizem a mesma coisa**: regras estruturais (README vazio, seção sem conteúdo, versão de STATUS ≠ CHANGELOG) e de fato (segredos em `.md`, endpoints citados que não existem no código, contagem de testes citada vs. estática). Vendoriza o hook no pre-commit dos repos consumidores e é dogfoodada no próprio repo via CI. Versão atual 0.5.1 (tag), instalada como vendor nos 31+ repos da frota.

## Fases

| Fase | Estado | Observação |
|---|---|---|
| v0.1–0.2: regras estruturais + revisão semântica opcional com IA | ✅ Concluído | `b33c4f3` (0.2.0), fora do hook, opt-in |
| v0.3.0: `doccheck status` — painel de deriva de versões | ✅ Concluído | `f697710` |
| v0.3.1: vendor com `.gitignore` próprio (sem `.pyc` no commit) | ✅ Concluído | `47d15e7` |
| v0.4.0: contexto do `review` inclui código citado, ponto de entrada e arquivo recente | ✅ Concluído | `db7caf7` — fecha o cenário B |
| v0.5.0: contagem de testes estática × doc viva (aviso) + teto de saída no review | ✅ Concluído | `08aac4b` |
| v0.5.1: `install` preserva `core.hooksPath` global (guarda de hooks) | ✅ Concluído | não sobrescreve mais a guarda em silêncio |
| Dogfooding: CI do próprio repo consome o reusable-doccheck | ✅ Concluído | `91725ca` |
| Sincronizar `version` do `pyproject.toml` com a tag (0.2.0 vs. 0.5.0) | ⏳ Pendente | `pyproject.toml` está defasado em relação ao README/tag |

## Pendências

- [ ] Atualizar `version` no `pyproject.toml` (está 0.2.0; tag/README estão em 0.5.0)
- [ ] Revisão semântica não julga semântica completa (limitação declarada no README) — melhorias futuras dependem de avaliação
