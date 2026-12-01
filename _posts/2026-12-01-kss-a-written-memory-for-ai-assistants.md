---
layout: post
title: "My AI assistant kept forgetting why. So I wrote it a constitution."
description: "KSS, the Knowledge Stewardship System: governance and drift checks for AI-assisted projects, what it adds over built-in memory, and how to use it."
author: Chris Csonka
---

An AI assistant with real access to a machine is astonishingly capable. It can
read the code, run the tools, fix the thing, and write it up. Then the session
ends. The model itself keeps nothing; whatever the next session knows comes
from files loaded at the start.

Tools have gotten good at loading those files. Claude Code reads `CLAUDE.md`
and keeps its own memory notes; other assistants have equivalents. That solves
*recall*. It does not solve the problem I kept hitting, which is about what
goes into those files and whether anyone checks it:

- **The assistant writes its own notes, and nothing verifies them.** A note
  that was true in July is still loaded in October, long after the machine
  changed underneath it.
- **Decisions get re-opened.** A note says *what* was decided, rarely *why*,
  so a later session "improves" it away.
- **Worst of all, invented reasons.** When the assistant finds something odd,
  it supplies a plausible explanation, and the plausible one is wrong because
  the real reason was never written down where it would be found.

I ran into this over and over while building my own apps for myself and my
business, on an ordinary subscription, with an AI assistant as my working
partner. **KSS, the Knowledge Stewardship System**, is what I built to stop it.
It is less a memory system than a governance system: rules the assistant can
propose but not change, and checks that fail when the docs stop matching
reality. It is now public:
[github.com/csonkarolliepollie/KSS](https://github.com/csonkarolliepollie/KSS).

## Isn't that what built-in memory is for?

Partly, and I use both. The difference is who owns the record and whether it
is checked:

| | Built-in memory | KSS |
|---|---|---|
| Who writes it | The assistant, for itself | The assistant proposes; the owner promotes doctrine |
| Who can change a rule | The assistant | Only the owner |
| Is it checked against reality | No | Yes: `check_drift.py` fails when a claim has rotted |
| What was tried and rejected | Not kept | A log with evidence, so it is not re-argued |
| Scope | Per project or per user | Across every project, including "do not assume" constraints |

Memory is recall. KSS is the part that keeps the recalled things true and keeps
the assistant from quietly rewriting the rules.

## What KSS is

KSS is a written system, not a service. It is a set of documents with fixed
jobs, a few rules about who may write what, and a handful of small Python
tools that fail loudly when the documents stop matching reality.

It splits knowledge into three layers:

| Layer | Answers | Who writes it |
|---|---|---|
| **Doctrine** | What a thing *is*, and the rules | The assistant proposes, the owner promotes |
| **State** | Where a project *stands* right now | The assistant may append directly |
| **Handoff** | Context passed between sessions | Never canon |

The one line that settles most arguments: **state is substrate, doctrine is
governance.** A document that says what a component *is* should never grow a
"Next steps" list. The moment it does, it has turned into state, and it will
rot.

## The parts that do the work

**A primer that routes instead of summarizing.** A fresh session reads
`PRIMER.md` first. It takes under a minute, and every line points at the file
that owns the answer instead of restating it. Copies drift from their source,
and nothing catches prose that disagrees with other prose. So the primer
refuses to copy.

**Propose-only doctrine.** The assistant can draft changes to the rules, but
they go into a `proposals/` folder. Only the owner promotes them. This sounds
like friction. In practice it is the thing that keeps an assistant's
confident guess from quietly becoming policy.

**Negative knowledge gets its own file.** `CONSTRAINTS.md` records what must
*not* be assumed: approaches that were rejected, limits on what a tool really
does. It is read for every project, whatever the project depends on, because
the classic failure is a limit discovered while building one thing and never
found while building the next. It has a line budget so it can afford to be
read every time.

**A tried-and-rejected log, with receipts.** Every tool that was actually
tested and turned down gets an entry: what was tested, why it lost, and what
would change the verdict. One entry records a code-indexing tool whose output
contained an instruction addressed to the assistant itself, telling it to
recite a "tokens saved" number to the user. That is marketing copy injected
into tool output. The lesson went into the log so it would not have to be
learned twice: whatever a tool returns lands in the assistant's context, and
some authors write to the assistant instead of to you.

**Corrections the owner can edit.** When I correct how the assistant works,
that correction goes into `WORKING.md`, a plain file I can read, argue with,
and delete. Mistakes that cost real time go into `LESSONS.md`. A correction
that lives only in a commit message or in one assistant's private memory is
one the owner cannot see or change.

## The tools: catching rot before it bites

Documents lie the moment the machine changes underneath them. KSS ships two
checks that look from opposite directions:

- **`check_drift.py`** reads the claims doctrine *makes* (paths, ports,
  services, repositories, links) and verifies each one against the live
  machine. Exit code 1 means a claim has rotted.
- **`check_pulse.py`** catches what nobody made a claim about: a service
  enabled but not running, a container stuck in a restart loop. It exists
  because of a container that crash-looped for two weeks without anyone
  noticing. Drift checking could not have caught that, because no document
  had said it should be running.

There is also `session_orient.py`, which gives a new session its briefing, and
`new_project.py`, which lays down the same six standard files for every new
project. Every file it writes says it is a stub, because a scaffold that
produces confident prose nobody wrote is worse than an empty file.

All of it is plain Python 3.11 with only the standard library.

## How to use it

1. Clone the repository.
2. Fill in `kss.toml` with your machine's facts: where projects live, which
   git server holds them. Empty settings are fine; a tool with nothing
   configured says so and skips that step.
3. Add a row to `kss/REGISTRY.md` for each project.
4. Make every session read it, automatically. With Claude Code that is a
   `SessionStart` hook that runs `tools/session_orient.py`: the assistant gets
   the primer and a briefing before you type anything, and a second hook
   (`session_close.py`) flags unwritten work before a long conversation is
   compacted. Other assistants get one line at the top of their instructions
   file pointing at `kss/PRIMER.md`. The README has the exact snippets.
5. Run `tools/check_drift.py` after any change to the docs or to what is
   deployed.

Then let it grow. Most of the files described in `FILES.md` do not ship; they
start the first time your setup needs them. What one machine learned means
nothing on another, so KSS ships the shape, not my history.

## What I learned building it

- **Write the reason next to the rule.** A rule without its reason gets
  "improved" away by the first confident reader, human or not.
- **Make the assistant propose, not decide.** It is better at drafting than at
  knowing which draft should win.
- **Check documents against the machine automatically.** Nobody, human or AI,
  reliably notices that a sentence written in July stopped being true in
  October.
- **Keep the record of what failed.** Tried-and-rejected is the cheapest
  document in the system and saves the most time.

KSS was built with Claude as the assistant it was written for, and it is
licensed CC BY 4.0: use it, adapt it, and tell me what breaks.

*Chris Csonka, [RolliePollie](https://rolliepollie.org).
[KSS on GitHub](https://github.com/csonkarolliepollie/KSS).*
