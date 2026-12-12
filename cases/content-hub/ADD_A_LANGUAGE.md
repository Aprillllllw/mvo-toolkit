# Add a second language to the dashboard

The dashboard ships in English. Give your agent the dashboard file and ask it to add your language.

## How the text is wired

`L10N` holds exact English keys and their translations. `T(s, values = {})` looks up a key, then replaces placeholders such as `{n}`. Missing keys keep their English text.

Buttons, titles, tabs, empty states, tooltips and labels use `T()`. `X` is an alias for `T`. The `el()` helper also passes text through `T()`. Card titles, summaries, angles and other card text shown through `el()` or `X` can therefore be translated. Only text that exactly matches a translation key is replaced. Arbitrary card text has no automatic translation.

At startup, `applyLang()` walks existing body text outside scripts and styles. It also translates marked text, placeholders and accessible labels. Text assigned directly later needs its own `T()` call.

## Option 1: one language

Paste this to your agent with the dashboard file:

```
Add a [your language] translation.
Find T calls, X calls, el text and startup interface text.
Fill L10N with exact English keys and translations.
Preserve symbols and placeholder names.
Set the document language to the right language code.
Review dynamic text and long labels.
Return the file and list any uncertain translations.
```

Publish the updated file over your old copy.

## Option 2: a language switch

Ask your agent to keep separate language tables. Add a small switch in the top bar. Save the choice in localStorage under `lang`. Make `T()` read the active table and re-render the interface on changes. Update the document language too. Keep original English keys available for startup text so switching does not translate already translated text.

## Dynamic strings

Count labels use `countText(n, 'post', 'posts')` and keys such as `{n} post` and `{n} posts`. Translate both keys and preserve `{n}`. The same helper handles large account counts.

Some other labels still concatenate values or use template strings. A string such as `${n} posts` creates a different lookup key for every number. Convert it to `T('{n} posts', {n})` and add that exact key to the table. For languages with more plural forms, extend `countText` with `Intl.PluralRules` and keys for each form.

## Card fields

Agents can write titles, summaries and angles in your language. Keep parser keys and values in English, including `type: decision card`, `status: ready` and `Angle:`. See [Hub rules](hub/HUB_RULES.md).

To accept translated field keys, ask your agent to add an alias table and document it in Hub rules.

## Check it worked

Open Overview and Workbench. Check buttons, card text, empty states, permissions, tooltips and form errors. Test one and several posts and large accounts. Check long translations on the small KPI cards at narrow widths.
