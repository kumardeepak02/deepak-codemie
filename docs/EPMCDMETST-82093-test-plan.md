# EPMCDMETST-82093 — Test Plan (Docs-only)

**Jira:** https://jiraeu.epam.com/browse/EPMCDMETST-82093

## 1. Test Strategy

### Test Levels
- **Functional UI checks (manual):** Primary, since this is static UI.
- **Optional automation (recommended):**
  - If repo is plain HTML only: consider Playwright/Cypress later for basic UI assertions.
  - If repo becomes React/SPA later: add unit/component tests and a11y checks.

### Test Types
- Functional (presence/labels/placeholders/links)
- Accessibility basics (labels associated, keyboard navigation)
- Negative/edge (toggle repeated, empty fields still render)

### Environments
- Local: open page in browser.
- CI (optional later): run headless UI tests.

### Entry Criteria
- Login page implemented with semantic form controls.

### Exit Criteria
- All AC-mapped test cases pass.
- No critical UI regressions (fields/links/toggle).

## 2. Executable Test Cases (AC Traceable)

> Note: “Login page” refers to the location decided in implementation (e.g., `login.html` or `/login`).

### TC-1 (AC-1): Header/logo and title
- **Steps:** Open login page.
- **Expected:** A logo element is visible (image or text) and heading text reads **“Welcome Back”**.

### TC-2 (AC-2): Email field label + placeholder + type
- **Steps:** Locate email field.
- **Expected:**
  - Label text is **“Email Address”** and is associated with the input.
  - Input has `type="email"`.
  - Placeholder is **“Enter your email”**.

### TC-3 (AC-3): Password field label + placeholder + type
- **Steps:** Locate password field.
- **Expected:**
  - Label text is **“Password”** and is associated with the input.
  - Input has `type="password"`.
  - Placeholder is **“Enter your password”**.

### TC-4 (AC-4): Password show/hide toggle behavior
- **Steps:**
  1. Enter a password value.
  2. Activate toggle control.
  3. Activate toggle control again.
- **Expected:**
  - After first toggle: input `type` becomes `text` and value remains unchanged.
  - After second toggle: input `type` becomes `password` and value remains unchanged.

### TC-5 (AC-5): Remember me checkbox and label
- **Steps:** Locate checkbox and its label; click label; use keyboard (Tab + Space).
- **Expected:**
  - Checkbox is present.
  - Label text is **“Remember me”** and toggles checkbox when clicked.
  - Keyboard can focus checkbox and toggle with Space.

### TC-6 (AC-6): Forgot password link
- **Steps:** Find the “Forgot password?” link; inspect href.
- **Expected:** Visible text is exactly **“Forgot password?”** and `href="/forgot-password"`.

### TC-7 (AC-7): Log In button
- **Steps:** Find primary submit button.
- **Expected:** Visible text is **“Log In”**.

### TC-8 (AC-8): Footer sign up link
- **Steps:** Find footer text; inspect “Sign up” href.
- **Expected:** Footer shows **“Don’t have an account? Sign up”** and “Sign up” points to `href="/signup"`.

## 3. Accessibility Checklist (lightweight)
- [ ] Each input has an associated `<label for>`.
- [ ] Toggle control is reachable via keyboard and has an accessible name (e.g., `aria-label`).
- [ ] Focus states are visible.

## 4. Reporting
- Record results in Jira EPMCDMETST-82093 comments (or in PR checklist) with pass/fail per TC.

## 5. Traceability (AC → Test Cases)
| Acceptance Criteria | Test Cases |
|---|---|
| AC-1 | TC-1 |
| AC-2 | TC-2 |
| AC-3 | TC-3 |
| AC-4 | TC-4 |
| AC-5 | TC-5 |
| AC-6 | TC-6 |
| AC-7 | TC-7 |
| AC-8 | TC-8 |
