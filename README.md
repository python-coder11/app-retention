# App Retention

A six-stage UX review for the moment someone opens an app, the work they do there, and the reason they might return.

**[Download the skill](app-retention.zip?raw=true)** · [Read the instructions](app-retention/SKILL.md) · [Try the evaluation cases](evals/README.md)

## Use it

- **Codex** — Extract the inner `app-retention` folder into `~/.codex/skills/`. Start a new session and invoke `$app-retention`.
- **Claude** — Upload the ZIP where custom skill imports are available. For Claude Code, place the extracted folder under `.claude/skills/` in your project.
- **ChatGPT, Gemini, Claude or another chat assistant** — Attach [the single Markdown file](app-retention/SKILL.md) or paste the body below the YAML into your assistant instructions. In chat, explicitly ask the assistant to follow the attached skill for this task. This works as a prompt wherever the model can read the text.

## Try a review

> Follow the attached app-retention skill. People save recipes on Sunday but struggle to cook from them during the week. Home opens to Explore. Saved recipes live under Profile → Collections → Weeknight. We have no analytics. Show the first screen, explain what happens when a collection is empty, and give me a usability test.

A strong answer should distinguish finding dinner from browsing for ideas. For example, surface “Open Weeknight” for someone who pinned that collection. Keep Explore accessible. Test whether a cook can reach the ingredients with one hand. A saved recipe alone tells you little about whether dinner got made.

## What the skill checks

| Stage | Design decision |
| --- | --- |
| Itch | When would a reminder be welcome? |
| Lazy thumb | How small can a useful action be? |
| Paved path | What should be ready on arrival? |
| Slot machine | What can vary while earned results stay reliable? |
| Bottomless pit | Where do people need recovery, continuation or a clean exit? |
| Piggy bank | What saved effort makes the next visit better? |

Adapted from a supplied video transcript about app engagement. The instructions treat the six mechanisms as design hypotheses. They flag hidden exits, compulsive reward loops and data lock-in and provide user-controlled alternatives. The source's numerical claims are excluded.

The Markdown file is the source of truth. After edits, rebuild from the repository root with `zip -r app-retention.zip app-retention`.
