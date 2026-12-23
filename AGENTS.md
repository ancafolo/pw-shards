# AGENTS.md — Allure TestOps project `anca_pw`

This repo's tests are managed in Allure TestOps through the `allure-testops-mcp` server.
Read this file before calling any `testops_*` tool.

## Project

- Project: **anca_pw** — ID **5525**, abbreviation **AN**. Pass `projectId: 5525` whenever the tool accepts it.
- Automated tests: Playwright (JS), e.g. `poco/poco.spec.js`. Results reach TestOps from CI uploads (launch names like `test/poco: anca-pw - #97`).
- Integrations (IDs for issue lookups):
  - Jira Software Cloud `qametasoftware.atlassian.net` — integration **747**
  - GitHub `api.github.com` — integration **233**
  - Jenkins `jenkins.qameta.in` — integration **2**

## Codex connection

- Use the `allure-testops-mcp` server configured in `~/.codex/config.toml` under `[mcp_servers.allure-testops-mcp]`. The server URL is the TestOps instance URL followed by `/api/mcp`.
- For direct HTTP access, use `env_http_headers = { "Authorization" = "ALLURE_TESTOPS_AUTH" }`. The variable must be available to Codex at startup and contain the full header value (`Api-Token <token>`). Never print it.
- On the first TestOps request in a session, call `testops_get_project` for ID `5525` and confirm the returned project is `anca_pw`. If the server is unavailable, authentication fails, or the project does not match, stop TestOps work and report the problem without exposing credentials.
- Restrict all TestOps operations to project `5525`. For tools that accept only a resource ID, verify the resource belongs to this project using a project-scoped lookup or a previously verified parent. If ownership is unclear, stop and ask for a project-scoped reference. Never search other projects.

## Test case conventions

Follow the existing cases. When unsure, find 2–3 similar cases first (`testops_find_testcases`) and copy their structure.

### Name
- Short, behaviour-focused sentence: `Account locks after 5 failed attempts`, `Expired reset link is rejected`.
- No prefixes like `TC-`, `Verify that…`, `Test …`.

### Custom fields (fill all that apply)
| Field | Meaning | Existing values (examples) |
|---|---|---|
| Epic | Business area | `Purchasing`, `User account` |
| Feature | Functional area | `checkout`, `authentication` |
| Story | User story | `Login`, `Password reset`, `Two-factor authentication`, `Account lockout`, `Logout`, `Place an order`, `Pay by credit card` |
| Microservice | Owning service | `auth`, `payment`, `cart`, `product` |
| layer | Technical layer | `web`, `integration` |
| Component, Browser | Only when relevant | — |
| Suite | Set by automation (spec file). **Do not set on manual cases.** | `poco/poco.spec.js` |

- Reuse existing values (exact spelling and case). Do not invent a new Epic, Feature or Microservice; ask the user instead.
- Check the current list with `testops_get_project` (`expand: ["custom_fields"]`) and existing values with `testops_find_testcases`.

### Test layer
One of: `Unit Tests`, `Integration Tests`, `API Tests`, `UI Tests`, `E2E Tests`, `Mobile Tests`, `UX Tests`, `LoadTests`.
Manual end-to-end flows use `E2E Tests`.

### Tags
- Manual cases: always `manual`, plus `e2e` or `smoke`.
- `smoke` only for the critical-path happy flows (e.g. valid login).
- Automated cases: `e2e`; tags come from code, not from MCP.

### Scenario
- One action per step; put the check in the step's expected result.
- Use a shared step for repeated setup (login, add to cart). Search `testops_find_sharedsteps` before creating a new one.
- Preconditions go in the precondition field, not in step 1.
- `testops_update_testcase` **replaces** a supplied list or scenario: always send the full list/scenario, not only the changed part.

### Workflow status (Default Manual)
`Draft` → `Review` → `Active` → `Outdated`
- New cases created by the agent: **always `Draft`**.
- Never set `Active` or `Outdated`. A human reviews and promotes.

### Links
- Link the Jira issue the case comes from (integration 747). Read it first with `testops_get_issue_details`.

## Workflows

### 1. Jira story → manual test cases
1. `testops_get_issue_details` for the key.
2. `testops_find_testcases` (`issue = "KEY"` or by Story) to avoid duplicates.
3. Propose the list of cases (names + one line each) and **wait for the user's OK**.
4. Create them with `testops_create_testcase` (status `Draft`, fields and tags as above, Jira link).
5. Report the new Allure IDs.

### 2. Manual case → Playwright automation
1. Find candidates: `automation = false and status = "Active"`.
2. Read the case with `expand: ["scenario", "custom_fields", "tags"]`.
3. Write the Playwright test, mirroring the steps with `test.step`.
4. **Link it to the existing case — never create a duplicate**: add `@allure.id:<ID>` to the test title, e.g.
   `test('Account locks after 5 failed attempts @allure.id:85420', async ({ page }) => { … })`
5. Add the same Epic/Feature/Story labels in code.
6. After CI uploads and the launch is closed, confirm the case is now automated (`id = <ID>`, check `automated: true`).

### 3. Launch triage
1. `testops_find_launches` — identify the launch by name/tag/branch/commit, not by name alone.
2. `testops_get_launch_progress` — wait until processing is finished.
3. `testops_find_testresults` with `launchId` (never project-wide; it is slow).
4. Summarise failures by Feature/Microservice.
5. Mute (`testops_create_mute`) or close (`testops_close_launch`) **only after the user confirms**. Always check progress before closing.

### 4. Coverage
- Requirements or API trees: `testops_create_coverage` / `testops_create_coverage_from_file` (OpenAPI JSON).
- On a launch: `testops_calculate_launch_coverage` (async) → `testops_get_launch_coverages` → `testops_find_launch_coverage_nodes` for gaps.

## What MCP cannot do here
- Create or start launches, or manage test plans. Runs start in CI (Jenkins/GitHub) and results are uploaded with allurectl.
- Set automated-case metadata from MCP. For automated cases, the code is the source of truth.

## Safety rules
- Ask before any write that affects more than 5 test cases, and before delete, mute, close launch, or `testops_synchronize_coverage` (it replaces the whole tree).
- Deleting moves a case to trash; restore with `testops_restore_testcase` if needed.
- Never put API tokens in this repo. Codex uses `ALLURE_TESTOPS_AUTH` as described above. Clients using `.mcp.json` continue to use `TESTOPS_TOKEN`.
- AQL: double-quoted strings, Unix-ms dates, no `now()`/`currentUser()`.
