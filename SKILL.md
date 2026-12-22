---
name: memory-curator
description: "Organize an AI assistant's long-term memory: unify messy memories into a \"timestamp + information\" format, tag them according to a judgement mechanism, file them into category files, and maintain the master index file's detailed routing table and running log. Use this skill whenever the user says \"organize my memory\", \"my memory is a mess\", \"classify my memories\", \"add a new memory category\", or \"clean up outdated memories\", or complains that they cannot find a memory, or that memories are duplicated or outdated. This skill comes with a complete folder architecture, default categories (customization allowed), a writing format, a judgement mechanism, and a tag system; it does not presuppose any existing memory environment and can be set up from scratch."
---

# Memory Curator

The value of memory is not in writing things down, but in finding them again. The sole criterion for classification is "in what situation will this be needed next time" — every category must be able to state in one sentence "when to read it"; a category that cannot is not a valid category.

This skill does not presuppose that the user already has any memory system. First make an environment judgement, then execute according to the architecture, format, and judgement mechanism below. The text uses local files as the example; if the user uses a note-taking app or another medium, map "file" to the corresponding page/note in that medium — the architecture and rules stay the same.

## Step 0: Environment judgement

Before starting, confirm the user's current memory state. Four situations, four entry points:

| Current state | Entry point |
|---|---|
| A complete set of memory files already exists (master index + category files) | Connect directly, starting from the format check gate in Step 1 |
| Only one messy file / a pile of scattered notes | Use it as raw material and run the first-time organization (the full sub-flow of Step 1) |
| Nothing at all | First build an empty structure from scratch per "Folder architecture", then take in new memories from Step 2 |
| The memory lives in another assistant / product (stored under someone else's classification) | First run "Handling foreign formats" below to convert it into a list, then start from Step 1 |

### Handling foreign formats (only for the fourth situation; a prerequisite to Step 1)

When existing memory is not in this format, do not adopt the other side's structure. Do only two things:

1. **Convert into an intermediate list**: obtain the entire content as a CSV or MD list with only two fields — time and content. The other side's original classification serves only as a comprehension clue; do not carry it over.
2. **Sort by time**: sort the list by timestamp, new → old, and use it as the input for the first-time organization in Step 1; entries without a time are marked "date unknown" — do not fabricate.

## Using this on Muse (adaptation boundaries)

Muse has its own memory territory. This skill touches only two places in it; everything else is read-only:

- **Only two places are touched**: the root `MEMORY.md` (the master index) and `memory/scenes/` (the category files). If scenes already exists, connect to it directly; create it only if it does not.
- **System-managed, do not touch**: `memory/bank/` and `memory/index/` are maintained by the Muse system — do not organize, move, or rewrite them.
- **System-maintained archives are not this skill's business**: `memory/people/`, `memory/groups/`, and `memory/products/` are not part of category organization. When the User category involves a person who already has a file in people/, record only a pointer (e.g. "see people/Zhang San") or only supplements the system does not have; do not re-record the whole thing, so the two places do not diverge.
- **The dated logs are the original ledger**: the files named by date under the `memory/` root correspond to this skill's logs. Leave them in place; use them only to verify timestamps and facts — do not move or rename them.
- Step 0 judgement in a Muse environment: MEMORY.md + scenes present → a complete set exists, connect directly; only dated logs → run the first-time organization, with the logs read-only as raw material.

## Folder architecture (expanded format)

```
<memory root>/
├── MEMORY.md          # Master index, containing only two sections: routing table (first) + running log (after)
├── scenes/            # Category files, one file per category
│   ├── User.md
│   ├── Rules.md
│   ├── Methods.md
│   ├── Info.md
│   ├── Matters.md
│   ├── Decisions.md
│   ├── Collection.md
│   ├── <Domain category>.md    # Defined by the user per their field, e.g. Network operations.md, Finance.md
│   └── trash.md       # Not a category: expired entries whose observation period has ended are moved here; after 7 days here, they are deleted during scheduled organization with the user's confirmation; not read while working
└── logs/              # Optional: daily raw logs, used only to verify timestamps and facts
    └── 2026-01-15.md
```

- The master index may also be placed one level above the memory root (e.g. on Muse: `MEMORY.md` in the home directory, categories in `memory/scenes/`); just write the actual paths in the routing table.
- The master index does only two things: pointing the way (routing table) and temporary storage (running log). Classified memories are stored only in the category files and are not displayed again in the master index.
- The daily logs are the original ledger, not current memory; when citing facts, the category files are authoritative, and the logs are used only to verify "on which day was this recorded, and how was it phrased at the time". Having no logs is perfectly fine — see the no-source handling in Step 1.

## Default categories

When building the library for the first time, the seven categories in the table below are enabled by default (domain categories are enabled as needed). This is the initial vocabulary of tags. The default categories are an out-of-the-box starting point, not iron law: the user may add, remove, rename, or merge them according to their own field (see "Customizing categories" at the end of this section); the revised table is the new vocabulary. Each category is delimited in one sentence:

| Category | What it holds | When to read | Delimitation |
|---|---|---|---|
| User | The user themselves and their circle: personal data, contact details, goals, physical state, habits; the identity, relationships, and recent state of people they know | When you need to understand the user themselves, or when something involves a person they know | This category is itself private (see below); no separate interpersonal category |
| Rules | Standards, tastes, and forbidden zones set by the user (long-term validity) | When confirming standards before doing anything | What the AI has learned does not go here — that is Methods |
| Methods | Small methods the AI has learned by testing in the course of executing tasks (situation → approach) | When looking for reusable approaches before executing a task | What the user has set does not go here — that is Rules |
| Info | Clues from the outside world: discounts, quotas, events, opportunities (a matter → what to do about it), with deadlines, expiring | When scanning for pending opportunities to act on | Long-term standards do not go here — that is Rules |
| Matters | Things one is handling oneself: ongoing projects, tasks, and commitments (status, next step, deadline) | When resuming a matter or reporting progress | Outside information does not go here — that is Info; when finished, mark [Matters·Completed], and once the outcome has been deposited into the corresponding category, clear it |
| Decisions | Things already decided: what was decided, why at the time, and how it turned out later | When facing a similar problem, or reviewing | Current long-term standards do not go here — that is Rules; for a decision that has settled into a standard, the standard goes separately into Rules and the record stays here |
| Collection | Outside material worth keeping for reference: articles, links, references | When looking for material you have stored | Clues with deadlines that demand action do not go here — that is Info |
| Domain categories (user-defined) | The current state and operational facts of some domain the user maintains long-term | When dealing with that domain's affairs | One-off information does not go here — that is Info |
| Running log | A staging area, not a category file; the second section of the master index | Emptied at every organization | Anything that fits no category goes here for now; do not force it in |

No separate "interpersonal" category: information about people one knows is invoked in the same situations as information about the user themselves (read together when you need to understand "who the user is and who is around them"), and it is equally sensitive — fold it into the User category and treat it all by the privacy standard.

**The User category is privacy**: entries in this category are automatically treated by the privacy standard — do not pass them on unless necessary, do not write them into outward-facing content; for passwords, keys, and tokens record only "existence + location", never the value.

### Customizing categories

Outside the default seven, or when a default category does not fit, change them by the procedure below. Every change must be synchronized in four places; missing one is drift: **the routing table, the tag vocabulary, the category file, and the file header**.

- **Add**: after the library is built, content of the same kind accumulating in the running log must reach 5 entries (suggested value) before it may become a category; write out "what it holds / when to read / delimitation" in the default category table's format, register it in the routing table and the vocabulary, then create the file and move the entries. Domain categories preset at build time according to the user's field are not subject to this threshold.
- **Rename**: change all four places — file name, routing table, tag vocabulary, file header; do not leave the old name as an alias, to avoid two names pointing at the same category.
- **Merge**: move all entries into the retained category, re-sort new → old; delete the merged-away category file, and delete its rows from the routing table and the vocabulary in sync.
- **Delete**: delete only empty categories or categories that have been completely superseded; if a category still holds current entries, migrate them first, then delete.
- **Cap**: the total number of categories should not exceed 12; if it does, merge similar categories first — do not keep adding.

## Writing format

### Master index MEMORY.md

```markdown
# MEMORY

## Routing table
| Category | File | What it holds | When to read |
|---|---|---|---|
| User | scenes/User.md | Personal data, contact details, goals, physical state, people one knows | When understanding the user themselves or when a person is involved |
| Methods | scenes/Methods.md | Small methods learned while executing tasks (situation → approach) | When looking for an existing approach before starting |
| …… | …… | …… | …… |

## Running log (unclassified, new first)
(Should be empty after organization)
```

The routing table's "what it holds" column must enumerate the content types item by item, in enough detail that reading the table tells you where to look; writing only the category name is not allowed.

### Category files

```markdown
# Methods

When to read: before executing a task, check whether there is an existing approach that can be reused.

- 2026.01.15 09:30 [Methods] Judging whether a data export has finished running → watch whether the log file size is still growing; the status page lags behind
- 2026.01.12 21:05 [Methods] Printer paper jam → open the rear cover first and pull along the paper-feed direction; do not yank
```

The file header is a fixed three lines: category name, what it holds, when to read. Entries are ordered new first, old last.

### Entry format and examples

Unified format: `timestamp [tag] information`. The timestamp uses the user's local timezone, precise to the minute (`2026.01.15 09:30`). One entry covers one topic only; write only facts, concise and precise, with no running-account phrasing.

- **Ordinary entry**: `2026.01.15 09:30 [User] This year's goal → finish reading 12 books; 3 completed`
- **Matter (status + next step + deadline)**: `2026.01.15 09:30 [Matters] Group-buy mini-program → order page done; next step: integrate payment; deadline 2026.02.01`
- **Method (situation → approach)**: raw note as-is: "that data export job — I never know if it has finished, the status page is unreliable, later I found watching the log size is the most dependable" → organized as `[Methods] Judging whether an export job has finished running → watch whether the log file size is still growing; the status page does not count`
- **Info (matter → what to do)**: raw note as-is: "the gym gave me a monthly pass, seems to expire at the end of the month" → organized as `[Info] Gym complimentary monthly pass, expires at the end of this month → activate and use it before it expires`
- **Split-entry example**: raw note as-is: "the landlord said the broadband fee went up and asked me to renew at his shop next week" spans two categories (a person's recent state + actionable information), so split it into two entries: `[User] Landlord announced a broadband fee increase` and `[Info] Broadband renewal → go to the landlord's shop next week to handle it`

## Judgement mechanism

To assign a memory its home, ask in order and stop at the first hit. Every question comes with a criterion; do not go by feel:

**Question 1: Does it concern the user themselves, or a person they know?** Yes → [User].
Criterion: the subject is the user themselves (their data, goals, body, habits), or the content is about the identity, relationships, or recent state of a person they know — both are invoked in the same situations and have the same sensitivity, so they belong to one category. Exception: if a preference would be treated as a standard for doing things (follow it from now on), it does not go to User, it goes to [Rules]; only what describes what kind of person the user is goes to [User].

**Question 2: What is its nature?** Stop at the first hit:
- [Rules]: a standard the user has explicitly set. Criterion: **long-term validity, repeatedly applicable** (e.g. "a report must start with an outline").
- [Decisions]: the history of a one-time decision. Criterion: **it records "what was decided at the time, and why", for looking up old accounts later**; for one that has settled into a long-term standard, the standard goes separately into Rules.
- [Matters]: something the user is handling themselves or has promised to handle. Criterion: **it carries a status and a next step, and the subject is one's own affair** (a clue from outside → Info).
- [Methods]: a trick the AI has learned by testing while working. Criterion: **it can be written as "situation → approach", and can be reused next time the same situation arises**.
- [Info]: an information clue from the outside world. Criterion: **it carries a deadline or timeliness, and is void once expired** (e.g. giveaways, quotas, events).
- [Collection]: outside material itself, worth keeping for reference. Criterion: **kept for looking up, does not urge action**; if it has a deadline and demands action → Info.

**Question 3: Does it concern a domain maintained long-term?** Yes → the corresponding [Domain category].
Criterion: the content is a fixed fact about some device, system, or service, or a routine maintenance cadence, belonging to that domain's current state.

**Question 4: None of the above** → stage it in the [Running log].

**Easily confused boundaries (criterion in one sentence)**:
- Rules vs Info: long-term and repeatedly applicable → Rules; one-off, with a deadline → Info.
- Methods vs Rules: learned by the AI → Methods; set by the user → Rules.
- Matters vs Info: one's own affair → Matters; a clue from outside → Info.
- Decisions vs Rules: history of a one-time decision → Decisions; current long-term standard → Rules.
- Collection vs Info: material for reference → Collection; deadline demanding action → Info.
- Domain state vs Info: a domain's fixed facts and routine cadence → Domain category; a one-off opportunity that pops up in a domain → Info.
- Methods vs Domain categories: a trick reusable across situations → Methods; a state fact belonging only to this domain → Domain category.

## Tag system

- **Main tag**: every entry must have one, and only one is allowed. The vocabulary is closed: tags = the category names registered in the routing table (the default seven + registered domain categories); choose only from the table, do not coin words on the spot. If nothing fits → [Running log].
- **Status suffixes**: current is the default and is not marked; anything not current must be marked after the tag, inside the same pair of brackets (for when to judge expiry and which suffix to use, see [references/expiry-judgment-logic.md](references/expiry-judgment-logic.md)):
- `[Info·Completed]`: the matter has been dealt with, or has expired and been disposed of
- `[Rules·Stopped]`: the rule has been terminated
- `[Domain category·Outdated]`: the statement has been overturned by a new fact; the current statement must be noted after it
- After the suffix, write the marking date, e.g. `[Methods·Outdated 2026.12.11]`. The observation period defaults to 7 days (one week suggested; the user may change it); once the observation period has passed without being overturned, move the entry into trash.md at the next scheduled organization; after a full 7 days in the trash, delete it during scheduled organization with the user's confirmation
- **One entry, one tag**: a memory spanning two categories is actually two entries — split it and tag each separately (see the split-entry example).
- Tags correspond one-to-one with files: whichever tag an entry carries, it goes into that category file; do not judge a second time when moving it.

## Organization procedure (five steps)

### Step 1: Format check gate

First check whether existing memory conforms to the "timestamp + information" format.

- **Conforms** → skip this step and go straight to Step 2.
- **Does not conform (never organized before)** → first-time organization: ① Full inventory: lay out all scattered memories (for foreign formats, use the converted list as input) and count the total number and kinds; ② Give each entry the format: **verify timestamps against a source where one exists** (daily logs, original file times, and chat records all count as sources); **for those genuinely without a source, mark "date unknown" as a placeholder — never fabricate a date or a minute count**; ③ one topic per entry, delete running-account phrasing, keep only facts.

### Step 2: Tagging

Give each entry its main tag according to the "Judgement mechanism", and at the same time make the expiry judgement and settle the status suffix — the status suffix is the conclusion of the expiry judgement, and the judgement must be completed in this step, not re-judged when moving. Execute the expiry judgement per [references/expiry-judgment-logic.md](references/expiry-judgment-logic.md): run each entry against the expiry signals; a hard-signal hit settles the suffix on the spot; entries with only soft signals, or conflicts without evidence, get no conclusion and are recorded in the pending-verification list. This step only judges, it does not move anything; if the judgement is wrong, just fix the tag.

### Step 3: Classify and move

Group entries by tag and move them into the corresponding category files, sorted new → old, and carry out the disposal according to Step 2's expiry-judgement conclusions: correct outdated statements and state the current statement explicitly; stopped projects are marked [Matters·Stopped] and do not silently disappear; expired entries whose observation period has ended, and invalid memories, are moved into `trash.md` (rules are in the expiry-judgment logic; if the file does not exist, create it in the same directory as the categories, with a header stating "not a category, not read while working, deleted after a full 7 days with confirmation" and the entry format). Deletion is not executed in this step — see Step 5. This step does not re-judge expiry; it only executes Step 2's conclusions.

### Step 4: Arrange the master index

- Routing table first (the detailed four-column version), running log after; after organization the running log should be empty.
- Supporting daily rule: **newly arising memories are first recorded into the running log in the form "timestamp (precise to the minute) + information", not classified on the spot, and classified at organization time.** If the user's environment has an agent rules file (e.g. AGENTS.md), write this rule into it in sync; if it is already there, do not add it again; in environments without a rules file, rely on this skill to execute the same principle each time it is triggered.

### Step 5: Scheduled organization

- Where the environment supports scheduled tasks: suggest the user set this skill to trigger once every x days (x set by the user; 7 days is the suggested default).
- Where it does not: degrade to reminding the user, at the end of each organization, of roughly when the next organization should be.
- Scheduled organization does classification, correction, cleanup, and reporting. Expired entries all go through "mark in place and observe for 7 days → move into the trash → keep in the trash for a full 7 days → confirm deletion during scheduled organization"; never delete immediately. **Before deleting, you must show the user the list, with each entry stating its marking date, how many days it has been expired, and the reason for deletion**; delete the confirmed ones on the spot, put the ones to keep back into their original category, and leave the unanswered ones to be reported again next time.

## Anti-drift rules

The main risk to a classification system is gradually falling into disorder through use. The following rules prevent drift:

- **Fit existing categories first**: anything that can fit into an existing category never opens a new one.
- **Accumulate into a category; a new category must be delimited**: details are in the "Customizing categories" section; a category not registered in the routing table and the vocabulary does not take effect.
- **Freeze once finalized**: once the category table is finalized for the first time it is frozen, and entries are normally just filed per the table; changing a category requires the user's explicit decision and one formal revision — no ad-hoc changes during daily organization.
- **One entry lives in one place only**: for an old category superseded by a new one, once all entries have been migrated into the new category, delete the now-empty category file; superseded old entries are not deleted directly — mark them for observation or put them in the trash per the expiry flow, to avoid two copies drifting in parallel.

## Verification and reporting

After organization, verification is mandatory; completion must not be judged by feel:

1. Reconcile the total entry count before and after organization (the increase from split entries must be explainable); if it does not add up, find the reason.
2. Spot-check key facts, confirming the new landing place exists and zero residue of the old format remains.
3. Update references pointing at deleted files or old categories (rules files, the routing table, other documents) in sync.
4. Report to the user: what was added / corrected, which outdated items and oversights were found during organization, the entries moved into the trash this time, the deletion list (those in the trash for a full 7 days: entry, marking date, how many days expired, reason for deletion), and the pending-verification list — and wait for their confirmation; after confirmation, delete, and report once more what was deleted.
