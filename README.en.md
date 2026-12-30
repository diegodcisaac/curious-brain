<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/banner-en-dark.jpg">
  <img src="assets/banner-en.jpg" alt="Banner. On the left, the name Curious Brain and the line: An interview led by the AI to clarify the idea before the work starts. On the right, Chocolat the bear at work">
</picture>

# Curious Brain

**Clarify an idea before you start the work, in an interview led by the AI, one question at a time.**

[Versão em português](README.md)

> **Language note.** The skill and its examples are written in Brazilian Portuguese.

A request made to an AI usually leaves out what matters most: the scene you observed, the word you avoid, the discomfort you have not yet put into words. The AI fills these gaps with assumptions, and the error appears only in the final result.

Curious Brain is a skill, a package of instructions for AI agents, that brings this conversation forward. The AI reads the existing material, researches the facts and asks what only you know. Each answer guides the next question, until no important point depends on an assumption. At the end, you receive a summary and a request ready to start the work.

## Example

The owner of a flower shop wanted to "show more of the shop" on Instagram. The case is fictional.

> **AI:** My guess is that people remember the story of who sent the flowers more than the flowers. What was the last order you told someone at home about?
>
> **Owner:** A gentleman who sent flowers to his ex-wife to thank her for their children. The note was beautiful. People put more care into the note than into the flowers.

The profile's theme shifted from the shop window to the notes. Read the [full conversation](skills/curious-brain/exemplos/floricultura-conversa.md) or [another case, which starts from a brief](skills/curious-brain/exemplos/farmacia-conversa.md), both in Portuguese.

## How to use it

Describe the subject to the AI or adapt one of these requests:

- "I have an idea, but I can't explain it yet. Ask me questions:"
- "I want to take better care of my business's Instagram. Help me think:"
- "I received this brief and want to talk before I start:"

Answer without worrying about form. Stories, hypotheses and "I don't know" are valid answers, and disagreement helps refine the idea. To speed things up, ask for the questions in rounds. To stop, say "enough".

## Deliverables

![Chocolat wears the scarf she knitted from the tangled yarn](assets/chocolat-cena.jpg)

1. The decisions made, in your own words.
2. The AI's assumptions, for you to correct.
3. The open questions and who can answer them.
4. A finished request, to use in another conversation or send to someone.

When the AI can write files, the conversation is also saved. The AI tells you the location, and you can decline.

## Limits

- **The interview moves one question at a time.** A fixed list would ignore the effect of each answer on the next question.
- **The answers are yours.** When the AI needs to assume something, it says so.
- **Small tasks do not need an interview.** For a caption or an adjustment, the AI does the work first and talks afterward.

## Installation

### In the Claude app, without a terminal

1. On the [main page of the repository](https://github.com/diegodcisaac/curious-brain), click **Code**, then **Download ZIP**. Unzip the file.
2. Open the `skills` folder and compress the `curious-brain` folder inside it.
3. In Claude, open **Plugins**, click **Add**, then **Upload plugin**, and send the compressed file. If the menu shows **Customize**, go to Skills, click **+**, then **Create skill** and **Upload a skill**.
4. Start a conversation and describe the idea.

Code execution must be enabled in the settings. If the menu differs, see the [official help](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### In Claude Code

```
/plugin marketplace add diegodcisaac/curious-brain
/plugin install curious-brain@curious-brain
```

### In other agents, with a terminal

```bash
npx skills add diegodcisaac/curious-brain -g
```

Requires [Node.js](https://nodejs.org) 22.20 or later. The `-g` option installs the skill for all projects.

## Credits

The method comes from [`grill-me`](https://www.aihero.dev/skills-grill-me), by Matt Pocock, which interviews a person until the idea is clear. Curious Brain applies this logic to marketing and branding. [CREDITOS.md](CREDITOS.md) (in Portuguese) records what belongs to the original author and what changed.

## Author

<img src="assets/chocolat.png" align="right" width="120" alt="Chocolat, a brown bear with a small white flower by her ear">

[Diego Isaac](https://diegoisaac.com.br) is a brand strategist who develops AI skills for strategy, branding and communication. Chocolat, the author's personal AI assistant, collaborated on the project. The tale [A ursa que sabia o norte e quis saber o destino](https://diegoisaac.com.br/chocolat.html), in Portuguese, imagines how that partnership began.

## License

[MIT](LICENSE).
