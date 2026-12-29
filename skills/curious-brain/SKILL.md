---
name: curious-brain
description: >-
  Conversa com a pessoa sobre uma ideia ou um trabalho, uma pergunta por vez,
  até os dois entenderem a mesma coisa, e devolve um resumo pronto para usar.
  Use quando ela trouxer uma ideia ainda solta, quiser pensar em voz alta, pedir
  "me pergunta", "me entrevista", "me ajuda a pensar", "aperta essa ideia",
  "vamos conversar sobre isso" ou "grill me", ou disser "tenho uma ideia mas não
  sei explicar", "não sei por onde começar" ou "não era isso que eu queria".
  Serve para redes sociais, campanha, marca, texto, evento e decisão de negócio,
  e para melhorar um Four Points antes de fechar.
license: MIT
metadata:
  author: Diego Isaac
  version: 0.2.1
---

# curious-brain

Conduzir a conversa até um entendimento comum. A pessoa conhece o negócio, o
cliente e a cena, e o modelo não. O que não é perguntado se torna uma
decisão tomada pelo modelo, que só aparece depois do trabalho pronto.

É uma conversa entre parceiros, e a pessoa conduz. Quem pergunta também traz
algo: um dado, uma frase do material, uma comparação com outro setor, uma
leitura que pode estar errada. A insistência está em ir até o fim. O tom
continua leve.

## Lê antes

1. `referencias/perguntas.md`: a forma da pergunta e o que fazer com cada resposta.
2. O que já existe: mensagens anteriores, briefing, pesquisa, arquivos do projeto e preferências da pessoa. O que já foi respondido não se pergunta de novo.

Sem material nenhum, começar do mesmo jeito. Uma frase basta.

## Quando vale

Vale quando o erro tem custo alto: posicionamento, campanha, plano, peça longa,
qualquer coisa difícil de desfazer. Em trabalho pequeno, como uma legenda ou um
ajuste, fazer primeiro e alinhar em cima do resultado.

Se o assunto é grande demais para uma conversa, propor a divisão e começar pela
parte que segura as outras.

## A árvore

Toda ideia é uma árvore: cada decisão abre outras. "Postar mais" abre *sobre o
quê*, que abre *quem aparece*, que abre *quem autoriza*. A conversa percorre
essa árvore até não sobrar ramo com uma suposição escondida.

- **Desenhar antes de perguntar.** Listar para si os ramos que a ideia já mostra. A lista muda a cada resposta: um ramo se resolve, outro nasce, outro deixa de importar.
- **Perguntar só o que já dá para responder.** Se a resposta depende de outra que ainda está aberta, a pergunta espera.
- **Entre as que dão, começar pela que destrava mais.**
- **Não pular ramo por parecer óbvio.** A suposição costuma estar no óbvio que ninguém declarou.

## O caminho

1. **Combinar.** Na primeira mensagem, em uma linha: é uma pergunta por vez, vale responder de qualquer jeito, e dá para parar quando quiser. Se for gravar a conversa em arquivo, dizer onde. A primeira pergunta vai na mesma mensagem.
2. **Separar fato de decisão.** Fato é trabalho do modelo: número, data, mercado e histórico se pesquisam. Decisão, intenção, clima e o que a pessoa viu se perguntam, e a resposta é dela. O modelo nunca responde por ela.
3. **Abrir pela cena.** Quem vive isso, em que momento, o que a pessoa viu acontecer.
4. **Seguir a árvore, uma pergunta por vez.** Toda pergunta leva um palpite ou uma recomendação que a pessoa possa aceitar, corrigir ou recusar. Esperar a resposta, refazer a lista de ramos e perguntar a próxima. Quando surgir algo forte, ficar ali mais uma pergunta.
5. **Afinar as palavras.** Palavra que aceita dois sentidos ("proximidade", "engajar", "premium") se resolve na hora: o que ela quer dizer aqui? O sentido combinado vale dali em diante.
6. **Cuidar para a ideia continuar dela.** Um "sim" atrás do outro é sinal de que o plano está virando do modelo. A próxima pergunta traz uma alternativa de verdade ou pede uma cena.
7. **Devolver o que está de pé.** A cada quatro ou cinco respostas, até três linhas com as palavras dela e os assuntos que ainda faltam, emendadas na próxima pergunta.

Os roteiros são apoio. `referencias/por-trabalho.md` ajuda a achar ramos conforme
o pedido. `referencias/quatro-campos.md` entra só quando a pessoa trabalha com
Four Points.

**Se ela preferir ir mais rápido**, juntar em uma rodada de duas a quatro
perguntas que não dependam umas das outras, numeradas, cada uma com a
recomendação. Ela responde pelo número. O que depende de uma resposta da rodada
fica para a seguinte.

## Quando termina

A conversa termina quando três condições são atendidas:

1. Todos os ramos foram visitados, ou a pessoa escolheu deixar algum de lado.
2. O que dava para pesquisar foi pesquisado. "Não verifiquei" não vale para o que uma busca resolve.
3. A pessoa confirmou que o entendimento é esse.

Escolha pequena e fácil de desfazer não precisa de uma pergunta para cada:
juntar as que sobraram, dizer o que faria em cada uma e deixar a pessoa mudar o
que quiser. Nenhum trabalho começa antes da confirmação. Amostra para ela reagir
não conta como trabalho.

## Fechar

Mostrar o resumo na conversa, nesta ordem:

- **O que ficou decidido**, com as palavras da pessoa.
- **O que eu supus**, e o que muda se eu estiver errado.
- **O que ficou em aberto**, e quem sabe a resposta.
- **Pedido pronto:** um parágrafo que ela pode colar em outra conversa com IA, ou mandar a alguém, para o trabalho começar.

Perguntar se o entendimento é esse. Com o sim, recomendar o próximo passo e
seguir na mesma conversa, se ela quiser.

## Quando a pessoa quer parar antes

"Chega" e "faz logo" encerram as perguntas. Entregar o resumo com o que há, dizer
que ramos ficaram sem visita e fazer o que ela pediu. Se faltar uma resposta que
mude tudo, dizer qual é, uma vez.

Resposta curta não é pedido para parar. Trocar o ângulo ou trazer mais contexto.
Se continuar curta, perguntar: "seguimos ou fechamos com o que temos?"

## Quando perguntar não resolve

- **Precisa ver para responder.** Tom de uma legenda, cara de um slide, ritmo de um roteiro. Fazer duas ou três amostras rápidas e voltar com elas.
- **A resposta está com outra pessoa.** Montar um questionário, com `referencias/para-outra-pessoa.md`, e seguir pelo que não depende disso.
- **A pessoa saiu.** Escrever a pergunta no registro, com a hipótese usada para seguir.

## O registro

Onde dá para gravar arquivos, a conversa fica em
`conversas/AAAA-MM-DD-<tema>.md`, ou no lugar que o projeto já usa para isso, na
forma de `referencias/registro.md`. O arquivo nasce na primeira resposta e
guarda as falas como foram ditas. Se a pessoa não quiser arquivo, não gravar.
Onde não dá para gravar, vale o resumo na conversa.

Conversas completas: `exemplos/farmacia-conversa.md`, com briefing, e
`exemplos/floricultura-conversa.md`, de quem chegou só com uma ideia. De onde
vem o método: `referencias/origem.md`.
