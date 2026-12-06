# Problem Patterns and Fixes

Detection hints, severity, and rewrite patterns for every category in the audit. Use when fixing findings. Severity: C = CRITICAL, M = MAJOR, m = MINOR.

## 1. Placeholder leftovers (C)

| Pattern | Detection hint |
|---|---|
| Lorem ipsum variants | `lorem`, `ipsum`, `dolor sit`, `consectetur` |
| Dummy text | `asdf`, `qwer`, `xxxx`, `test test`, `foo bar`, `John Doe`, `Jane Doe` |
| Work-in-progress markers | `TODO`, `FIXME`, `XXX`, `placeholder`, `sample text`, `your text here`, `insert ... here` |
| Template leftovers | `{{ }}` rendered raw, `%s` unformatted, `undefined`, `NaN` |

Fix: replace with real, contextual copy describing the actual feature. Never ship a "prettier" placeholder.

## 2. Robotic AI tone (m/M)

| Robotic | Human | Rule |
|---|---|---|
| "Please note that saving is permanent" | "Saving is permanent" | Drop preamble; state the fact |
| "It should be noted that..." | (delete) | Empty preamble |
| "In order to continue, sign in" | "Sign in to continue" | "in order to" -> "to" |
| "Utilize our dashboard to..." | "Use the dashboard to..." | prefer "use" |
| "Leverage the power of AI" | "Let AI do the work" | no marketing inflation in functional UI |
| "You can easily create..." | "Create..." | drop "you can easily"; the button says it |
| "Oops! Something went wrong" | "Couldn't save your changes. Check your connection and try again." | no cutesy errors; give the fix |

Also flag: em-dash overuse, "delve", "tapestry", "seamlessly", "robust", "cutting-edge" in functional UI text.

## 3. Inconsistent terminology (M)

Pick one pair and enforce: Sign in / Sign out (or Log in / Log out), Delete / Remove (Delete = destroy; Remove = detach), Create / Add (Create = new entity; Add = bring existing). Fix code keys AND visible text together. Grep both the i18n files and components.

## 4. Casing violations (m)

- Buttons, labels, menu items, toasts: sentence case ("Save changes")
- ALL-CAPS headings: convert, unless a documented brand style exists
- Title Case buttons: convert ("Save Changes" -> "Save changes")
- Be consistent per surface, not per file

## 5. Punctuation and emoji abuse (m)

- No `!!`, `??`, `?!`, trailing `...` on statements
- No "Oops!", "Whoops!", "Yay!" in functional UI
- Zero decorative emoji in buttons, errors, forms, toasts unless the brand guide requires them
- Exclamation: at most one per product surface, prefer zero

## 6. Vague error messages (M)

Bad -> good:

- "Error" -> "Couldn't load your projects. Check your connection and try again."
- "Invalid input" -> "Enter a valid email address, like name@company.com."
- "Something went wrong" -> "We couldn't save the invoice. Your changes are kept as a draft — try again in a minute."
- "404 Not Found" -> "This page doesn't exist. Go back to the dashboard."
- "Authentication failed" -> "Your session expired. Sign in again to continue."

Anatomy: what failed + plain why (when known) + the user's next action. Say what was preserved when data is safe.

## 7. Missing states (M)

Every view needs four strings: empty (where + why + action), loading (specific), error (retry path), success (outcome + next step). Write them when they are absent — inventing them is the fix.

## 8. Hardcoded strings (M)

When the project has an i18n layer, move literals to locale files using the project's existing `t()` pattern. Add the key to EVERY locale file. Keep keys semantic. If the component interpolates values, use full-sentence keys: `t('errors.network', { action: 'retry' })`, not concatenation.

## 9. Accessibility-unfriendly text (M)

- "click here", "here", "read more" -> describe the destination ("Read the pricing guide")
- Icon-only button -> add aria-label describing the action ("Close dialog", "Delete row 3")
- Placeholder used as the only field label -> add a real label
- Alt text repeating "image of" -> describe the information the image carries

## 10. Locale and formatting (M)

- Hardcoded `MM/DD/YYYY`, `$`, `,` thousand separators -> use the locale formatter
- Persian/Arabic UI: decide native vs Latin digits per product convention and apply everywhere
- ZWNJ in Persian: `می‌شود` (with U+200C), not `می شود` with a regular space

## 11. Truncation and verbosity (m)

- Button text over ~24 characters: shorten to verb + object
- Toast over ~90 characters: outcome only, move detail to a linked view
- Menu labels that truncate ambiguously: shorten or widen the container

## 12. Wrong-language and mixed text (C in localized products)

- Orphan English in Persian/Arabic UI: translate everything; brand names may stay Latin-script but should follow the product convention
- Machine-translation artifacts (دریافت نشد، لطفا مجدداُ تلاش کنید with wrong ZWNJ/spacing): normalize to natural Persian/Arabic copy
- Never mix keyboard layouts mid-sentence

## Fix discipline (applies to every pattern)

1. Only string literals and visible text; never logic, props, styles, or structure
2. Preserve every fact: names, numbers, prices, legal terms
3. Match the existing product voice; when absent, establish one and report your choices
4. Keep code identifiers, keys, and test expectations in sync when text changes
5. When copy is clearly deliberate human authorship, flag instead of rewriting
