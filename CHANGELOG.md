# Changelog

Formato baseado em [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/);
versão em [SemVer](https://semver.org/lang/pt-BR/).

## [0.5.2] — 2026-11-26

### Corrigido
- Metadado de versão alinhado: `pyproject.toml` declarava `0.2.0` enquanto `doccheck.__version__` e a tag estavam em `0.5.1` (pacote instalado via `pip` anunciava versão errada). Teste `test_pyproject_acompanha_a_versao` barra a divergência entre `pyproject.toml` e `__version__`.

## [0.5.1] — 2026-11-26

### Corrigido
- `doccheck install` não sobrescreve mais `core.hooksPath` já configurado: quando o valor não é `.githooks` (ex.: guarda global de hooks com gitleaks), o valor é preservado e o comando avisa qual é e como encadear `.githooks/pre-commit` no hook existente. Antes, a instalação apontava para `.githooks` incondicionalmente e **desligava a guarda global em silêncio** (falha de segurança).

## [0.5.0] — 2026-11-12

### Adicionado
- Regra `testes`: compara o número de testes citado na doc viva com a contagem estática no código (`def test_`, `[Fact]`/`[Theory]`+rows, `test(`/`it(`) — **só avisa**, nunca bloqueia; teto de saída no `review` (`max_tokens` 8000 default, `DOCCHECK_IA_MAX_TOKENS`).
- Documentação do teto do rate card no README (`DOCCHECK_IA_PRECO_IN/OUT`).
- Primeiro consumidor do reusable-doccheck no CI do próprio repo (dogfooding).

### Corrigido
- Vendor com `.gitignore` próprio para o `.pyc` do hook não entrar no commit (0.3.1).

### Histórico (resumo do git log)
- 0.4.0: contexto do `review` inclui código citado, ponto de entrada e arquivo alterado recentemente (fecha o cenário B).
- 0.3.0: `doccheck status` — painel de deriva de versões dos repos vendorizados.
- 0.2.0: revisão semântica com IA opcional, fora do hook.
