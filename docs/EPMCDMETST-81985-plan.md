# EPMCDMETST-81985 — Implementation Plan (Docs-only)

Story: https://jiraeu.epam.com/browse/EPMCDMETST-81985

## 1) Objective
Enhance the existing static login page UI by:
- Adding a clear UX hint for the **“Remember me”** checkbox (placeholder behavior until backend auth exists).
- Adding appropriate `autocomplete` attributes to credential inputs.

### Success criteria (mapped to AC)
- **SC-1 → AC1:** A visible hint exists near “Remember me” explaining intended behavior.
- **SC-2 → AC2:** Email/Password inputs have correct `autocomplete` attributes.
- **SC-3 → AC3 (if included):** “Remember me” preference is persisted safely (no password stored).

## 2) Scope
### In scope
- Static UI change on login page (currently implemented as `login.html`).
- Add helper text (or tooltip) for “Remember me”.
- Add `autocomplete` attributes:
  - Email: `autocomplete="username"` (per story guidance)
  - Password: `autocomplete="current-password"`
- Optional placeholder persistence using `localStorage` for **checkbox state only** (and/or email only if explicitly approved later).

### Out of scope
- Real authentication/session management.
- Persisting password or any secrets.
- Backend/API changes.
- Visual redesign beyond minimal additions for the hint.

## 3) Assumptions & Dependencies
- The story is explicitly **frontend-only**; backend auth is out of scope.
- No Figma link is provided in the ticket; styling will follow existing Tailwind/HTML conventions already used.
- Browsers support `localStorage` (only relevant if persistence is implemented).

## 4) Approach (High-level)
### A) “Remember me” persistence hint
- Add a small, readable helper text under the checkbox label (mobile-friendly).
- Copy recommendation (adjustable):
  - “This will keep you signed in on this device (demo only).”

### B) Autocomplete attributes
- Email input: add `autocomplete="username"` and (optional) `inputmode="email"`.
- Password input: add `autocomplete="current-password"`.

### C) Optional placeholder persistence (if implemented)
- Store checkbox state in `localStorage` under a stable key, e.g. `login.rememberMe`.
- On page load:
  - Read the value and set checkbox accordingly.
- On toggle:
  - Update stored value.
- Explicitly avoid storing password. Do not store email unless separately approved.

## 5) Work Breakdown Structure (WBS)
| Task ID | Task | Owner | Notes |
|---|---|---|---|
| T1 | Confirm current login page file/path and baseline UI | Dev | Expect `login.html` |
| T2 | Add “Remember me” helper hint (static text) | Dev | Minimal markup + Tailwind classes |
| T3 | Add `autocomplete` attributes to email/password fields | Dev | As per AC |
| T4 (optional) | Implement `localStorage` persistence for checkbox state | Dev | No secrets stored |
| T5 | Update docs-only artifacts (this plan + test plan) | PM/Dev | Kept in `docs/` |
| T6 | Peer review | TL/Dev | DoD requires peer approval |

## 6) Milestones / Estimates (rough)
- M1: Update markup for hint + autocomplete (0.5 day)
- M2: Optional localStorage persistence (0.5 day)
- M3: Review + adjustments (0.25 day)

## 7) Risks & Mitigations
- **Risk:** Ambiguity on whether the app should have routing `/login` or just static HTML.
  - **Mitigation:** Keep changes within existing `login.html` for this story.
- **Risk:** Copy/design mismatch without Figma.
  - **Mitigation:** Use minimal helper text consistent with current typography.
- **Risk:** Storing sensitive data.
  - **Mitigation:** Never store password; store checkbox boolean only.

## 8) Communication Plan
- Stakeholders: PM, TL, QA.
- Cadence: single async review on PR; follow-up comment for any scope adjustments.

## 9) Rollout / Rollback
- Rollout: merge docs-only PR; subsequent implementation PR can follow same branch naming convention.
- Rollback: revert the docs commit if needed (no runtime impact).

## 10) Definition of Done (DoD) checklist
- [ ] Peer reviewed and approved.
- [ ] Planned tests defined (see test plan doc).
- [ ] No secrets stored client-side.
- [ ] Changes are minimal and traceable to AC.

## 11) Traceability (AC ↔ Tasks)
| Acceptance Criteria | Implementation Tasks |
|---|---|
| AC1: Show “Remember me” hint | T2 |
| AC2: Add autocomplete attributes | T3 |
| AC3: Optional persistence placeholder | T4 |
