# Web component specification

Reference for section 5 of [chat-ux.md](chat-ux.md). The plugin ships no executable code. Write the component in the session working directory from this specification, adapted to the customer, and hand the file to the user.

## Contract with LoyJoy

1. **Input**: all `prop` mappings arrive as one JSON object on the `properties` property or the `properties` attribute, as an object or as a JSON string. Support both, observe the attribute, and treat invalid JSON as an empty object. Props may arrive before or after the element is connected; update the card in both cases.
2. **Language**: take `lang` from the props, then the document language, then the browser language. Use the first two letters and fall back to English when no texts exist for them.
3. **Output**: dispatch the `variables` event as described in chat-ux.md, exactly once, on the primary button. Send every value as a string.
4. **Registration**: wrap the script in a function scope and define each custom element only if its name is not registered yet. One file may define several elements.

## Shared behaviour

1. Render into an open Shadow DOM. Inherit the chat font.
2. Keep brand colors, texts per language, and the option catalogue (id, name, price, key figures) as separate constants at the top, so that they can be adapted without touching the logic.
3. Accept only known values from the props: allowed option ids, numbers within their range. Ignore everything else and keep the default.
4. Never insert prop values as HTML; set them as text.
5. After submit, lock the card: disable the button, show a confirmation with a check mark, dim the inputs, and ignore later clicks and prop changes.
6. Use real buttons with `aria-pressed` for selectable options and a label for every input.
7. Write non-ASCII characters in the script as Unicode escapes, otherwise umlauts can break.

## Pattern 1: configurator

All inputs on one card, live result, one primary button.

1. Layout from top to bottom: title, one section per input (segmented buttons for two to four choices, a slider with its current value for numbers), a result area in the accent color (label, recommended option as the largest text, one key figure), the primary button, a small note that example figures are indicative.
2. State: one value per input with a sensible default, prefilled from the props of the same name.
3. A single pure function maps the state to one option of the catalogue. Every input change recalculates the result at once.
4. Output: every input value plus the id of the recommended option.

## Pattern 2: comparison

Two or three options side by side, select one, continue.

1. Layout: title, one selectable column per option (name, price as the largest figure, two or three rows with the same facts in the same order), the primary button, the note.
2. The recommended option comes from the `option` prop, carries a badge, and is preselected. Without a valid prop, choose a sensible default.
3. The selected column has a clear accent border. The button names the selected option ("Weiter mit Plus").
4. Output: the id of the selected option. Show prices only for display; never use a price from the card for billing.

## Checks before handing over

1. Render at 390 px width with no props, with valid props, and with invalid props.
2. Click through every option and confirm that the result, the event content, and the locked state are correct.
3. Check every language of the agent.
