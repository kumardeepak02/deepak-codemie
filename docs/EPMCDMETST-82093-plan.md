# EPMCDMETST-82093 — Implementation Plan (Docs-only)

**Jira:** https://jiraeu.epam.com/browse/EPMCDMETST-82093

## 1. Overview

### Objective
Implement the **AC2 UI elements** for a clean, static login page by converting placeholder text into usable, semantic UI components (form controls + links + password visibility toggle).

### In Scope (Goals)
- Header with a **logo element** (image or text placeholder) and heading **“Welcome Back”**.
- A semantic HTML `<form>` containing:
  - Email input with label **“Email Address”** and placeholder **“Enter your email”** (`type="email"`).
  - Password input with label **“Password”** and placeholder **“Enter your password”** (`type="password"`).
  - Password **show/hide toggle** control inside the password field container; toggles input type `password` ↔ `text` without clearing the value.
  - **“Remember me”** checkbox with associated label.
  - Link **“Forgot password?”** with `href="/forgot-password"`.
  - Submit button with visible text **“Log In”**.
- Footer text **“Don’t have an account? Sign up”** with **“Sign up”** linking to `href="/signup"`.

### Out of Scope (Non-goals)
- Backend authentication, API integration, token/session handling.
- Full validation and error-state implementation (AC3).
- Building `/forgot-password` and `/signup` pages (links only).

### Success Criteria (mapped to ACs)
- All required UI elements exist with correct text/attributes and are keyboard-accessible (AC-1…AC-8).

## 2. Assumptions & Dependencies
- Target is **static UI**; form submit will be a no-op or placeholder handler (to be decided in implementation story/PR).
- A logo asset may not be available; default to a text logo placeholder unless provided.

## 3. Proposed Approach (High-level)
- Use semantic HTML structure:
  - `<header>` for logo + title
  - `<main>` containing a centered card container
  - `<form>` with properly associated `<label for>` + `<input id>`
- Implement password toggle with minimal inline JS:
  - A button (type="button") inside the password field wrapper.
  - Toggle input `type` and update toggle label (e.g., Show/Hide) or icon `aria-label`.
- Add minimal CSS for layout cleanliness and responsive behavior (centered card, spacing).

## 4. Work Breakdown Structure (WBS)

### Dev Tasks
1. **Implement semantic form markup** in the login page
   - Add header/logo/heading
   - Add labeled email/password inputs with required placeholders
   - Add remember-me checkbox
   - Add correct links and button text
   - **Maps to:** AC-1, AC-2, AC-3, AC-5, AC-6, AC-7, AC-8
2. **Implement password show/hide toggle** inside password input container
   - Toggle type `password` ↔ `text` without clearing value
   - Ensure accessible toggle control (`aria-label`, focusable)
   - **Maps to:** AC-4
3. **Add minimal CSS** to keep the page clean and readable (and responsive)
   - Card layout, spacing, focus states
   - **Maps to:** AC-1…AC-8 (presentation support)

### QA Tasks
4. Validate UI presence, link hrefs, toggle behavior, and keyboard navigation
   - **Maps to:** AC-1…AC-8

### PM/TL Tasks
5. Confirm implementation approach (plain HTML page vs framework route), and provide logo asset if required.

## 5. Milestones & Rough Estimates
- M1: Markup completed (0.5 day)
- M2: Toggle + minimal styling (0.5 day)
- M3: QA verification + fixes (0.5 day)

## 6. Risks & Mitigations
- **Risk:** No confirmed app routing (`/login`) context.
  - **Mitigation:** Implement as static `login.html` unless a framework is specified.
- **Risk:** Missing logo asset.
  - **Mitigation:** Use text placeholder logo.

## 7. Release/Environments
- No special release constraints identified for this UI-only change.

## 8. Rollout / Rollback
- **Rollout:** Merge UI changes; publish static assets.
- **Rollback:** Revert the commit/PR.

## 9. Definition of Done (DoD) Checklist
- [ ] All ACs (AC-1…AC-8) met.
- [ ] Basic keyboard navigation works (Tab/Shift+Tab, toggle focusable).
- [ ] Links point to correct href routes.
- [ ] Code reviewed and merged.

## 10. Traceability (AC → Tasks)
| Acceptance Criteria | Implementation Tasks |
|---|---|
| AC-1 | Dev Task 1, Dev Task 3; QA Task 4 |
| AC-2 | Dev Task 1; QA Task 4 |
| AC-3 | Dev Task 1; QA Task 4 |
| AC-4 | Dev Task 2; QA Task 4 |
| AC-5 | Dev Task 1; QA Task 4 |
| AC-6 | Dev Task 1; QA Task 4 |
| AC-7 | Dev Task 1; QA Task 4 |
| AC-8 | Dev Task 1; QA Task 4 |
