# Clear Language — a Claude Code plugin

Makes Claude Code answer in plain, human language in every session, automatically. No skill to invoke, no command to remember: the rules ride in the system prompt itself.

Works in any language the conversation uses, with dedicated annexes for English and Spanish (rioplatense-aware).

## What it enforces

The rules are the convergence of three sources:

- **[ASD-STE100 Simplified Technical English](https://asd-ste100.org/)** — principles only, restated in original words: one idea per sentence, short sentence targets, active voice, one term = one meaning, verbs over noun clusters.
- **Argentina's lenguaje claro movement** — the [Manual SAIJ de lenguaje claro](http://lenguajeclaroargentina.gob.ar/guia-saij-de-lenguaje-claro/) (Ministerio de Justicia) and related guides: explicit subjects, minimal gerunds, no archaisms or Latinisms, short single-topic paragraphs.
- **[unslop](https://github.com/theclaymethod/unslop) doctrine** — the anti-AI-slop pattern families, language-neutralized: no throat-clearing openers, no inflated significance, no "it's not X, it's Y" framing, no vague attribution, no moralizing codas, no filler jargon, no chatbot residue, no em-dash chains.

## How it works

Two layers, both automatic once the plugin is enabled:

1. **`output-styles/clear-language.md`** — an output style with `force-for-plugin: true`. Claude Code appends it to the system prompt of every session and it overrides the user's `outputStyle` setting while the plugin is enabled. `keep-coding-instructions: true` preserves all of Claude Code's normal engineering behavior; only the prose changes.
2. **`hooks/hooks.json` + `scripts/session-context.sh`** — a SessionStart hook that re-injects a short digest of the rules on every session start, resume, `/clear`, and context compaction. This keeps the rules present in long sessions where conversation context gets compressed.

There are no scanners, evals, or rewrite commands. This is deliberately just the always-on background behavior.

## Install

From the terminal, inside any Claude Code session:

```
/plugin marketplace add ShlomoSerber/claude_code_clear_language_plugin
/plugin install clear-language@shlomo-serber
```

Restart Claude Code (or run `/clear`) so the new system prompt takes effect. Output style changes are read once at session start.

To try it without installing, launch a session with the repo as a local plugin:

```
claude --plugin-dir /path/to/claude_code_clear_language_plugin
```

## Verify it is active

- `/plugin` → the **clear-language** plugin shows as enabled.
- `/config` → **Output style** shows *Clear Language* applied.
- Ask anything: the answer should start with the answer.

## Uninstall / disable

Disable it from `/plugin`, or uninstall with:

```
/plugin uninstall clear-language@shlomo-serber
```

## Notes

- The style applies to the main conversation. Subagents run their own system prompts and are not affected (a forked agent inherits it).
- ASD-STE100 is a copyright and trademark of ASD, Brussels. This plugin restates general principles in its own words and does not reproduce the specification or its dictionary.
