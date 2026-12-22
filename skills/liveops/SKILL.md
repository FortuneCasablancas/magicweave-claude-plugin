---
name: liveops
description: Ask Magicweave's Djinn why a live game's economy is off, have it test a fix on your players, read the changed files, then apply the fix to development.
version: 0.1.0
door: write
# The toolsets whose tools this skill uses. djinn_watch is in the drawer
# unless operate is granted; the body says how to reach it.
toolsets:
  - operate
tools:
  - djinn_watch
  - djinn_ask
  - djinn_fix
  - djinn_status
  - djinn_stop
  - djinn_apply
  - list_environments
  - economy_health
  - diff_draft
  - read_draft_document
pages:
  - operate/economy-health
  - concepts/drafts-and-releases
---

# Fix a live economy with Djinn

One line starts it: "ask Djinn why gold is inflating and apply its fix to
development." Djinn reads the game's last 14 days of players, tests a change on
them, and hands back the changed documents. You read them, compare them with
your own copy, and only then apply.

**Door: write.** Asking and watching work at the read door; starting a fix spends
credits and needs write. Stopping a fix (`djinn_stop`) finalises its charge, and applying
writes the working draft, so both need write too.

**What it costs.** A question is 2 AI credits and a fix is 8. A fix you stop (`djinn_stop`), or
one that finds nothing, costs 2; a fix that fails or runs out of time costs
nothing. A fix asked for while one runs is refused, free. A view-only member can ask but cannot
fix or apply: say so, and name who can, rather than trying again.

**Drawer tool.** `djinn_watch` is an `operate` tool. If it is not in `tools/list`,
`find_tools` with "djinn watch" finds it and `run_read_tool` runs it.

## Phases

| #   | Phase   | Tool                                 | Stop                                                              |
| --- | ------- | ------------------------------------ | ----------------------------------------------------------------- |
| 1   | Look    | `djinn_watch`, `economy_health`      | what Djinn's watch last found is quoted back                      |
| 2   | Ask     | `djinn_ask`                          | the answer is read before a fix is started                        |
| 3   | Fix     | `djinn_fix`                          | a `fix_id` came back; the goal and what must stay are in the call |
| 4   | Wait    | `djinn_status` (`djinn_stop` to end) | the fix is done, stopped or failed                                |
| 5   | Read    | `djinn_status` files                 | each changed document is read whole                               |
| 6   | Compare | `diff_draft`, `read_draft_document`  | the repository's copy matches what the fix started from           |
| 7   | Apply   | `djinn_apply`                        | written to the working draft; development plays it                |

### 1 — Look

`djinn_watch` (`project`) says when Djinn last checked, what it found, and any
finding waiting for a person (`w-0412`). The watch only reads: it never starts a
fix. `economy_health` (`project`, `environment`, `since`) is the same game in
numbers; read `operate/economy-health` if it is new to you.

### 2 — Ask

`djinn_ask` (`project`, `question`, optional `context` with `page`, `subject`,
`environment`) waits up to a minute and returns the answer as data. Use it for
"why", not "change". If it says it is still working, call `djinn_status` with the
id it gave and the `project`.

### 3 — Fix

`djinn_fix` (`project`, `goal`, `keep`) returns at once with a `fix_id` like
`fx_0412`. Put the goal in numbers when you can ("gold earned/spent under 2×")
and name what must not move in `keep` ("wheel price"). One fix runs in a game at
a time; if one already does, the refusal says "A fix is running. Stop it with
`djinn_stop`, then ask again." and names the running fix. A running fix takes nothing new:
to change course, stop it and ask again.

**Free cards.** Before it spends anything Djinn may answer with a card instead of a result: it read
your fix back and waits for **go** (nothing is started, nothing charged), it was not sure what you
meant and offers readings, a value is outside its number's room and offers the nearest one, or it
cannot answer from one read and lists what it can. The result says so, names each button by its id
and says how to press one: call the same tool again with `reply_id` (the card's id) and `choice`
(the button's id). `djinn_fix` with `choice: go` starts the fix; `djinn_ask` presses only a reading
(`read:1`) or a follow-up (`ask:1`), never a button that starts a fix.

### 4 — Wait

`djinn_status` (`fix_id`) answers "running · simulating 200 runs · 1:12" while it
works, under a first line that says the goal Djinn read, in code's words ("Gold earned per
spent under 2×", "Lower gold earned per spent"). Read that line back to the person: if
it is not what they meant, stop it with `djinn_stop` and ask again with the goal reworded.
Poll it every ten seconds or so; it usually finishes in a few minutes. It
only reads. To stop a fix, call `djinn_stop` (`fix_id`): it ends the work, costs 2
credits and writes nothing, and only the person who started the fix or an owner or
admin may do it. Ask the person before stopping a fix they did not ask you to stop.

### 5 — Read

When it is done, `djinn_status` returns the label (tested on your players, tested
on typical players, or not tested), the window and the players, the headline and
the figures, what changed row by row, and **each changed document whole as a
file**, before anything is applied. Read the figures back to the person in plain
words: what moved, by how much, and what the simulator cannot see (the result says).

A studio that works git-first can stop here: write the files to the repository,
commit on a branch and open a pull request, quoting the label and the figures as
the evidence. Nothing has been applied to Magicweave.

### 6 — Compare

The draft may have moved since the fix was built, and your repository may differ
from the draft. Run `diff_draft` (`project`, `environment`) and read the touched
documents with `read_draft_document` against the files from phase 5. If they
disagree, stop and say how; do not apply over someone else's change.

### 7 — Apply

`djinn_apply` (`fix_id`) refuses a fix that is unknown or not finished. Otherwise
it answers "written to the working draft as <person> via Djinn · Development plays
it now · Production unchanged". Production changes only when a release is
published and an environment is pointed at it: `edit` is the skill for that.
`djinn_apply` also refuses when Production plays the draft directly.

## Never

- Start a fix without the person asking for one: a fix costs 8.
- Apply a fix that has not finished, or one whose files were not read.
- Apply over a draft that moved: compare first.
- Put a fix's figures in your own words from memory: quote the result.
- Read "Production unchanged" as permission to publish. Releasing is a person's
  decision.

## When to stop and ask

Stop, say what was found, and wait for a person when:

- the label is "not tested" or "closest I can get": the fix does not reach the goal;
- the comparison in phase 6 finds a difference;
- Production plays the draft directly;
- the studio is short of credits: the refusal names the way out, which is a
  person's decision.
