---
name: "loyjoy-phone-agent-builder"
description: "Create and configure new LoyJoy phone agents in staging, and build, iterate, or debug their custom voice prompts and AI agent skills. Covers the standard-plus-custom-plus-skills architecture, reusing LoyJoy library skills and tenant skills before writing custom ones, moving use cases out of the prompt into skills, the mandatory realtime-model gate, reading the LoyJoy standard voice prompt through the Manager MCP server, maintainable prompt structure, a scripted prompt-budget and redundancy check, conformance with the OpenAI Realtime prompting guide, tool reconciliation, an anticipation pass that replaces unavailable test calls, and the boundary between a configured process and a telephony-ready agent. Use for requests such as \"Erstelle einen vollständigen Phone Agent\", \"Phonebot Prompt\", \"Voice-Agent anpassen\", \"Custom-Prompt für Telefon\", \"Phone Agent Feedback umsetzen\", \"Telefonbot debuggen\", \"Voice-Prompt optimieren\", or \"Skill für den Phone Agent\"."
---

# LoyJoy Phone Agent Builder

This skill captures the methodology, patterns, and debugging techniques developed across multiple LoyJoy phone-agent projects. It is the voice-specific counterpart to `loyjoy-chat-agent-builder`. Use it whenever the work involves a phone agent, voice bot, or speech-to-speech assistant, in any vertical.

For chat agents (web chat, in-app chat, embedded widgets), use `loyjoy-chat-agent-builder` instead. Voice patterns (acknowledge-first, no markdown, spoken pronunciation, character-by-character digits, transfer with consent) and chat patterns (markdown links, bullet lists) do not translate between the channels.

The skill is meant for internal LoyJoy use and for sharing with customers. It names no individual customers. Patterns are written so they apply to any vertical.

## Reference files

This file carries the workflow and the rules that apply to every job. Five reference files carry the detail, plus one shared reference in the `loyjoy-headless` skill; read the relevant one when the step calls for it.

- `loyjoy-headless` skill, `references/agent-skills.md` — AI agent skills: the decision order library, tenant, custom; what belongs in a skill and what stays in the custom block; how to write and verify a custom skill. Read before writing any use case into the custom block and before the first skill write.
- `references/patterns.md` — recommended section structure for the custom block, the full pattern catalog, the anti-pattern list, and the template skeleton. Read when drafting or auditing a block.
- `references/working-copy.md` — the session working file: the custom block as a file, the iteration loop, snapshots, and the handover rules. Read when drafting or iterating, and before writing a block to the platform.
- `references/openai-guide.md` — conformance with the OpenAI Realtime prompting guide: section mapping, formatting rules, easily missed elements, and LoyJoy's declared deviations. Read before every delivery.
- `references/debugging-and-delivery.md` — debugging workflow, symptom-to-layer routing table, side workflows (feedback analysis, change-proposal document, stakeholder mail, standard-prompt promotion, advisory configuration), and the delivery checklist.
- `references/prompt-check.md` — the specification of the prompt checker: size against budget, duplicate sentences, overlap with the standard prompt, cross-reference resolution, tool consistency, search-discipline contradictions, and voice-formatting defects. The plugin ships no code: write the checker from this specification in the session and run it before every delivery.

Section names referenced without a file belong to this file.

## When to start

Invoke this skill for any phone-agent work: creating or configuring an agent, building or optimizing a prompt (from test calls, customer feedback, or a workshop protocol), debugging misbehavior, or producing a change-proposal document.

## Rückfragen vor Plan

Before producing a plan or a draft, decide deliberately whether to ask first. Drafting on wrong assumptions wastes more time than one round of questions.

Ask first when any of the following is true:
- The target model is unknown (see Modell festlegen). This one is never skippable.
- The number of use cases, the target audience, or the success criterion of the call is not stated.
- Tool availability is unknown, or the brief names capabilities without naming tools.
- The source material is a raw workshop protocol, a feedback spreadsheet, or a transcript, i.e. unstructured input with implicit priorities.
- Two plausible interpretations would lead to materially different prompts.
- The change touches a live production agent and the desired blast radius is unclear.
- A rule you are about to write would need a vague quantifier ("generally", "normally") because the real condition is unknown.
- The alternative behavior to a required negative rule is unknown.

Go straight to work when:
- The request is a narrow, well-specified single change ("Anrede auf Sie umstellen", "Notfall-Nummer korrigieren").
- The Ist-Stand is readable via MCP and the requested change is unambiguous against it.
- The user has already answered the same questions earlier in the conversation.

How to ask:
- One round, bundled. Use AskUserQuestion where available, with short, decision-shaped options, not open prose questions.
- Maximum four questions. Prioritize the ones that change the structure of the prompt, not the wording.
- State your own recommendation per question. The user wants a sparring partner, not a form.
- Never ask for information you can read yourself via MCP.

## Modell festlegen

**The target realtime model must be established before the first line of prompt text is written.** It is not a detail to clarify later: it decides prompt length budget, how defensive the rules have to be, whether reasoning effort and message channels are available, and how examples are interpreted. A prompt written for the wrong model class has to be rewritten, not patched.

Establish it in this order:

1. In Connected mode, read the configured model from the tenant instead of asking. If the tenant does not expose it, ask.
2. If the user does not know, ask which model class the deployment runs on and do not proceed with a draft until it is answered.
3. Only if the question genuinely cannot be answered in this session, write for the weakest plausible model (the non-reasoning class) and state that assumption in the first line of the delivery. Rules calibrated for the weaker model also work on the stronger one; the reverse is false.

Every prompt delivery, change proposal, and stakeholder mail states the model the prompt was written for. A custom block handed over without that line will eventually be pasted onto a different model and blamed for the result.

### Model classes and what they change

| Class | Examples | Reasoning | Prompt implications |
| --- | --- | --- | --- |
| Non-reasoning realtime | `gpt-realtime-1.5` (LoyJoy default via Azure, EU data zone) | none | Needs more defensive rules, explicit flows, tighter scope. Blanket `never`/`always` are tolerated but still cost instruction-following budget. No message channels, no reasoning effort. |
| Reasoning realtime | `gpt-realtime-2`, `gpt-realtime-2.1`, `gpt-realtime-2.1-mini` | configurable effort | Set reasoning effort to low by default; raise only for multi-step planning use cases. Use message channels (commentary vs final) for preambles. Literal reading of `must`/`never`/`always` makes the agent rigid: use precise scope instead. |

Known behavior deltas worth asking about before promising anything:
- `gpt-realtime-2.1` improves alphanumeric recognition, silence and noise handling, and interruption behavior over `gpt-realtime-2`. If number capture is the pain point, a model upgrade may be the cheaper fix than another prompt round.
- `gpt-realtime-2.1` is tuned for open conversation and is reported to regress on deterministic, branched flows: unsolicited narration, commentary-channel leakage, and literal matching of examples instead of semantic intent. On a strictly scripted agent, verify the flow on real calls before migrating, and cut example lists further than you would on 1.5.
- Azure-hosted `gpt-realtime-1.5` in the EU data zone lacks Semantic VAD. Turn-taking complaints on that deployment are an infrastructure item, not a prompt item.
- Model names and availability change. Confirm the configured model per tenant; never infer it from this table.

## Arbeitsmodus: Advisory oder Connected

**Connected**: the LoyJoy MCP tools are available for the relevant tenant. Default whenever they are. Work against the real state of the agent, not a pasted snapshot.

**Advisory**: no MCP access (customer tenant, strict role separation, external stakeholder). Deliver copy-paste-ready text and configuration instructions.

A tenant may contain a prototype or demo copy while the productive agent lives in the customer's own tenant. Never edit a prototype as a proxy for the real agent. Confirm which artifact is live before touching anything.

### Toolchain in Connected mode

Before the first connected write, load the `loyjoy-headless` skill of this plugin and follow its rules for tenant selection, targeted reads, staging writes, write verification, model checking, diff review, and publishing. This skill adds the phone-specific decisions; it does not replace the headless safety workflow.

Every tool takes the confirmed `tenant_id`; request bodies go into the argument `body`. Tools that are not in your tool list, e.g. `bpmn_processes_post`, `flow_element_add_post`, `i18n_by_key_put`, or `instruction_sub_types_get`, are called through `call_tool` or `call_tool_read_only` as described in the `loyjoy-headless` skill.

1. `list_tenants` and `bpmn_processes_get` — confirm the tenant and resolve an existing agent by name. Never guess IDs.
2. `bpmn_process_xml_grep_get` and `bpmn_process_element_get` — read the smallest relevant XML fragments: the custom instruction, the configured tools, and the model configuration. Use `bpmn_process_xml_get` (full XML) only when the whole structure is genuinely needed.
3. `bpmn_processes_post`, `bpmn_process_element_attributes_patch`, `bpmn_process_elements_post` — create or edit the staging process. Update an instruction with `bpmn_process_element_attributes_patch(..., body={"name":"text","value":"..."})`. Create a missing one with `bpmn_process_elements_post(body={"parent_id":..., "element_type":"instruction", "initial_attrs":{"type":"custom","text":"..."}})`.
4. Verification — preview every write with `dry_run=true` and check its `diff` for the exact attribute names; after writes without `dry_run` support (`flow_element_add_post`, `i18n_by_key_put`) read the element with `bpmn_process_element_get`. The XML round trip does not catch invented attribute names.
5. `issues_summary_by_bpmn_process_get` — BPMN correctness; inspect `LOCALE_NOT_MAINTAINED` issues for language gaps before delivery or publishing.
6. `bpmn_processes_versions_diff_get` — review the complete production-to-staging change.
7. `bpmn_process_publish_post` — only after the user explicitly requests or approves publication.

### Rules for write access

- Never write without having read the current state in the same session.
- Never write a block the user has not seen and approved.
- Verify every write (dry-run diff, or `bpmn_process_element_get` after writes without dry run) and run `bpmn_processes_versions_diff_get` after the complete change.
- One logical change per write. Five requested items can be one write, but do not bundle unrelated cleanup into it silently. Name what you changed.
- Work in staging. Touch production only through `bpmn_process_publish_post`, and only with explicit approval.

### Hard limits of Connected mode

- MCP can create, configure, validate, diff, and publish a process. It cannot create or upload assets, assign a phone number, configure external telephony routing, or perform a real voice call. Existing assets may only be referenced after their exact IDs and suitability have been verified.
- **Do not use `completion_eval_message_post` for phone agents.** It is a text chat path and does not represent the voice channel.
- **Real test calls are currently not available from this workflow.** Nothing in the toolchain can place or evaluate a call. This does not lower the bar, it moves the work forward: run the anticipation pass (see Antizipation statt Testanruf) and report the voice test as open.

### What "complete phone agent" means

Report these levels separately, never as one state:

1. **Staging configuration complete**: the process is a phone agent, contains exactly one `AI_AGENT_SUBPROCESS`, has a custom instruction written for the confirmed model, its configured tools and skills match the requested use cases (library skills referenced where one fits, custom skills read back), all process locales have complete i18n texts, XML round-trip is identical, model checking has no blocking findings, and the diff has been reviewed.
2. **Published**: the validated staging state was published after explicit user approval.
3. **Telephony ready**: a phone number and external routing are connected, the active standard voice prompt and realtime model are confirmed, and representative real voice calls passed.

MCP can reach levels 1 and 2. It cannot prove level 3, and no test call can be placed from this workflow at all. "Erstelle einen vollständigen Phone Agent" is therefore actionable, but the result is described as a fully configured staging process whose voice behavior is anticipated, not verified. Never describe an anticipation pass as a test.

## Order of operations

1. Determine the working mode (Connected or Advisory).
2. Connected: confirm the tenant, resolve the process, read the smallest relevant XML fragments. Record the instruction's BPMN element ID and current `text`, and read the agent's current skills with `skills_get`. Advisory: request the current custom block and skill texts.
3. **Fix the target model (see Modell festlegen). Do not draft before this is answered.**
4. Read the current LoyJoy standard voice prompt with `instruction_sub_types_get` (see Den Standard-Prompt lesen, nicht danach fragen). Do not ask the user which version is live. The custom block complements the standard, it does not duplicate it.
5. Materialize the session working files `custom.txt` and `standard.txt` (see `references/working-copy.md`). From here on the block lives in the file and is never reprinted in the chat.
6. Identify the project type: new build, optimization, debugging, or proposal document.
7. Apply the Rückfragen-vor-Plan gate. Collect remaining constraints in one bundled round (see Clarification checklist).
8. Reconcile the tool inventory (see Tool-Inventar abgleichen).
9. Plan the skill split before drafting (see Skills statt Promptlänge): which use cases a LoyJoy library skill covers, which a tenant skill covers, which become custom skills, and what stays in the custom block.
10. Draft and iterate on the session working files, using the section structure and patterns in `references/patterns.md` (see `references/working-copy.md`). Custom skill bodies are working files too.
11. Run the prompt checker over the custom block and the custom skill bodies (Prompt-Budget und Redundanzprüfung), then check the block against `references/openai-guide.md`.
12. Run the anticipation pass over the scenario matrix, including the skill activation rows (see Antizipation statt Testanruf), and deliver its result with the prompt.
13. Connected: round-trip check after every write; read every skill back after writing it; before delivery run model checking, review locale issues, inspect the production-to-staging diff.
14. Work through the delivery checklist in `references/debugging-and-delivery.md`.
15. Report the three completeness levels separately. Publish only on explicit approval. Leave the real voice test visible as an open requirement until it has happened.

When test calls show problems, diagnose with the workflow and the layer table in `references/debugging-and-delivery.md` before changing anything.

### Creating a new phone agent in Connected mode

Do not create an empty process while essential requirements are unknown. Work through the Clarification checklist first.

Then follow "Create a phone agent" in the `loyjoy-headless` skill's `references/examples.md`; its tool arguments and validation sequence are authoritative. The phone-specific gates:

1. `bpmn_processes_post`, then `bpmn_process_element_get` on the new process.
2. Set `name="loyjoy:type"` to `value="phone_agent"` on `element_id=process_id` with `bpmn_process_element_attributes_patch`; check the dry-run diff.
3. Add exactly one `flow_element_add_post(bpmn_process_id=process_id, body={"tag":"subProcess","type":"AI_AGENT_SUBPROCESS","parent_id":process_id,"index":0})`, retain its ID, read it back with `bpmn_process_element_get`.
4. Under that subprocess, add one custom `instruction` extension element with `type=custom` and the complete approved text; check the dry-run diff.
5. Configure only tools required by the approved use cases. Use exact element types and attributes discovered through the schema and existing structure; never invent a tool name.
6. Add the planned skills to the AI agent module with `skills_post` (`parent_id` is the AI agent subprocess id): library references first, then copied tenant skills, then custom skills. Read each back with `skill_get`.
7. Add all customer-visible texts for every configured process locale. Run `issues_summary_by_bpmn_process_get` and resolve every `LOCALE_NOT_MAINTAINED` issue introduced by the task.
8. `issues_summary_by_bpmn_process_get`, resolve blocking findings, review `bpmn_processes_versions_diff_get`.
9. Report what is complete and what remains for telephony readiness. Publish only after explicit approval.

### Editing an existing custom instruction in Connected mode

1. Locate the instruction with `bpmn_process_xml_grep_get` and read its full current text and `revision` with `bpmn_process_element_get`.
2. Apply the methodology in this skill on the session working file and obtain approval for the complete replacement text (see `references/working-copy.md`).
3. Write with `bpmn_process_element_attributes_patch(process_id, element_id, body={"name":"text","value":"..."})`: first with `dry_run=true`, then with `expected_revision`.
4. Check the dry-run diff, then run `issues_summary_by_bpmn_process_get` and `bpmn_processes_versions_diff_get`; inspect locale warnings as well as blocking findings.

## Clarification checklist

Before drafting, each item must be known from the brief, readable via MCP, or asked.

- Target realtime model and, for reasoning models, the intended reasoning effort.
- Target audience: B2C, B2B, or mixed (typical distribution if mixed).
- Language and form of address (Du / Sie / dialect), and whether callers in other languages are served at all.
- Tone keywords (warm, sober, energetic, formal).
- Tools available to the agent (knowledge search, product search, email, transfer, hangup, booking, custom integrations).
- Whether a knowledge base exists at launch or the agent must work without one.
- Email recipients for transcripts, callback requests, lead handoffs.
- Transfer target: real telephony transfer with hidden number, or spoken referral only.
- Working hours of the receiving human team.
- Emergency or safety scenarios requiring special routing (outages, gas leaks, claims with injuries, accidents).
- Sensitive data the agent must never collect or disclose.
- Number fields to capture (customer number, contract number, meter reading, booking reference) and whether DTMF keypad entry is available.
- Greeting placement: spoken by the agent or external (Twilio/IVR)? In LoyJoy deployments it is usually external. Confirm explicitly.

## Architecture

LoyJoy phone agents use three layers:

- **Standard voice prompt**: maintained by LoyJoy, applies to all tenants. Role basics, service conversation, voice-output rules, turn-taking, tool mechanics, knowledge discipline, data capture, edge cases, anti-jailbreak, anti-hallucination, termination conditions, date injection, locale, response length.
- **Custom block**: tenant-specific, appended to the standard, read on every turn. Tenant role, persona, scope, tool rules, emergency priority, sensitive-data negative list, escalation paths, and the tenant parameters the skills read.
- **Skills**: self-contained use cases and topics on the AI agent module, loaded only when a caller's concern needs them. LoyJoy library skills (standard and per industry), skills copied from other agents of the tenant, or custom skills. See Skills statt Promptlänge.

Hard rule: do not duplicate standard rules in the custom block. Only override or extend. When an override is needed, say explicitly that it overrides the standard, and place it in the section that owns the topic. A custom rule that merely asserts the opposite of a standard rule without declaring itself an override will lose in ambiguous cases.

When a mechanic turns out to be tenant-independent, promote it to the standard instead of copying it into the next custom block, and remove it from the custom blocks that already carry it. Number capture is the canonical example.

### Den Standard-Prompt lesen, nicht danach fragen

The standard voice prompt is maintained by LoyJoy and assembled by the platform at runtime; its text is not stored in the process. Read it through the LoyJoy Manager MCP server at the start of every job instead of asking the user which version is live.

1. Connected: grep the AI agent module for `loyjoy:instruction` and note the `subType` of every standard instruction it carries (for example `ROLE_PHONE`, `PERSONALITY_NEUTRAL`, `GUARDRAIL_ALL`). The selection differs per agent.
2. Call `instruction_sub_types_get(tenant_id)`. It returns every standard building block with `name`, `instruction_type`, labels, and `text`.
3. Write the `text` of exactly the configured blocks, in the order of the agent's instructions, to `standard.txt`.
4. Advisory: ask the user to paste the standard if they have it; otherwise use the table below as the map of what the standard covers, run the checker without a standard file, and say so in the delivery.

The typical phone blocks (the texts change with LoyJoy releases; the table maps topics, the tool returns the wording):

| Block | Covers |
| --- | --- |
| `ROLE_PHONE` | role and scope boundary, plus the full phone base: service conversation (goal, several concerns, emotions, leading the call, sounding human), turn-taking, knowledge and tools (search obligation, at most four tool calls per caller turn, bridging sentence before tool calls), spoken output, data capture, unclear audio, call ending with the hangup tool, boundaries for insulting callers |
| `BASE_PHONE` | the same phone base without the role sentences, for agents with another role block |
| `PHONE_PRONUNCIATION_DEFAULT` / `_ENGLISH` | accent and grammar of the spoken language |
| `PHONE_PRONUNCIATION_FULL_DUPLEX` | barge-in behavior on full-duplex lines |
| `REPLY_LENGTH_PHONE` | core answer in one or two sentences, longer content in chunks |
| `ANSWER_LANGUAGE_PHONE` | reply only in the configured language |
| `CONTEXT_DATE` | current date and time |
| `GUARDRAIL_ALL_PHONE` or `GUARDRAIL_ALL` | anti-hallucination, anti-jailbreak, stop condition, prompt leak |
| `NAME_DEFAULT`, `REASONING_DEFAULT`, `PERSONALITY_*` | name, internal vetting, tone |

At runtime the active instructions are concatenated with blank lines into the final system message. Chat agents receive a different set of blocks, which is why chat rules must never be copied into a voice block.

Two properties of the current standard that change how a custom block is written:
- `PHONE_PRONUNCIATION_DEFAULT` is written in German while the other blocks are English. A tenant served in another language needs an explicit language override, and a pronunciation rule in that language, in the custom block.
- The phone tool budget is four calls per user message and resets with every new user message. A use case that needs more lookups than that per turn has to be restructured, not prompted harder.

The custom block uses the same template strings as the standard: `${...}` resolves at runtime, including a ternary operator and function calls such as `formattedLocalDateTime("HH")`, `localDateDayOfWeek()`, or `arrayIncludes("[2, 3]", 3)`. The full list is in the LoyJoy docs at `agents/modules/functions/functions.md`. Use it to inject the current time or state (e.g. "Servicecenter ist gerade geöffnet / geschlossen") instead of leaving the model to derive it. Placement of dynamic values follows Pattern: Dynamischer Zustand über Template-Ausdruck in `references/patterns.md`.

Pass the extracted standard to the mechanical checks:

```
prompt_check(custom="custom.txt", standard="standard.txt")
```

Every rule the checker reports as duplicated against the standard is deleted from the custom block or rewritten as a declared override. There is no third option.

## Skills statt Promptlänge

Prompt length is the main limit of phone agents: a realtime agent re-reads the whole system message every turn, and it cannot hand flows to process modules the way a chat agent can. Skills are the answer. The custom block keeps what must hold in every turn; each self-contained use case moves into a skill that the model loads only when the caller's concern needs it. Follow `agent-skills.md` in the `loyjoy-headless` skill for the rules; the phone-specific decisions:

1. **Check the library before writing a use case.** Call `skills_library_get` with the tenant's industry and with `standard`. The library already holds phone-ready flows such as message taking with reliable capture of numbers, names, email addresses, and addresses; appointment requests; opening hours and events; and, for utilities, changes of the monthly payment, payment arrangements, and tariff offers. A library skill replaces the corresponding use case section and its capture rules in the custom block.
2. **Then check the tenant.** `skills_tenant_get` shows the custom skills of the tenant's other agents, for example the chat agent of the same customer. Copy a fitting one instead of writing it again.
3. **Write a custom skill** for every remaining use case that a caller's concern triggers and that is more than a few sentences long. Write it channel-neutral where possible, so the customer's chat agent can reuse it.
4. **Keep in the custom block**: persona, tool rules with eagerness classes, Notfall-Vorrang, sensitive-data negative list, escalation triggers, the greeting decision, dynamic state, and the `Parameter für Skills` section (mailbox and field set per request, service hours, fixed wordings, the behavior after a failed capture or tool). Emergency and safety rules never move into a skill: they must fire without an activation step.
5. **Do not restate a skill in the custom block.** A routing sentence ("Bei Terminwünschen gilt der Skill appointment-request") is allowed when two skills or a skill and a custom rule compete for the same concern.
6. **Over budget, move before you cut.** When the custom block exceeds its budget, first move self-contained use cases into skills, then apply the cut order of Prompt-Budget und Redundanzprüfung.
7. **Skills do not lower the bar for the prompt rules.** A custom skill body follows Wartbare Prompt-Struktur and Entfernen vor Verbieten like the custom block, and the checker runs over it.

## Wartbare Prompt-Struktur

A phone-agent prompt is a long-lived artifact changed by several people over months. Structure it so the next change is cheap. This matters more than elegance of any single instruction.

1. **One rule, one place.** Every behavior is defined exactly once. If two sections need it, one references the other by section name. Duplicated rules drift apart and then contradict each other. Conflicting instructions are the single largest quality loss on realtime models.
2. **Shared building blocks are centralized.** Data capture, farewell, escalation, and email templates are their own sections. Use cases reference them ("nutze Datenerfassung, Felder 1 bis 4") instead of restating the steps.
3. **Use cases are self-contained and named.** Each has a goal, the steps, sample phrases, and an explicit exit ("wechsle in Gesprächsabschluss"). Adding a use case must not require editing existing ones.
4. **Stable section labels.** `## N. Name` headings that stay constant across versions, so change requests and review comments can reference them and diffs stay readable.
5. **Abstract the requirement, do not enumerate the instances.** One rule covering a class beats ten examples of it. Examples disambiguate only: two or three where the class boundary is genuinely unclear. Long example lists teach the model to pattern-match instead of generalize, and they are the main driver of prompt bloat. Reasoning models match examples more literally, so cut harder there.
6. **Interaction sequences are numbered flows, not bullet lists.** Anything with a state (asked, received, read back, confirmed, done) is an ordered flow. Bullets carry no order and no state, so the model re-fires earlier steps. This is the most reliable cause of loops in data capture. Everything that is not a sequence stays a short bullet, never a paragraph.
7. **Preconditions come before steps.** A condition written after the flow ("only take this down outside business hours") reads as an afterthought and is ignored.
8. **One term, one meaning.** Reserve a phrase for exactly one actor and one action. Before adding a rule, search the prompt for the terms you are about to use. A phrase that means one thing for the caller and another for the agent will collapse into a loop.
9. **Length discipline.** See Prompt-Budget und Redundanzprüfung. Before adding, check whether an existing section can absorb the change.
10. **No dead weight.** Rules for dropped use cases, removed tools, or scenarios that never occurred get deleted, not commented out.
11. **Formulate actively.** Where an active form exists, the prompt uses it; passive voice and negation are the exception, not the default. Legitimate negative rules follow Entfernen vor Verbieten.
12. **Every rule contains a concrete action.** A rule without a concrete verb for what is said or done is a description, and the agent does not follow descriptions reliably.
13. **No vague quantifiers.** "generally", "normally", "meistens", "in der Regel" move the decision into the model. Name the condition; if it is unknown, ask for it (Rückfragen vor Plan) instead of writing vaguely.
14. **No terms opaque to the model.** Platform vocabulary ("tenant", "Mandant", "staging") tells the call agent nothing; the prompt states what they mean for the caller (e.g. the customer name instead of "[tenant]").

## Prompt-Budget und Redundanzprüfung

Run this before every delivery, on every iteration, not only on the first draft. **This check is mechanical and is not done by hand.** Measuring size, spotting near-duplicate sentences, resolving cross-references, and finding overlap with the standard are exactly the tasks a model performs unreliably and a script performs exactly.

### The checker

```
prompt_check(
    custom="custom.txt",
    standard="standard.txt",
    skills="skills/",
    budget="single" | "service" | "complex",
)
```

Write the current custom block to a file first — this is the session working file (see `references/working-copy.md`; in Connected mode, take the block from `bpmn_process_element_get` or `bpmn_process_xml_grep_get`). Write the standard from `instruction_sub_types_get` to `standard.txt` and pass it as `standard`. Write every custom skill body to `skills/<name>.md` and pass the folder as `skills`; library skills are not checked, but their bodies go into `skills/library/` so duplicates of library content in the custom block surface.

`prompt_check` is a throwaway script you write in the session working directory from `references/prompt-check.md`, once per session, before the first check. It implements the specification exactly; never ship or commit it. **Do not perform these checks by hand under any circumstances.**

The checker reports:

| Check | What it catches |
| --- | --- |
| `size` | words, characters, token estimate (German: characters divided by three), verdict against budget and hard ceiling |
| `duplicate` | sentences inside the block that repeat each other above 70 percent similarity, and a shorter sentence fully contained in a longer one (partial duplicate) |
| `standard` | sentences that duplicate a standard rule, which must be deleted or declared as an override |
| `sections` | duplicate section names, and shared sections no use case references |
| `topics` | a topic regulated in more than one section, excluding sentences that merely reference another section; also prints the topic map |
| `crossref` | "siehe X" pointing at a section that does not exist |
| `tools` | tool lines without an eagerness class, tools no use case uses |
| `search` | a term appearing in both a must-search and a no-search rule |
| `format` | markdown, emoji, pseudocode in a voice prompt |
| `primitives` | validation that depends on counting digits |
| `flow` | a stateful sequence written as a bullet list instead of a numbered flow |
| `variety` | sample phrases without an anti-lock-in line, or no variety rule at all |
| `date` | a hardcoded date without a date template; dynamic template expressions placed in the middle instead of at the end |
| `skills` | custom skill bodies: size, duplicates against the custom block, the standard, library skills, and each other; skill names and descriptions that break the format rules |

Exit code 1 means at least one ERROR. **Errors are fixed before delivery.** Warnings are decided deliberately and the decision is stated; they are not ignored silently. INFO lines are context, not findings.

The checker finds mechanical defects. It cannot tell whether a rule is correct, whether a flow matches the business process, or whether the tone fits the brand. Those stay with you.

### Budgets

| Scope | Budget | Hard ceiling |
| --- | --- | --- |
| Custom block, single use case | 800 tokens | 1,500 |
| Custom block, typical service agent (3 to 6 use cases) | 2,000 tokens | 3,000 |
| Custom block, complex multi-flow agent | 3,000 tokens | 4,000 |
| Standard plus custom, total | 5,000 tokens | 7,000 |
| One custom skill body | 1,200 tokens | 2,000 |

Skill bodies do not count toward the per-turn total, because the model reads them only after activation. All skill descriptions do count: the model sees them on every turn.

Over budget the prompt still works, but every further change gets more expensive and instruction following degrades unevenly. Over the hard ceiling, stop adding and restructure. On reasoning models the prompt is re-read every turn, so the budget is also a latency and cost lever.

**Move before you cut**: when the custom block is over budget, first move self-contained use cases into skills (see Skills statt Promptlänge). **Then cut in this order**: example lists first, then duplicated rules, then use cases the customer dropped, then rules for tools that are not configured, then wording. Never cut safety sections, the sensitive-data list, or the emergency numbers to save length.

### Self-critique pass

The checker does not read for meaning. After it comes back clean, re-read the block once against six questions and fix what you find: which instructions are ambiguous, which terms are undefined, which pairs conflict, which assumptions are unstated, which topic is regulated in more than one section (the checker's topics map names the candidates), and which negative rule names no alternative behavior. Apply fixes surgically; a rewrite at this stage loses the review history.

### Report

Deliver the checker output together with the prompt: measured size, what was removed, what was added, remaining warnings and why they were accepted.

## Antizipation statt Testanruf

Real test calls are not available from this workflow. That does not make the verification step optional, it changes what it consists of: instead of observing behavior, you predict it, in writing, against the prompt you just wrote. Done seriously this catches the majority of defects that a first test call would have caught, and it produces the script that whoever does get to call can work through.

Rules for the pass:

- **Simulate against the text, not from memory.** For each scenario, walk the caller's turns one by one and name the section and the sentence the agent would follow. A prediction without a cited sentence is a guess and does not count.
- **Predict the failure, not the success.** Assume the caller is uncooperative: interrupts, answers a different question, gives a compound number, changes topic mid-flow, says "okay" ambiguously. The happy path is the least informative case.
- **Two sections firing on the same turn is a finding.** Whenever two sections could both match a caller utterance, write down which one wins and why. If you cannot say, the prompt cannot either.
- **Mark every prediction as a prediction.** It is a hypothesis until a human calls. Never phrase it as a result.

- **A skill that does not activate is a defect.** For every skill, predict from its description alone whether the caller's words activate it, and whether a neighbouring skill or a custom-block section catches the turn first.

The scenario matrix to run, twenty rows plus one per configured use case and the skill activation rows, is in `references/debugging-and-delivery.md`.

### Deliverable of the pass

A short table: scenario, predicted behavior, the section and sentence it comes from, and a verdict of ok, risk, or defect. Defects are fixed before delivery. Risks are listed for the first real call, ordered by severity, so whoever calls knows what to try first.

State in one sentence that this is anticipation and that levels of certainty differ from a test. Hand the matrix over as the test script.

## Änderungen am bestehenden Prompt: Entfernen vor Verbieten

The most common way a prompt degrades is scar tissue: the agent does something unwanted, and instead of removing the instruction that caused it, a negative rule is stacked on top. The prompt then contains both an instruction and its prohibition. It grows, it contradicts itself, and instruction following degrades across the board.

Default on every change request: **find and remove or rewrite the cause first.**

1. Locate the instruction that produces the behavior. Search the custom block first, then the active skills, then the standard. A library skill is fixed in the library, not with a counter-rule; until then, a tenant parameter in the custom block is the stopgap. When the custom block looks clean, the cause is usually in the standard, and the right fix is a change to the standard plus a declared override as a stopgap.
2. If the cause is in the custom block, remove or narrow it. A rule whose scope was too wide gets a precise scope, not a counter-rule.
3. If the behavior comes from a use case that is no longer wanted, delete the use case rather than telling the agent not to run it.
4. Only if no removable cause exists is a negative rule the right answer. Place it in the section that owns the topic, not at the end.

Negative rules are legitimate, and belong in the prompt explicitly, for:
- legal or compliance boundaries (sensitive-data list, no advice in regulated domains),
- scope boundaries against caller-initiated topics the prompt never mentions (competitors, off-topic chat),
- overriding standard-prompt behavior that cannot be edited per tenant,
- suppressing a model tendency with no source in the prompt at all (invented tool names, invented URLs, defaulting to the free tier).

A negative rule always names the alternative behavior. If the alternative is unknown, ask the user what the agent should do instead before writing the rule.

Judgment rule: if you can point to the sentence that causes the behavior, remove that sentence. If you cannot, a negative rule is justified. State which of the two you did and why, so the user can disagree.

### Hygiene rules for the edit itself

These are the mistakes made while fixing other mistakes. They cost more test calls than the original bugs.

- **Replace, do not add in parallel.** A better phrasing means the old one is deleted in the same edit. Two formulations for the same moment produce unpredictable behavior.
- **Grep before you write.** Search for every key term in your new rule. If it already appears, decide whether to reuse it consistently or pick a different term.
- **Sweep the dependents when removing a rule.** A deleted rule usually has references elsewhere. Search for them in the same edit.
- **After the third patch to one section, rewrite the section.** Three rounds of patching means the structure, not the wording, is wrong.
- **Do not build a rule on a primitive the model is bad at.** Counting, arithmetic across many items, and precise length control are unreliable. Validation that depends on them produces false positives on correct data, which is worse than no validation.
- **After a series of edits to one section, run the anticipation pass over that section** before touching it again, and say that it is unverified. Repeated blind edits compound.
- **Verify by search, not by memory.** After an edit round, grep for the terms you removed and for every cross-reference, and confirm each resolves.

## Tool-Inventar abgleichen

Prompt and tool configuration must match. In Connected mode, inspect the configured tool elements with `bpmn_process_xml_grep_get` or `bpmn_process_element_get`. Reconcile on every job.

1. Derive the required tool set from the use cases and from every skill body (knowledge search, email, transfer, hangup, booking, custom integrations). A skill brings no tools: a library skill that sends a message needs the mail tool on the agent.
2. Compare against what is actually configured.
3. **Missing tools**: name them explicitly and ask the user to add them before the prompt goes live. Never write a prompt referencing a tool that does not exist. The model will invent the name or claim success without calling anything.
4. **Superfluous tools**: a configured tool that no use case needs is an active risk, because the model will eventually use it. Ask the user to deactivate it. Do not solve this in the prompt with a negative rule. A stray web search tool is the classic case: it silently turns a curated knowledge agent into an open-web agent.
5. **Name mismatch**: the prompt uses the exact configured tool name. Correct the prompt, not the configuration, unless the configured name is itself misleading.
6. Deliver the result as a short soll/ist list the user can act on in one pass.

## Mandatory voice-output rules (in standard, do not repeat)

The LoyJoy standard voice prompt already enforces these. The custom block inherits them by being appended and must not restate them:

- No markdown, no bullet syntax, no list rendering, no emoji.
- Numbers, dates, prices, currencies spoken as words.
- URLs spoken in pronounceable form in the active language (German "Punkt", not English "dot").
- Email addresses spelled out.
- Phone numbers, IDs, codes spoken character by character.
- Acknowledge-first preamble where it hides latency.
- Verbosity capped at one to two sentences per turn.
- Never claim a tool ran successfully unless it did.

A tenant-specific override (e.g. a pronunciation rule) is stated explicitly in the custom block as an override.

## Style for working with the user

- Compact answers. No filler, no unnecessary em dashes.
- Numbered lists where the user needs to reference items by number.
- Honest diagnostics. When a problem cannot be solved at the requested layer, say so plainly and route it.
- When iterating, edit the session working file and report the change in one or two sentences; never reprint the artifact in the chat (see `references/working-copy.md`). Hand over the complete final file, or write it to the platform, after approval.
- Sparring tone: push back when the proposed change creates a new problem, especially when it would add scar tissue instead of removing a cause, or when a literal reading would overcorrect.
- When the user proposes a better solution than yours, say so plainly and adopt it.
- Mark exactly what is new and what was removed. Removals matter as much as additions.
- **Measure before promising.** Do not quote a reduction in words, tokens, or lines without counting first, and report the measured result afterwards even when it undershoots.
- **Own your own regressions explicitly.** When a symptom traces back to your previous edit, say so in the first sentence.
- Be transparent about where a finding came from, including when it came from an artifact you were later asked not to use.
- Never recommend chat-specific patterns for voice prompts.

