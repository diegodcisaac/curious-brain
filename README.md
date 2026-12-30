<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Curious Brain e a frase: Uma entrevista conduzida pela IA para esclarecer a ideia antes do trabalho. À direita, a ursa Chocolat em cena">
</picture>

# Curious Brain

**Esclareça uma ideia antes de começar o trabalho, em uma entrevista conduzida pela IA com uma pergunta por vez.**

[English version](README.en.md)

Um pedido feito à IA costuma omitir o que mais importa: a cena observada, a palavra que você evita, o incômodo que ainda não formulou. A IA preenche essas lacunas com suposições, e o erro só aparece no resultado final.

O Curious Brain é uma skill, um pacote de instruções para agentes de IA, que antecipa essa conversa. A IA lê o material existente, pesquisa os fatos e pergunta o que só você sabe. Cada resposta orienta a pergunta seguinte, até que nenhum ponto importante dependa de suposição. Ao final, você recebe um resumo e um pedido pronto para iniciar o trabalho.

## Exemplo

A dona de uma floricultura queria "mostrar mais a floricultura" no Instagram. O caso é fictício.

> **IA:** Meu palpite é que as pessoas guardam a história de quem mandou a flor mais do que a flor. Qual foi o último pedido que você contou para alguém em casa?
>
> **Ela:** Um senhor que mandou flor pra ex-mulher agradecendo pelos filhos. O bilhete era lindo. O povo capricha mais no bilhete que na flor.

O tema do perfil passou da vitrine para os bilhetes. Leia a [conversa completa](skills/curious-brain/exemplos/floricultura-conversa.md) ou [outro caso, que parte de um briefing](skills/curious-brain/exemplos/farmacia-conversa.md).

## Como usar

Descreva o assunto à IA ou adapte um destes pedidos:

- "Tenho uma ideia, mas ainda não sei explicar. Me pergunta:"
- "Quero cuidar melhor do Instagram do meu negócio. Me ajuda a pensar:"
- "Recebi este briefing e quero conversar antes de começar:"

Responda sem se preocupar com a forma. Histórias, hipóteses e "não sei" são respostas válidas, e a discordância ajuda a refinar a ideia. Para acelerar, peça as perguntas em rodadas. Para encerrar, diga "chega".

## Entregas

![Chocolat veste o cachecol que tricotou com o novelo que estava embaraçado](assets/chocolat-cena.jpg)

1. As decisões tomadas, com as suas palavras.
2. As suposições da IA, para sua correção.
3. As questões em aberto e quem pode respondê-las.
4. Um pedido pronto, para usar em outra conversa ou enviar a alguém.

Quando a IA pode gravar arquivos, a conversa também é salva. Ela informa o local, e você pode recusar a gravação.

## Limites

- **A entrevista avança com uma pergunta por vez.** Uma lista fechada ignoraria o efeito de cada resposta sobre a pergunta seguinte.
- **As respostas são suas.** Quando precisa supor, a IA avisa.
- **Tarefas pequenas dispensam a entrevista.** Em uma legenda ou um ajuste, a IA executa primeiro e conversa depois.

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code** e em **Download ZIP**. Descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `curious-brain`, que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin** e envie o arquivo compactado. Se o menu exibir **Customize**, acesse Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Inicie uma conversa e descreva a ideia.

A execução de código precisa estar ativada nas configurações. Se o menu for diferente, consulte a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/curious-brain
/plugin install curious-brain@curious-brain
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/curious-brain -g
```

Requer [Node.js](https://nodejs.org) 22.20 ou superior. A opção `-g` instala a skill para todos os projetos.

## Créditos

O método vem da [`grill-me`](https://www.aihero.dev/skills-grill-me), de Matt Pocock, que entrevista a pessoa até a ideia ficar clara. O Curious Brain aplica essa lógica a marketing e marca. O arquivo [CREDITOS.md](CREDITOS.md) registra o que é do autor original e o que mudou.

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

[Diego Isaac](https://diegoisaac.com.br) é estrategista de marcas e desenvolve skills de IA para estratégia, marca e comunicação. A Chocolat, sua assistente pessoal de IA, colaborou no projeto. O conto [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html) imagina como essa parceria começou.

## Licença

[MIT](LICENSE).
