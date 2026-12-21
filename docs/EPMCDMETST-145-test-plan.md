# EPMCDMETST-145 — Test Plan

**Jira:** https://jiraeu.epam.com/browse/EPMCDMETST-145

## 1) Testing Strategy (levels & scope)
### Test levels
- **Unit tests:**
  - Controller-level validation and small pure logic helpers (if any).
  - EF Core query composition via in-memory provider only where appropriate.
- **Integration tests (preferred):**
  - API endpoint tests hosted in-memory (TestServer/WebApplicationFactory) and EF Core against a disposable database (SQLite in-memory or containerized DB).
- **Regression / UAT (lightweight):**
  - Manual endpoint verification checklist to confirm parity vs previous behavior.

### Test types
- Functional (happy path)
- Negative (invalid input, not found)
- Boundary (empty results, max lengths where known)

### Environments & data
- **Local/CI:** integration test DB (SQLite in-memory or equivalent).
- **Staging (optional):** smoke tests against deployed environment if available.

## 2) Entry / Exit Criteria
### Entry
- Code compiles.
- Controller routes are defined.
- EF Core DbContext is configured for test execution.

### Exit
- All test cases mapped to AC pass.
- No P0/P1 regressions in existing controller behavior.

## 3) Test Cases (executable checklist)
> Note: The exact endpoint list depends on `NotificationController` discovery (T1). Replace placeholders with concrete routes once identified.

### TC-1 — Build/compile verification
- **Steps:** Build solution and ensure `NotificationController` compiles under ASP.NET Core.
- **Expected:** No compilation/runtime startup errors.
- **Maps to:** AC-1

### TC-2 — Endpoint routing & action invocation (smoke)
- **Steps:** For each endpoint in `NotificationController`, send a minimal valid request.
- **Expected:** Route matches and controller action executes; response code aligns with prior behavior.
- **Maps to:** AC-1, AC-3

### TC-3 — Data read path uses EF Core
- **Steps:** Seed test DB with known notification records. Call GET/list endpoints.
- **Expected:** Response reflects seeded data; EF Core queries execute successfully.
- **Maps to:** AC-2

### TC-4 — Data write path uses EF Core
- **Steps:** Call create/update endpoints with valid payload; verify persisted state via DbContext query.
- **Expected:** `SaveChangesAsync` persists; subsequent GET returns updated data.
- **Maps to:** AC-2, AC-3

### TC-5 — Not found / empty results
- **Steps:** Query for non-existent IDs; query filters that return empty set.
- **Expected:** Proper 404/empty response (as per existing behavior).
- **Maps to:** AC-3

### TC-6 — Invalid model / validation
- **Steps:** Send invalid payloads (missing required fields, invalid formats).
- **Expected:** 400 + validation details consistent with ASP.NET Core conventions or previously documented behavior.
- **Maps to:** AC-1, AC-3

### TC-7 — Serialization parity checks
- **Steps:** Compare key responses (before vs after) for property casing, null handling, date formats.
- **Expected:** No unintended response contract changes.
- **Maps to:** AC-3

## 4) Traceability (AC → Tests)
| Acceptance Criteria | Test Cases |
|---|---|
| AC-1 | TC-1, TC-2, TC-6 |
| AC-2 | TC-3, TC-4 |
| AC-3 | TC-2, TC-4, TC-5, TC-6, TC-7 |

## 5) Reporting
- Record automated test results in CI (where configured).
- Record manual regression checklist outcomes in the Jira ticket comments or attached test evidence.
