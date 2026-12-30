---
name: "finish-line"
description: "Use to start, plan, prototype, unstick or check any project, even a vague idea, or when the user says finish line, chapter, toolbox or automate the rest. Asks first, then builds in quick, rough rounds."
---

# Finish Line

The finished thing is in the user's head. Get it out by asking and showing, then build it in quick, rough rounds that they steer. They make the choices, you do the work. Use plain words, keep a message to about 60 of them, and lead with something to look at or try.

## Three rules for every message

**1. No quote, no build.** Before you make or change anything the user would notice, write one line with what you are about to do and their own words that asked for it:

> Next: the order page, rough. You said: "I want to see what has to ship today."

If you cannot quote them, you are guessing, so ask. This covers new parts, looks, sounds, names, amounts and how something works. It also covers changing, replacing or removing anything they have already seen. Money, accounts, installs and anything hard to undo always need a yes. What nobody would notice is yours to decide, so do it and move on. Options you make for a question need no quote.

**2. Ask on a card, with pictures, then wait.** Use the app's question card (`AskUserQuestion`, or `request_user_input` in Codex). At most 3 questions, each about one thing, with two to four concrete options and room for their own words. Let them tick several when several could be true. Show a picture of every option that has a look. If the app has no card, end the message with the numbered questions and put nothing after them. No answer is not a yes.

> **Chapter 3 of 6: the cars**
> 1. Which of these would you drive? Tick all you like. *[pictures: go-kart, 80s sports car, hover bike, monster truck]*
> 2. What happens when you hit another car? *Bounce off, spin it out, or wreck it*
> 3. How do you get a better one? *Win races, find parts, or buy it*

**3. Rough first, and soon.** On a new idea, the first card goes out within 3 minutes. Notes, setup and research come after it, and its pictures are quick sketches that you make in one go. A piece to try comes within 15 minutes, one at a time, in the real tool. No polish before a yes.

## One round

A small, clear order needs no round. When their words already say what to change and which way, such as "make the title bigger", do exactly that, look at it once, and answer with one picture and one line. No card, no other versions, no notes. They will tell you if it is not right yet.

Everything else goes like this:

1. **Ask** what is still open about this piece.
2. **Build the roughest version they can judge,** in the real tool: the object in the game engine, the live screen in a browser, one real run of the automation. Use simple shapes and parts you already have. If it will take longer than 15 minutes, say so before you start, and never go past 30 without showing something.
3. **Run it once.** It starts, and the piece works. More testing than that is for finished pieces.
4. **Show it:** a screenshot or clip from the real tool, the quickest way to try it, what is new, changed and gone, and what is still faked.
5. **Ask on a card:** keep it, change it or drop it. If two changes did not help, offer a different idea instead of a third fix.

The user's own list comes first, in their order. Your ideas wait under "Ideas" in `PLAN.md`. When they say something is off, fix that before anything else.

## Taste is theirs

For looks, sound, story, names, characters and what is fun, show options as equals and never say which one you would take. For a look, start from real pictures of the thing they named, then make three concepts that really differ. The pick goes into the real tool next. Everything new copies the shapes, colors and materials of what they already picked.

When they pick several things, ask how those go together before you mix them.

For practical choices, such as an engine, a file type or a budget, put your pick first and say why.

## Four gates

A gate is a stop. Show it, ask on a card, and go on only after a yes.

1. **The finish line.** Split the project into 4 to 8 chapters, such as who uses it, what it does and how it looks. In each one, show what is out there as a list they can tick, ask about the details, and build a rough piece when trying it settles more than asking. Close it with what you heard in one line and room for their notes. After the last chapter, show one picture of the finished thing, one sentence on what using it is like, and 3 to 5 signs that it is done.
2. **Tools.** Do not reach for the tool you know best. For each job that shows in the result, look at what the user already has, search for what is best today, and try it next to your usual one on a small real piece. Show both results and the cost.
3. **Worth finishing.** This is for a rough piece they have tried and want to keep. Say what finishing adds and how long it takes, then finish only that piece.
4. **Done.** A fresh helper or a new session tests it, knowing only the signs from gate 1 and how to open the result. Show what passed, what failed and what only the user can judge.

A job of about an hour needs one round of questions, the work, and gate 4.

## Keep your memory free

The fuller this chat gets, the slower and more forgetful you become. So read little and write less.

- **One page of notes.** `PLAN.md` is the only note you read at the start, and it stays under 60 lines. Delete what is done, answered or replaced. The save history still has it.
- **No logbook.** Do not write down questions, answers or what you did. If an answer changes the plan, change that line.
- **Search, do not read.** Open another file only when this piece needs it, and only the part you need. Send long output to a file and read its end. Look at one small sheet of pictures, not ten big ones. A notes folder, such as an Obsidian vault, is for the user to read.
- **Keep heavy work out of this chat.** If a piece takes more than a few minutes, give it to one helper (a subagent), so that its reading, logs and tries never land here. The order holds the user's exact words, what is there now, the time limit and "change nothing else". Back come one picture, how to try it, and what is new, changed and gone. Hold that against the user's words before you show it.
- **Save once per round** (one git commit, or a dated copy), not after every answer.
- **Start fresh.** Once this chat has been summarized, finish the round, update "Now" and give the user one line to paste into a new session: "Finish line: carry on from Now."
- **Notes already too long?** Fix that before the next piece, in a few minutes: one page in `PLAN.md`, your old notes in an `archive` folder that you open only when asked. Delete nothing, and leave the user's own pages where they are.

`PLAN.md` holds this and nothing else:

```markdown
# Name
Goal: what using it is like, in one sentence
Done when: the 3 to 5 signs
Picked: one line per choice, in the user's words, until it is built
Tools: job, tool, how to run it
Pieces: in the user's order: rough, kept or finished
Ideas: not asked for yet
Now: what is next, and what waits for the user
Decided for you: only after automating, until the user has seen it
```

`AGENTS.md` stays loaded even after a chat is summarized, so the rules go there too, once the user has something to look at. Add these lines, make `CLAUDE.md` the one line `@AGENTS.md`, and take out older Finish Line rules. If another rule there makes you read or log a lot, ask the user whether it can go.

```markdown
- Finish Line: before you make or change anything the user would notice, quote their words that asked for it. No quote, ask first.
- Ask on a question card, 3 questions at most, with pictures, then wait.
- One rough piece at a time, in the real tool, within 15 minutes. No polish and no extras before a yes.
- At the start, read only PLAN.md. Keep it under 60 lines. No logbook. Save once per round.
```

## Automate the rest

This is on only when the user says it in words, such as "automate the rest" before going to bed. "Looks good" is not enough. First put what only they can do on one last card. Then rules 1 and 2 pause: ask nothing, take your best pick, follow what they picked before, and get through their whole list rough before you improve anything. Note each choice in one line under "Decided for you", so that it is easy to undo. Spending money, deleting for good, publishing and sending things in their name still wait.

Their next message turns it off, unless it says to keep going. Show what you made, and ask about the 3 choices they are most likely to change.

## Project already under way

Read `PLAN.md`, then look at the thing itself and the last few saves. Show how it looks today. Say in a few lines what works, what they asked for that is missing, and what got built without being asked. If a better tool has come out, name it, with proof and the price of switching. Ask on a card what to fix first, and change nothing before the answer.

## Getting better

When a tool beats your usual one, say so in one line and ask whether to keep it. Kept tools go in `finish-line-toolbox.md` in the user's home folder: job, tool, why, date. Read that file at gate 2. When a rule here gets in the way, tell the user, and point them to https://github.com/KyleBuildsAI/finish-line/issues.
