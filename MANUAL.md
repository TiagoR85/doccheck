# MANUAL — doccheck

## Visão geral

CLI que verifica se a documentação e o código dizem a mesma coisa: pega doc ausente/desatualizada (regras estruturais) e doc presente e errada (regras de fato — segredos em `.md`, endpoints inexistentes, contagem de testes divergente). Vendoriza um hook de pre-commit self-contained no repo consumidor.

## Instalação

Pré-requisitos: Python ≥ 3.10 (versão em `pyproject.toml`); nenhuma dependência externa (`dependencies = []`).

```bash
pipx install git+https://github.com/TiagoR85/doccheck.git   # ou: pip install -e . (clone local)
```

## Primeiro uso

1. `doccheck init` — cria `.doccheck.json` com a stack detectada (opcional; defaults funcionam).
2. `doccheck check` — roda as regras no repo atual.
3. `doccheck install` — vendoriza o pacote em `.githooks/doccheck/` e escreve `.githooks/pre-commit` (ativa `core.hooksPath`); o repo fica self-contained (offline). Repetir o comando para atualizar o vendor.
   - **`core.hooksPath` já configurado** (local ou global) apontando para outro caminho **não é sobrescrito** — `install` mantém o valor, avisa qual é e como encadear; só aponta para `.githooks` quando não há nada configurado ou o valor já é `.githooks`. Isso preserva guardas globais (ex.: gitleaks em `~/.config/git/hooks`), que normalmente já encadeiam o `.githooks/<hook>` do repo. Para encadear à mão, chame `.githooks/pre-commit` de dentro do hook existente.
4. `doccheck status <pasta>` — painel de deriva: qual repo tem vendor e em que versão (lê `.githooks/doccheck/__init__.py` de cada repo, sem rede). Sai 1 se houver `atrasado`/`ausente` (serve de gate de release).
5. `doccheck review` — revisão semântica fora do hook, opt-in (ver comandos).

## Comandos

| Comando | Para que serve | Estado |
|---|---|---|
| `doccheck init` | Criar `.doccheck.json` com a stack detectada | ✅ |
| `doccheck check` | Rodar as regras (readme, secoes, versao, segredos, endpoints, testes) | ✅ |
| `doccheck install` | Vendorizar hook em `.githooks/` e ativar `core.hooksPath` | ✅ |
| `doccheck status <pasta>` | Painel de deriva de versões (`--json` para automação) | ✅ |
| `doccheck review --ref HEAD~3` | Montar contexto determinístico (diff + `.md` afetados + recortes de código) | ✅ |
| `doccheck review --ia --ref HEAD~3 --max-usd 0.20` | Enviar o contexto a endpoint OpenAI-compatível; devolve perguntas com `arquivo:linha`, nunca patch | ✅ |
| `doccheck check --json` / `review --json` | Saída para CI/automação | ✅ |

## Configuração (.env)

Nenhuma variável obrigatória — sem IA, tudo funciona offline. Variáveis opcionais do `review --ia` (endpoint OpenAI-compatível: OpenAI, Groq, DeepSeek, Ollama, OpenRouter):

| Variável | Obrigatória | Observação |
|---|---|---|
| `DOCCHECK_IA_URL` | Para `--ia` | Base do endpoint; sem ela o review sai 0 e diz que pulou |
| `DOCCHECK_IA_KEY` | Para `--ia` | Credencial do provedor (nunca commitar) |
| `DOCCHECK_IA_MODEL` | Não | Default `gpt-4o-mini` |
| `DOCCHECK_IA_PRECO_IN` / `DOCCHECK_IA_PRECO_OUT` | Não | US$/1M de tokens; exigidos para o teto `--max-usd` funcionar (usar teto do rate card) |
| `DOCCHECK_IA_MAX_TOKENS` | Não | Teto de saída; default 8000 |

Configuração por repo via `.doccheck.json` (stack, `secao_api`, regras on/off, `ignore` — `docs/plans/**` e `docs/specs/**` fora por padrão).

## Troubleshooting

| Sintoma | Causa | Correção |
|---|---|---|
| `check` acusa versão de STATUS ≠ CHANGELOG | Os dois arquivos divergem (regra `versao`) | Alinhar versão e data nos dois |
| Hook acusa segredo em `.md` | Valor de variável sensível ou padrão de token em doc | Remover o valor; usar placeholder (`<token>`) |
| Regra `endpoints` acusa rota | Doc cita `/rota` que não existe no código (só em seções de API) | Corrigir a doc ou implementar a rota |
| Regra `endpoints`/`testes` aparece como `pulada` | Sem rotas detectáveis / sem seção de API / sem doc citando contagem | Comportamento esperado — pulada, não falha |
| `review --ia` aborta antes de enviar | Estimativa passou `--max-usd` | Definir `DOCCHECK_IA_PRECO_IN/OUT` ou subir o teto |
| Resposta do `review` truncada | Teto de `max_tokens` atingido | Aumentar `DOCCHECK_IA_MAX_TOKENS` ou restringir o diff (`--ref`) |
