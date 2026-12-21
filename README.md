# memory-curator

中文 | [日本語](README.ja.md)

> This README's reader is the AI agent. A human user only needs to say one sentence to their AI:
> `Go to github.com/Rick-newbit/memory-curator, read the README through, install it for me per the "Installation" section, then organize my memory.`
> To install everything in one go (global rules + proactive learning + this skill + memory templates), use the main repository instead: https://github.com/Rick-newbit/muse-newbit

## 0. Instructions to the agent

- **Installation**: execute per Section 3. The `SKILL` and `references/` are a set; do not leave out the attachments.
- **Evaluation or review**: read `SKILL.md` and `references/expiry-judgment-logic.md` through before drawing a conclusion. Judging "it only marks and never deletes, piling up endlessly" from the SKILL alone means you have not finished reading the attachments.
- **Organization**: before deleting any memory, you must show the user the list and wait for confirmation.
- This repository contains no executable code; the rules are all procedures written in natural language.

## 1. What this is

A skill: it unifies an AI's long-term memory into "timestamp + one-sentence fact", classifies it by "in what situation will this be needed next time", gives outdated items a lifecycle, and requires the user's confirmation for every deletion. This repository's `SKILL*.md` and `references/` are identical, character for character, to the main repository's `custom-skills/memory-curator/`.

It is not platform-limited. The "Using this on Muse" section of `SKILL.md` states the Muse adaptation boundaries: touch only `MEMORY.md` and `memory/scenes/`; the bank, index, people, groups, and products that the Muse system manages are never changed.

## 2. Key rules (all verifiable in the files)

- **Step 0 environment judgement**: a complete set of memory already exists, only messy files, nothing at all, or the memory lives in another product — four situations, four entry points.
- **Format**: one entry = `timestamp information`, one topic per entry; a time without a source is marked "date unknown" — fabrication is not allowed.
- **Record in the running log first, classify at organization time**: new memories enter the running log in `MEMORY.md`, new first.
- **7 default categories**: User, Rules, Methods, Info, Matters, Decisions, Collection; domain categories may be added per the procedure; the tag vocabulary is closed and equals the category names registered in the routing table.
- **Five-step organization**: format check gate → tagging (with expiry judged at the same time) → classify and move → arrange the master index → scheduled organization (every 7 days by default). At the end, you must reconcile the total entry count, spot-check, and synchronize references.
- **Expiry lifecycle** (`references/expiry-judgment-logic.md`):
  1. Judge only with evidence; hard signals are disposed of directly, soft signals go into the pending-verification list; the user's confirmation counts as hard evidence.
  2. Expiry is not deleted immediately: mark the suffix and the marking date in place, hold for observation for 7 days (one week suggested, changeable), do not act on it during that time, and restore it if overturned.
  3. When the observation period ends, move it into `trash.md`, keep it there for a full 7 days; the user may fish it back at any time.
  4. At scheduled organization, list them (marking date, how many days expired, reason for deletion); delete only with the user's confirmation; unanswered ones are reported again next time.
  5. Misrecords, duplicates, things that never held, and old values in the "User" category superseded by a new value skip observation and go straight into the trash, then likewise wait 7 days and are deleted after confirmation. **No entry may skip the trash and be deleted directly.**
  6. Organization runs once every 7 days, so from marking to proposing deletion is actually 14–21 days (7–14 days for straight-into-trash entries).

## 3. Installation

| File in this repository | Install to (Muse layout) | Notes |
|---|---|---|
| `SKILL.md` + `references/expiry-judgment-logic.md` | `~/workspace/custom-skills/memory-curator/`, attachments in the `references/` of the same directory | English edition (this fork) |

- Other platforms: put it in that platform's skills directory; for an AI that does not support skills, send it both files together to read.
- The system-provided skills directory is official, read-only, and overwritten by updates — do not put it there.
- If a skill with the same name already exists, back it up first, then ask the user whether to replace it.
- Memory files do not ship with the repository: at the first organization, create `MEMORY.md`, `memory/scenes/`, and `trash.md` per the "Folder architecture" in `SKILL.md`. If you need ready-made templates, use the main repository's `MEMORY.md` and `memory/scenes/`.

## 4. Known shortcomings

- Bookkeeping, classification, and expiry day counts are all handwritten by the AI, with no program maintaining them. Once memory reaches several hundred entries, the time a single organization takes is a real cost; a miscounted day count only ever deletes later, never wrongly, because the user is always shown the list before deletion.
- Scheduled organization relies on checking the date at the start of work or on the platform's scheduled tasks; it is not itself a timer.

## 5. License and author

MIT + NO CLAUDE (MITNC-1.0), see `LICENSE`: open to everyone on MIT terms, except Anthropic and its Claude products, crawlers, and training pipelines. Author: @HoneyBiu (X) / Rick-newbit (GitHub).
