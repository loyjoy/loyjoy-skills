# AI agent skills: reuse, create, wire

Reference for `loyjoy-chat-agent-builder`, `loyjoy-phone-agent-builder`, and every task that adds or changes the skills of an AI agent module. Read it before writing a long section into a custom block, and before the first skill write of a task.

## What a skill is

A skill is an instruction packet on an AI agent module (`AI_AGENT_SUBPROCESS`). It has three parts:

1. `name`: 1 to 64 characters of `a-z`, `0-9`, and `-`.
2. `description`: what the skill does and when to use it, at most 1,024 characters. The model sees every description in every turn and decides by the description alone whether it loads the skill.
3. `body`: Markdown instructions. The model reads them only after it activated the skill.

`skill_source` is `loyjoy` (a reference to the LoyJoy skill library; the library content reaches the agent directly, the body is read-only) or `custom` (own content). `skill_disable=true` hides a skill from the model without deleting it.

The custom block is read on every turn, a skill body only when it is needed. Moving self-contained content into skills therefore shortens the prompt the model processes per turn, lowers latency and cost, and lets several agents share one maintained flow. On phone agents this is the main lever against prompt length, because realtime agents cannot delegate flows to process modules.

## Tools

All skill tools are reached through `call_tool_read_only` or `call_tool` (see "Tools that are not in your tool list" in `SKILL.md`). Describe them once per task with `describe_tools`.

| Tool | Use |
| --- | --- |
| `skills_library_get(tenant_id, industry?)` | Every LoyJoy library skill with name, description, body, and industry (`standard`, `utilities`, ...). |
| `skills_tenant_get(tenant_id, bpmn_process_id?)` | The custom skills of the other agents of the tenant (staging). Pass the current process to exclude it. |
| `skills_get(tenant_id, bpmn_process_id, parent_id)` | The skills of one AI agent module; `parent_id` is the id of the `AI_AGENT_SUBPROCESS`. |
| `skill_get(tenant_id, bpmn_process_id, id)` | One skill. |
| `skills_post(tenant_id, bpmn_process_id, parent_id, body)` | Add a skill. Library reference: `body={"skill_source":"loyjoy","name":"<library name>"}`. Custom: `body={"skill_source":"custom","name":...,"description":...,"body":...}`. |
| `skill_put(tenant_id, bpmn_process_id, id, body)` | Change a skill, including `skill_disable`. |
| `skill_detach_post(tenant_id, bpmn_process_id, id)` | Turn a library reference into a custom copy. Library updates no longer reach it. |
| `skill_delete(tenant_id, bpmn_process_id, id)` | Remove a skill. |

The skill writes have no `dry_run`. Read the skill back with `skill_get` after every write and compare name, description, body, and source with what you intended. All writes go to staging; publishing follows the normal publish rules.

## Decision order

Run this before writing any section of more than a few sentences into a custom block, and when the custom block is over budget.

1. **LoyJoy library first.** Call `skills_library_get`, read descriptions and bodies of the matching industry and of `standard`. If a library skill covers the task, add it as a reference. Never copy a library body into the custom block or into a custom skill: the copy stops receiving LoyJoy's fixes.
2. **Then the tenant.** Call `skills_tenant_get`. If another agent of the tenant already has a fitting custom skill, copy it with `skills_post`. Tell the user that the copy does not follow later edits of the original, and name both places.
3. **Only then a new custom skill**, if the content qualifies (next section).

Detach a library skill only when the agent must deviate from it and a tenant parameter in the custom block cannot express the deviation. Ask the user first: detaching ends library updates for this agent.

Library skills state that "your instructions" take precedence. Their tenant parameters therefore belong in the custom block, not in the skill: mailbox and field set per request, opening hours, online booking address, minimum monthly payment, fixed wordings, the behavior after a failed tool. Collect them in one custom-block section (for example `## Parameter für Skills`) and name the skill each parameter serves.

## Skill or custom block

**Into a skill** when all of these hold:

1. The content serves a task or topic that occurs only in part of the conversations (a use case flow, a consultation for one product line, a troubleshooting procedure, a capture routine such as digit sequences or addresses).
2. A situation describable in the customer's words triggers it.
3. It is self-contained: it needs no other section to make sense, apart from tenant parameters.
4. It is long enough to matter, as a rule of thumb more than about 150 tokens.

**Stays in the custom block:**

1. Everything that must hold in every turn: persona, tone, form of address, scope, global exclusions, tool eagerness, dynamic state from template expressions.
2. Emergency priority and safety instructions. They must fire without an activation step.
3. Sensitive-data negative lists and legal boundaries that apply to every answer. A compliance rule set tied to one recognizable topic (for example regulated wording for environmental or health claims) may become a skill; then its description names every trigger term, and the anticipation pass proves the activation.
4. Tenant parameters that skills read.

**Belongs elsewhere:**

1. Facts (products, prices, opening hours) belong in the knowledge base or product database, not in a skill body.
2. In chat, a deterministic capture with input fields, validation, or buttons belongs in process modules (questionnaire, form, appointment booking) reached by a jump tool. A skill guides the conversation; it does not replace a form.
3. A rule that belongs in the LoyJoy standard prompt belongs there (see the standard-promotion workflow of the phone agent builder).

## Writing a custom skill

1. **Name** the task, not the customer: `damage-report-household`, `meter-reading`, `colour-consultation`. Unique per agent.
2. **Description** in three sentences: what the skill does (including channel: "in chat or on the phone"), when to use it with the customer's own trigger terms, and when not to use it, naming the neighbouring skill or flow. The model sees nothing else before activation, so a vague description means a skill that never fires or fires everywhere.
3. **Body** in this order, modelled on the library skills:
   1. `# Title`
   2. `Goal:` one sentence on the outcome for customer and company.
   3. One sentence that the agent's instructions define the tenant parameters and take precedence.
   4. `## Rules`: hard boundaries, each negative rule with its alternative.
   5. `## Flow`: numbered steps, one field or decision per step, with the exit.
   6. Failure handling: missing data after two attempts, failed tool, out-of-scope turn.
4. **Same writing rules as the custom block**: active wording, a concrete verb per rule, no vague quantifiers, no pseudocode, no rule that duplicates the standard prompt, the custom block, or another skill.
5. **Channel-neutral where possible.** "On the phone read it back digit by digit in short groups; in chat write it as digits" lets one skill serve both channels. Write a channel-specific skill only when the flow differs.
6. **Language.** The LoyJoy library is written in English, and English bodies work for German conversations. Write trigger terms in the description in the language customers use, including German compounds where they are the customer's words ("Abschlag", "Ratenzahlung").
7. **Size**: about 300 to 1,200 tokens. Split a skill with two independent triggers into two skills.
8. **Tools**: a skill brings no tools. Every tool the body names must be configured on the agent with exactly that name; reconcile it like every other tool reference.
9. **No tenant parameters in a skill meant for reuse.** A skill for exactly one agent may carry them, but say so in the delivery.

## Wiring and verification

1. Do not list skills or restate their descriptions in the custom block. Reference a skill by name only where a routing rule needs it ("Bei Terminwünschen gilt der Skill appointment-request").
2. After adding or changing skills, run the prompt checker over the custom block and the skill bodies together, so duplicates between them surface (see the checker specification of the builder skill in use).
3. Add activation rows to the test plan or the anticipation matrix: one trigger utterance per skill, one utterance that sits between two neighbouring skills, and one off-topic utterance that must not activate any skill.
4. Report skills in the delivery: source (library or custom), name, and for custom skills the reason it is not in the library.

## Promotion to the library

When the same custom skill appears in a second agent or tenant, it is a candidate for the LoyJoy library. Propose it in tenant-independent wording, with the tenant parameters moved out, and name the agents whose copies can then be replaced by a library reference.
