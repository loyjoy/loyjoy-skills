---
name: loyjoy-chat-agent-builder
description: "Build, restructure, and review LoyJoy chat agents (web chat, in-app chat, WhatsApp) in staging according to LoyJoy best practices: process structure with welcome, decision gateway for start options, message start event and AI agent module; flows that no button reaches and that the AI agent or a jump starts (placed in the free space between end event and message start event); AI agent skills from the LoyJoy library or as custom skills; custom chat prompts on top of the LoyJoy standard; knowledge configuration and testing. Use for requests such as \"Chat-Agent erstellen\", \"Chatbot-Prototyp bauen\", \"Startoptionen als Buttons\", \"Entscheidungs-Gateway\", \"Prozess, den der KI-Agent aufruft\", \"Modul ohne Button\", \"Skill für den Chat-Agenten\", \"Custom-Prompt Chat\", or \"Chat-Agent überarbeiten\". For phone agents use loyjoy-phone-agent-builder."
---

# LoyJoy Chat Agent Builder

This skill turns a brief into a well-structured LoyJoy chat agent, or brings an existing one up to LoyJoy best practice. It covers what the agent consists of and how the parts work together: process structure, AI agent configuration, skills, custom prompt, knowledge, and testing. It is the chat counterpart to `loyjoy-phone-agent-builder`.

The skill names no customers. Its patterns come from many chat projects across consumer brands, insurers, utilities, manufacturers, and sports clubs, and apply to any vertical.

## Reference files

- `references/process-patterns.md`: the target process structure, the decision gateway, flows outside the button flow (in the free space between end event and message start event) and their entry points, jumps, handover, and the MCP calls to build each. Read before the first structural write.
- `references/custom-prompt.md`: how to write the custom chat block on top of the LoyJoy standard, chat patterns from projects, and the budget. Read before drafting or editing a custom block.
- `loyjoy-headless` skill, `references/agent-skills.md`: when to reference a LoyJoy library skill, reuse a tenant skill, or write a custom skill. Read before writing any long section into the custom block.
- `loyjoy-headless` skill, `references/chat-ux.md`: branding, question types, product cards, and the visual check. Read before building anything customer-facing.

Load the `loyjoy-headless` skill before the first connected call and follow its rules for tenant confirmation, targeted reads, narrow writes, write verification, model checking, diffs, and publishing. This skill adds the chat decisions; it does not replace the headless safety workflow.

## Clarify before building

Decide deliberately whether to ask first. A wrongly structured agent is rebuilt, not patched.

Ask in one bundled round (AskUserQuestion where available, at most four questions, each with your recommendation) when any of these is unknown:

1. **Goal and success criterion**: what the agent resolves, and what counts as resolved (answered question, captured lead, booked appointment, handover).
2. **Start options**: which entry points the visitor sees as buttons at the start, if any. Two to four, each a clear user intent.
3. **Audience, language, form of address**: B2C, B2B, or mixed; languages; Du or Sie as used on the customer's website.
4. **Processes and handover**: which flows exist beyond answering (appointment, callback, claim, application, live chat), with mailbox or system per flow, and service hours for live chat. Decide per flow whether it is agentic, a click flow, or a hybrid (see Agentic or guided).
5. **Knowledge**: which sources exist (website areas, documents, product data), and whether the domain is regulated (insurance, finance, health claims).

Go straight to work when the request is a narrow change readable against the current state, or when the user answered these questions earlier in the conversation. Never ask for anything you can read through MCP or from the customer's website.

## Plan limits

Check the tenant's plan before planning the structure; read it through MCP where possible, otherwise ask.

1. **Starter**: no process modules, no BPMN workflows, and no "Prozess ausführen" jump tool. The agent is the AI agent module with knowledge and the standard tools. Tell the user before building that flows, decision gateways with processes, and handovers built from process modules are not available in this plan, and name the plan that includes them. Do not build them anyway.
2. **File tools** (list, search, read) for long documents need the Enterprise plan.
3. **Knowledge refresh**: in the Professional plan, sources are not automatically re-indexed every week. Plan the refresh with the customer before go-live.

## Agentic or guided

Not everything belongs to the AI agent. Pick per flow:

1. **Click flow**: fixed steps with buttons and questionnaires, where data must be complete and correct (applications, claim reports, orders). Deterministic, auditable, and cheaper to test.
2. **Hybrid**: a few buttons with fixed routing first, then the AI agent for questions. Good when the visitor's intent is known after one or two clicks.
3. **Agentic**: open questions, consultation, and anything the visitor phrases freely.

Never put a deterministic flow into the prompt.

## Templates

Check the template catalogue (`templates_get` with `q`) for a starting point before building from scratch. Many templates do not yet follow these patterns (for example jumps instead of gateway branches, flows behind a stop after the AI agent). Use a template for content and module configuration, then bring its structure in line with `references/process-patterns.md`; never copy its structure as best practice.

## Order of operations

1. Confirm the tenant and resolve the process (`loyjoy-headless`). Check the plan (see Plan limits). For a change to an existing agent, run the unpublished-changes gate.
2. Read the current state with targeted greps: top-level modules, the AI agent module with its instructions, tools, and skills (`skills_get`), and the configured locales.
3. Apply the clarification gate.
4. Check the templates (see Templates). Research the customer's website for structure, wording, form of address, and visual style. Restrict prototype web search to the customer's domain; do not crawl the whole website into the knowledge base unless the user asks for it.
5. Plan the agent as a short outline before writing: the process structure (see `references/process-patterns.md`), the AI agent tools, the skill split (library, tenant, custom), and the sections of the custom block. Show the outline when the build is larger than a few modules or when it deviates from the standard structure.
6. Build the process structure in staging with narrow writes.
7. Configure the AI agent module: model, standard instructions, custom block, tools, skills.
8. Configure knowledge, branding, and every locale text.
9. Check: run the prompt checker over the custom block and the custom skill bodies (`references/custom-prompt.md`), run model checking, resolve `LOCALE_NOT_MAINTAINED` issues introduced by the task, and verify that every flow is reachable and every flow ends with an exit (see `references/process-patterns.md`).
10. Test (see Testing) and review the production-to-staging diff.
11. Report the completeness levels separately. Publish only on explicit approval.

## Target structure in one view

```
Start event
  Welcome                      greeting that says it is an AI assistant, one or two lines
  Decision gateway             only if start options exist: one question, two to four branches
    Branch "Option A"          modules of flow A; the AI agent may jump to its first module
    Branch "Option B"          ...
    Branch "Frage stellen"     short invitation to type
End event                      the button flow ends here
  Flow X                       free space: flows without a button, started by AI agent tools; ends with a stop
  Flow Y                       ...
Message start event            activates the input field; every typed message enters here
  AI agent module              instructions, tools, skills
```

Details, variants, and the MCP calls are in `references/process-patterns.md`. The three rules that matter most:

1. **Start options are a decision gateway**, not a questionnaire with conditions and not a list of jumps. Each branch is a visible path in the editor.
2. **A flow that no button reaches sits in the free space between the end event and the message start event**, and ends with a stop module or end event. A flow that also has a button stays in its gateway branch.
3. **The AI agent reaches a process through a jump tool** with a precise description. Auto and decision jumps are an exception that needs a reason; flows end back in free input, not in a jump.

## AI agent module

1. **Model**: read the configured model; the LoyJoy standard chat model runs on LoyJoy's own hardware in Germany. State in the delivery which model the custom block was written for.
2. **Standard instructions**: keep the LoyJoy standard blocks (role, base, guardrails, output format, reply length, personality) unless the brief requires another variant. Pick the personality block that matches the brand instead of describing tone in the custom block.
3. **Custom block**: tenant-specific rules only (see `references/custom-prompt.md`).
4. **Tools**: derive them from the use cases.
   1. Knowledge search with a description that names the content, restricted to the relevant folders, reranker on.
   2. Web search only when deliberately wanted, restricted to the customer's domain. A stray web search turns a curated agent into an open-web agent.
   3. Product search and display for product consultation. The search is SQL and `LIKE` is case sensitive, so add an instruction: search text with `LOWER` and a lowercase word, e.g. `WHERE LOWER(title) LIKE '%lamp%'`, and filter the price by the column that contains it as a number, e.g. `WHERE price < 50.0`.
   4. One jump tool per flow the agent may start, each with a `name` and a description that says when to call it and what to do or not do before (for example "Vorher variables_set aufrufen", "Vorher keine Schadendetails abfragen").
   5. Mail, variables, memory, MCP connections only when a use case needs them.
   6. Deactivate every tool no use case needs. Never compensate a superfluous tool with a prompt rule.
5. **Calls to action**: place the conversion step (demo, appointment, offer) where the conversation calls for it, not in every answer. An agent that offers it in every reply annoys visitors and lowers conversion.
6. **Skills**: follow the decision order in `agent-skills.md`: library, tenant, then custom. A chat agent with several flows usually needs fewer prompt rules and more flows and skills.

## Knowledge

1. Prefer DOCX and PDF over Excel as knowledge sources; spreadsheets are extracted less reliably.
2. Long, dense documents (terms and conditions, manuals) need the file tools (list, search, read) in addition to knowledge search, because chunk retrieval misses context there.
3. Organize sources in folders and restrict each knowledge tool to its folders, so tool descriptions can tell the model which source answers what.
4. When the agent fails to link a product page, inspect the source page: link texts without content (colour swatches, icon links) cannot be mapped to names. That is a crawler or data fix, not a prompt fix.
5. Videos and other media can be knowledge sources; add them when the customer's how-to content lives there.
6. Agree the refresh interval of every crawled source with the customer (see Plan limits).

## Testing

Real conversations decide quality, not the prompt.

1. **Question set**: build a test set from the brief, the website, and the customer's real inquiries, and let the customer add theirs. Cover every start option, every flow, every skill trigger, neighbouring topics, and off-topic requests.
2. **Test automation**: run the set with the platform's AI test automation and evaluate the export (question, response, locale, process id). Rerun the full set after every prompt change; compare against the previous run, not against memory.
3. **Play every flow to its end** with `evaluation_message_post` before reporting it as working: start without `text`, then continue the conversation with the returned `evaluation_id`, press buttons with `reply`, and fill form fields with `form` instead of `text`.
   1. Play every start option to its last message, and every jump tool once with a typed request. A jump works only when the first question of the flow appears; the announcement of the AI agent proves nothing.
   2. Check that everything the user asked for really came up, for example the terms of a raffle.
   3. In the report, name each flow that was not played to its end as not tested. A flow with a mail module sends a real email; ask before playing it.
4. **Preview**: test in the Manager preview. Restart a test conversation with the preview button next to "Veröffentlichen", not with the reload icon inside the chat window, which does not reliably reset the session. The AI messages view shows tool calls and retrieved context. Recommend the same to customer testers instead of a landing-page link.
5. **Web components** only render in the published agent; publish (with approval) before testing them.
6. **Visual check**: follow `chat-ux.md` section 7 at phone size before calling a build finished.

## What "complete" means

Report these levels separately:

1. **Staging complete**: structure as planned, every flow reachable and closed, AI agent with model, instructions, custom block, tools, and skills configured, all locales maintained, no blocking model-check findings, prompt checker clean, test set run, diff reviewed.
2. **Published**: after explicit approval.
3. **Live**: the widget or channel is embedded on the customer side and real conversations run. MCP cannot prove this level.

## Style for working with the user

- Compact answers, numbered lists, no filler, no em dashes.
- Sparring partner, not a yes-sayer: push back when a request would put a deterministic flow into the prompt, stack a negative rule instead of removing its cause, or try to fix a data problem in the prompt.
- Iterate on working files, not in the chat (see `references/custom-prompt.md`).
- Mark what was added and what was removed. Removals matter as much as additions.
- Own your own regressions in the first sentence.
- Never recommend voice patterns for chat, or chat patterns for voice.
