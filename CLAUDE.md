# claude_code_clear_language_plugin — harness notes

Start with `README.md`. Update it when behaviour changes.

## Facts a new session needs

| Thing | Where / value |
|---|---|
| Purpose | Always-on plain-language output for Claude Code: ASD-STE100 principles, Argentina's lenguaje claro rules and anti-AI-slop rules, in any language, with Spanish and English annexes. |
| Layout | `output-styles/clear-language.md`: the rules, as an output style with `force-for-plugin: true` and `keep-coding-instructions: true`. `hooks/hooks.json` + `scripts/session-context.sh`: a SessionStart hook that re-injects a short digest on start, resume, `/clear` and compaction. `.claude-plugin/`: `plugin.json` (`clear-language`) and `marketplace.json` (marketplace `shlomo-serber`). |
| Install on this machine | `clear-language@shlomo-serber`, user scope, from the GitHub marketplace `ShlomoSerber/claude_code_clear_language_plugin`. Local edits do not apply until they are pushed, the version in `plugin.json` is bumped, and the marketplace and plugin are updated. |
| Try local edits | `claude --plugin-dir "<this repo>"`. Output style changes load only at session start. |
| Testing | No automated tests. Run `scripts/session-context.sh` to check the digest. Open a new session and confirm `/config` shows the Clear Language output style. |
| Remote | `git@github.com:ShlomoSerber/claude_code_clear_language_plugin.git`, branch `main`. |

## Invariants

1. **The digest matches the style.** `scripts/session-context.sh` summarizes `output-styles/clear-language.md`. Change them together.
2. **Prose only.** `keep-coding-instructions: true` stays on. The plugin must not change Claude Code's engineering behaviour, code, identifiers or quoted text.
3. **No commands, skills, scanners or evals.** The plugin is only the always-on background behaviour.
4. **ASD-STE100 is restated in original words.** Never copy the specification or its dictionary.

## Conventions

Docs in English, terse. The user writes in Spanish (es-AR, voseo) and prefers autonomy: do the work, ask only before destructive or outward-facing actions. Commit and push only when asked.
