---
name: ai-ui-copy-guard
description: Audits and repairs user-facing UI copy (microcopy) in AI-generated interfaces before they ship. Use when building or reviewing frontend code from any AI coding tool (Claude Code, Cursor, Copilot, v0, Bolt, Lovable), when the user asks to check, clean up, review or professionalize UI text, or before committing UI work. Detects placeholder leftovers (lorem ipsum, TODO, dummy text), mixed or untranslated languages, robotic AI tone, inconsistent terminology, emoji overuse, ALL-CAPS abuse, vague error messages, hardcoded strings that break i18n, RTL/LTR mistakes, and accessibility-unfriendly labels, then rewrites findings to professional UX-writing standards and outputs a severity-ranked audit report.
license: MIT
metadata:
  author: HamidReza Mehrabadi (hmplus28)
  version: 1.0.0
  repository: https://github.com/hmplus28/AI-UI-Copy-Guard
  keywords: ui copy, microcopy, ux writing, placeholder text, lorem ipsum, i18n, rtl, accessibility, audit
---

# AI UI Copy Guard

Guard the words users actually read. AI coding tools generate functional UI fast, but the visible text — buttons, labels, errors, empty states, toasts — is where they embarrass you: lorem ipsum left in production, "Something went wrong" everywhere, three different words for "delete", robotic phrasing, untranslated strings in RTL apps. This skill turns that mess into a professional, consistent, ship-ready interface copy layer.

## When to activate

- Any UI-building or UI-editing task has just finished, before the user commits or deploys
- The user asks: "check the text", "review the copy", "is there any lorem ipsum", "clean up the UI text", "make it sound professional", "prepare for release"
- The UI contains non-English content (especially RTL locales such as Persian or Arabic)
- The user reports that the interface "looks AI-generated" or "sounds off"

Be proactive: when a frontend task completes, offer a copy audit as the final step.

## Workflow

Follow the five phases in order. Do not skip SCAN or VERIFY.

### 1. SCAN — inventory every user-visible string

Collect, with file paths and line numbers:

- Component text in templates/JSX/HTML/Vue/Svelte/Flutter strings
- i18n resource files (all locale files, not just the default)
- aria-label, alt text, title/tooltip attributes, placeholder attributes
- Toast/notification/dialog strings, including ones constructed in code
- Validation messages, API-mapped error text, form field labels
- Email subjects, push-notification text, meta titles/descriptions if in scope

Ignore: comments, log messages, console output, CSS content meant for dev tools, test fixtures clearly excluded from the build.

### 2. CLASSIFY — run the 14-category audit

Check every string against the categories below. Full surface-by-surface checklist: read `references/audit-checklist.md`. Pattern table with detection hints and rewrite examples: read `references/problems-and-fixes.md`.

| # | Category | Typical findings |
|---|----------|------------------|
| 1 | Placeholder leftovers | lorem ipsum, TODO/FIXME, "sample text", "xxx", asdf, dummy names |
| 2 | Untranslated / mixed language | English fragments inside localized UI; locale files missing keys |
| 3 | Robotic AI tone | "Please note that", "It should be noted", "Furthermore", "utilize", "leverage" |
| 4 | Inconsistent terminology | Delete vs Remove vs Trash; Sign in vs Log in, used interchangeably |
| 5 | Casing policy violations | Title Case buttons next to sentence case ones; ALL-CAPS headings |
| 6 | Emoji and punctuation abuse | Decorative emoji in functional controls; "!!!", "?!", "Oops!" |
| 7 | Vague error messages | "Something went wrong", "Invalid input", no next step |
| 8 | Missing UI states | No text for empty, loading, error, or success states |
| 9 | Technical jargon leaks | Stack traces, "undefined", "null", "NaN", raw status codes shown to users |
| 10 | Hardcoded strings | Literals in components when an i18n layer exists (release blockers) |
| 11 | Accessibility-unfriendly text | "click here" links; icon-only buttons without aria-labels; placeholder-only form labels |
| 12 | Truncation risk | Labels too long for their containers; no ellipsis handling |
| 13 | Locale formatting | Hardcoded date/number/currency formats; wrong digit system for the locale |
| 14 | RTL integrity (Persian/Arabic) | Leftover LTR strings, mirrored-icon mismatches, Latin digits in Persian copy, broken bidi in mixed text |

Assign a severity to each finding:

- CRITICAL — blocks release: lorem ipsum or dummy text in a user path; untranslated or broken strings; exposed technical errors or secrets; profanity or wrong-language text
- MAJOR — must fix: vague errors; missing empty/error/success states; inconsistent core terminology; accessibility-unfriendly labels; hardcoded i18n strings
- MINOR — should fix: tone drift, casing, punctuation, emoji overuse, truncation risk, verbosity

### 3. REPORT — output the audit

Present one compact table per file or per severity, then a verdict line. Never dump the full string list into prose.

```
UI Copy Audit — <scope or file> (<n> strings scanned)

| # | Location            | Category | Severity | Issue                        | Suggested fix            |
|---|---------------------|----------|----------|------------------------------|--------------------------|
| 1 | src/App.tsx:42      | #1       | CRITICAL | "Lorem ipsum dolor sit amet" | "Save changes"           |

Verdict: 2 CRITICAL, 3 MAJOR, 1 MINOR — do not ship before fixing CRITICAL items.
```

If the scan found fewer than 5 strings and nothing suspicious, report that inline instead of forcing a table.

### 4. FIX — rewrite, do not restructure

- Only change string literals and visible text. Never alter logic, props, styles, component structure, or tests' behavior
- Preserve meaning and all facts. Never invent prices, names, legal claims, or feature descriptions
- Rewrite rules per pattern: see `references/problems-and-fixes.md`
- Product voice: match the existing terminology; if none exists, establish one consistent set and state the choices you made
- Buttons: verb + object, as short as the action allows ("Save changes", not "Click here in order to save your changes")
- Errors: what happened + plain-language why + what to do next
- Empty states: where the user is + why it is empty + the primary action
- i18n: when moving a literal into the i18n layer, use the project's existing t() call pattern and add the key to every locale file, not just the default
- RTL locales: fully translate, use locale-appropriate digits and dates, check that directional icons and bidi text remain correct
- For CRITICAL items, apply fixes immediately. For subjective MINOR items in intentionally human-authored copy, flag and ask instead of rewriting

### 5. VERIFY — close the loop

- Re-scan the changed files: zero CRITICAL and zero MAJOR remaining
- Confirm the diff touches only strings: list files changed and lines touched
- Report the delta: "Fixed 6 of 6 findings (2 CRITICAL, 3 MAJOR, 1 MINOR). Rescan clean."

## Guard mode — prevention defaults

When GENERATING new UI (not auditing existing code), apply these defaults from the first line:

- Never emit lorem ipsum or placeholder prose; write real, contextual copy
- Every data view gets empty, loading, error, and success text from day one
- Route all user-facing literals through the project's i18n layer
- Sentence case for headings and buttons unless the product style says otherwise
- Icon-only controls always get an aria-label
- Errors follow the what + why + next-step anatomy
- For RTL locales, set direction from the start; do not retrofit

## Scope and limits

- This skill reviews and fixes text only — it does not redesign layouts or change functionality
- Brand names, legal text, prices, and regulated copy: flag, never rewrite without explicit instruction
- Marketing landing pages benefit too, but editorial voice decisions belong to the user
- When the product already has a style guide or voice document, it wins over this skill's defaults

## References — read on demand

Progressive disclosure: load these only when the task needs them.

- `references/audit-checklist.md` — surface-by-surface checklist (buttons, forms, errors, empty states, toasts, modals, navigation, onboarding, accessibility, i18n, RTL). Read before auditing a large or unfamiliar UI.
- `references/problems-and-fixes.md` — 40+ problem patterns with detection hints, severity, and before/after rewrites. Read when fixing findings.
- `references/examples.md` — worked examples: a seeded React form audit and a Persian RTL landing-page audit, with sample reports. Read when the report format or rewrite judgment needs a model to follow.