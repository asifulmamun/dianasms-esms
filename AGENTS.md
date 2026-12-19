# AGENTS.md

Main instruction file for AI agents working on **dianasms-esms**, a small Laravel package that sends SMS through the ESMS gateway. `CLAUDE.md` only links here.

## Project at a glance

- `src/Esms.php`: the whole package. `Esms::send($recipient, $message, $options)` returns an array.
- `config/esms.php`: settings read from `.env` (`ESMS_*`).
- `composer.json`: PSR-4 `Asifulmamun\DianasmsEsms\` → `src/`. PHP ^8.1, `illuminate/http` ^10|^11.
- No tests, no CI, no service provider.

More detail: [docs/analysis.md](docs/analysis.md), [docs/architecture.md](docs/architecture.md), [docs/structure.md](docs/structure.md).

## Rules for code changes

- Keep `send()` returning an array; callers depend on it never throwing for HTTP or connection errors.
- Never commit a real API token or sender ID. Use `.env` and `XXXX` placeholders in docs.
- Use placeholder phone numbers (`017XXXXXXXX`) in docs and examples; this repo is public.
- Run `php -l src/Esms.php config/esms.php` before committing.
- Commit identity: `asifulmamun <asifulmamun@gmail.com>`.

## Docs, tasks, plans and logs (the owner's convention)

The owner uses the same pattern across all their repos. Follow it here.

| What | Where |
|---|---|
| Plans (bigger ideas, design before work) | `docs/plans/` |
| Tasks (one file per task + an index) | `docs/tasks/` |
| Logs of finished work + an index | `docs/logs/` and `docs/logs/index.md` |
| How to manage them | [skills/task-log-manage/SKILL.md](skills/task-log-manage/SKILL.md) |

How it works:

1. Write a plan in `docs/plans/` when the work needs thinking first.
2. Break work into tasks in `docs/tasks/` before coding (backend and frontend tasks first, where a repo has both).
3. When a task is finished, it becomes a log: write `docs/logs/YYYY-MM-DD-slug.md` and add a row to `docs/logs/index.md`.
4. Every log file and the logs index start with a **"do not read unless needed"** header.
5. Keep the log going: every agent that finishes work here adds its log and index row.

Why:

- **Tokens and focus:** agents should not load old history on every run. The header tells them to skip logs unless the index points to one they need.
- **Continuity:** a later agent, or the owner, can see what was done, when and why, without reading git diffs.
- **One habit everywhere:** the same layout in every repo means no relearning per project.
