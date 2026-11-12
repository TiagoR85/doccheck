# Decisões (ADR)

Não há `docs/adr/` neste repo; a decisão de arquitetura mais evidente está no código e no README (`docs/engenharia.md` registra o processo). Resumo:

## #01 — Regra que não dá para avaliar é *pulada*, nunca falha

**Data:** 2026 (desde a primeira versão, antes da 0.2.0) · **Status:** aceita

**Decisão:** toda regra do `check` que não consegue avaliar (sem rotas no código, sem seção de API, sem CHANGELOG+STATUS) sai como `skipped` com código 0 — falso positivo crônico ensinaria a usar `--no-verify`, o que mataria o mecanismo.

**Contexto:** o hook roda offline no pre-commit de dezenas de repos de stacks diferentes; bloquear com informação incompleta quebra a confiança na ferramenta.

**Alternativas:** falhar conservadoramente; exigir configuração completa para rodar.

**Consequência:** cobertura desigual entre repos (regras puladas silenciosamente); em contrapartida o hook é ~0,3 s e nunca falso-positivo.

## #02 — Contagem de testes é estática e é aviso, nunca veredito

**Data:** 2026 (v0.5.0) · **Status:** aceita

**Decisão:** contar declarações de teste no código sem executar a suíte; até 10% de divergência da doc é silêncio, acima vira aviso (`!`), nunca erro.

**Contexto:** o hook tem que ser rápido e offline; contagem estática é aproximada (parametrização varia o número real) e regra que bloqueia precisa ser exata.

**Alternativas:** executar a suíte para contar; bloquear em cima da contagem estática.

**Consequência:** regra informativa; medido na frota: 3 avisos, todos plausíveis.
