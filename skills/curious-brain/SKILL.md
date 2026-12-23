---
name: curious-brain
description: >-
  Conversa com o usuário até os dois terem o mesmo entendimento de um trabalho:
  uma pergunta por vez, cada uma com contexto e uma leitura arriscada, e tudo
  registrado. Use quando ele trouxer uma ideia ainda solta, quiser pensar em voz
  alta, pedir "me pergunta", "me entrevista", "aperta essa ideia", "vamos
  conversar sobre isso" ou "grill me", e quando quiser melhorar um Four Points
  antes de fechar. Serve para estratégia, marca, campanha, redes sociais, texto
  e decisão de negócio.
license: MIT
---

# curious-brain

Conversar até haver um entendimento só. O usuário esteve na sala com o cliente
e sabe o que importa ali; o modelo não lê a cabeça dele, por melhor que seja.
Tudo o que não se pergunta vira decisão que o modelo tomou sozinho e que só
aparece depois da peça pronta.

É uma conversa, e o usuário conduz. Quem pergunta traz matéria: um dado do
projeto, uma frase do briefing, uma ideia estranha de outro setor, uma leitura
que pode cair. A insistência está em ir até o fim, e nunca no tom.

## Lê antes

1. `referencias/perguntas.md`: a forma da pergunta e o que fazer com cada resposta.
2. O que o projeto já tem: briefing, pesquisa, conversas anteriores e, se houver, as preferências do usuário e o que se sabe do cliente. O que já foi respondido não se pergunta de novo.

## Recebe

Qualquer coisa: uma frase, um áudio transcrito, um briefing, um incômodo, um
Four Points escrito. Ideia vaga é bom começo.

## Entrega

O entendimento, e o registro dele, escrito enquanto a conversa acontece, em
`conversas/AAAA-MM-DD-<tema>.md`. Se o projeto já tem um lugar para isso, vale o
lugar dele. O arquivo nasce na primeira resposta do usuário, na forma de
`referencias/registro.md`. Onde não dá para gravar arquivo, a síntese vai na
própria conversa.

## Quando vale

Vale quando errar sai caro: posicionamento, campanha, plano, peça de muitas
páginas, qualquer coisa difícil de desfazer. Em trabalho pequeno (uma legenda,
um ajuste, uma mensagem), fazer primeiro e alinhar em cima do resultado.

Se o assunto é grande demais para uma conversa, propor a divisão e começar pela
parte que segura as outras.

## O caminho

1. **Chegar sabendo.** Ler o que existe antes da primeira pergunta. Fato é trabalho do modelo: número, data, mercado e histórico se pesquisam. Decisão, intenção, clima e o que o usuário viu se perguntam. O modelo nunca responde por ele.
2. **Abrir pela pessoa.** Quem vive isso, em que momento, o que o usuário viu acontecer.
3. **Seguir a árvore.** Cada decisão abre outras. Perguntar primeiro a que destrava mais, e só o que já dá para responder. Uma por vez. Quando ele disser algo forte, ficar ali mais uma pergunta.
4. **Afinar as palavras.** Palavra que aceita dois sentidos ("proximidade", "engajar", "premium") se resolve na hora: o que ela quer dizer neste trabalho? O sentido combinado entra no registro e vale dali em diante.
5. **Usar os roteiros como apoio.** `referencias/por-trabalho.md` abre a conversa, conforme o pedido: redes sociais, campanha, marca, texto. `referencias/quatro-campos.md` entra quando ela chega à estratégia. Um não exclui o outro.
6. **Devolver o que está de pé.** A cada quatro ou cinco respostas, até três linhas com as palavras dele, emendadas na próxima pergunta.
7. **Fechar.** Quando só sobrarem escolhas fáceis, não perguntar uma a uma: decidir todas, listar de uma vez e deixar o usuário mudar o que quiser. Mostrar a síntese e o próximo passo.

*Sai quando:* o usuário diz que o entendimento é esse. Acabarem as perguntas não
basta, e nenhuma peça começa antes disso. Amostra para ele reagir não é peça.

## Quando conversar não resolve

- **Precisa ver para responder.** Tom de uma legenda, cara de um deck, ritmo de um roteiro. Parar de perguntar, fazer duas ou três amostras rápidas e voltar com elas.
- **A resposta está com outra pessoa.** Montar um questionário para ela, com `referencias/para-outra-pessoa.md`, e seguir pelo que não depende disso.
- **O usuário não está na sessão.** Escrever a pergunta no registro, com a hipótese usada para seguir e o que muda se ela estiver errada.

## Quando o Four Points já existe

Dizer em uma frase o que merece ficar, e só se algo merece. Depois, ir ao ponto
que segura os outros e perguntar por ele. Os campos servem para achar onde
perguntar, e não para reprovar um pensamento no meio. Pedido de avaliação ou de
nota é outro trabalho.

## Ao fechar

- Cada resposta está no registro, com as palavras do usuário.
- Pergunta que ele achou ruim, óbvia ou travada fica anotada no registro, para não se repetir.
- Recomendar o próximo passo e, com o sim dele, seguir na mesma sessão, enquanto a conversa está viva.

Uma conversa inteira está em `exemplos/farmacia-conversa.md`. De onde vem o
método: `referencias/origem.md`.
