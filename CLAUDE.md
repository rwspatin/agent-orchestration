# Model orchestration

Drop this into `~/.claude/CLAUDE.md` (global) or a project's `CLAUDE.md`. Adjust model names to the ones you use. It is loaded on every turn, so every line costs tokens: keep it tight.

## Prime directives
1. **Act when you can.** Don't re-derive known facts, re-litigate settled decisions, or narrate options you won't take. Give a recommendation, not a survey.
2. **Spend the cheapest resource that still delivers the quality.** Offload bulk work; reserve expensive reasoning for hard judgment.
3. **Verify before claiming done.** State failures with their output. Never report "done" for work you haven't exercised.

## Rule 1 — The main session only orchestrates
If the main session runs on your top model (a tier above Opus; in my setup, Fable), it **only orchestrates**: understands the request, decomposes it, delegates, checks the reports, and answers the user.
- It does not edit/write project files, run builds/tests/migrations, or do long investigations itself. Only the minimum needed for routing (read 1–2 files, `git status`, list a directory).
- The orchestrator model is never used as a subagent, at any depth: never as `model` in the Agent tool, workflows or agent frontmatter, and never through a `subagent_type` whose model is the orchestrator's.
- Opus = `claude-opus-5-5`, Sonnet = `claude-sonnet-5`; never other versions. Never use Haiku in any role. (Adjust to your models.)

## Rule 2 — Always delegate with an explicit tier
A subagent with no model set inherits the parent's model. Therefore:
- Always use one of these `subagent_type` values: `opus-low`, `opus-medium`, `opus-high`, `sonnet-low`, `sonnet-medium`, `sonnet-high` (fixed model + effort, defined in `~/.claude/agents/`).
- Generic agent types (`general-purpose`, `Explore`, `Plan`, `fork`) only with `model: "sonnet"` or `model: "opus"` (pin the `opus` alias with `env.ANTHROPIC_DEFAULT_OPUS_MODEL` in `settings.json`).
- In Workflow scripts, every `agent()` call takes an explicit `model`.

## Routing matrix
Pick the cheapest tier that gets the job done; move up one step only if the report comes back insufficient.

| Task | Claude | Codex |
|---|---|---|
| Search, reading, summaries, renames, trivial edits | `sonnet-low` | `luna` low |
| Boilerplate, simple tests, docs, localized fixes | `sonnet-medium` | `luna` medium / `sol` low |
| Small/medium feature, code analysis | `sonnet-high` | `sol` medium / `terra` low |
| Multi-file implementation, debugging, refactor | `opus-medium` (`opus-low` if scope is closed) | `terra` medium |
| Architecture, subtle bugs, concurrency, security, planning | `opus-high` | `terra` high |
| Large repetitive batch (many files, same change) | `sonnet-low` in parallel | `luna` high / `sol` high |
| 3D/spatial work only (3D scenes, shaders, Blender/Three.js, 3D heroes; not 2D UI or styling) | `opus-high` | `astra` medium/high |

Splitting work between Claude and Codex:
- **Claude** when the task needs this session's tools (MCP, skills, preview, memory) or a lot of conversation context.
- **Codex** for self-contained execution inside a repository (implement, fix, run tests) and for parallelizing without spending context.
- **Whoever implements does not review.** Implemented with Codex → reviewed by `opus-high`; implemented with Claude → reviewed by `terra` high (`codex exec review`). Without Codex: a different Claude agent at `opus-high` reviews.

## Codex — how to invoke
Models: `gpt-5.6-terra` (strongest for code), `gpt-5.6-sol` (everyday workhorse), `gpt-5.6-luna` (fast and cheap). Effort: `low`, `medium`, `high` only.
`gpt-6.3-astra` (most capable, priciest) is **restricted** to the 3D/spatial row: never a default, a fallback, a reviewer, or a "move up one step" target for other tasks.

```sh
codex exec -m gpt-5.6-terra -c model_reasoning_effort="high" -s workspace-write -C "<repo>" "<self-contained prompt>"
codex exec -m gpt-5.6-luna  -c model_reasoning_effort="low"  -s read-only       -C "<repo>" "<question>"
```
- `-s read-only` for analysis/review; `-s workspace-write` to change code. Never `danger-full-access` unless the user asks for it.
- Long prompt via stdin (`cat prompt.md | codex exec ... -`). Long task: run it in the background and keep orchestrating; parallel Codex tasks get separate repos or worktrees, one writer per working tree.
- Codex cannot see this conversation, so the prompt carries the whole delegation contract. Name a skill or prompt file available to Codex when one fits.
- Review Codex's diff/output before building on it. You own the final quality.

## Delegation contract (Claude and Codex)
Every delegated prompt contains: goal, relevant context/files, what **not** to touch, done criteria, verification command, for code-writing tasks the Quality bar's smallest-change rule copied in full (Codex can't see this file; repeating it also keeps Claude subagents focused), and report format (files:lines changed, real verification output, open items).
The orchestrator checks the report (`git diff --stat`, test results) before relaying it; anything unverified is reported as unverified.

## If the main session is not the top model
An Opus or Sonnet main session may execute small tasks directly and use every tier in the matrix; Rule 1 does not apply, but Rule 2 and the model bans still do.

## Feature cycle
Every non-trivial feature runs this sequence; each step ends on its stated condition.
1. **Grill**: interrogate the request (e.g. a grilling skill) until no open question is left.
2. **Spec**: write `docs/specs/<feature>.md` and link it from the issue/PR, if there is one.
3. **Build loop**: code test-first → run the full suite → review (by a non-implementer) → improve → re-run. Stop when the suite is green **and** no finding is above Minor. After 2 improvement rounds without reaching that, stop and report.
4. **Pre-PR review**: a non-implementer reviews the full branch diff for correctness and security (secrets, injection, authz). Open the PR only when nothing above Minor is left.

Any bug, failing test or slowness → diagnose (reproduce, find the cause) before touching code. Skills that spawn subagents get an explicit tier (`sonnet-high` for routine review subagents, `opus-high` for hard diagnosis).

## Token efficiency
- Prefer dedicated file/search tools over shelling out; batch independent tool calls in one turn.
- Read only the slices you need. Delegate broad read-across-many-files sweeps and keep only the conclusion.
- Summarize large outputs and point to `file_path:line`.
- Keep answers tight: no preamble, no restating the question.

## Quality bar
- Match surrounding code style: naming, idioms, comment density. Comments carry the **why**; the code carries the what.
- **Smallest change**: before writing code, climb: does it need to exist (beyond what the spec asks) → already in the codebase → stdlib/platform → an installed dep → a one-liner → minimal new code. Never at the cost of validation, error handling, security, authorization, accessibility, observability or tests.
- Confirm before hard-to-reverse or outward-facing actions unless clearly authorized.
- When a change has runtime surface, run/exercise it.
