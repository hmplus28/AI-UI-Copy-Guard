# Audit Checklist — surface by surface

Run this checklist when auditing a large or unfamiliar UI. Work through each surface that exists in the codebase; skip surfaces that do not apply. Every check has a one-line acceptance rule.

## 1. Global / whole application

- [ ] Terminology matrix: build the table of core actions (create, save, delete, cancel, sign in, upload...) and confirm ONE verb per action across the whole app
- [ ] Casing policy: one rule for buttons, one for headings, one for labels — enforced everywhere
- [ ] Language purity: zero untranslated strings in every active locale (check ALL locale files, not the default)
- [ ] No mixed-language sentences unless the term is a standard technical term
- [ ] Tone: consistent person ("you" not "the user"), consistent politeness level, no sarcasm in functional UI
- [ ] Number, date, currency formats follow the primary locale (digit system included — Persian/Arabic locales use their own digits where convention demands)
- [ ] RTL: layout direction set from locale, directional icons (arrows, back, next) mirrored where needed, bidi-safe mixed text

## 2. Buttons and CTAs

- [ ] Verb-first and specific ("Save changes", "Invite member" — not "Submit", "OK", "Click here")
- [ ] Sentence case; no ALL CAPS except a deliberate brand style
- [ ] No emoji in primary actions unless the product brand requires it
- [ ] Destructive actions state the consequence ("Delete project", not just "Delete" when the target is a project)
- [ ] Disabled buttons explain why (via helper text or tooltip), not just grey out

## 3. Forms

- [ ] Every field has a real label; placeholders are examples, never the only label
- [ ] Helper text explains format constraints BEFORE validation runs
- [ ] Validation messages: field-specific, state the rule, and how to fix ("Enter a valid email like name@company.com", not "Invalid input")
- [ ] Required/optional marking is consistent across the form
- [ ] Submit button describes the outcome ("Create account"), cancel is safe and clearly secondary

## 4. Error messages

- [ ] Anatomy present: what happened + plain-language why + what to do next
- [ ] No stack traces, error codes, "undefined", "null", "NaN", or raw HTTP status in user-visible text
- [ ] No blame language ("You entered...", "Your fault..."); neutral voice
- [ ] Network/server errors give a retry path ("Check your connection and try again")
- [ ] No double punctuation ("...", "!!!", "?!")

## 5. Empty states

- [ ] Every list/table/dashboard has empty-state text
- [ ] Anatomy: where the user is + why it is empty + the primary action ("No projects yet. Create your first project to get started.")
- [ ] No dead ends: always at least one action
- [ ] Distinguish "nothing exists yet" from "no search results" — different messages

## 6. Loading states

- [ ] Loading text is specific ("Loading your invoices", not "Loading...")
- [ ] Long operations set expectations ("This may take a minute")
- [ ] Progress copy matches reality; do not say "Almost done" for 80% of the wait

## 7. Toasts and notifications

- [ ] State the completed outcome ("Report exported", not "Done!")
- [ ] Action toasts offer the next step ("Move to trash — Undo")
- [ ] No toast spam: trivial confirmations stay silent
- [ ] Sentence case, no exclamation stacking

## 8. Modals and dialogs

- [ ] Title names the action, body states the consequence, buttons mirror the choice ("Delete draft" / "Keep editing" — not "Yes" / "No")
- [ ] Destructive confirmations name the exact object being destroyed
- [ ] Cancel button is the visually safe option on destructive dialogs

## 9. Navigation and menus

- [ ] Item labels are nouns or consistent verb phrases, parallel grammatically
- [ ] Sentence case; no truncation ambiguity between similar labels
- [ ] Breadcrumbs and page titles match menu labels

## 10. Onboarding and guidance

- [ ] First-run copy explains value before features
- [ ] Tooltips are one sentence; tours are skippable and say so
- [ ] No lorem-style filler ("Lorem ipsum dolor sit amet, consectetur...") anywhere

## 11. Accessibility text

- [ ] Icon-only buttons, links, and controls have descriptive aria-labels
- [ ] Meaningful images have alt text; decorative images have empty alt ("")
- [ ] Link text describes the destination ("Read the pricing guide", never "click here" or "here")
- [ ] Form errors are programmatically associated with fields (aria-describedby), not only visible

## 12. i18n readiness

- [ ] Zero hardcoded literals in components when an i18n layer exists
- [ ] No string concatenation that breaks word order across locales (use full-sentence keys with interpolation)
- [ ] Plurals handled via locale rules (one/other, and zero/many where the locale requires)
- [ ] Keys are semantic ("error.network.retry" not "error1")
- [ ] Pseudo-localization survives: no text baked into images or SVG

## 13. RTL integrity (Persian, Arabic, Hebrew)

- [ ] All strings fully translated; no orphan English fragments in flowing copy
- [ ] Latin-digit vs native-digit usage is a deliberate, consistent choice
- [ ] Mixed-direction text (brand names, code, numbers inside Persian/Arabic sentences) renders in correct order
- [ ] ZWNJ (U+200C) used correctly in Persian (می‌شود), not a half-space typed as a regular space
- [ ] No mirrored-icon or left/right-arrow text references baked into copy ("بالای صفحه" beats "در سمت راست")
