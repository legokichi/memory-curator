# Expiry Judgement Logic

Whether a memory still counts, and how to dispose of it once expired, is governed uniformly by this file. The main skill defines only the status suffixes and the actions; the judgement logic here is authoritative.

## General principles

1. **Judge only with evidence**: an expiry judgement must have evidence — a deadline has arrived, a new fact has appeared, the user has stated something explicitly, or a test result has overturned it. Feelings, or "it seems it hasn't been mentioned in a long time", are not evidence.
2. **Do not delete without evidence**: entries with insufficient evidence go into the pending-verification list; ask the user to confirm when reporting — do not mark them expired or delete them on your own initiative.
3. **Expired ≠ deleted immediately; mark and hold for observation first**: an expired entry is first marked in place with a status suffix, the suffix carrying the marking date (e.g. `·Outdated 2026.12.11`), with the current statement noted, and enters the observation period. The observation period defaults to 7 days (one week suggested; the user may change it). During the observation period the AI no longer acts on it; if new evidence appears proving it still holds, remove the suffix and restore it to current. Once the observation period has passed without being overturned, move it into the trash at the next scheduled organization.
4. **Keep only one current copy**: after an old statement is marked outdated, update references in sync, so that old and new do not both exist in a current capacity.
5. **Invalid memories and superseded old values get no observation**: entries that were recorded wrongly, are synonymous duplicates of a current entry, never held in the first place, and old values of value-type facts in the "User" category after being superseded by a new value, are moved directly into the trash. An old value left in place would be mistaken by the AI for the current one, so it gets no observation; but it still stays in the trash for a full 7 days and is deleted only with the user's confirmation, so it can be fished back if the change was wrong.
6. **7 days in the trash; confirm deletion at scheduled cleanup**: after an entry is moved into the trash it stays there for a full 7 days; during that time, if the user says to keep it, remove the suffix and put it back into its original category. At each scheduled organization (once every 7 days), list the entries that have been in the trash for a full 7 days and hand the list to the user, stating for each "entry, marking date, how many days expired, reason for deletion"; entries the user confirms are deleted outright on the spot, ones to keep go back to their original category, and unanswered ones stay in the trash to be reported again next time.

## Expiry signals and judgements by category

| Category | Expiry signal | Hard / Soft | Disposal |
|---|---|---|---|
| Info | The deadline stated in the entry has passed; today is later than the deadline date | Hard | Done → mark `·Completed`; expired undone → mark `·Completed` and note "expired, not done" |
| Info | Relative deadline ("end of this month", "next week") | Hard (must convert first) | Convert into a concrete date anchored on the entry's timestamp, then compare with today |
| Rules | The user explicitly cancels or changes their statement | Hard | Mark `·Stopped`, note where the new rule lives |
| Rules | The project / affair it was attached to has terminated | Hard | Mark `·Stopped`, processed in the same batch as the project entry |
| Rules | Merely not mentioned for a long time, with no other evidence | Soft | Do not judge; into the pending-verification list |
| Methods | Proven by testing not to work, or a better alternative exists and has passed verification | Hard | Mark `·Outdated`, note the current approach |
| Methods | The tool, service, or environment it depends on no longer exists | Hard | Mark `·Outdated`, note the reason |
| Methods | Merely "feels old" | Soft | Do not judge |
| User | A value-type fact changes (a new value appears for contact details, address, etc.) | Hard | The new value takes effect on the spot; the old value gets no observation and is moved directly into the trash (deletion reason written as "superseded by the new value of <new-value timestamp>") |
| User | A journey-type fact progresses (a goal is achieved, progress changes) | Hard | Keep the entry, update its status and note the achievement / change date |
| User | The user corrects something verbally | Hard | Correct immediately, and trace and fix references of the same kind along with it; the corrected wrong statement is treated as an invalid memory and moved directly into the trash |
| Domain categories | A state fact changes (a service goes offline, an address changes, a routine cadence changes), with a source | Hard | Correct to the current statement; mark the old statement `·Outdated` and note the supersession relation |
| Domain categories | A rumour of change from an unknown source | Soft | Do not judge; into the pending-verification list |
| Matters | The matter is finished or cancelled (there is an outcome, or the user confirms) | Hard | Mark `·Completed`; deposit the outcome facts into the corresponding category |
| Matters | No progress for a long time, not mentioned by anyone | Soft | Do not judge; into the pending-verification list |
| Decisions | Overturned by a later new decision | Hard | Mark `·Outdated`, note which decision superseded it |
| Collection | Link dead, content taken down (actually opened and verified) | Hard | Mark `·Outdated` |
| Collection | Merely not consulted for a long time, with no other evidence | Soft | Do not judge |

Every entry in the table marked "mark with a suffix" is thereafter handled per General principles 3 and 6: mark and observe for 7 days → move into the trash → stay in the trash for a full 7 days → hand to the user for confirmation during scheduled organization, then delete. Value-type facts in the "User" category are the only shortcut: the new value replaces on the spot, the old value skips observation and goes directly into the trash, and is likewise kept for a full 7 days and deleted after confirmation. **No entry may be deleted directly without going through the trash.**

## Conflict judgement (old and new on the same topic contradict)

- When two entries contradict each other, the one with the **newer timestamp** is provisionally current, and the older is marked `·Outdated` with a note "superseded by the entry of (new entry's timestamp)".
- Exception: the new entry's date is unknown, or the two contradict on the same day → do not judge automatically; into the pending-verification list for the user to decide.
- The user's own latest statement always takes priority over any old entry, and counts as hard evidence.

## Disposal tiers

| Tier | Condition | Action |
|---|---|---|
| Tier A: direct disposal | A hard signal hits | Mark with a suffix (with marking date) / correct; state the basis for each entry when reporting; afterwards observe, move to trash, and confirm deletion per General principles 3 and 6 |
| Tier B: pending-verification list | Only soft signals, or a conflict without evidence | Do not touch the original text; the list states clearly "entry + doubtful point + what evidence is still missing", and waits for the user's confirmation. The user's confirmation is itself hard evidence: confirmed expired → mark the suffix and marking date on the spot, moving to Tier A; confirmed to be a misrecord or a duplicate → move to Tier C; confirmed still valid → keep the original text, note "pending verification passed <confirmation date>" at the end of the entry, and the same soft signal is not reported again afterwards; no reply → leave the original text untouched and report again at the next organization |
| Tier C: straight into the trash | Invalid memories: recorded wrongly, synonymous duplicates of a current entry, never held; old values in the "User" category superseded by a new value | No observation; move directly into the trash during organization; after a full 7 days in the trash, hand to the user for confirmation and deletion during scheduled organization |

## The trash

- Location: `memory/scenes/trash.md`. It is not a category: it does not enter the routing table, does not enter the tag vocabulary, and the AI does not read it while working.
- Entry format: `date moved in [original tag·suffix marking date] original entry content | reason for deletion`, new first. The date moved in determines when it may be proposed for deletion.
- Things move in and out only during scheduled organization: move in (expired entries whose observation period has ended, invalid memories); propose deletion (those in for a full 7 days — list them for the user's confirmation, delete after confirmation); fish back (ones the user wants to keep go back to their original category).

## Actual durations (at an organization cadence of once every 7 days)

Organization runs only once every 7 days, and every movement in and out of the trash happens at organization time, so the day counts are "the next organization after a full 7 days", not precise timing:

| When marked | Moved into trash | Proposed for deletion | From marking to proposing deletion |
|---|---|---|---|
| Marked during an organization | The next organization (a full 7 days later) | The organization after that | 14 days |
| Marked between two organizations | The organization after the observation period completes 7 days | The organization after that | 15–21 days |
| Straight into the trash (Tier C, superseded old values) | The current organization | The organization after a full 7 days | 7–14 days |

For entries the user does not answer, reporting repeats from the next organization onward and durations extend accordingly. Day counts are always computed by subtracting dates, never estimated; when unsure whether a full 7 days have passed, treat it as not yet full — later rather than earlier.

## Judgement flow

At each organization: pick from the trash the entries that have been in for a full 7 days and prepare the deletion list → move expired entries that have been observed for 7 days without being overturned into the trash → scan category by category → apply the signals per the table above → sort into tiers A / B / C → Tier A gets its suffix marked on the spot, Tier C moves directly into the trash → scan once more, confirming no old and new are both marked current → report: hand the deletion list (entry, marking date, how many days expired, reason for deletion) and the Tier B pending-verification list together to the user → entries the user confirms are deleted on the spot, ones to keep go back to their original category. Entries moved in this time are proposed for deletion only at the next scheduled organization.
