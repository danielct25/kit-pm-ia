# Confiança, Governança e Risco — autonomia com dono, limite e registro

**Produto:** [Nome do Produto]
**Agente ou feature de IA:** [Nome]
**Dono responsável:** [Nome da pessoa]
**Data:** [DD/MM/AAAA]

> Governança, em linguagem simples, é responder três perguntas a qualquer momento: **quem é o dono, o que ele pode fazer e o que ele já fez**. Quando a IA só respondia, isso era desejável. Agora que ela executa, é obrigatório.

---

### 1. Identidade e dono

- **Nome do agente:** [nome que aparece para usuários e no registro]
- **Dono:** [pessoa responsável por qualidade, custo e incidentes]
- **Quem pode mudar instruções e permissões:** [nomes/papéis]
- **Quem pode desligar:** [nomes/papéis]
- **Data da próxima revisão:** [a cada trimestre, no mínimo]

Agente sem dono vira terra de ninguém. Se o dono sair, outro assume no mesmo dia.

### 2. Permissões, uma a uma

Conceda o mínimo necessário. Permissão nova pede justificativa e teste de qualidade.

| Sistema ou dado | Pode ler? | Pode alterar? | Precisa de aprovação? | Por quê |
| :--- | :---: | :---: | :---: | :--- |
| [ ] | [ ] | [ ] | [ ] | [ ] |

Regras práticas:

- Conta própria para o agente, nunca a senha ou a sessão de uma pessoa.
- Acesso separado por cliente/área: um nunca enxerga o outro.
- Permissão de escrita é mais séria que de leitura. Trate assim.
- Revise permissões a cada trimestre e retire o que não é usado.

### 3. Registro e auditoria

Para cada tarefa executada, deve ser possível reconstruir:

- quem pediu, quando e o quê;
- quais fontes e ferramentas foram usadas;
- o que foi decidido pela IA e o que foi aprovado por pessoa;
- o resultado final e como desfazer, se for possível.

Defina: onde o registro fica, quem pode consultar e por quanto tempo ele é guardado. Registro que ninguém consegue ler não protege ninguém.

### 4. Riscos principais e cuidados

| Risco | Como acontece, em palavras simples | Cuidado |
| :--- | :--- | :--- |
| Inventar informação | A IA completa lacunas com algo plausível e errado | Exigir fonte, dizer “não sei”, testar casos sem resposta |
| Instrução escondida | Um documento ou página traz ordem maliciosa que a IA obedece | Tratar conteúdo externo como dado, nunca como ordem; limitar ferramentas |
| Vazamento de dados | Resposta mistura dados de clientes ou expõe dado pessoal | Separação por cliente, mínimo de dados, revisão de amostras |
| Ação errada em sistema | Executa certo a tarefa errada, ou no registro errado | Aprovação humana, confirmação do alvo, desfazer fácil |
| Abuso por usuário | Pedidos para burlar regra, extrair dado ou gerar conteúdo proibido | Limites escritos, recusa educada, registro de tentativas |
| Custo fora de controle | Muitas chamadas, contexto gigante, tentativa repetida | Limite por tarefa e por usuário, alerta de gasto, parada automática |
| Dependência de fornecedor | Modelo muda, preço sobe ou serviço sai do ar | Plano B testado, instruções e casos de teste guardados com você |

### 5. Privacidade e regras do Brasil

- Trate dado pessoal com a **LGPD** como referência vigente: finalidade clara, mínimo necessário, segurança e direitos da pessoa.
- Acompanhe o **PL 2.338/2023**, marco legal da IA em tramitação no Congresso. Enquanto não virar lei, use-o como sinal de direção — transparência, gestão de risco e responsabilidade — sem afirmar obrigação que ainda não existe.
- Avise o usuário quando ele estiver falando com IA e quando uma decisão tiver participação dela, em linguagem que ele entenda.
- Para uso em setor regulado ou governo, envolva jurídico e segurança **antes** do piloto, não depois do problema.

Este template ajuda a organizar o cuidado; ele não substitui orientação jurídica.

### 6. Incidente: quando algo der errado

1. **Pare** o agente ou reduza a autonomia na hora.
2. **Avise** dono, suporte e usuários afetados, com o que se sabe e o que ainda não se sabe.
3. **Preserve o registro** para entender a causa.
4. **Corrija e teste**: o caso vira teste de qualidade permanente.
5. **Volte aos poucos**, com aprovação humana reforçada até a confiança retornar.

Escreva aqui os contatos e o passo a passo do seu produto: [links e nomes]

### 7. Revisão periódica

A cada trimestre, o dono responde por escrito:

- A qualidade se manteve nos casos reais?
- Alguma permissão pode ser retirada?
- Houve incidente, reclamação ou quase-erro? O que mudou depois?
- O custo por tarefa continua fazendo sentido?
- A autonomia pode subir um passo, deve ficar ou precisa descer?

### Checklist de saída

- [ ] Agente tem nome, dono e data de revisão.
- [ ] Permissões são mínimas, separadas e revisadas.
- [ ] Toda ação importante pode ser reconstruída pelo registro.
- [ ] Riscos principais têm cuidado prático, não só boa intenção.
- [ ] Existe plano de incidente e jeito simples de parar.
