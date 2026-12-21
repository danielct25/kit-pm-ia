# Canvas do Agente — o que ele faz, até onde pode ir e quem aprova

**Produto:** [Nome do Produto]
**Agente:** [Nome simples, que o usuário entende]
**Responsável (dono):** [Nome da pessoa]
**Data:** [DD/MM/AAAA]

> Um agente é uma IA que não só responde: ela executa passos para concluir uma tarefa. Este canvas desenha esse trabalho com limite claro. Se você não consegue preencher uma linha, o escopo ainda está grande ou confuso — reduza antes de construir.

---

### 1. A tarefa, em uma frase

- **Quem pede:** [perfil do usuário]
- **O que ele quer concluir:** [resultado final, não a tecnologia]
- **Como é feito hoje, sem IA:** [passos, tempo, dor]
- **Como saberemos que deu certo:** [resultado conferível]

Exemplo simples: “A analista pede a conferência de um documento; o agente compara os dados, aponta divergências e prepara um resumo para ela aprovar. Deu certo quando ela aprova sem precisar refazer a conferência.”

### 2. Nível de autonomia

Marque um nível por tipo de ação. Comece baixo; suba só com qualidade provada.

| Nível | O que significa | Quando usar |
| :--- | :--- | :--- |
| **1. Sugere** | Mostra uma proposta; a pessoa faz | Erro custa caro ou confiança ainda é baixa |
| **2. Prepara** | Deixa tudo pronto; a pessoa aprova e executa | Maioria dos casos no começo |
| **3. Executa e avisa** | Faz e registra; a pessoa pode desfazer | Ação reversível e qualidade provada |
| **4. Executa sozinho** | Faz sem avisar a cada vez; há acompanhamento por amostragem | Só com histórico forte, limite baixo e auditoria |

### 3. O que ele pode fazer

Liste ações concretas, uma por linha. Evite verbos vagos como “ajudar” ou “otimizar”.

| Ação | Ferramenta ou sistema que usa | Nível de autonomia | Pode desfazer? |
| :--- | :--- | :--- | :--- |
| [Ex: consultar cadastro] | [sistema] | [1–4] | [sim/não] |
| [Ex: preparar minuta] | [documentos] | [1–4] | [sim/não] |
| [Ex: enviar mensagem] | [e-mail/chat] | [1–4] | [sim/não] |

> Ferramentas podem ser conectadas por APIs ou por padrões como o MCP, que é uma forma comum de ligar a IA a sistemas e dados. Para o PM, o nome importa menos que a regra: **cada ferramenta é uma permissão**, e permissão se concede uma a uma.

### 4. O que ele nunca pode fazer

Escreva sem vergonha. Limite claro protege usuário, empresa e time.

- Nunca [ex: aprovar pagamento, excluir registro, enviar sem revisão, acessar dados de outro cliente].
- Nunca inventar informação quando não encontrar a fonte; deve dizer que não sabe e pedir ajuda.
- Nunca continuar tentando sozinho depois de [número] falhas; deve parar e chamar uma pessoa.

### 5. Aprovação humana

- **Quem aprova:** [papel, não só “o usuário”]
- **O que a pessoa vê antes de aprovar:** [resumo, fontes, o que vai mudar, risco]
- **Tempo esperado de aprovação:** [minutos/horas]
- **Se ninguém aprovar:** [expira, volta para fila, cancela — nunca executa sozinho por silêncio, salvo regra escrita e aprovada]
- **Como a pessoa corrige:** [editar, rejeitar com motivo, pedir outra tentativa]

Aprovação boa é rápida de entender. Se a pessoa precisa refazer o trabalho para conferir, o agente não economizou nada.

### 6. Informações que ele pode usar

- **Fontes permitidas:** [documentos, sistemas, bases]
- **Fontes proibidas:** [o que nunca entra]
- **Dados pessoais envolvidos:** [quais, por quê, por quanto tempo ficam guardados]
- **Atualidade necessária:** [tempo real, diária, pode ser antiga?]
- **Quando a fonte estiver velha ou faltando:** [avisar, parar, pedir]

### 7. Quando algo dá errado

| Situação | O que o agente faz | O que a pessoa vê |
| :--- | :--- | :--- |
| Não entendeu o pedido | Pergunta de forma simples | [mensagem] |
| Não achou a informação | Diz que não achou e mostra onde procurou | [mensagem] |
| Ferramenta fora do ar | Para, registra e avisa | [mensagem] |
| Resultado incerto | Mostra a dúvida e pede decisão | [mensagem] |
| Pedido fora do limite | Recusa com educação e explica o limite | [mensagem] |

### 8. Como parar

- **Botão ou comando de parada:** [onde fica, quem pode usar]
- **Quem pode desligar o agente:** [nomes/papéis]
- **O que acontece com tarefas em andamento:** [pausa, cancela, volta para pessoa]
- **Registro do que foi feito:** [onde consultar, por quanto tempo]

Todo agente em produção precisa de um jeito simples de parar. Sem isso, não lance.

### 9. Qualidade mínima para lançar

- Casos reais de teste aprovados: [link para o Plano de Testes de Qualidade]
- Taxa mínima de acerto nos casos que importam: [ex: 95%]
- Erros que **nunca** podem acontecer: [lista curta]
- Pessoas do piloto: [quantas, quem são]
- Duração do piloto e data da decisão: [datas]

### Checklist de saída

- [ ] A tarefa cabe em uma frase e o sucesso é conferível.
- [ ] Cada ação tem nível de autonomia e permissão própria.
- [ ] A lista do “nunca pode” está escrita e aprovada.
- [ ] Aprovação humana é rápida de entender e corrigir.
- [ ] Erros têm caminho claro e existe botão de parada.
- [ ] Qualidade mínima e piloto estão definidos antes do lançamento.
