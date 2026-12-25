![curious-brain](assets/banner.png)

# Curious Brain

**Conversa sobre a ideia, uma pergunta por vez, até vocês dois estarem falando da mesma coisa.**

Uma skill para agentes de IA (Claude Code, Claude e outros compatíveis com o formato [Agent Skills](https://agentskills.io)), feita para quem trabalha com estratégia, marketing e comunicação. Em português.

[English version](README.en.md)

## O que esta skill faz

Quem pede um trabalho a um agente costuma deixar de fora o que mais importa: a cena que viu na visita, a palavra que o cliente evita, o incômodo que ainda não virou frase. O agente preenche esse buraco por conta própria, e o erro só aparece na peça pronta.

Esta skill inverte a ordem. O agente lê o que existe, pesquisa o que é fato e pergunta o que só você sabe. Cada pergunta chega com contexto e com uma leitura que pode estar errada, para você corrigir. As respostas ficam registradas com as suas palavras.

Há roteiros para redes sociais, campanha, marca, evento, texto, decisão de negócio e para os quatro campos do Four Points.

Leia a skill inteira em [`skills/curious-brain/SKILL.md`](skills/curious-brain/SKILL.md).

## Veja funcionando

[Uma conversa curta](skills/curious-brain/exemplos/farmacia-conversa.md) sobre o programa de fidelidade de uma rede de farmácias. O caso é inventado.

## Instalação

### Claude Code

```
/plugin marketplace add diegodcisaac/curious-brain
/plugin install curious-brain@curious-brain
```

### Manual

```bash
git clone https://github.com/diegodcisaac/curious-brain.git
cp -R curious-brain/skills/curious-brain ~/.claude/skills/
```

## Como usar

- "Me pergunta: estou com uma ideia para o Instagram de uma cooperativa."
- "Aperta esse Four Points."
- "Quero pensar em voz alta sobre esse briefing."

## O que esta skill não faz

- **Não manda lista de perguntas.** É uma por vez, porque cada resposta muda a próxima.
- **Não responde por você.** Quando precisa supor, a suposição fica à vista.
- **Não escreve a estratégia.** Ela entrega o entendimento de que a estratégia parte.

## Créditos

A ideia vem da skill `grill-me`, de Matt Pocock. O que é dele e o que mudou está em [CREDITOS.md](CREDITOS.md).

## Autor

Feito por [Diego Isaac](https://github.com/diegodcisaac), estrategista de comunicação.

## Licença

[MIT](LICENSE).
