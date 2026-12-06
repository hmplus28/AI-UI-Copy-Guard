# Worked Examples

Two worked audits showing the report format and rewrite judgment.

## Example 1 — React signup form (seeded problems)

Scan of `src/pages/Signup.tsx` (23 user-visible strings found):

```
UI Copy Audit — src/pages/Signup.tsx (23 strings scanned)

| # | Location       | Category              | Severity | Issue                                        | Suggested fix                              |
|---|----------------|-----------------------|----------|----------------------------------------------|--------------------------------------------|
| 1 | Signup.tsx:18  | #1 Placeholder        | CRITICAL | "Lorem ipsum dolor sit amet" as hero copy    | "Create your account in under a minute"    |
| 2 | Signup.tsx:27  | #7 Vague error        | MAJOR    | "Invalid input" on email field               | "Enter a valid email, like name@work.com"  |
| 3 | Signup.tsx:31  | #6 Punctuation        | MINOR    | "Oops! Password too short!!"                 | "Password must be at least 8 characters"   |
| 4 | Signup.tsx:40  | #11 Accessibility     | MAJOR    | Icon-only show-password button, no aria-label| aria-label="Show password"                 |
| 5 | Signup.tsx:44  | #8 Missing state      | MAJOR    | No empty/success state after submit          | "Check your inbox to confirm your email"   |
| 6 | Signup.tsx:52  | #2 Robotic tone       | MINOR    | "Please note that registration is free"     | "Registration is free"                     |
| 7 | Signup.tsx:58  | #10 Hardcoded string  | MAJOR    | "Terms of Service" literal bypasses i18n     | t('legal.terms') + key added to locales    |

Verdict: 1 CRITICAL, 3 MAJOR, 3 MINOR — fix CRITICAL before commit.
```

After fixes: rescan clean, 7 findings resolved, diff touches only string literals plus one aria-label and three locale files.

## Example 2 — Persian RTL landing page (seeded problems)

Scan of `src/pages/Landing.fa.tsx` and `locales/fa.json` (31 strings found):

| # | Location        | Category            | Severity | Issue                                            | Suggested fix                                  |
|---|-----------------|---------------------|----------|--------------------------------------------------|------------------------------------------------|
| 1 | Landing.fa.tsx:9  | #14 RTL           | CRITICAL | English hero text left untranslated              | Translate fully; keep the brand name Latin     |
| 2 | Landing.fa.tsx:14 | #13 Locale format | MAJOR    | Latin digits in Persian copy ("3 روز تست") | Product convention: native digits «۳ روز» |
| 3 | locales/fa.json:41 | #2 Missing keys  | CRITICAL | 6 keys exist in en.json, missing in fa.json      | Add translated keys to fa.json                 |
| 4 | Landing.fa.tsx:22 | #12 Mixed text    | MAJOR    | Broken bidi: امتیازاتتون در API  چه می‌شه؟ renders scrambled | Wrap the Latin token with directional marks    |
| 5 | Landing.fa.tsx:30 | #5 Casing/n-A    | MINOR    | لطفاً with stray keyboard-layout characters   | Normalize to لطفاً with correct layout       |

Verdict: 2 CRITICAL, 2 MAJOR, 1 MINOR — do not ship; fa.json missing keys show raw key names to users.

## Judgment notes

- Example 1 #6: the fix keeps the fact and drops the preamble — do not "improve" it into marketing copy
- Example 2 #2: native vs Latin digits is a product-level convention; when absent, choose native digits for Persian and report the decision
- In both examples the component logic, styles, and structure were untouched — the diff is text-only
