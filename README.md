<div align="center">

# 🧠 Kit PM de IA — Ferramentas para Product Managers de Inteligência Artificial

[![License: MIT](https://img.shields.io/badge/License-MIT-blue.svg)](https://opensource.org/licenses/MIT)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen.svg)](http://makeapullrequest.com)
[![Made with Markdown](https://img.shields.io/badge/Made%20with-Markdown-1f425f.svg)](http://commonmark.org)

**Templates práticos e prontos para uso em todo o ciclo de vida de produtos de IA.**

*Criado por [Daniel Candido](https://www.linkedin.com/in/d-candido/) — Sr. Product Manager | IA & Produtos Digitais*

---

</div>

## Sobre o Kit

Gerenciar produtos de Inteligência Artificial apresenta desafios únicos: **incerteza técnica**, a necessidade de **dados de alta qualidade**, **considerações éticas complexas** e a dificuldade de comunicar o valor da IA para stakeholders e usuários.

Este kit foi projetado para estruturar o pensamento, alinhar equipes multidisciplinares e aumentar as chances de sucesso na construção de produtos de IA que geram impacto real no negócio. Cada template cobre uma fase específica do ciclo de vida do produto, desde a descoberta até o pós-lançamento.

---

## Estrutura do Kit

O kit está organizado em **6 fases** do ciclo de vida de um produto de IA:

```
kit-pm-ia/
├── 01_descoberta/          # Discovery — Encontrar e validar problemas
├── 02_estrategia/          # Strategy — Definir visão e direção
├── 03_definicao/           # Definition — Traduzir em requisitos
├── 04_validacao/           # Validation — Testar hipóteses
├── 05_lancamento/          # Launch — Go-to-Market e pós-lançamento
├── 06_prompts/             # Prompts úteis para o dia a dia do PM
├── archive/
│   ├── README.md           # Marca legacy_docx/ como DEPRECATED
│   └── legacy_docx/        # DEPRECATED — duplicatas históricas em .docx
├── CHANGELOG.md            # Histórico de versões do kit
├── LICENSE                 # Licença MIT
└── README.md               # Este arquivo
```

> **Fonte única:** os templates ativos são os arquivos Markdown (`.md`) em `01_descoberta/`–`06_prompts/`. Os `.docx` em `archive/legacy_docx/` são duplicatas históricas e estão **`DEPRECATED`** — mantidos apenas para referência (veja [`archive/README.md`](./archive/README.md)).
>
> Este kit pode ser usado de forma **independente**, como caixa de ferramentas do PM, ou **integrado ao fluxo AI-SDLC do [Orkestra OS](https://github.com/danielct25/orkestra-os)**, em que cada template alimenta a etapa correspondente da esteira agêntica de produto — da descoberta ao lançamento.

---

## 📋 Templates Disponíveis

### Fase 1: Descoberta (Discovery)

> Encontrar e validar problemas reais de clientes que possam ser resolvidos de forma única e eficaz com IA.

| Template | Descrição |
| :--- | :--- |
| [Problem Statement Canvas (Foco em IA)](./01_descoberta/01_problem_statement_canvas_ia.md) | Articular o problema do cliente, garantindo que a IA seja parte essencial da solução. |
| [AI Opportunity Canvas](./01_descoberta/02_ai_opportunity_canvas.md) | Avaliar oportunidades de negócio destravadas com IA, conectando problema, dados e UX. |
| [Roteiro de Entrevista com Usuário](./01_descoberta/03_user_interview_script_ia.md) | Guia para entrevistas que investigam o problema e sondam abertura para soluções inteligentes. |
| [Lean Canvas (Foco em IA)](./01_descoberta/04_lean_canvas_ia.md) | Canvas adaptado para pensar na vantagem competitiva gerada por dados e modelos de IA. |

### Fase 2: Estratégia (Strategy)

> Definir a visão de longo prazo, como vencer no mercado e os princípios que guiarão o desenvolvimento.

| Template | Descrição |
| :--- | :--- |
| [Visão e Estratégia de Produto (IA)](./02_estrategia/01_ai_product_vision_strategy.md) | Visão de longo prazo, missão e pilares estratégicos com ênfase no Flywheel de dados. |
| [AI Product Roadmap](./02_estrategia/02_ai_product_roadmap.md) | Roadmap temático e baseado em resultados, ideal para ambientes de alta incerteza. |
| [Checklist de IA Responsável e Ética](./02_estrategia/03_ai_ethics_checklist.md) | Garantir que o produto é construído de forma justa, segura e transparente. |

### Fase 3: Definição (Definition)

> Traduzir a estratégia em requisitos claros para engenharia e ciência de dados.

| Template | Descrição |
| :--- | :--- |
| [PRD com Foco em IA](./03_definicao/01_ai_product_requirements_document_prd.md) | PRD expandido com requisitos do modelo, métricas de IA e UX inteligente. |
| [Data Requirements Document (DRD)](./03_definicao/02_data_requirements_document.md) | Detalhamento de necessidades de dados: fontes, features, rótulos e volume. |

### Fase 4: Validação (Validation)

> Testar hipóteses com o menor esforço possível antes de escalar o desenvolvimento.

| Template | Descrição |
| :--- | :--- |
| [Plano de Teste A/B para IA](./04_validacao/01_ab_test_plan_ia.md) | Medir com rigor estatístico se um novo modelo ou feature de IA é melhor que o controle. |
| [Plano de Teste Wizard of Oz](./04_validacao/02_wizard_of_oz_test_plan.md) | Validar uma ideia de IA antes de escrever código, usando um humano para simular a IA. |

### Fase 5: Lançamento (Launch)

> Comunicação cuidadosa para gerenciar expectativas e habilitar equipes internas.

| Template | Descrição |
| :--- | :--- |
| [Plano Go-to-Market (GTM)](./05_lancamento/01_go_to_market_strategy_ia.md) | Lançamento em fases, posicionamento e alinhamento de Marketing, Vendas e CS. |
| [Monitoramento e Iteração Pós-Lançamento](./05_lancamento/02_monitoring_and_iteration_plan.md) | Monitorar performance do modelo, coletar feedback e priorizar iterações. |

### Fase 6: Prompts Úteis

> IA generativa como ferramenta do próprio PM no dia a dia.

| Template | Descrição |
| :--- | :--- |
| [Prompts Úteis para PMs de IA](./06_prompts/01_prompts_uteis_para_pms_de_ia.md) | Coleção de prompts para brainstorming, user stories, análise de riscos éticos e mais. |

---

## Como Usar

1. **Clone este repositório** ou faça download dos templates.
2. **Navegue até a fase relevante** do seu projeto.
3. **Copie o template** para seu ambiente de trabalho (Notion, Confluence, Google Docs, etc.).
4. **Preencha** com o contexto do seu produto.
5. **Use como ferramenta de discussão e alinhamento** com sua equipe e stakeholders.

```bash
git clone https://github.com/danielct25/kit-pm-ia.git
```

> **Nota:** Estes são templates, não regras rígidas. Adapte-os à sua realidade, cultura da empresa e complexidade do produto.

---

## Contribuições

Contribuições são bem-vindas! Se você tem sugestões de novos templates, melhorias ou correções, sinta-se à vontade para abrir uma **Issue** ou enviar um **Pull Request**.

---

## Autor

<div align="center">

**Daniel Candido** — Sr. Product Manager | IA & Produtos Digitais

[![LinkedIn](https://img.shields.io/badge/LinkedIn-0077B5?style=for-the-badge&logo=linkedin&logoColor=white)](https://www.linkedin.com/in/d-candido/)
[![GitHub](https://img.shields.io/badge/GitHub-100000?style=for-the-badge&logo=github&logoColor=white)](https://github.com/danielct25)

</div>

---

## Licença

Este projeto está licenciado sob a [MIT License](LICENSE).
