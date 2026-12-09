# Changelog

Tracks `version` in `.devin-plugin/plugin.json` (`<upstream>-devin.N`).

## 0.15.51-devin.1

- Sync `skills/` and `skills/pstack/agents` to backnotprop/pstack 0.15.51
  (`691e258`), up from 0.15.49.
- New skill `no-prose` (audit agent-facing prose, encode enforceable rules
  as code and checks, prune the rest by blinded ablation). Listed in
  README. poteto-help routes to it. No removed skills.
- Eval playbook gains preregistration, control arms, ablation, `k >= 2`
  trials, and deterministic grading before the judge. statechart prose
  tightened.
- poteto-mode `SKILL.md` Harness now covers Antigravity. The adapter maps
  `invoke_subagent` (drop `TypeName`), `ask_question`, and `schedule` onto
  Devin tools, and says upstream's other-harness mappings and
  `docs/harness/antigravity.md` do not apply on Devin. Skill folders now
  name `AGENTS.md` and `.devin/rules/*.md` as the rules folders `no-prose`
  inventories. Two new rows in `docs/devin-mapping.tsv`; its base version
  row now reads 0.15.51.

## 0.15.49-devin.2

- Fix Devin plugin-cache discovery. The always-on rule, adapter, and child-session
  kickoff lines now look under `~/.devin/plugins_cache/cache` and match the encoded
  `pstack-devin` cache directory, instead of the nonexistent `~/.devin/plugins/cache`
  layout and a `*/pstack*` pattern that cannot match it.

## 0.15.49-devin.1

- Sync `skills/` and `skills/pstack/agents` to backnotprop/pstack 0.15.49
  (`3d02484`), up from 0.15.48. No new or removed skills.
- statechart can now also check a Lean 4 proof and draw its lemma
  dependencies and proof tree as Mermaid (new `scripts/lean/` pipeline and
  tests). poteto-help's statechart row follows.
- poteto-mode `SKILL.md` is unchanged and the diff adds no Cursor-only
  terms, so the adapter needed no edits.

## 0.15.48-devin.3

- `AGENTS.md`: when the adapter is still missing after the retry, tell the
  user it did not load and suggest `@skills:pstack` or a fresh session.

## 0.15.48-devin.2

- New always-on rule `AGENTS.md` at the plugin root. Every session with the
  plugin reads `skills/pstack/SKILL.md` before its first action, so
  poteto-mode applies from the first turn without `@skills:pstack`. Loaded
  as a rule, the adapter leaves the one-active-skill slot free, so other
  skills stay invocable.

## 0.15.48-devin.1

- Sync `skills/` and `skills/pstack/agents` to backnotprop/pstack 0.15.48
  (`c81f1bf`), up from 0.15.46.
- New skill `reframe` (expert vocabulary for what you're building, with
  checked citations, then a rewritten description). Listed in README.
  poteto-help now routes to it. No removed skills.
- poteto-mode `SKILL.md` is unchanged, so the adapter needed no edits.

## 0.15.46-devin.1

- Sync `skills/` and `skills/pstack/agents` to backnotprop/pstack 0.15.46
  (`d164eec`), up from 0.15.44. No new or removed skills.
- Upstream raised the Gemini panel seat from `gemini-4-neon-high` to
  `gemini-4-neon-xhigh` (poteto-mode, arena, setup-pstack). The adapter's
  model-name mapping and panel line now name `gemini-4-neon-xhigh`.
- Upstream added `agents/openai.yaml` (Codex invocation policy) to each
  skill. Mirrored verbatim; Devin ignores it.
- statechart: POSIX launcher note for native Windows; watch-pr script fixes.

## 0.15.44-devin.2

- Restructure: `lib/` moved to `skills/` so every leaf skill is directly
  invocable as `/<plugin>:<name>` (same UX as pstack-ports/devin-pstack).
  The adapter still routes internal skill calls as file reads, so the
  one-active-skill constraint is unchanged.
- `skills/pstack/{playbooks,references,scripts}` removed — they were
  byte-identical copies of `skills/poteto-mode/`'s own extras, which now
  hold the canonical copies.
- New bundled skills from `cursor-team-kit` (via pstack-ports/devin-pstack):
  `deslop`, `control-cli`, `control-ui`. The adapter's Harness section now
  points at them instead of saying they are missing.
- `sync-upstream.sh` syncs upstream `skills/` into `skills/` directly
  (excluding `pstack/` and the three cursor-team-kit ports) and drops the
  duplicated poteto-mode extras pass.

## 0.15.44-devin.1

- Sync `lib/` and `skills/pstack/{playbooks,references,scripts,agents}` to
  backnotprop/pstack 0.15.44 (`4a4f41c`), up from 0.15.2.
- New skills (11): `benchmark-checklist`, `correct`,
  `create-formal-verification-skill`, `in-your-own-words`, `ketchup`,
  `ketchup-video`, `maintain-formal-verification-skill`, `poteto-help`,
  `principle-explain-the-number`, `sharpen`, `statechart`. No skills removed.
- Removed upstream: the Orchestrate playbook, `scripts/orch`, `scripts/check-plan.mjs`,
  and several leaf `references/` files (folded into their SKILL.md upstream).
- Adapter SKILL.md re-based on the rewritten poteto-mode: condensed triggers
  (first-message goal restatement, worker.md kickoff, benchmark-checklist),
  Explain the Number principle, new model defaults, fresh-subagents rule,
  condensed Writing the reply, Comments section dropped, compact playbook list.
- New Harness mappings: `worker.md` kickoff line via `find` on the child VM,
  named agents (`comment-sicko`) pasted from `agents/<name>.md`, Opus 5.5 /
  Fable 5.2 / Gemini 4 Neon slugs → `devin_mode`, `environment: "local"` →
  `request_local_machine`, `effort`/`generalPurpose` dropped, Claude Code
  settings path, Cursor Project workers and Custom Modes.

## 0.15.2-devin.2

- SKILL.md find-fallback: wait ~15s and retry at session start — plugin files
  materialize at bootstrap and a still-populating cache shows only `.tmp*` dirs.

## 0.15.2-devin.1

- Initial release: adapter SKILL.md + verbatim `lib/` (46 skills) + poteto-mode
  playbooks/references/scripts/agents. lib/ mirrors backnotprop/pstack v0.15.2.
