<p align="center"><img src="assets/logo.png" alt="Finish Line" width="480"></p>

# Finish Line

**Turn a vague idea into a finished project, without the AI guessing what you want.**

Finish Line is a skill for Claude and Codex. It asks a few questions at a time, shows you pictures to choose from, and checks each part with you before it builds anything. It works for business systems, AI agents, apps, automations, documents and more.

> **AI assistant for a team, chapter 2 of 6: the first job**
>
> 1. What should it do first? *[pictures: sort the inbox, write replies, book meetings]*
> 2. When should it ask a person? *Every time, when it's about money, or when it isn't sure*
> 3. What do you want to see every morning? *[pictures: what it did, what needs you, what it wasn't sure about]*

## Install

### Claude app, on the web or a computer

1. Open [claude.ai/plugins](https://claude.ai/plugins).
2. Click **Add**, then **Add marketplace**.
3. Enter `KyleBuildsAI/finish-line`.
4. Open **Finish Line** and click **Add**.

It also shows up in Claude Code when you sign in there with the same account. If Claude ignores it, turn on **Code execution and file creation** in Settings, under Capabilities.

### Claude Code only

```
/plugin install KyleBuildsAI/finish-line
```

On an older version, run `/plugin marketplace add KyleBuildsAI/finish-line` and then `/plugin install finish-line@kylebuildsai`.

### Codex

In a terminal:

```
codex plugin marketplace add KyleBuildsAI/finish-line
codex plugin add finish-line@kylebuildsai
```

Then start a new Codex session.

### Cursor and others

You need [Node.js](https://nodejs.org) for this one. In a terminal:

```
npx skills add KyleBuildsAI/finish-line -g
```

## Use it

Start a chat or open your project folder, and say "finish line" with your idea. In Codex, those two words matter, because it picks skills by name.

- "Finish line: our team is buried in email."
- "Finish line: is this project still on track?"
- "Finish line: automate the rest." It makes the choices that are left while you sleep. It still waits for you before it spends money, publishes, or deletes something for good.

## How it works

1. **Chapters.** It splits the project into topics and goes through them with you, 3 questions at a time.
2. **Quick prototypes.** It builds one rough piece at a time in the real tool and aims to show it within 15 minutes. You keep it, change it or drop it. Small, clear changes happen right away.
3. **Concepts.** When the look is the open question, you pick from three pictures. Then it moves into the real tool.
4. **Tools.** Before a piece gets finished, it compares the best tools for the job, instead of using the one it knows best.
5. **Finish and check.** Nothing gets polished before you say yes. A helper that did not build it then tests it.

Before it builds something, it quotes the words you asked for it with. If it can't, it asks you.

It is one short page and keeps one page of notes, so your AI stays sharp in long sessions.

It never tells you which look to pick, because taste is yours.

## Updates

- **Claude app:** turn on **Sync automatically** for this marketplace, or click **Check for updates**.
- **Claude Code:** type `/plugin`, open **Marketplaces**, pick `kylebuildsai` and turn on auto-update.
- **Codex:** run `codex plugin marketplace upgrade`.
- **Cursor and others:** run `npx skills update`.

Your own list of favorite tools lives in `finish-line-toolbox.md` in your home folder, so an update never touches it.

## What it does on your computer

This is a page of instructions that your AI reads. There is no code in it and no tracking, and nothing is sent to me. In a project folder, it has your AI keep a one-page plan (`PLAN.md`) and a few rules (`AGENTS.md` and `CLAUDE.md`). If your notes have grown too long, it moves the old ones into an `archive` folder. It also has your AI search the web for current tools.

## Ideas and problems

[Open an issue](https://github.com/KyleBuildsAI/finish-line/issues). MIT license, made by [KyleBuildsAI](https://github.com/KyleBuildsAI).
