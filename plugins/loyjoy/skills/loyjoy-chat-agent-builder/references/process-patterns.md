# Process patterns for chat agents

Reference for `loyjoy-chat-agent-builder`. Read before the first structural write. Every call follows the `loyjoy-headless` rules: resolve element types and attribute names from the schema and a working template before writing, and text keys with `i18n_keys_get` once the element exists; preview with `dry_run` where the tool supports it; read back after `flow_element_add_post` and `i18n_by_key_put`.

## How a LoyJoy process runs

1. The top-level modules of a process run in document order from the start event. There are no sequence-flow arrows: order is position.
2. An **end event** ends the sequential flow. A **message start event** behind it activates the input field and receives every typed message; the modules after it (usually the AI agent module) run for each message.
3. A **stop module** (`STOP_SUBPROCESS`) stops execution at its position. Modules below it run only when something jumps to them.
4. Modules between the end event and the message start event (the free space in the editor) are reached only by jumps. This is where flows without a button belong.
5. A **decision gateway** (`PATTERN_SPLIT_DECISION_SUBPROCESS`) asks one question and shows one quick reply per branch (`PATTERN_SPLIT_BRANCH_SUBPROCESS`). The modules inside the chosen branch run; afterwards the flow continues with the first module after the gateway.
6. Jumps move the conversation to another module of the same agent or into another agent. Variables survive the jump.

## Target structure

```
Start event
  1  Welcome (WELCOME_SUBPROCESS)
  2  Decision gateway (PATTERN_SPLIT_DECISION_SUBPROCESS)     only if start options exist
       Branch per option (PATTERN_SPLIT_BRANCH_SUBPROCESS)
  End event
  3  Flows outside the button flow (free space), one block per task, each closed with an exit
Message start event
  4  AI agent (AI_AGENT_SUBPROCESS)
```

New chat agents created with `bpmn_processes_post(seed=true)` already contain a welcome module and an AI agent module. Build on that seed instead of adding a second welcome or AI agent. Grep for `<subProcess |<startEvent|<endEvent|messageEventDefinition` before the first structural write to see which events the seed placed, and add only what is missing. For an existing agent without AI part, `bpmn_process_seed_message_start_event_ai_agent_put` adds the message start event with an AI agent module; `end_events_post` adds an end event. Describe both with `describe_tools` before the first use and read the result back; if a tool does not fit the case, ask the user to place the event in the Manager.

## Welcome

1. Greeting and introduction in one or two short lines. Say clearly that the visitor talks to an AI assistant, and in a sentence what it helps with.
2. No list of capabilities in the greeting: the start options show them.
3. Text keys: read them from the seeded welcome module (`welcome_greeting/<id>`, `welcome_intro/<id>`, and variants for returning visitors) and fill every configured locale.

## Start options: decision gateway

Use a decision gateway whenever the agent offers options at the start. It is the standard for start options because each option becomes a visible branch in the editor, the branches merge afterwards, and the options count as one decision in analytics.

Rules:

1. One short question, two to four options, labels of at most three or four words that describe the visitor's intent ("Schaden melden", "Termin vereinbaren"), not the module.
2. Each branch contains the modules of its flow. When the AI agent may start the same flow, its jump tool targets the first module of the branch; the flow then runs through the branch and reaches the end event like a button click. Do not move such a flow into the free space and do not put an auto jump into the branch. Never build the same flow twice.
3. If the agent answers free questions, give one option that invites a question ("Frage stellen") with a short message inviting the visitor to type. The input field is active anyway because of the message start event; the option makes the possibility visible.
4. After the gateway the flow reaches the end event and waits for typed input. The last message of a branch tells the visitor what happens next or invites a further question; the standard prompt asks whether anything else is open.
5. Use a questionnaire (`DATA_COLLECTION_SUBPROCESS`, `quick_reply` or `single_choice_icon`) instead when the answer is data to store and evaluate later. Never use conditions on a questionnaire answer as navigation for start options.
6. Many topics: keep three or four intents on the first level (for example find a solution, request a consultation, support, careers) and put the topics into a nested gateway inside the branch. Six or more buttons on one level overload the start.
7. A branch whose path is fixed ("Beratung anfragen", "Schaden melden") starts its flow directly, without a detour through the AI agent. Never rely on a prompt rule to detect which button was pressed: the model ignores it under retrieval pressure.
8. Do not use decision jumps (`JUMP_DECISION_SUBPROCESS`) for start options or as a closing question ("Kann ich noch helfen?"). See Jumps.

Build with MCP:

1. Resolve the constants: `bpmn_process_xml_schema_grep_get(grep="xml:lang=\"de\">Entscheidungs-Gateway<", context=3)` returns `PATTERN_SPLIT_DECISION_SUBPROCESS`. Read a working example: `templates_xml_grep_get(locale="de", grep="pattern_split_decision", context=2)`.
2. `flow_element_add_post(body={"tag":"subProcess","type":"PATTERN_SPLIT_DECISION_SUBPROCESS","parent_id":<process_id>,"index":<position after the welcome>})`, keep the returned gateway id, read it back.
3. One `flow_element_add_post(body={"tag":"subProcess","type":"PATTERN_SPLIT_BRANCH_SUBPROCESS","parent_id":<gateway id>,"index":<n>})` per option, in display order. Keep every branch id.
4. Texts, once per configured locale: the question with key `pattern_split_decision_question/<gateway id>`, each label with key `pattern_split_decision_quick_reply/<branch id>`.
5. Modules inside a branch: `flow_element_add_post` with the branch id as `parent_id`.
6. Model check after the complete gateway; a branch without a label is a locale finding.

## Flows outside the button flow

Some flows must not be reachable by a button: the AI agent starts them when the conversation calls for it (a callback request, a live chat handover, a feedback question), or a handover module jumps to them (opening hours, live chat exit). Only these flows belong in the free space; a flow that also has a start option stays in its gateway branch. In the Manager these modules sit in the free space between the end event of the button flow and the message start event. In the process XML they are top-level modules between `<endEvent>` and the `<startEvent>` with `messageEventDefinition`.

### Placement rules

1. **Place them in the free space between the end event and the message start event.** The button flow stops at the end event, and typed messages enter at the message start event, so nothing reaches these modules in sequence. Some older templates place such flows after the AI agent module behind a stop module; in new builds use the free space, and do not mix both places in one agent.
2. **One block per task.** Give the first module of each block a `name` that says what the flow does ("Rückruf-Erfassung", "Live-Chat Übergabe"). The name is what the editor, jump targets, and tool configurations show.
3. **Every block ends with a stop module** (`STOP_SUBPROCESS`) or an end event, otherwise execution runs into the next block below. The conversation then returns to free input. The flow directly above the message start event ends there anyway; check this once in the preview.
4. **Never end a flow in a dead end.** The last message says what happens next or invites a further question. Do not add a closing question as a decision jump: the standard prompt already asks whether anything else is open.
5. **Jump to the first module of a block or of a gateway branch**, never into the middle.
6. **Reuse a block from every entry point** instead of duplicating it.
7. Before a process is called finished, verify reachability: every block has at least one entry (a jump tool, an opening-hours or live-chat jump attribute), and every block ends with a stop or end event. A block without an entry is dead weight; delete it or name it to the user.
8. **Name blocks as services.** A clean, self-contained flow with a clear name ("Termin vereinbaren", "Produktberatung") can also be offered to other AI assistants when the agent runs as a WebMCP server. Another reason not to tangle flows with jumps.

### Jumps

Auto jumps (`JUMP_AUTO_SUBPROCESS`) and decision jumps (`JUMP_DECISION_SUBPROCESS`) are allowed but not the preferred pattern: they hide the flow in the editor, make processes hard to read and maintain, and tie flows together.

1. Start options: decision gateway, not jumps.
2. Shared flows: keep the flow in its gateway branch and let the AI agent jump tool target the first module inside the branch, never the branch element itself: a jump to a `PATTERN_SPLIT_BRANCH_SUBPROCESS` starts nothing, the visitor only sees the announcement.
3. End of a flow: stop module or end event, back to free input. No auto jump to a closing module.
4. Use an auto or decision jump only when no other pattern fits (for example a jump into another agent, or a deliberate loop the customer requires), and name the reason to the user.
5. Never auto-jump into the AI agent module: it answers at once and repeats the confirmation the flow just sent.

### Entry points

| Entry | Element | Target attribute |
| --- | --- | --- |
| AI agent decides | `loyjoy:tool` with `type="jump"` ("Prozess ausführen") on the AI agent module | `jumpBpmnSubProcessId` (same agent) or `jumpBpmnProcessId` (other agent) |
| Time-based | `OPENING_HOURS_SUBPROCESS` | `loyjoy:openingHoursOpenJumpBpmnSubProcessId`, `loyjoy:openingHoursClosedJumpBpmnSubProcessId` |

Exception only (see Jumps): `JUMP_AUTO_SUBPROCESS` with `loyjoy:jumpAutoBpmnSubProcessId`, and `JUMP_DECISION_SUBPROCESS` with `loyjoy:jumpDecision1BpmnSubProcessId` to `...7...` and texts `jump_decision_question/<id>`, `jump_decision_<n>_quick_reply/<id>`.

Resolve every attribute with `bpmn_process_xml_schema_grep_get` before writing it; the table is orientation, the schema is the source of truth.

### Jump tools on the AI agent

1. One jump tool per flow. Set `name` (snake_case, describes the flow: `rueckruf_anliegen`, `schadenmeldung`, `live_chat`) and `description`.
2. The description says when to call the tool, in the visitor's situations, and what to do or not do before: "Aufrufen, sobald der Kunde einen Schaden melden möchte oder einen konkreten Schadenfall schildert. Vorher keine Schadendetails abfragen." The model decides by this text alone.
3. When the flow needs data from the conversation (topic, product, contract number), configure the `variables_set` tool, say in the jump description "Vorher variables_set aufrufen", and let the first module of the flow read the variables (as a prefilled form value or in a message).
4. The LoyJoy standard prompt already tells the agent to ask before moving the visitor into another flow, unless the visitor asked for it. Do not repeat that rule in the custom block.
5. Text the model writes in the same turn as a jump tool is shown before the flow starts. Allow one short sentence at most, and tell the model to call each tool exactly once: a second call shows the first question of the flow twice.
6. Rare case: to bring the visitor back into a running guided flow after a side question (for example a configurator or an application), add a jump tool back to that flow with a description such as "Erst aufrufen, nachdem du die Frage vollständig beantwortet hast". Bring such flows back to the exact step with modules that skip questions already answered.

Build with MCP:

1. Grep the top level (`^ {4}<(subProcess|startEvent|endEvent)`) to see the order and find the end event of the button flow and the message start event.
2. Add the flow modules between them with `flow_element_add_post(body={"tag":"subProcess","type":...,"parent_id":<process_id>,"index":<position before the message start event>})`, read each back and confirm its position with the same grep. Set the `name` of the first module with `bpmn_process_element_attributes_patch`, and close the block with a stop module.
3. Read the jump tool attributes from a working template (`templates_xml_grep_get(grep="loyjoy:tool [^>]*type=\"jump\"")`) and the schema, then add the tool: `bpmn_process_elements_post(body={"parent_id":<AI agent id>,"element_type":"tool","initial_attrs":{"type":"jump","name":...,"description":...,"jumpBpmnSubProcessId":<first module id>}})` with `dry_run=true` first. Check every attribute name in `data.diff`.
4. Verify that the target id exists and is the first module of its block or branch, not the `PATTERN_SPLIT_BRANCH_SUBPROCESS` around it.

## Handover to people

1. Live chat: an opening-hours module in front of the live chat module; inside hours the live chat, outside hours a callback or mail flow. Both are blocks in the free space, started by a `live_chat` jump tool whose description names the triggers (asks for a person, complaint, two failed answers).
2. Mail handover: a questionnaire for the missing fields, then the mail module with the recipients from the brief and one confirmation, then a stop.
3. Keep phone numbers and recipients in the module and tool configuration, not in the prompt.

## Lead and ticket capture

Contact data is captured by a questionnaire, never in free text by the prompt. The custom block says that the agent never asks for contact data itself and hands over with `variables_set` plus a jump tool.

1. **Consent first**: a questionnaire with one quick reply (yes, no) and the privacy link in the question. The "no" path is a message with an alternative contact path. Every later module of the flow carries a condition on the "yes" answer.
2. **Data questionnaire**: name, company, email (`email`), phone (`phone_number`, skippable for leads, required for tickets), and for leads the preferred date as quick replies; for tickets the customer number, skippable.
3. **Context from the conversation**: a `variables_set` tool fills the fields the team needs (leads: topic, summary of the need, recommended solutions; tickets: system, error, since when, users affected, priority). When a button starts the same flow without the AI agent, ask the missing summary as an extra question with the condition `hasBpmnProcessVariable(<variable>) eq false`.
4. **Mail module**: recipients as a list with `add` on `loyjoy:mailRecipientsTo`, the subject in `mail_subject/<module id>`, the fields as a table in `mail_html/<module id>` with `${<question key>}` as placeholders, then an end event. Confirm once: the module shows the text `mail_send_confirmation/<module id>` when it is set, so either set it or add a separate confirmation message, not both. For tickets add a message conditioned on high priority with the hotline. Unset variables render empty in the mail.
5. **Lead agents** offer the consultation early (see `custom-prompt.md`), and even pure marketing agents get a support option with a ticket flow, because visitors use any chat for support.
6. `data_collection_questions_post` appends new questions at the end whatever `position` says; create them in display order.

## Raffle with terms

The participation module (`PARTICIPATION_SUBPROCESS`) asks for acceptance of the terms only when the process attribute `loyjoy:termsEnable` is `true`. The texts alone (`terms_text/<process id>`, `terms_html/<process id>`) ask nothing. When the user wants the terms confirmed, set the attribute on the process element, maintain the texts, and do not add a separate `TERMS_SUBPROCESS`, which would ask twice.

## Checks before calling the structure finished

1. Exactly one AI agent module, one message start event, and an end event before it.
2. Start options as a decision gateway with labels in every locale.
3. Flows outside the button flow sit between the end event and the message start event.
4. Every block in the free space: named first module, at least one entry, closed with a stop or end event.
5. Every jump tool: name, description with trigger and preconditions, existing target that is a module and not a gateway branch.
6. No duplicated flow; auto and decision jumps only with a named reason, and no auto jump into the AI agent module.
7. Contact data only in questionnaires with consent first.
8. `issues_summary_by_bpmn_process_get` without blocking findings and without new `LOCALE_NOT_MAINTAINED` issues.
