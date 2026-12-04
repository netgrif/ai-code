# Role and permission scenarios

Read this when the process has role permissions (roles on transitions or data
fields) or user-bound fields, or when who may see a case matters (R6 in
`generate-process`). It extends Stage 2 of `test-process`: the same approval,
redeploy rules and report, but every step runs as the user who is supposed to do
it. It tests the process, not the engine-mcp mechanism itself.

## What the engine MCP enforces (NAE 7.1.1)

Tested on the starter stack on 2026-12-04 with
`netgrif/application-engine-with-mcp:7.1.1` as rebuilt that day. An older pull
of the same tag does not check permissions at all (a user without the role
executed a task of another role); if a denial you expect does not come, run
`docker compose pull engine` and recreate the engine.

With an impersonation token the engine MCP checks the call with the engine's
own authorization, the same as the REST API:

- `assign_task`, `execute_task` (assign, set data, finish), `finish_task`,
  `cancel_task`, `set_data_at_task`: the user needs the task permission of one
  of their roles (`set_data_at_task` alone was not run in the test; the module
  checks it the same way).
- `list_tasks_of_case` returns only the tasks the user may see; `get_task` of
  any other task is refused.
- `create_case` needs a role with the create permission on the process,
  `delete_case` one with the delete permission.
- `deploy_process` (also with `replaceExisting`) and `delete_process` need an
  admin user.
- A refusal is a tool error `User '<username>' is not allowed to <action> ...`.
- `get_case` was allowed to every logged-in user for a process without
  case-level role permissions.

## How impersonation works

- **Prerequisite:** the engine mints tokens only with the Spring profile
  `local` (or `test`) and `netgrif.engine.mcp.impersonation.enabled=true`.
  Both are set for the `engine` service in `docker-compose.yaml`. Without
  them `create_user` returns no token and every call runs as system.
- **Minting:** `create_user(...)` returns the new `User`. Its impersonation
  token is in the response at `attributes["MCP_IMPERSONATION_TOKEN"]` (an
  attribute object; the token is its `value`). Reuse that exact string for
  every call as that user.
- **Applying:** these tools take `impersonationToken`: `whoami`, `create_case`,
  `delete_case`, `deploy_process`, `delete_process`, `assign_task`,
  `cancel_task`, `finish_task`, `execute_task`, `set_data_at_task`, `get_case`,
  `get_task`, `list_tasks_of_case`. The engine evaluates the whole call as that
  user: author, view filtering, assign/set/finish rights, delete rights.
- **No token means system:** a call without the token runs as the system user
  with unlimited rights. Never draw a permission conclusion from a token-less
  call. Omit the token deliberately and only for admin-side work: deploying or
  replacing the process and the final cleanup.
- **Never take a token:** `create_user`, `delete_user`, `get_user`,
  `assign_role`, `get_process`, `list_processes`, `list_process_roles`,
  `list_global_roles`.
- **Roles:** the `roles` arguments are the `stringId` of the roles, as strings.
  `assign_role` rejects an `importId` (`Invalid composite ID format: <id>`).
  Read the ids with `list_process_roles(processIdentifier)`: it returns the
  local roles of the process and the global roles it declares. A global role
  declared in the XML as `<id>x</id>` has `importId` `global_x` and
  `processIdentifier` null. `list_global_roles` lists all global roles,
  including the built-in `default` and `anonymous` (`importId` without the
  `global_` prefix). `processRoles` in `get_user` shows what a user has. A new
  user already has the `default` role.
  `assign_role` is authoritative: the list replaces the user's whole set of
  roles, and an omitted id is removed, so include the roles the user must keep
  (for example the global `default`; check `get_user` first).
- **Role ids change when a process is replaced.** After every deploy read the
  local role ids again with `list_process_roles` and assign them again. Never
  reuse ids from before the redeploy.
- **Tokens are secrets.** Do not write them into files, the report or chat
  output. Name users instead.
- A tool error such as "Invalid or tampered token" or "Unknown impersonation
  user ..." is a result. Report it, do not work around it.

## Setup (as system, no token)

1. Deploy the process (see "Redeploying while iterating" in `SKILL.md`) and read
   the `stringId` of its roles with `list_process_roles` and of `default` with
   `list_global_roles`.
2. Create one test user per role to test, plus one user without roles. Check the
   `create_user` schema for its parameters and give every test user a
   recognizable name prefix with a run suffix (`mcptest_<run>_clerk`), so cleanup can tell them from real users. A
   username cannot be reused after `delete_user`: its group stays and
   `create_user` fails with `Group with identifier [...] already exists`.
3. `assign_role` per user with the ids from step 1. Check the result with
   `get_user`.
4. `whoami` with each user's token: it must return exactly that user. If not,
   stop and report: every later result would be worthless.

## Expected matrix first

Before running anything, derive from the process XML who may do what, and write
a matrix: user (role) × action → expected outcome. Actions are: see the case,
see the task, assign, set data, finish, cancel, delete. If the XML does not
decide an outcome, ask the user instead of guessing.

## Scenarios

Cover the ones that apply to the process:

1. **View enforcement.** `list_tasks_of_case`, `get_task` and `get_case` as a
   role-holder, a non-holder and an unrelated user. Distinguish "empty or
   filtered" from "error" and report which one it was.
2. **Operation rights.** Assign, set data, finish and cancel a task as the right
   role (must work) and the wrong role (must fail with `is not allowed to`;
   note where in the flow it is refused). Also `execute_task` end to end as
   both.
3. **Role changes mid-case.** Grant a role with `assign_role`, rerun a
   previously denied action (must now work), revoke the role, rerun (must fail
   again).
4. **Author attribution.** `create_case` as user X, then `get_case` as X shows X
   as the author.
5. **Per-user cases.** Where each user has their own case, user A must not see
   user B's case.
6. **Destructive rights.** `delete_case` as a user without the right (must
   fail), only if the process or requirement cares. Run `delete_process` as a
   non-admin last, and only if it matters: if it unexpectedly succeeds, the
   process under test is gone and must be redeployed.

## While running

- Every step uses the token of the user who is supposed to do it. A step without
  a token is system and proves nothing about permissions.
- A divergent result is the finding. Report the exact tool output: error text,
  filtered versus empty, author and user names. Never retry and adjust until the
  result matches the expectation.
- Label each outcome: process permission behavior, schema or validation error, or
  suspected engine or MCP defect.
- A mismatch with the matrix is either a process bug (fix the XML, validate,
  replace the deployed process, run a new scenario) or an engine defect (report
  it).

## Cleanup (after every scenario, also after a failed one)

1. Delete the cases you created, including cases that actions created in other
   processes, with `delete_case` and no token. A replaced process already took
   its cases with it.
2. `create_user` also creates an `Import filters <first> <last>` and an
   `Export filters <first> <last>` case for every user (titled with the user's
   first and last name), and `delete_user` leaves them. Find them in
   Elasticsearch (`http://localhost:9200`, `processIdentifier` `import_filters`
   / `export_filters` and that title) and delete them with `delete_case` too.
3. Delete the test users with `delete_user`.
4. A deleted case can stay in Elasticsearch as a ghost document (case and its
   tasks). Report any you see; they are only search results, the case is gone.

Never delete anything you did not create. The deployed processes and the menu
stay. Report what you deleted and anything you could not find or delete.

## Admin roles (last step of the implementation)

The `admin` account does not get the roles of processes automatically. Once,
after the last deploy and the last scenario (not after every replacement), do
the "Admin roles" steps from `AGENTS.md`: collect the `stringId` of the roles of
all deployed processes and of their global roles; change nothing if
`admin` already has all of them, otherwise `assign_role` with the union of its
existing roles and these. This step needs no approval and is not part of the
scenario presented for approval. A replaced process has new local role ids, so a
replacement counts as a change. Report whether the roles were assigned or left
unchanged.

## Report

Add to the `test-process` report: the scenario matrix (user × action → expected /
observed / verdict), the outcome label of every deviation, and the cleanup
result.
