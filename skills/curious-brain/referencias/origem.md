# De onde vem o método

A curious-brain parte da skill `grill-me`, de Matt Pocock, que faz o agente
entrevistar a pessoa antes de planejar um software
([mattpocock/skills](https://github.com/mattpocock/skills), licença MIT).

A página da skill está em [aihero.dev/skills-grill-me](https://www.aihero.dev/skills-grill-me).

A pesquisa foi feita em 2026-12-23, em vídeos e textos dele, e conferida em
2026-12-25 com a página e com o texto atual da `grilling`, que é o motor da
`grill-me`. As ideias estão em
paráfrase, com o minuto. As transcrições são as automáticas do YouTube, e nem
todos os vídeos foram vistos inteiros.

## As ideias que vieram dele

| Ideia | Onde |
|---|---|
| Modelo mais inteligente não elimina a distância entre a pessoa e o agente: ele não sabe a que você dá valor. | [The Pragmatic Engineer](https://www.youtube.com/watch?v=4DhcSPkEbwI&t=2220s), 37:00 a 38:00 |
| O que se busca é a ideia comum entre quem cria junto. O conceito e a árvore de decisões são de Frederick Brooks, em *The Design of Design*. | [palestra na AI Engineer](https://www.youtube.com/watch?v=v4F1gFy-hqg&t=307s), 5:07 a 6:09 |
| O modo de planejamento tem pressa de entregar um plano. A entrevista segura isso. | [cinco skills](https://www.youtube.com/watch?v=EJyuu6zlQCg&t=138s), 2:18 a 2:35 |
| É conversa, e a pessoa conduz. Quem só concorda sai com um plano que não é seu. | [nove erros](https://www.youtube.com/watch?v=UzMNBN6xLLA&t=345s), 5:45 a 6:52 |
| Há pergunta que depende de ver. Para essas, faz um protótipo e volta. | nove erros, 1:35 a 3:41 |
| Assunto grande demais se divide antes. | nove erros, 3:41 a 5:45 |
| As respostas são o que há de mais valioso ali, e não se jogam fora. | nove erros, 6:52 a 8:37 |
| Sem vocabulário comum, a conversa se repete. | [grill with docs](https://www.youtube.com/watch?v=6BB6exR8Zd8&t=167s), 2:47 a 6:38 |
| O que é pequeno e fácil de desfazer se alinha depois de feito. | The Pragmatic Engineer, 1:12:56 a 1:14:42 |
| Quando a resposta está com outra pessoa, as perguntas viram documento. | [versão 1.2](https://www.youtube.com/watch?v=gaDdrDdczO4&t=246s), 9:05 a 9:48 |

## A lógica que se mantém

- A ideia é uma árvore, em que cada decisão abre outras.
- Só se pergunta o que já dá para responder com o que foi decidido até ali.
- Toda pergunta leva uma posição do modelo.
- Fato o modelo pesquisa. Decisão é da pessoa.
- Termina quando todos os ramos foram visitados, nada ficou suposto em silêncio e a pessoa confirmou.
- Antes da confirmação, nenhum trabalho começa.

## O que mudou aqui

| Lá | Aqui |
|---|---|
| planejamento de software | marketing, marca, texto e decisão de negócio |
| resposta recomendada em toda pergunta | só nas de decisão. Nas de descoberta entra uma leitura que pode estar errada, porque resposta pronta fecha a memória de quem responde |
| perguntas em rodadas, com uma por vez como opção | uma por vez, com rodada como opção. As escolhas pequenas do fim o modelo junta e lista |
| entrevistador adversário | parceiro curioso: a insistência fica, o confronto sai |
| glossário do código | palavras combinadas |
| guarda termos e decisões, ou nada | guarda a conversa, se a pessoa quiser, e entrega um pedido pronto |
