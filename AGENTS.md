# AGENTS.md for loyjoy-skills

- Changes MUST NOT be pushed to origin, automatically.
- Skills MUST be written in English.
- Every change to a plugin's skills, README or listing MUST bump `version` in the same change, in `plugin.json` and both entries of `marketplace.json`; otherwise the marketplace submission does not see a new version.
- Files under `plugins/` MUST pass Anthropic's directory policy check, which matches words and word stems:
  1. No install, setup or download wording (the stem also matches `instalment`), shell commands, command-line options (`--name`), package manager names (`npm` etc.) or variables (`$TOKEN`).
  2. No names of settings, credentials, hook or agent files (`.mcp.json`, `CLAUDE.md`, `AGENTS.md`), hook names or Claude Code options. Configure MCP servers inline in `plugin.json`.
  3. No web addresses in skills; once the plugin is live they stop an update. They may stay in the plugin README and in link fields of `plugin.json` and `marketplace.json`.
  4. No HTML character codes (`&#39;`) and no links other than plain `[text](target)`. The LoyJoy template syntax `${...}` stays where a skill teaches it; appeal if it is flagged.

## Methodology

- When the user asks the AI to fix an AI-generated feature, the AI SHOULD check if the AGENTS.md needs to be updated to learn from the fix. 
- Additions MUST be as concise as possible.
