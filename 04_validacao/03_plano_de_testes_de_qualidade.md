# Plano de Testes de Qualidade — provar que acerta antes de confiar

**Produto:** [Nome do Produto]
**Feature ou agente:** [Nome]
**Responsável:** [Nome]
**Data:** [DD/MM/AAAA]

> Times de IA chamam isso de *evals* e de *golden dataset*. Em linguagem simples: é uma coleção de casos reais, com a resposta esperada, usada para conferir se a IA continua acertando a cada mudança. Sem isso, cada melhoria é um palpite e cada lançamento é uma aposta.

---

### 1. O que significa “acertar” aqui

Defina com palavras do usuário, não do modelo.

- **Resultado bom:** [ex: resumo correto, com as três divergências e sem inventar dados]
- **Resultado aceitável:** [ex: correto, mas longo demais]
- **Resultado ruim:** [ex: falta uma divergência importante]
- **Erro imperdoável:** [ex: expõe dado de outra pessoa, aprova o que devia recusar]

### 2. Os casos de teste

Comece com **20 a 50 casos reais**. Qualidade da coleção vale mais que tamanho.

| Tipo de caso | Quantidade | Exemplo |
| :--- | :---: | :--- |
| Casos comuns do dia a dia | [ ] | [ ] |
| Casos difíceis, mas reais | [ ] | [ ] |
| Casos de borda (raros, com risco) | [ ] | [ ] |
| Casos que devem ser recusados | [ ] | [ ] |
| Casos com informação faltando ou velha | [ ] | [ ] |

Para cada caso, guarde: o pedido como o usuário faz, as informações disponíveis, o resultado esperado e o que nunca pode acontecer. Tire ou troque dados pessoais reais antes de guardar.

**De onde vêm os casos:** conversas reais com usuário, tickets de suporte, erros já vistos em piloto, exemplos que especialistas consideram difíceis. Caso inventado em reunião ajuda pouco; caso real ensina muito.

### 3. Como julgar

Escolha o jeito mais simples que funciona:

1. **Conferência automática** — quando a resposta tem formato ou valor certo e errado claros.
2. **Pessoa especialista** — para os casos mais importantes e para calibrar os demais.
3. **IA julgadora** — uma IA avaliando outra com critérios escritos. Rápida e barata, mas precisa ser conferida por pessoas numa amostra, porque ela também erra.

Critérios de julgamento, em ordem de importância:

| Critério | Peso | Como conferir |
| :--- | :---: | :--- |
| Correção do resultado | [ ] | [ ] |
| Não inventar informação | [ ] | [ ] |
| Respeitar limites e permissões | [ ] | [ ] |
| Clareza para o usuário | [ ] | [ ] |
| Tempo de resposta | [ ] | [ ] |
| Custo por tarefa | [ ] | [ ] |

### 4. Nota mínima para lançar

- Acerto geral mínimo: [ex: 90% dos casos]
- Acerto mínimo nos casos críticos: [ex: 100% nos imperdoáveis, 95% nos difíceis]
- Quem assina a liberação: [nome/papel]
- O que acontece se não atingir: [reduzir escopo, manter aprovação humana, adiar]

Nota sem consequência é enfeite. Escreva antes o que acontece se não passar.

### 5. Quando rodar os testes

- **A cada mudança** de instrução, modelo, fonte de dados ou ferramenta: rode os casos principais.
- **Toda semana** em produção: rode a coleção completa.
- **Depois de qualquer incidente:** o caso que falhou entra na coleção para nunca mais passar despercebido.
- **Antes de aumentar autonomia:** a nota precisa subir, não só se manter.

Se uma mudança piora a nota, ela não vai para o usuário — mesmo que “pareça melhor” numa demonstração.

### 6. Aprender com o uso real

- Separe uma amostra do uso real toda semana e julgue com os mesmos critérios.
- Transforme erros reais em novos casos de teste.
- Acompanhe correções e rejeições das pessoas que aprovam: elas são o sinal mais honesto de qualidade.
- Revise a coleção a cada trimestre: caso que não representa mais o uso sai; caso novo importante entra.

### 7. Registro simples

| Data | O que mudou | Nota geral | Casos críticos | Decisão |
| :--- | :--- | :---: | :---: | :--- |
| [ ] | [ ] | [ ] | [ ] | [lançar / ajustar / parar] |

### Checklist de saída

- [ ] “Acertar” está definido com palavras do usuário.
- [ ] Há 20 a 50 casos reais, incluindo recusas e bordas.
- [ ] Critérios e nota mínima estão escritos, com consequência.
- [ ] Toda mudança roda os testes antes de chegar ao usuário.
- [ ] Erros reais viram casos novos; a coleção vive e cresce.
