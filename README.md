<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-pt-dark.jpg">
  <img src="assets/banner-pt.jpg" alt="Banner. À esquerda, o nome Curious Brain e a frase: Uma conversa com a IA, com uma pergunta por vez, até a ideia ficar clara. À direita, a ursa Chocolat em cena">
</picture>

# Curious Brain

**Tem uma ideia solta? Converse com a IA, uma pergunta por vez, até ela ficar clara.**

[English version](README.en.md)

Quando a gente pede um trabalho à IA, costuma deixar de fora o que mais importa: a cena que viu, a palavra que evita, o incômodo que ainda não virou frase. A IA preenche esse buraco sozinha, e o erro só aparece no fim.

Aqui a conversa vem antes. A IA lê o que já existe, pesquisa o que é fato e pergunta o que só você sabe. Cada resposta abre a próxima pergunta, até não sobrar nada importante suposto. No fim, você sai com um resumo e um pedido pronto para começar o trabalho.

## Veja funcionando

A dona de uma floricultura queria "mostrar mais a floricultura" no Instagram. O caso é inventado.

> **IA:** Meu palpite é que as pessoas guardam a história de quem mandou a flor mais do que a flor. Qual foi o último pedido que você contou para alguém em casa?
>
> **Ela:** Um senhor que mandou flor pra ex-mulher agradecendo pelos filhos. O bilhete era lindo. O povo capricha mais no bilhete que na flor.

O assunto passou da vitrine para os bilhetes. [Leia a conversa inteira](skills/curious-brain/exemplos/floricultura-conversa.md) ou veja [outra, que parte de um briefing](skills/curious-brain/exemplos/farmacia-conversa.md).

## Experimente

Copie um destes e complete com o seu assunto:

- "Tenho uma ideia, mas ainda não sei explicar. Me pergunta:"
- "Quero cuidar melhor do Instagram do meu negócio. Me ajuda a pensar:"
- "Recebi este briefing e quero conversar antes de começar:"

Responda do jeito que sair. Vale história, palpite e "não sei". Discorde à vontade, porque é aí que a ideia melhora. Se quiser ir mais rápido, peça as perguntas em rodada. Para parar, diga "chega".

## O que você recebe

![Chocolat veste o cachecol que tricotou com o novelo que estava embaraçado](assets/chocolat-cena.jpg)

1. O que ficou decidido, com as suas palavras.
2. O que a IA supôs, para você corrigir.
3. O que ainda está em aberto, e quem sabe a resposta.
4. Um pedido pronto, para colar em outra conversa ou mandar a alguém.

Onde a IA pode gravar arquivos, a conversa também fica salva. Ela avisa onde, e você pode dizer que não quer.

## O que ela não faz

- **Não despeja uma lista de perguntas.** É uma por vez, porque cada resposta muda a próxima.
- **Não responde por você.** Quando precisa supor, avisa.
- **Não segura trabalho pequeno.** Para uma legenda ou um ajuste, ela faz primeiro e conversa depois.

## Instalação

### No aplicativo Claude, sem terminal

1. Nesta página, clique em **Code**, depois em **Download ZIP**, e descompacte o arquivo.
2. Abra a pasta `skills` e compacte a pasta `curious-brain` que está dentro dela.
3. No Claude, abra **Plugins**, clique em **Add** e em **Upload plugin**, e envie o arquivo. Se o seu menu mostrar **Customize**, vá em Skills, clique em **+**, em **Create skill** e em **Upload a skill**.
4. Abra uma conversa e conte a sua ideia.

A execução de código precisa estar ligada nas configurações. Se o menu estiver diferente, veja a [ajuda oficial](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### No Claude Code

```
/plugin marketplace add diegodcisaac/curious-brain
/plugin install curious-brain@curious-brain
```

### Em outros agentes, com terminal

```bash
npx skills add diegodcisaac/curious-brain -g
```

Precisa do [Node.js](https://nodejs.org) 22.20 ou mais novo. O `-g` instala para todos os seus projetos.

## Créditos

O método vem da [`grill-me`](https://www.aihero.dev/skills-grill-me), de Matt Pocock, que entrevista a pessoa até a ideia ficar clara. A curious-brain leva essa lógica para marketing e marca. O que é dele e o que mudou está em [CREDITOS.md](CREDITOS.md).

## Autor

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, uma ursa marrom com uma pequena flor branca junto à orelha">

Feito por [Diego Isaac](https://diegoisaac.com.br), estrategista de marcas explorando a IA, com a ajuda da Chocolat, a assistente pessoal de IA que aparece nas imagens desta página.

## Licença

[MIT](LICENSE).
