# EPMCDMETST-145 — Implementation Plan

**Jira:** https://jiraeu.epam.com/browse/EPMCDMETST-145

## 1) Overview
### Objective
Migrate `Ollert/Api/NotificationController.cs` from legacy ASP.NET MVC/Web API patterns to **ASP.NET Core MVC** and refactor its persistence layer to **Entity Framework Core**, while preserving existing behavior.

### Problem statement / user impact
The current `NotificationController` uses legacy namespaces/APIs and non‑EF data access. This blocks modernization and limits maintainability and compatibility with ASP.NET Core.

### In-scope goals
- Update controller namespaces and base types to ASP.NET Core MVC equivalents.
- Refactor controller methods/signatures to compile and behave correctly under ASP.NET Core MVC.
- Replace data access logic with EF Core (DbContext, DbSet, async queries where appropriate).
- Maintain existing functional behavior.

### Explicit non-goals
- Redesign of the notification domain model.
- Breaking API contract changes (routes, payloads) unless required for ASP.NET Core compatibility and agreed.
- New features or behavior changes unrelated to the migration.

### Acceptance Criteria (from Jira, normalized)
- **AC-1:** `NotificationController` is fully functional with ASP.NET Core MVC.
- **AC-2:** All data access in `NotificationController` is performed via Entity Framework Core.
- **AC-3:** All existing functionalities work as expected after migration (no regressions).

### Success criteria
- Builds successfully on the target branch with no compilation errors related to the controller migration. *(AC-1)*
- All controller endpoints operate correctly using EF Core backed data access. *(AC-1, AC-2)*
- Regression tests (or equivalent verification) confirm parity vs previous behavior. *(AC-3)*

## 2) Assumptions & Dependencies
### Assumptions
- The repository contains (or will contain) an ASP.NET Core project structure and EF Core is an accepted persistence approach for the solution.
- Existing route patterns and payloads should remain stable.

### Dependencies
- Availability of an EF Core `DbContext` (existing or to be introduced) that models the notification tables/entities.
- Connection string/environment configuration for local/dev execution.

## 3) Proposed Approach / Architecture (high-level)
1. **Controller migration:**
   - Replace `System.Web.Mvc` / legacy Web API namespaces with `Microsoft.AspNetCore.Mvc`.
   - Update action result types (`IActionResult`, `ActionResult<T>`) and attributes (`[ApiController]`, `[Route]`, `[HttpGet]`, etc.) as needed.
   - Update binding and validation patterns (e.g., `[FromBody]`, `ModelState` handling).

2. **EF Core refactor:**
   - Introduce or reuse a `DbContext` (e.g., `AppDbContext`) injected via DI.
   - Convert data access to EF Core queries (`_db.Notifications...`) and persist changes with `SaveChangesAsync()`.
   - Ensure transactional consistency if multiple writes are performed.

3. **Behavior parity:**
   - Preserve routes, response codes, and response shape.
   - Preserve any filtering/sorting/paging semantics.

## 4) Work Breakdown Structure (WBS)
> Suggested owners: **Dev**, **QA**, **TL/Reviewer**.

### T1 — Repository discovery & baseline
- Identify current `NotificationController` endpoints, routes, and dependencies.
- Identify current data access mechanism and schema mapping.
- Capture “before” behavior notes (inputs/outputs, status codes).
- **Owner:** Dev/TL

### T2 — ASP.NET Core MVC migration
- Update namespaces and controller base class.
- Update routing and HTTP method attributes.
- Update model binding and validation patterns.
- Ensure compilation under ASP.NET Core.
- **Owner:** Dev

### T3 — EF Core data access implementation
- Identify/create EF Core entities for notifications (if missing).
- Identify/create EF Core `DbContext` and DI registration.
- Replace all reads/writes in controller with EF Core queries/commands.
- Prefer async APIs (`ToListAsync`, `FirstOrDefaultAsync`, `SaveChangesAsync`) where reasonable.
- **Owner:** Dev

### T4 — Regression verification & fixes
- Verify all endpoints behave as before (manual and automated where possible).
- Fix discrepancies (serialization differences, null handling, status codes).
- **Owner:** Dev + QA

### T5 — Documentation & handoff
- Document endpoint list and any intentional changes.
- Note how to run locally (connection string, migrations).
- **Owner:** Dev

## 5) Milestones & Rough Estimates
- **M1 (Discovery):** 0.5–1 day *(T1)*
- **M2 (Controller migration):** 1–2 days *(T2)*
- **M3 (EF Core refactor):** 1–3 days *(T3)*
- **M4 (Testing/regression):** 1–2 days *(T4)*

## 6) Risks & Mitigations
- **Risk:** API behavior changes due to ASP.NET Core default JSON serialization differences.
  - **Mitigation:** Compare response payloads; align serializer settings if needed.
- **Risk:** Missing/incorrect EF Core mappings.
  - **Mitigation:** Validate entity configuration; add integration tests against a test DB.
- **Risk:** Hidden coupling to legacy HTTP context APIs.
  - **Mitigation:** Replace with ASP.NET Core equivalents via `HttpContext` and DI.

## 7) Environments / Release Constraints
- **Environments:** dev / stage / prod (assumed; confirm if different).
- **Constraints:** No special release constraints were provided in the Jira ticket.

## 8) Rollout / Rollback
- **Rollout:** Standard deploy with migrated controller and EF Core access.
- **Rollback:** Revert the commit(s) for controller migration and EF Core refactor; redeploy prior build.

## 9) Definition of Done (DoD)
- Code compiles on CI.
- All AC met and verified.
- Tests added/updated and passing.
- No unintended API contract breaks.
- PR reviewed and approved.

## 10) Traceability (AC → Tasks)
| Acceptance Criteria | Implementation Tasks |
|---|---|
| AC-1 | T1, T2, T4 |
| AC-2 | T1, T3, T4 |
| AC-3 | T1, T4, T5 |
