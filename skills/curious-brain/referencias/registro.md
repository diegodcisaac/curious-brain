# O registro da conversa

Vale para a curious-brain e para qualquer skill que converse com o usuário no
meio de um trabalho.

## As regras

- **Na hora.** Cada resposta entra no arquivo antes da pergunta seguinte. Sessão pode cair, e a fala dele não se reconstrói de memória.
- **Com as palavras dele.** A resposta entra literal. Se for longa, a parte que importa entra literal e o resto em resumo, dito como resumo.
- **A leitura fica separada.** O que o modelo entendeu vai em campo próprio, para o usuário poder dizer que não foi isso.
- **Um arquivo por conversa.** Conversa retomada no mesmo dia continua no mesmo arquivo. Em outro dia, arquivo novo, apontando para o anterior.
- **A pessoa sabe que existe.** O lugar do arquivo é dito uma vez, no começo, e de novo no fechamento. No meio, o chat fica só com a conversa. Se ela não quiser arquivo, não gravar.
- **Dado sensível fica de fora.** Nome de cliente final, saúde, documento e senha não entram, mesmo quando aparecem na fala. Trocar por uma descrição.

Pergunta avulsa, no meio de outro trabalho, não abre arquivo. De três perguntas
em diante, já é conversa e ganha arquivo próprio.

## O modelo

```markdown
---
tipo: conversa
data: AAAA-MM-DD
tema: <em poucas palavras>
status: em andamento | síntese aprovada pelo usuário em DD/MM
anterior: <arquivo da conversa anterior, se houver>
---

# Conversa: <tema>

## Síntese
<escrita no fechamento>

**O que ficou decidido.** <com as palavras do usuário>
**Palavras combinadas.** <o termo e o sentido dele neste trabalho>
**O que o modelo decidiu.** <as escolhas fáceis, listadas de uma vez, para o usuário mudar o que quiser>
**O que é suposição.** <cada uma, com o que a derrubaria>
**O que ficou em aberto.** <a pergunta, e com quem está a resposta: usuário, cliente ou pesquisa>
**Pedido pronto.** <um parágrafo que dá para colar em outra conversa>
**Próximo passo.** <uma linha>

## Os ramos da ideia

| Ramo | Quando abriu | Como ficou |
| --- | --- | --- |
| <a decisão> | <no pedido, ou depois de qual resposta> | <resolvido, aberto ou deixado de lado> |

## A conversa

### 1. <o assunto da pergunta>
- **Contexto trazido:** <o dado e a origem>
- **Leitura ou recomendação:** <uma frase>
- **Pergunta:** <como foi feita>
- **Resposta do usuário:** "<literal>"
- **O que mudou:** <o que a resposta confirmou, derrubou ou abriu>

## Perguntas guardadas
<as que surgiram e ainda não couberam, em ordem de importância>
```

Os campos do Four Points a que cada resposta serve podem entrar em "O que
mudou". É aí que a etapa seguinte procura a matéria.
