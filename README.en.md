<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Curious Brain and the line: A talk with your AI, one question at a time, until the idea gets clear. On the right, Chocolat the bear at work">
</picture>

# Curious Brain

**Have a loose idea? Talk it through with your AI, one question at a time, until it gets clear.**

[Versão em português](README.md)

> **Language note.** The skill and its examples are written in Brazilian Portuguese.

## What it does

![Chocolat wears the scarf she knitted from the tangled yarn](assets/chocolat-cena.jpg)

The AI reads what already exists, looks up the facts and asks what only you know. Each question comes with some context and a guess that may be wrong, so you can correct it. Each answer opens the next question, until nothing important is left assumed. You leave with a summary and a ready-to-paste request to start the work.

It helps with social media, campaigns, brand, events, writing and business decisions. See [a short invented conversation](skills/curious-brain/exemplos/floricultura-conversa.md) (in Portuguese) or read [the skill](skills/curious-brain/SKILL.md).

## Installation

In Claude Code:

```
/plugin marketplace add diegodcisaac/curious-brain
/plugin install curious-brain@curious-brain
```

In other agents, with [Node.js](https://nodejs.org) 22.20 or newer:

```bash
npx skills add diegodcisaac/curious-brain -g
```

In the Claude app, compress the `skills/curious-brain` folder and upload it. See the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

## Credits and license

The method comes from Matt Pocock's [`grill-me`](https://www.aihero.dev/skills-grill-me). Details in [CREDITOS.md](CREDITOS.md) (in Portuguese). Made by [Diego Isaac](https://diegoisaac.com.br), a brand strategist exploring AI, with the help of Chocolat, the personal AI assistant you see in the pictures. [MIT](LICENSE).
