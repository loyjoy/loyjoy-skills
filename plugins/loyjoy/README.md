# LoyJoy

Build, edit, compare, and publish LoyJoy AI Agents for chat and phone through the LoyJoy Manager MCP server.

Part of [LoyJoy Skills](https://github.com/loyjoy/loyjoy-skills) — the official collection of Agent Skills and Claude Code plugins for the [LoyJoy Platform](https://www.loyjoy.com).

## Skills

### loyjoy-headless

1. **Inspect** agent configurations — read the BPMN XML that defines any LoyJoy AI Agent, grep for specific elements, and read templates or views.
2. **Edit** safely — narrow, semantic changes (instructions, prompts, modules, subprocesses, knowledge, tools, AI agent skills, branding, locales) instead of full-document rewrites.
3. **Compare** staging against production — surface unpublished diffs before every write so unrelated changes never silently ride along.
4. **Publish** with intent — confirm tenant, confirm scope, then promote staging to production.

Trigger it whenever a LoyJoy agent, process, module, or BPMN process is involved — including German phrasing like "Agent anpassen", "Modul hinzufügen", "Staging veröffentlichen".

### loyjoy-chat-agent-builder

1. **Structure** chat agents the LoyJoy way — welcome, a decision gateway for start options, a message start event with the AI agent module, and flows the AI agent starts through jump tools, placed in the free space between end event and message start event and closed with an exit.
2. **Reuse before writing** — LoyJoy library skills and the tenant's existing skills first, custom skills only where nothing fits, so the custom prompt stays short.
3. **Write custom chat prompts** on top of the LoyJoy standard, read at runtime: recommendation priorities, exclusion lists, regulated wording, fallback links, mandatory hints.
4. **Test** with question sets, test automation, and the Manager preview, and report staging, published, and live separately.

### loyjoy-phone-agent-builder

1. **Create** telephony-ready LoyJoy AI Agents in staging, end to end.
2. **Build** custom voice prompts using the standard-plus-custom-plus-skills architecture — a lean custom block for what holds in every turn, and use cases as LoyJoy library skills or custom skills that load only when a caller needs them.
3. **Iterate** on real test calls — turn concrete call feedback into concrete prompt changes without regressing existing behavior.
4. **Debug** misbehavior — trace acknowledge-first, spoken-number, digit-confirmation, and transfer-with-consent issues to their prompt sources, and route the ones that are not prompt-fixable to the right layer.
5. **Gate on the model** — the target realtime model (`gpt-realtime-1.5`, `gpt-realtime-2.1`, …) is fixed before the first line of prompt text, because it decides length budget, defensiveness, reasoning effort, and how examples are read.
6. **Keep prompts lean** — a prompt checker, written in the session from the specification in `references/prompt-check.md`, measures size against budget and sweeps for duplicates, overlap with the standard prompt and between prompt and skills, dangling cross-references, tool inconsistencies, and voice-formatting defects. Errors block delivery.
7. **Anticipate instead of guess** — where real test calls are not available, a 20-scenario anticipation matrix predicts behavior against the written prompt and doubles as the call script.

The standard voice prompt is not duplicated in the skill. It is read at runtime through the `instruction_sub_types_get` tool of the LoyJoy Manager MCP server. Voice patterns and chat patterns do not translate between the two channels; the skill handles that boundary explicitly.

## Installation

```bash
/plugin marketplace add loyjoy/loyjoy-skills
/plugin install loyjoy@loyjoy-skills
```

## Requirements

1. A [LoyJoy](https://www.loyjoy.com) account with access to the **LoyJoy Manager MCP server** (and phone-agent capabilities for the phone agent builder).
2. An Agent Skills–compatible AI assistant, e.g. [Claude Code](https://code.claude.com) or Claude.

The MCP server is preconfigured in this plugin at `https://cloud.loyjoy.com/mcp`.

## License

[Apache-2.0](../../LICENSE) © [LoyJoy GmbH](https://www.loyjoy.com)
