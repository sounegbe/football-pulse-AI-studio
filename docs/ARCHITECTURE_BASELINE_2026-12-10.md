# Football Pulse AI Studio — Architecture Baseline

**Review date:** 2026-12-10  
**Repository:** `sounegbe/football-pulse-AI-studio`  
**Reviewed branch:** `master` baseline commit `a9d349b7c96a262230a962943dbf8bc87b551f14`  
**Purpose:** Record the verified starting point for the production-readiness roadmap. This is an engineering baseline, not a production-readiness approval.

## Existing capabilities identified

- FastAPI application and creator workspace for desktop/mobile.
- User registration, login and server-side sessions.
- Projects, drafts, revisions and project assets.
- Research sources, claims, claim-evidence links, reviews and source events.
- Generation jobs with cancellation/retry behavior and usage/cost records.
- OpenAI and Gemini provider adapters.
- SQLite database with migrations; local filesystem asset storage.
- Python, JavaScript and real HTTP/restart test suites.
- Individual saved-draft PDF export.

## Important limitations

| Area | Baseline finding | Status |
|---|---|---|
| Tenant model | Project ownership is user-based; tenant membership and tenant-scoped roles are not implemented. | Not implemented |
| Database | SQLite is the current application database; production PostgreSQL migration is outstanding. | Not implemented |
| Asset storage | Local filesystem storage; shared durable object storage is outstanding. | Not implemented |
| Research workflow | Manual project-scoped research APIs exist; immutable asynchronous research requests/runs are outstanding. | Not implemented |
| Evidence verification | Evidence and review history exist; the richer assessment/source-version model is outstanding. | Partial |
| Workers | Generation worker runs in the FastAPI process; durable independent workers, leases, heartbeats and checkpoint recovery are outstanding. | Partial |
| Provider fallback | Both provider adapters exist, but configuration selects one provider; an authorization-aware fallback coordinator is outstanding. | Not implemented |
| Data lifecycle | Individual draft PDF export exists; tenant-wide export, deletion and retention workflows are outstanding. | Partial |
| CI | No workflow existed on the baseline branch. | Added on cleanup branch |
| Production operations | Current demo is disposable; production staging, monitoring, backups and rollback are outstanding. | Not implemented |

## Repository hygiene change

The baseline tree contained 2,320 tracked entries under `venv/`, despite ignore rules already covering `venv/` and `.venv/`. A cleanup branch removes the committed virtual environment without rewriting history. The local environment must be recreated as `.venv/` from the documented requirements before pulling the cleanup.

## Fresh automated verification

On cleanup branch commit `67f493c9d66eef21addfcfbf9ef2a2c5eecb22e7`, GitHub Actions completed successfully:

- Python unit test suite — passed.
- Real HTTP and restart smoke test — passed.
- Frontend JavaScript test suite — passed.
- Production CSS build and generated-CSS cleanliness check — passed.

These results verify the tests executed by CI on that commit. They do not verify untested production conditions, multi-tenant isolation, PostgreSQL, independent workers, production storage, or deployment recovery.

## Next engineering sequence

1. Finish repository hygiene and establish required CI checks.
2. Add tenant/membership/role foundation and database-enforced tenant relationships.
3. Add security event auditing, request correlation and layered rate limits.
4. Extend immutable source versions and claim assessments.
5. Add versioned asynchronous research requests and runs.
6. Add durable independent workers with leases, checkpoints and recovery.
7. Add authorized provider fallback and tenant spend controls.
8. Migrate production persistence to PostgreSQL and object storage.
9. Complete operational, security, backup/restore and failure testing.
10. Conduct controlled release acceptance before any production launch.

## Explicit non-claims

- Historical test counts in older documentation are not treated as current results.
- AI generation or publishing is not represented as production-ready merely because provider adapters or UI elements exist.
- No production security, scale, backup/restore or tenant-isolation sign-off is granted by this baseline.
