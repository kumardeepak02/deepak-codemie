# EPMCDMETST-81985 — Test Plan

Story: https://jiraeu.epam.com/browse/EPMCDMETST-81985

## 1) Testing Strategy
This change is UI/UX-only on a static login page. Testing focuses on:
- Functional correctness of helper hint visibility.
- Correct HTML `autocomplete` attributes.
- (If implemented) safe local persistence of checkbox state using `localStorage`.
- Basic accessibility checks around labels and keyboard interaction (where relevant to the changes).

## 2) Test Levels
### Unit tests
- If no JS is added, unit tests are not applicable.
- If `localStorage` persistence JS is added, add lightweight unit tests for:
  - read/write behavior
  - default values
  - no password persistence

### Integration/UI tests (recommended)
- DOM-level checks using a lightweight runner (or Playwright) to assert:
  - Helper hint renders
  - Attributes exist on inputs
  - (Optional) persistence works across reload

### Manual checks
- Cross-browser sanity check: Chrome, Firefox, Safari.
- Mobile viewport check via responsive mode.

## 3) Environments
- Local: open `login.html` directly or via a simple static server.
- CI (optional): run Playwright headless checks if introduced later.

## 4) Test Data
- None required (no backend).

## 5) Entry / Exit Criteria
### Entry
- Markup changes complete.
- Any optional JS for persistence implemented.

### Exit
- All test cases below pass.
- No password stored in browser storage.

## 6) Executable Test Cases (AC mapped)

### TC-AC1-01 — Remember me hint is visible
- **Maps to:** AC1
- **Steps:**
  1. Open the login page.
  2. Locate the “Remember me” checkbox.
- **Expected:** Helper hint text is visible near the checkbox, readable on mobile and desktop.

### TC-AC2-01 — Email autocomplete attribute present
- **Maps to:** AC2
- **Steps:**
  1. Inspect the email input element.
- **Expected:** `autocomplete="username"` is present (or an alternative such as `email`, approved by the TL).

### TC-AC2-02 — Password autocomplete attribute present
- **Maps to:** AC2
- **Steps:**
  1. Inspect the password input element.
- **Expected:** `autocomplete="current-password"` is present.

### TC-AC3-01 — Remember me persistence stored safely (optional)
- **Maps to:** AC3 (optional)
- **Steps:**
  1. Open DevTools → Application/Storage → Local Storage.
  2. Toggle “Remember me” on.
  3. Refresh the page.
- **Expected:**
  - Checkbox remains checked after refresh.
  - Storage contains only a boolean-like value under a non-sensitive key.
  - No password is stored.

### TC-AC3-02 — Unchecking clears the stored preference
- **Maps to:** AC3 (optional)
- **Steps:**
  1. Check “Remember me”, refresh, confirm it stays checked.
  2. Uncheck it and refresh.
- **Expected:** Checkbox is unchecked after refresh; `login.rememberMe` is `false`.

### TC-AC3-03 — Page works with storage unavailable
- **Maps to:** AC3 (optional)
- **Steps:**
  1. Block site data / use a mode where `localStorage` throws.
  2. Open the page and toggle “Remember me”.
- **Expected:** No console errors or broken UI; checkbox simply does not persist.

### TC-A11Y-01 — Hint and label association
- **Maps to:** AC1, accessibility
- **Steps:**
  1. Click each label (Email Address, Password) and confirm the matching input is focused.
  2. With a screen reader (or the accessibility tree), focus the “Remember me” checkbox.
- **Expected:** Labels focus their inputs; the checkbox exposes the hint via `aria-describedby`; hint text contrast meets WCAG AA.

### TC-SEC-01 — No password persisted
- **Maps to:** DoD safety constraint
- **Steps:**
  1. Enter a password in the password field.
  2. Toggle “Remember me”.
  3. Refresh.
  4. Submit the form (Sign In), then inspect Local Storage/Session Storage.
- **Expected:** Password is not present in any storage, both before and after submit.

## 7) Regression Considerations
- Ensure no existing UI elements overlap due to helper hint.
- Ensure keyboard navigation remains intact (Tab order unchanged).

## 8) Reporting
- Record results in the PR checklist/comment.

## 9) Traceability (AC ↔ Tests)
| Acceptance Criteria | Test Cases |
|---|---|
| AC1 | TC-AC1-01, TC-A11Y-01 |
| AC2 | TC-AC2-01, TC-AC2-02 |
| AC3 (optional) | TC-AC3-01, TC-AC3-02, TC-AC3-03 |
