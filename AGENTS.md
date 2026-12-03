# AGENTS.md

This repository is a **template for applications on the Netgrif Platform (NAE)**.
It is not a code project: the application logic lives in **Petriflow processes**
that run on the Netgrif Application Engine, and the user interface is the
standard Netgrif frontend, which runs as a container. This repository has no
frontend sources.
Reply in the language the user writes in.

## Repository layout

| Path                       | Purpose                                                                                                                      |
|----------------------------|------------------------------------------------------------------------------------------------------------------------------|
| `docker-compose.yaml`      | Local stack: `engine` (:8080), `frontend` (:4200), `builder` (:4300), `petriflow-mcp` (:3000), MongoDB, Elasticsearch, Redis |
| `nae/engine/modules/`      | Built modules, unzipped here, loaded by NAE at start. Output only, never sources                                             |
| `nae/engine/logs/`         | NAE logs (mounted from the container), including `nae.log`                                                                   |
| `nae/engine/storage/`      | NAE storage (mounted from the container)                                                                                     |
| `nae/engine/certificates/` | JWT key pair, created once by the `init` job on the first start. Secret, git-ignored, never read into reports or copied      |
| `processes/<app_name>/`    | One folder per application: Petriflow process XMLs and a `README.md`. Shared live with the builder (read-write)              |
| `modules/<artifactId>/`    | Java/Spring module sources, one Maven project per module                                                                     |
| `.agents/skills/`          | Task playbooks for agents (see below)                                                                                        |
| `.mcp.json`                | MCP servers: `petriflow-mcp` (local docker) and `engine-mcp` (needs running NAE)                                             |
| `.env.example`             | Optional settings (`PUID`, `PGID` for the builder); a real `.env` is git-ignored                                             |

## How to implement a requirement

Choose the first option that works. Move down only when the one above cannot do it:

1. **Petriflow process** (data, transitions, roles, actions, forms). Default for all
   app logic. The application menu is also a process (`generate-menu-import`).
2. **Module**, only if the logic cannot be a process or action (a whole service,
   e.g. OCR). Use the `write-module` skill.

Explain to the user why you moved down a level before doing it.

Do not create or change frontend code. If a requirement needs a user interface
that forms in processes and the menu cannot provide, tell the user instead of
working around it.

## Skills

Load the matching skill before the task:

- `generate-process`: create or change a Petriflow process.
- `generate-action`: write Groovy action code inside a process.
- `generate-menu-import`: menu import process (menu items, folders, views).
- `generate-dashboard-items`: dashboard import process (dashboard items and the dashboard that lists them).
- `test-process`: validate a process and run it on the local NAE.
- `write-module`: custom NAE module (Java/Spring).

For any design or change of Petriflow processes, load `generate-process` first,
before brainstorming or any planning skill. Its architecture steps decide which
processes exist; a design document or plan is written from that architecture,
not the other way round.

Do not run IDE "reformat code" on files in `.agents/skills/`: it breaks the code blocks
inside the Markdown. Keep `name` equal to the folder name, and no `<` or `>` in
the frontmatter.

## MCP servers

- `petriflow-mcp` is the `petriflow-mcp` container of the compose stack, on
  `localhost:3000` (image 1.1.2). Use it to validate (`validate_process` with
  `app_name`, `validate_action`), to look up Petriflow versions, components and the
  Action API, and to generate an application manifest (`generate_app_manifest`).
  Never write Petriflow or Action API syntax from memory. Two separate versions:
  1.1.2 is the MCP server (image); the Petriflow language has its own version
  (e.g. 1.0.9), which you read from the MCP and pass to `validate_process`.
- `engine-mcp` works only while `engine` runs on `localhost:8080`.
  If it is not reachable, say so and stop. Do not fake results.

## Project setup

Prerequisites: Docker with Compose, and (only when developing modules) Java 21 and
Maven. **Warn the developer** that developing a module requires Java 21 and Maven installed; if they are missing, say so
and stop before module work.

1. Start the stack from the repository root: `docker compose up -d` (Docker Compose v2). It starts
   the engine, the frontend, the builder, the Petriflow MCP and the databases. A short
   `init` job runs first: it fixes the owner of `nae/engine/logs` and `storage` and, only if
   `nae/engine/certificates/private.der` is missing, generates the JWT key pair there. The frontend
   waits for a healthy engine.
2. Wait until NAE is healthy: `curl http://localhost:8080/manage/health` returns
   status `UP` (no authentication needed), or `docker compose ps` shows the
   services as healthy. If not, read `nae/engine/logs/nae.log`.
3. Open the frontend at http://localhost:4200 and log in as `admin`. Its
   password is set in `docker-compose.yaml`
   (`netgrif.engine.security.auth.admin-password`, a local dev default). The
   frontend is a single-page app: the browser calls the engine on
   `localhost:8080` directly. The builder, a visual editor of the files in `processes/`,
   is at http://localhost:4300.
4. Deploy the processes from `processes/`: with the `engine-mcp` MCP (`deploy_process`), or in the UI via the "more"
   icon (bottom left) →
   view **Workflow** → **+** → select the XML file → **Upload**.
   Then create a case to try the process.

## Rules

**Approval.** Anything that changes the local NAE or the machine needs user
approval first: deploying a process, creating a case, executing a task,
creating or deleting users, assigning roles, copying/removing a module, restarting or recreating containers. Read-only
calls (validate, list, get) don't. The one exception is the "Admin roles" step below. Never delete
Docker volumes or data.

**Credentials.** The `admin` password is a secret. Read it from
`docker-compose.yaml` only when needed, and never write it into other files,
commits or reports. The one exception is the hand-off message to the user (see
"Hand-off to the user"), where you give it as the login.

**Test users.** Role tests use disposable users that you create (with a
recognizable name prefix), their generated passwords and impersonation tokens
(see `test-process`). Never test with the `admin` user or existing users. Treat
passwords and tokens like the `admin` password: never write them into files,
commits, reports or chat output. After every test scenario delete the test
cases and users you created; deployed processes and the menu stay.

**Admin roles.** `admin` does not get the roles of deployed processes
automatically. Once at the end of an implementation (after the last deploy and
the last test scenario, not after every replacement of a process): read the
`stringId` of the roles of every deployed process of the application with
`list_process_roles` (it returns the local roles and the global roles the
process declares), then read `admin` with `get_user`. If `admin` already has all of them, change
nothing. Otherwise call `assign_role` with the union of its current roles and
the missing ones (`assign_role` replaces the whole set). This is the one role
assignment that needs no approval. Report whether the roles were assigned or
left unchanged. Details: `test-process`, `references/role-scenarios.md`.

**Processes.**

- An application is a folder `processes/<app_name>/` with process XMLs and a
  short `README.md` that includes a process map (Mermaid diagram). Applications
  only separate business logic; all deployed processes can reference each other.
- `app_name` and process names are snake_case. The process `id` is
  `<app_name>/<process_name>` (e.g. `hello_world/hello_world`), unique across
  the whole NAE deployment. The file is `processes/<app_name>/<process_name>.xml`.
- Use the latest Petriflow version from the Petriflow MCP unless pinned.
- Pass `app_name` to `validate_process` (parameter `appId` in Petriflow MCP 1.1.2); Petriflow MCP enforces
  that the root process id is `<app_name>/<processId>`.
- The user can edit the same files in the builder. Before you edit or deploy a
  process file, compare `git hash-object <file>` (first 8 characters) with the
  value you noted when you last read or wrote it in this session, or with the
  `Hash` column of the application `README.md` if you did not read it this
  session. Re-read only files that differ, keep the user's changes and never
  revert them. After your last write of a task, put the new hashes in the README.
- Every process change must pass `validate_process`. Do not hand-wave around errors.
- Actions are validated with `validate_action` (Petriflow MCP 1.1.2 or newer) before the
  process is validated. Actions are short, use Action API methods, one concern each. Never use Grape,
  meta-classes or other reflection. Longer or reusable code becomes a Petriflow
  function. Whole services become modules.

**NAE data folders.** `nae/engine/logs` and `nae/engine/storage` belong to the
engine container (owned by its user). Read logs from there, never write there.
`nae/engine/certificates` holds the JWT private key: it is created by the `init` job,
never edit, delete, print or copy its files, and never put them in commits or reports.

**Modules.**

- Sources in `modules/<artifactId>/`, built with `nae-module-maven-plugin`,
  ZIP unzipped into `nae/engine/modules/<artifactId>/`, then restart the
  engine (`docker compose restart engine` in the repository root).
- Actions call a module as `NaeModule.<group>.<serviceBeanName>.<method>(args)`. `petriflow-mcp` validates the process
  XML, not the module. Otherwise use standard Java and Spring practice.

**Git.**

- Never commit jars, zips, `target/`, logs, `.env`, or
  secrets. `.gitignore` already covers them; never use `git add -f`.
- Do not change image versions in `docker-compose.yaml` without asking. The
  engine and frontend images are released together, so they stay on one version.

## Hand-off to the user

When you finish building or changing processes (or the menu), end your last
message with a **Try it now** block. Write it in the user's language, in plain
words. The user may not be technical: no ports, logs or commands except the one
named below.

1. **Open the app:** open http://localhost:4200 in your browser.
2. **Sign in:** user `admin`, password = the value of
   `netgrif.engine.security.auth.admin-password` in `docker-compose.yaml`, which
   you read and write out. `admin` has every role of this application
   (assigned in the "Admin roles" step), so you can do every step, but you will
   not see role restrictions this way. This is the only message where
   you may write the password.
3. **Try it:** steps for this application with real names: which menu item to
   open, how to start a new case, which task is first and what to fill in, and
   what should happen. Describe only steps you checked in the process or in your
   live test.
4. **Change it:** tell me what to change, in plain words, or open the builder at
   http://localhost:4300 to see and edit the processes visually. Reload the
   builder after I change a process, and do not edit the same process in both
   places.

If the processes are not deployed, do not write step 3 as if they were. Say they
are not deployed yet and why. Offer: "ask me to deploy them", or "upload the
file in the **Workflow** view". If the app is not running, the one step is: start
Docker, then run `docker compose up -d` in the project folder.

## Testing and definition of done

A change is done only when the relevant checks pass and you have seen the output:

| Change           | Check                                                                                                             |
|------------------|-------------------------------------------------------------------------------------------------------------------|
| Process / action | `validate_process`, then a live scenario with the `test-process` skill                                            |
| Module           | `mvn -f modules/<artifactId>/pom.xml clean package`, deploy with approval, check NAE logs, call it from an action |

Report what was run and the results. If a check cannot run (NAE or MCP down),
say that instead of claiming success.
