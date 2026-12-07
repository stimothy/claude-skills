---
name: plan-studio
description: "Keeps a Plan Studio plan's log (the claude-plans command): the decisions, assumptions and open questions of the work. Use when the user mentions Plan Studio, claude-plans, or a Plan Studio plan or its id, or asks to resume or log against such a plan, or when the project's instructions name a Plan Studio plan. Not for Claude Code's plan mode or plan files, or for changing the claude-plans code itself."
---

# Plan Studio

Plan Studio and `claude-plans` are the same application; `claude-plans` is also its command.

Once the work has a Plan Studio plan, named by the user or by the project's instructions, keep its log without being asked. Resume it when you start, and add each decision, assumption and question as it comes up. Work only through the command; never read or write the studio's database or files. Keep secrets out of entries; anyone with the studio's page can read them. Commands below are `claude-plans` subcommands; each `log` command takes `--plan <id>`. Full usage: `claude-plans help log` and `claude-plans help plan`.

If the server is not running, run `claude-plans start --detached`.

## Resuming and reading

Given an id, run `plan show <id>`. Given a name, look in `plan list` (only this repository's unarchived plans), then `plan list --every-project --all`. If a list reports more, rerun it with the `--limit` it names. If neither has it, ask before adding it with `plan add <name> --title <text>`. If no project has this repository, ask which project to use or whether to add one; do not add a project unasked.

`plan show` (`--limit 10` for short) prints counts, open questions, standing assumptions and the log's change number, but only counts decisions; read them with `log list --type decision --state standing`. Narrow `log list` with `--state`, `--type`, `--text` and `--limit`. `--since <change number>` shows only what changed since your last read, and `log show <id>...` the entries whose detail you need. Skip `--json`, which is longer than the text.

## Adding entries

Use `log add --by <who> --type <type> [--for <who>] [--detail <text>] [--resolves|--replaces|--confirms|--overturns <id>]... <summary>`. The summary is one line, and anything more goes in `--detail`. Commands take the full ids that `add` prints, not entry numbers.

- `decision`: only what the user agreed to or asked you to decide.
- `assumption`: a choice made without an answer that the user would want to review or would be costly to undo, such as scope, behaviour, data or interfaces; not routine implementation detail.
- `question`: something to answer, with `--for user` or `--for claude` naming who answers. Answer a question you can settle yourself, such as a fact you look up, with an assumption that `--resolves` it.

When the user answers a question, add a decision `--by user --resolves <question>`; when the user accepts or rejects an assumption, add one `--by user --confirms` or `--overturns <assumption>`.

Use `--by user` only for what the user said or agreed to in this conversation; otherwise `--by claude`.

Links: `--resolves` takes a question and comes from a decision or an assumption; `--confirms` and `--overturns` take an assumption and come only from a decision; `--replaces` works between any two entries.

Entries cannot be deleted or reworded; correct one by adding an entry that replaces it. A replacement keeps the old entry's links: its question stays answered, its assumption confirmed or overturned. To reopen the question, add a new one; to change the assumption's outcome, add a decision that confirms or overturns it, since the newest link counts. Use `log edit <id> --reviewed` only for an assumption the user has seen but not decided ("leave it for now"); explicit agreement is a decision that confirms it. `--replaces` already marks the old entry replaced, so use `log edit <old> --replaced-by <new>` only for a newer entry added without it.

To add several entries all or none, pipe JSON lines to `log add --batch` (fields in `claude-plans help log`).
