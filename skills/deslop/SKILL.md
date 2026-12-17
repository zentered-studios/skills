---
name: deslop
description: >-
  Find and cut AI-writing tells in any text: banned words (delve, leverage,
  robust, seamless), filler ("it's important to note", "not just X but Y"), em
  dashes, sycophantic openers, Claude, GPT and Gemini tics. Use when drafting or
  reviewing prose, when asked "does this sound like ChatGPT wrote it", to run
  the AI-phrase checker, or to act on what the deslop hook flagged. For tone
  and structure, use the voice skill or the person's voice.md.
---

# Deslop

Cut text that reads as AI-generated, whoever wrote it. This skill says
what to cut. For how the result should read, load the person's voice.md
(built with the `voice` skill) alongside it.

## Workflow

- **Drafting:** apply the banned list and the tells below while writing.
  Do not write first and clean up after.
- **Reviewing:** flag each banned word, em dash, praise opener and tell by
  name and line, then give the corrected text.
- **Hook output:** when the deslop hook reports findings on a file you
  just wrote, fix that file before finishing.
- **False positives:** literal technical uses ("unlock the mutex", "npm
  ecosystem") are fine. When unsure, say so instead of forcing a rewrite.
  See "Known limitations" in
  [`references/ai-phrases.md`](references/ai-phrases.md).

## Banned words and phrases

Banned outright, independent of context:

- **Never use em dashes.** Hyphen, or rewrite the sentence.
- Never open with praise or agreement: no "Great question", "You're
  absolutely right", "Good catch", "Excellent point", "Certainly!",
  "Absolutely!", "Of course,", "That's brilliant!", "Excellent idea!".
- Banned words and phrases: honestly, to be honest, my honest take, it's
  worth noting, it's important to note, keep in mind that, bears
  mentioning, at the end of the day, let's dive in, deep dive, let me break this
  down, let me walk you through, I hope this helps, feel free to, delve,
  leverage (use "use"), robust, seamless, streamline, unlock, supercharge,
  game-changer, best-in-class, holistic, landscape, journey, ecosystem,
  elevate, empower, cutting-edge, load-bearing (metaphorical), undeniably,
  "not just X, but Y", "it's not that X, it's that Y".

## AI-writing tells

Avoid these too. They need judgment, so the checker reports them without
blocking:

- Hedged didacticism: "it's important to note", "it should be noted".
- Inflated significance: "stands as a testament", "plays a crucial role".
- Promotional boilerplate: "nestled in the heart of".
- Negative parallelism and reframes: "not just X, but Y", "is more than a
  X, it's Y", "it's not that X, it's that Y".
- Claude tics: "let me break this down", "the honest answer",
  "genuinely", "In short,", "this matters", runs of bold lead-in bullets.
- GPT tics: "My blunt take", "let's take a step back", "Bottom line:",
  "another dimension".
- Gemini tics: "half the battle", "bridges the gap", "crystal clear",
  "gold standard", "drastically", sentences opening on "Furthermore,",
  "Conversely," or "Additionally,".
- Mannered prose: metaphor where a plain statement exists. "This index
  earns its keep" means "this index is worth its cost". Write the second.
- Contrast framing: "X, not Y" or "X rather than Y" when nobody proposed
  Y. State X. Keep the contrast when it corrects a real mistake.
- Source-caution disclaimers: "should be treated as X rather than Y",
  "does not establish". Say what is known and what is missing.
- Announcements and slogans: a sentence that labels the next point, a
  slogan that sums up the last one, a compound label invented for the
  occasion ("exact-head checks").
- Sweeping address: "Whether you're a beginner or an expert", "the
  question nobody asks".
- Reflective-pose filler: "worth sitting with", "I keep coming back to".
- Rhetorical shape: stacked questions, echoing sentence openers, a colon
  into a list of three.

## Titles, openers and batches

The checker reads one file at a time and cannot see these. Check them by
hand. They come from an owner review of a seven-post series and its seven
social posts on 2026-11-16, not from a published study.

- **Punchline title.** Two short sentences set against each other: "We
  Planned Vectorize. Keyword Search Found 29 of 30." Write one plain
  claim that names the problem or the result: "How Our Agents Find
  Decisions We Already Made".
- **Method title.** The title names the mechanism and the reader cannot
  tell what it is for: "Issues Become Tasks: Every Field Is a Column".
  Test the title and the description with one question: what is this for,
  and what problem does it solve?
- **Flat setup opener.** The first line defines its subject: "Cloudflare
  Artifacts hosts Git repositories." Open on the event, the number or the
  decision.
- **Batch sameness.** Several pieces written together share one shape:
  the same kind of opener, the same section order, the same closing
  heading ("What we gave up" on three posts), the same sign-off ("Link in
  the first comment" on seven). Each piece passes alone. Read all titles,
  all first lines and all headings as one list, and vary any shape that
  repeats.
- **ISO dates in prose.** "On 2026-11-09 the minutes ran out" reads as
  machine output. Write "On November 9, 2026". Keep ISO dates in front
  matter, code, logs and data tables.

The full catalogue, grouped by source and model with citations, is in
[`references/ai-phrases.md`](references/ai-phrases.md). Read it when a
review needs the source of a pattern or a tell not listed here.

## Checker

`scripts/check-ai-phrases.js` checks text against the full catalogue.
Node only, no dependencies. Run it by absolute path, since the working
directory is the user's project:

```
node <skill dir>/scripts/check-ai-phrases.js --file draft.md
echo "$TEXT" | node <skill dir>/scripts/check-ai-phrases.js
```

Exit 0 means no pattern matched, exit 1 means tells found. A clean exit is
not a pass: the 5.5 Claude models write almost no em dashes, and the newest
models have no measured phrase list yet. Read for mannered prose, contrast
framing and announcements by hand. `--strict` checks the banned list only.

Installed as a plugin on Claude Code or Codex, the same script runs as a
`PostToolUse` hook (`hooks/hooks.json` at the plugin root) after each
write to a `.md`, `.mdx`, `.markdown`, `.txt`, `.rst` or `.adoc` file. It
returns findings as context and never blocks. It does not see commit
messages, PR bodies or chat replies: apply this skill by hand there. On
hosts without the hook (Gemini CLI, a copied skill folder), run the
checker before finishing a prose file.
