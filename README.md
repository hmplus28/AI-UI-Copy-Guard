**🇺🇸 English** | [🇮🇷 فارسی (Persian)](README.fa.md)

# AI UI Copy Guard

> A Claude Code skill that audits and fixes AI-generated UI copy - placeholder text, lorem ipsum leftovers, robotic AI tone, inconsistent terminology, i18n and accessibility problems - before your app ships.

[![License: MIT](https://img.shields.io/github/license/hmplus28/AI-UI-Copy-Guard)](LICENSE)
[![Version](https://img.shields.io/badge/version-1.0.0-blue)]()
[![Platform](https://img.shields.io/badge/platform-Claude%20Code%20%7C%20Claude.ai-blueviolet)]()
[![GitHub stars](https://img.shields.io/github/stars/hmplus28/AI-UI-Copy-Guard?style=social)](https://github.com/hmplus28/AI-UI-Copy-Guard/stargazers)
[![PRs Welcome](https://img.shields.io/badge/PRs-welcome-brightgreen)](CONTRIBUTING.md)

AI coding tools - Claude Code, Cursor, Copilot, v0, Bolt, Lovable - build working interfaces in minutes, but the **words users actually read** are where they embarrass you: lorem ipsum left in production, "Something went wrong" on every error, three different verbs for "delete", robotic phrasing, untranslated strings in RTL apps.

**AI UI Copy Guard** is a [Claude Code skill](https://github.com/anthropics/skills) that runs a professional UX-writing QA pass over your UI text: it scans every user-visible string, classifies problems into 14 categories with severities, produces a ranked audit report, and rewrites findings to clean microcopy - while leaving your logic, styles, and structure untouched.

## What it detects

| # | Category | Severity | Example |
|---|----------|----------|---------|
| 1 | Placeholder leftovers | CRITICAL | `Lorem ipsum dolor sit amet`, `TODO`, `sample text`, `asdf` |
| 2 | Untranslated / mixed language | CRITICAL | English fragments inside Persian or Arabic UI; missing locale keys |
| 3 | Robotic AI tone | MINOR/MAJOR | "Please note that...", "In order to...", "utilize", "leverage" |
| 4 | Inconsistent terminology | MAJOR | Delete vs Remove vs Trash used interchangeably |
| 5 | Casing policy violations | MINOR | Title Case buttons next to sentence case ones; ALL-CAPS headings |
| 6 | Emoji and punctuation abuse | MINOR | "Oops! Password too short!!" |
| 7 | Vague error messages | MAJOR | "Something went wrong" with no next step |
| 8 | Missing UI states | MAJOR | No empty, loading, error, or success text |
| 9 | Technical jargon leaks | CRITICAL | Stack traces, `undefined`, `NaN`, raw status codes shown to users |
| 10 | Hardcoded strings | MAJOR | Literals bypassing the i18n layer |
| 11 | Accessibility-unfriendly text | MAJOR | "click here" links; icon-only buttons without aria-labels |
| 12 | Truncation risk | MINOR | 40-character button labels |
| 13 | Locale formatting | MAJOR | Hardcoded `MM/DD/YYYY`, wrong digit system for the locale |
| 14 | RTL integrity | CRITICAL/MAJOR | Broken bidi in Persian/Arabic text, wrong ZWNJ, mirrored icons |

## Quick start

### Install as a Claude Code plugin (recommended)

```bash
# In Claude Code:
/plugin marketplace add hmplus28/AI-UI-Copy-Guard
/plugin install ai-ui-copy-guard@hmplus28-skills
```

### Install manually

Clone the repo and copy the skill folder into your skills directory:

```bash
git clone https://github.com/hmplus28/AI-UI-Copy-Guard.git
mkdir -p ~/.claude/skills
cp -r AI-UI-Copy-Guard/skills/ai-ui-copy-guard ~/.claude/skills/
```

### Use in Claude.ai

Upload the `skills/ai-ui-copy-guard` folder as a zip in **Settings > Capabilities > Skills**.

## Usage

Just ask naturally after building or editing any UI:

```text
Run the UI copy audit on the signup page
Check my UI text for lorem ipsum and placeholder leftovers
Clean up the copy in this dashboard before I commit
Make the error messages in this app actually useful
Is this Persian UI ready to ship? Check RTL and translations
```

You get a severity-ranked report, then fixes applied to strings only:

```text
UI Copy Audit - src/pages/Signup.tsx (23 strings scanned)

| # | Location      | Category       | Severity | Issue                          | Suggested fix                        |
|---|---------------|----------------|----------|--------------------------------|--------------------------------------|
| 1 | Signup.tsx:18 | #1 Placeholder | CRITICAL | "Lorem ipsum dolor sit amet"   | "Create your account in 1 minute"    |
| 2 | Signup.tsx:27 | #7 Vague error | MAJOR    | "Invalid input"               | "Enter a valid email, like a@b.com"  |

Verdict: 1 CRITICAL, 1 MAJOR - do not ship before fixing CRITICAL items.
```

## Guard mode: prevention, not just cleanup

When Claude generates **new** UI with this skill active, it applies professional copy defaults from the first line: real contextual text instead of lorem ipsum, all four states (empty / loading / error / success) for every data view, i18n-ready literals, sentence case, aria-labels on icon-only controls, and what + why + next-step error anatomy. Retrofitting copy costs more than getting it right the first time.

## Strong on i18n and RTL

Built by a Persian-speaking developer, the skill ships with first-class RTL rules: full translation checks across every locale file, Persian/Arabic digit conventions, correct ZWNJ (U+200C) usage, bidi-safe mixed-direction text, and directional-icon awareness - the checks generic linters skip entirely.

## How it compares

| Tool | Focus | Gap AI UI Copy Guard fills |
|------|-------|----------------------------|
| [markj81/ux-writing](https://github.com/markj81/ux-writing) | Scans user-facing text for clarity and tone | Adds placeholder forensics, i18n/RTL checks, and a severity-ranked release gate |
| [content-designer/ux-writing-skill](https://github.com/content-designer/ux-writing-skill) | Writing and editing UX copy | Adds detection-first auditing plus guard mode that prevents bad copy at generation time |
| Spell checkers (Grammarly etc.) | Grammar and spelling | They cannot see code files, locale keys, aria-labels, or missing UI states |
| Manual QA review | Human judgment | Slow and inconsistent; the audit runs in seconds on every commit |

The audit report doubles as a release gate: CRITICAL findings mean do not ship.

## FAQ

**How do I remove lorem ipsum from an AI-generated website?**
Install the skill and run `Check my UI text for lorem ipsum and placeholder leftovers`. It finds every variant (lorem ipsum, TODO, sample text, dummy names) across components and locale files, and replaces them with real contextual copy.

**Does it work with Cursor, Copilot, or other AI tools?**
The skill is written for the [Agent Skills standard](https://agentskills.io). With Claude Code it activates automatically; with other tools, paste `SKILL.md` as a system prompt or rules file to get the same audit workflow.

**Will it change my code logic or styles?**
No. The fix phase touches string literals, aria-labels, and locale files only - never logic, props, structure, or styles. The verify step confirms the diff is text-only.

**Does it support Persian and Arabic (RTL)?**
Yes - RTL integrity is a dedicated audit category: untranslated strings, native digit conventions, ZWNJ correctness, bidi rendering, and locale formatting.

**What is the difference between CRITICAL, MAJOR, and MINOR?**
CRITICAL blocks release (lorem ipsum in a user path, exposed stack traces, untranslated strings). MAJOR must be fixed (vague errors, missing states, accessibility-unfriendly labels). MINOR is polish (tone, casing, punctuation).

## Documentation

- [SKILL.md](skills/ai-ui-copy-guard/SKILL.md) - the full skill: workflow, severity model, rewrite rules
- [Audit checklist](skills/ai-ui-copy-guard/references/audit-checklist.md) - surface-by-surface checks (buttons, forms, errors, empty states, toasts, modals, i18n, RTL)
- [Problem patterns and fixes](skills/ai-ui-copy-guard/references/problems-and-fixes.md) - 40+ patterns with detection hints and before/after rewrites
- [Worked examples](skills/ai-ui-copy-guard/references/examples.md) - sample audits with reports

## Roadmap

- [ ] Screenshot-based audit for pixel-level truncation checks
- [ ] Terminology glossary export (JSON/CSV) for design systems
- [ ] CI mode: comment audit findings on pull requests
- [ ] Voice-and-tone profile files per product

## Contributing

Issues and PRs are welcome - see [CONTRIBUTING.md](CONTRIBUTING.md).

## License

[MIT](LICENSE) (c) [HamidReza Mehrabadi](https://github.com/hmplus28) - [hamidrezamehrabadi.ir](https://hamidrezamehrabadi.ir)
