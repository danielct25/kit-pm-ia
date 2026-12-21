# Changelog

Todas as mudanças relevantes deste projeto serão documentadas neste arquivo.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e este projeto adota o [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [2.0.0] - 2026-12-21

### Alterado

- Movimentação dos 14 arquivos `.docx` duplicados da raiz do repositório para `archive/legacy_docx/`, marcados como **`DEPRECATED`** (duplicatas históricas; nenhum arquivo foi excluído). A fonte única ativa dos templates são os `.md` em `01_descoberta/`–`06_prompts/`.
- Atualização do `README.md` com a árvore de diretórios real e alinhamento conceitual ao fluxo AI-SDLC do Orkestra OS, deixando claro que o kit pode ser usado de forma independente ou integrado a esse fluxo.

### Adicionado

- `archive/README.md` marcando `legacy_docx/` como `DEPRECATED`.
- `CHANGELOG.md` (este arquivo).
- `.gitignore` padrão (arquivos de sistema operacional, editores e temporários).

## [1.0.0] - 2026-02-25

### Adicionado

- Estrutura inicial do kit em 6 fases (`01_descoberta/` a `06_prompts/`).
- 14 templates em Markdown (`.md`) e suas versões `.docx`.
- `README.md` com a descrição do kit, tabelas de templates por fase, contribuições, autor e licença.
- Licença MIT (`LICENSE`).
