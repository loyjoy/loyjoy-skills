# The custom chat block

Reference for `loyjoy-chat-agent-builder`. Read before drafting or editing the custom instruction of a chat agent.

## Architecture: standard, custom block, skills

1. **Standard instructions**, maintained by LoyJoy and selected per agent: role, base, output format, reply length, personality, guardrails, context (date, current page). They already regulate the search obligation per turn, the tool budget (six calls per message, reset per message), follow-ups relating to the last named entity, asking before moving the visitor into another flow, URL discipline and link format, the internal checklist, and the anti-hallucination and anti-jailbreak rules.
2. **Custom block** (`type="custom"` instruction on the AI agent module): only what is specific to this agent and must hold in every turn.
3. **Skills**: self-contained tasks and topics the model loads on demand (see `agent-skills.md` in the `loyjoy-headless` skill).

Read the standard instead of asking which version is live: grep the AI agent module for `loyjoy:instruction` to see which `subType` blocks are configured, call `instruction_sub_types_get(tenant_id)`, and write the `text` of exactly those blocks, in their order, to `standard.txt`. Chat and phone agents use different blocks; never take a phone block as the reference for a chat agent.

Hard rule: the custom block does not repeat the standard. A rule that must deviate from it says that it overrides the standard and sits in the section that owns the topic. A rule that every chat agent needs belongs in the standard; propose it there instead of copying it into the next tenant.

## Working files

1. Session directory `.loyjoy-work/<tenant>-<agent>/` with `custom.txt` (current block), `standard.txt`, `skills/<name>.md` for every custom skill (first line `description: …`, body below), and `skills/library/<name>.md` for the referenced library skills. Scratch only, never committed.
2. Snapshot before each decision point (`custom.r01.txt`, ...). Edit line by line, one logical change per round. Report each round in one or two sentences; never reprint the block in the chat.
3. Write to the platform only the complete approved file, with `bpmn_process_element_attributes_patch(body={"name":"text","value":...})`, `dry_run=true` first, then with `expected_revision`.

## Recommended sections

Not every agent needs every section. Keep the static part on top and dynamic values at the end.

1. `## Override gegenüber Standard` (only if overrides exist)
2. `## Rolle und Ziel`: whom the agent serves and what counts as resolved, in two or three sentences.
3. `## Tonalität und Anrede`: only what the selected personality block does not cover; form of address as on the customer's website.
4. `## Beratung`: whether and how the agent recommends (see Patterns).
5. `## Sortiment und Prioritäten` or `## Themen`: orientation for search terms and ranking, never an answer source.
6. `## Ausschlüsse`: products, topics, and wordings that never appear, each with the alternative.
7. `## Pflicht-Hinweise`: hints that belong to certain contexts.
8. `## Links`: the fallback whitelist, if one is needed.
9. `## Parameter für Skills`: mailboxes, field sets, opening hours, fixed wordings that library skills read.
10. `## Aktueller Zustand`: template expressions such as opening status, at the very end.

Flows (claims, callbacks, appointments, applications) do not belong in the custom block. They are process modules reached by jump tools or skills.

## Writing rules

1. Every rule contains a concrete verb for what the agent says or does.
2. No vague quantifiers ("meistens", "in der Regel", "normalerweise"). Name the condition or ask for it.
3. Every negative rule names the alternative behavior. If the alternative is unknown, ask before writing the rule.
4. No platform vocabulary the model cannot map ("Mandant", "Staging"); say what it means for the visitor.
5. No fixed sentences that make the agent sound scripted. Give two or three sample phrases at most, marked as inspiration to vary.
6. One rule, one place. A topic regulated in two sections will contradict itself after the next edit.
7. Stateful sequences are numbered flows; everything else is short bullets or prose.
8. Remove the cause before adding a prohibition: when the agent does something unwanted, find the sentence that causes it (custom block, standard, skill, tool description) and narrow or delete it.

## Patterns from chat projects

### Advise by default

Agents recommend: they ask one or two criteria, then name the best fit first and say why. They lead the conversation like a good salesperson or pharmacist: answer first, then ask a follow-up only where it improves the recommendation, never a fixed question after every answer. In regulated domains (insurance, finance, health) the agent informs and does not advise; the custom block says so explicitly and names the contact path for advice.

### Lead agents: offer the consultation early

When the goal is a consultation request, the agent asks at most two clarifying questions, then recommends and ends the same message with the offer of a consultation. Any sign of interest, even a short "ja", starts the capture flow at once, without further questions. The agent never asks for contact data itself (see Lead and ticket capture in `process-patterns.md`).

### Recommendation priorities

When the customer wants certain lines or brands first, write the order per need as a short list ("bunte Wandfarbe: zuerst Linie A, dann Linie B"). Add that a concrete product the visitor names is answered even if it is not prioritized. If the order is still ignored on the configured model, sort in the data or switch to a stronger model instead of repeating the rule.

### Exclusion lists

List inactive or unwanted products and wordings once, in one section, numbered, each with the alternative ("auf die Frage nach X verweist du auf Y"). When a visitor asks for an excluded product, the agent says that it is no longer available and names the alternative from the active range.

### Regulated wording

For claims that are legally regulated (environmental and sustainability claims, health claims, guarantees, coverage):

1. The agent reproduces every such statement in the wording of the search result, without synonyms, intensification, or comparison.
2. A closed list of words the agent never uses.
3. The agent does not adopt the visitor's term ("Ist das umweltfreundlich?" is answered with the documented individual facts).
4. A documented statement applies only to the product it is documented for, never to the company.
5. Without a source the answer is a fixed fallback with a reference to the data sheet or the contact path.

If the rule set is long and tied to a clearly recognizable topic, it can become a custom skill; then its description names every trigger term and the test set covers them.

### Calls to action

Name the conversion step (demo, appointment, offer, shop link) with its trigger situations: after a recommendation, on purchase or pricing intent, when the visitor asks for contact. Never at the end of every answer. Test it with a set of plain information questions: none of them should end with the call to action.

### Mandatory hints

Hints that belong to certain contexts (test patch before choosing a colour, safety data sheet for allergies) are listed with their trigger, at most one hint per answer, in one sentence.

### Follow-up "Ja"

When the agent ends with an offer and the visitor answers "Ja", the standard links the answer to the conversation. For consultations with several follow-up steps, define the order of steps once (effect, application, tip, complementary product; one step per "Ja") so the agent does not repeat itself.

### Fallback URL whitelist

When retrieval URLs are unreliable, add a short list of verified overview URLs (range pages, store finder, contact). The customer maintains it when the website changes. Never add product URLs by pattern: the standard forbids constructed URLs, and the whitelist is the only exception.

### Greeting and identity

The greeting comes from the welcome module, not from the prompt. The agent does not greet again in later turns. It says that it is an AI assistant when asked.

## Budget

| Scope | Budget | Hard ceiling |
| --- | --- | --- |
| Custom block, single topic | 800 tokens | 1,500 |
| Custom block, service agent with several topics | 2,000 tokens | 3,000 |
| Custom block, broad range consultation | 3,000 tokens | 4,000 |

Tokens are estimated as characters divided by three for German. Over budget, move content in this order: flows into process modules, self-contained topics into skills, long example lists out, duplicates out. Never cut exclusions, regulated-wording rules, or the sensitive-data list to save length.

## Prompt check

Run a mechanical check on every round, not by hand. The `loyjoy-phone-agent-builder` skill specifies the checker in `references/prompt-check.md`; write it once per session from that specification (never ship or commit it) and run it in chat mode:

```
prompt_check(custom="custom.txt", channel="chat", standard="standard.txt", skills="skills/", budget="single" | "service" | "complex")
```

Chat mode skips the voice-only checks. Passing `skills` makes duplicates between custom block, skill bodies, library skills, and standard visible.

Errors are fixed before delivery; warnings are decided and the decision is stated. After a clean run, re-read the block once for ambiguous instructions, undefined terms, conflicting pairs, unstated assumptions, topics regulated twice, and negative rules without an alternative.

## Layer routing

| Symptom | Layer |
| --- | --- |
| Invented or wrong URL although a search ran | Retrieval data: inspect the source page and its link texts |
| Generic page instead of the product page | Crawler: link texts missing in the source |
| No search, answer from the prompt | Prompt: orientation content in the custom block reads like an answer source; mark it as orientation or remove it |
| Priority order ignored | Prompt placement, then data sorting or model |
| Agent starts the wrong flow | Jump tool descriptions overlap; sharpen triggers and preconditions |
| Flow never starts | Missing or vague jump tool description, or the tool is not configured |
| Flow runs into another flow | Missing exit at the end of a flow in the free space |
| Skill never fires | Description lacks the visitor's trigger terms |

Fix problems in their layer. The prompt cannot create data that is not in the index.
