# Changelog

Todas as mudanças relevantes deste projeto serão documentadas neste arquivo.

O formato segue [Keep a Changelog](https://keepachangelog.com/pt-BR/1.1.0/) e este projeto adota o [Versionamento Semântico](https://semver.org/lang/pt-BR/).

## [3.0.0] - 2026-12-21

### Adicionado

- `GUIA_PM_2027.md`: porta de entrada do kit, com a ideia central de 2027 (autonomia com limite, qualidade provada e conta que fecha), ordem de uso dos templates, ritmo semanal de foco e plano dos primeiros 90 dias.
- `03_definicao/03_canvas_do_agente.md`: o que o agente pode fazer, níveis de autonomia, aprovações humanas, limites, erros e botão de parada.
- `04_validacao/03_plano_de_testes_de_qualidade.md`: casos reais de teste e nota mínima para provar qualidade antes de confiar.
- `02_estrategia/04_confianca_governanca_e_risco.md`: dono, permissões, registro, riscos práticos, LGPD, direção do PL 2.338/2023 e plano de incidente.
- `05_lancamento/03_custo_preco_e_retorno.md`: custo por tarefa bem feita, limites de gasto, modelos de preço e regra de decisão.
- `06_prompts/02_contexto_e_pedido_ao_agente.md`: modelo de pedido completo ao agente e prompts de trabalho para o PM.

### Alterado

- Os 14 templates existentes ganharam seção “Para 2027” em linguagem simples: delegação e custo do erro na descoberta; vantagem que dura e roadmap por confiança provada na estratégia; agente, qualidade e custo no PRD; contexto, permissão e atualidade no DRD; qualidade antes do A/B e simulação de aprovação no Wizard of Oz; lançamento de confiança e acompanhamento da tarefa no pós-lançamento; contexto completo no lugar do prompt solto.
- `README.md` atualizado para a v3.0, com guia de entrada, novos templates nas tabelas e árvore de diretórios.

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
