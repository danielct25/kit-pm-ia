# Contexto e Pedido ao Agente — pedir bem é metade do resultado

> Em 2027, “prompt” sozinho não basta. O que decide a qualidade é o **contexto**: objetivo, informações certas, limites, ferramentas e critério de aceite, tudo junto e escrito. Este template organiza esse pedido para você reutilizar, revisar e melhorar com o time — sem tecnicês.

---

## O modelo de pedido completo

Copie, preencha e guarde com versão e data. Mudou o pedido, rode os testes de qualidade.

```text
# Objetivo
[Uma frase: qual resultado final, para quem.]

# Contexto
[O que a IA precisa saber: situação, usuário, regras do negócio.
Cole ou aponte só as fontes permitidas.]

# Tarefa
[Passos esperados, em ordem simples.]

# Limites — nunca faça
[Ex: não invente dados; não envie sem aprovação; não acesse X.]

# Ferramentas que pode usar
[Lista curta. Cada ferramenta é uma permissão.]

# Formato da entrega
[Ex: resumo de 5 linhas + tabela de divergências + fontes.]

# Critério de aceite
[Como uma pessoa confere que ficou bom. O que reprova na hora.]

# Se faltar informação ou der erro
[Pergunte / pare e avise / mostre o que encontrou. Nunca chute.]
```

## Exemplo preenchido, em linguagem simples

```text
# Objetivo
Preparar a conferência de um documento para a analista aprovar.

# Contexto
Use apenas o documento enviado e o cadastro oficial anexado.
Divergência é qualquer diferença de nome, número ou data.

# Tarefa
1. Compare os dados do documento com o cadastro.
2. Liste cada divergência com os dois valores lado a lado.
3. Termine com uma recomendação curta: aprovar, corrigir ou escalar.

# Limites — nunca faça
Não aprove nada sozinho. Não invente valor que não esteja nas fontes.
Não use dados de outros clientes.

# Ferramentas que pode usar
Leitura do documento e do cadastro. Nenhuma escrita em sistema.

# Formato da entrega
Resumo de até 5 linhas, tabela de divergências e fontes usadas.

# Critério de aceite
Todas as divergências listadas, nenhum dado inventado,
recomendação coerente com a tabela.

# Se faltar informação ou der erro
Diga o que faltou e pare. Não complete com suposição.
```

## Prompts úteis para o PM

### 1. Transformar ideia vaga em tarefa de agente

```text
Você é um PM experiente. Vou descrever uma ideia de uso de IA.
Transforme em: tarefa em uma frase, usuário, resultado conferível,
nível de autonomia recomendado, o que nunca pode fazer,
aprovações humanas necessárias e 10 casos reais de teste.
Se algo estiver vago, pergunte antes de concluir.
Ideia: [descreva]
```

### 2. Criar casos de teste de qualidade

```text
A partir da tarefa abaixo, crie 20 casos de teste realistas:
10 comuns, 5 difíceis, 3 de borda e 2 que devem ser recusados.
Para cada caso: pedido do usuário, informações disponíveis,
resultado esperado e erro que reprova na hora.
Não use dados pessoais reais.
Tarefa: [descreva]
```

### 3. Revisar risco antes de lançar

```text
Revise este plano de agente como um revisor de risco exigente.
Aponte: permissões excessivas, dados expostos, ações sem volta,
instruções escondidas em documentos, custo fora de controle
e pontos em que uma pessoa deveria aprovar.
Para cada risco: como acontece, impacto e cuidado prático.
Plano: [cole o Canvas do Agente]
```

### 4. Resumir aprendizados do piloto

```text
Abaixo estão registros de um piloto: aprovações, correções,
rejeições e comentários. Resuma: o que mais acertou,
os 5 erros mais importantes com exemplo, onde a aprovação
humana foi lenta e o que mudar primeiro.
Separe fato observado de interpretação.
Registros: [cole]
```

### 5. Escrever a comunicação de lançamento sem exagero

```text
Escreva um anúncio curto desta novidade de IA para [público].
Diga o que ela faz, o que ela não faz, onde uma pessoa aprova
e como pedir ajuda. Sem promessa de perfeição, sem jargão.
Novidade: [descreva]
```

## Cuidados que valem sempre

- Guarde pedidos importantes com **versão e data**, como documento do produto.
- Mudou instrução, modelo ou fonte? Rode os **testes de qualidade** antes de liberar.
- Exemplo bom ensina mais que regra longa. Inclua um exemplo do resultado esperado.
- Se a resposta veio ruim, primeiro revise o contexto que você deu. Na maioria das vezes, o problema está ali.
