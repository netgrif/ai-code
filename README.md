# Describe a business process. Your AI assistant turns it into a running app where people, systems and AI agents work together.

**Netgrif AI Code** is the whole [Netgrif](https://netgrif.com) platform on your machine, prepared for any AI coding
assistant. You describe what the business needs; the assistant generates a complete Netgrif application in
[Petriflow](https://petriflow.org/#/) (workflow, data, forms, roles, actions and the menu), checks it and runs it.
Login, the portal, task lists and the database are already there. If you need more, extend it with your own Java
modules, or with your own frontend in TypeScript and HTML through the
[frontend starter](https://github.com/netgrif/nae-frontend-application-starter).

Netgrif orchestrates the process: each step is done by a person, an existing system or an AI agent, and a person
always has the last word. Whatever an agent cannot solve goes to a person.
[Watch: AI agents inside real processes](https://www.youtube.com/watch?v=Msmqxwey94g)

**All you need is [Docker](https://www.docker.com/products/docker-desktop/) and any AI coding assistant.** Everything
else runs in containers: no Java, Node or database to install. Only if you write your own Java modules
you need Java 21 and Maven 3+.

[![A Word brief goes to any AI coding assistant, it builds the onboarding app with roles, forms and demo users, HR, the manager and IT work in it at localhost:4200, and the next prototype is one sentence away](docs/media/demo.gif)](https://youtu.be/LpdUfdaEqT4)

<sub>HR's Word document goes to the AI assistant as it is. A few minutes later HR raises a request, the manager approves
it and IT ticks off the accounts. A change is one sentence, and the same files go to your server.
[Watch the narrated walkthrough on YouTube](https://youtu.be/LpdUfdaEqT4)</sub>

## Get started

**1. Make it your own.** This repository is a template. Click **Use this template → Create a new repository** at the
top of this page and name it after your application, for example `onboarding-app`.

**2. Start Netgrif.** Clone your new repository, start Docker and run:

```bash
git clone https://github.com/<your-account>/<your-app>.git
cd <your-app>
docker compose up -d
```

The first start downloads the images (the engine, the frontend, the databases) and takes a few minutes; later starts
take seconds. Netgrif runs at **http://localhost:4200** once `curl http://localhost:8080/manage/health` returns `UP`.
Log in as
`admin`; its password is set in [`docker-compose.yaml`](docker-compose.yaml)
(`netgrif.engine.security.auth.admin-password`). Change it there before you share the machine with anyone.

**3. Describe what the business needs.** Open the folder in any AI coding assistant: Claude Code, Codex, Cursor,
GitHub Copilot, Gemini CLI or any other. There is nothing to configure. Hand it a Word document, an e-mail or a diagram
you
already have, or tell it the way you would tell a colleague:

> We need an app for **[your process]**. **[Who]** starts it and fills in **[what]**.
> **[Who]** approves it, and if they send it back, **[what happens]**. After approval
> **[who]** does **[what]**. Everyone should see where each request is stuck.
> Build it on this platform and prove it runs in the engine before you tell me it is done.

The assistant writes the application into `processes/<app_name>/`, validates it, shows you the plan and deploys it
after your yes. Then it tells you where to sign in.

**4. Use it, update it if needed.** Work in the app and ask for changes in plain words. Each change is a new version;
running cases keep theirs. The last prototype is the app. You can also open and edit the processes visually in the
**builder** at **http://localhost:4300**. It edits the same files in `processes/`, so reload it after the assistant has
changed a process, and do not edit one process in both places at once.

**5. Deploy it to your server.** The application is the set of files in `processes/<app_name>/`. Deploy them to your
company's Netgrif portal: upload them in its **Workflow** view, or let the assistant deploy them after your yes.
Production use needs a commercial licence: see [Licence and production use](#licence-and-production-use).

## What it is good for

Netgrif is the tool for **orchestrating people, systems and AI agents in one process, with a human in the loop**:
who does what, in which order, with which data, and where each thing stands right now. In a large company, a small
team, a school, a municipality, a club or a one-off event alike.

**A good fit:** any process where people, steps, decisions and documents meet, inside an organisation or open to its
customers, members and partners:

- **Orchestration** of people, existing systems and AI agents into one process and one task list. An agent step is a
  task whose action sends the case data to a language model and writes the answer back; a person confirms the result
  or takes the case over.
- **Requests and approvals**, where someone asks, someone decides and everyone sees the state: leave, purchases,
  expenses, access rights
- **Case handling**, where a case moves through several people or teams until it is resolved: complaints, claims,
  incidents
- **Forms with a back office**, where a customer, citizen or member fills in a form and staff process it:
  applications, registrations, orders
- **Records and registers** of anything you need to manage over time: assets, equipment, vehicles, members,
  suppliers, inspections and their renewals

<details>
<summary><strong>More examples</strong></summary>

- **Contracts and documents**, from intake and review to signature and archive
- **Service desks and ticketing**, with queues, deadlines and escalation
- **Onboarding and offboarding**, where HR, managers and IT each tick off their part
- **Projects, events and recurring work**, from a team's checklist to the preparation of a conference or a season of a
  sports club

</details>

Anything that is today a spreadsheet, an e-mail thread or a shared folder with rules nobody wrote down is a candidate.

**Customer-facing too:** eForms put the same process in front of your customers, citizens or members, in their own
branding, with no account needed. SSE, the largest energy supplier in Central Slovakia, runs online contracting for its
customers on Netgrif.

**Your own screens:** where the screen itself matters, build your own frontend in TypeScript and HTML on the platform's
REST API with the [frontend starter](https://github.com/netgrif/nae-frontend-application-starter).

**Not what it is for:** games, marketing websites, real-time analytics or streaming data.

## What it is made of

| Part                                                                 | What it does                                                                                                              | Where                                                                                    |
|----------------------------------------------------------------------|---------------------------------------------------------------------------------------------------------------------------|------------------------------------------------------------------------------------------|
| **Application Engine** (`netgrif/application-engine-with-mcp:7.1.1`) | The backend: interprets Petriflow, REST API, and the engine MCP the assistant deploys and tests with, at `localhost:8080` | [`docker-compose.yaml`](docker-compose.yaml)                                             |
| **Frontend** (`netgrif/application-engine-frontend:7.1.1`)           | The portal your users work in, at `localhost:4200`                                                                        | [`docker-compose.yaml`](docker-compose.yaml)                                             |
| **Builder** (`netgrif/application-builder:2.1.1-local`)              | A visual editor for the process files in `processes/`, at `localhost:4300`                                                | [`docker-compose.yaml`](docker-compose.yaml)                                             |
| **Petriflow MCP** (`netgrif/petriflow-mcp:1.1.2`)                    | Petriflow knowledge and validation for the assistant, at `localhost:3000`                                                 | [`docker-compose.yaml`](docker-compose.yaml)                                             |
| **MongoDB, Elasticsearch, Redis**                                    | Data, search and cache                                                                                                    | [`docker-compose.yaml`](docker-compose.yaml)                                             |
| **Rules for the assistant**                                          | How to build, check and test a Netgrif application, and when to ask you                                                   | [`AGENTS.md`](AGENTS.md), [`.agents/skills/`](.agents/skills/), [`.mcp.json`](.mcp.json) |
| **Your application**                                                 | The Petriflow files the assistant writes, one folder per application (with a `hello_world` example)                       | [`processes/`](processes/README.md)                                                      |
| **Your modules** (optional)                                          | Java code the engine loads at start                                                                                       | [`modules/`](modules/README.md)                                                          |

More about the stack, ports and commands: [nae/README.md](nae/README.md).

### Versions and requirements

Everything below runs in containers from [`docker-compose.yaml`](docker-compose.yaml). Nothing is installed on your
machine or server: Java runs inside the engine image, the databases in their own images.

| Container           | Image                                       | Inside                                                                  | Port                         |
|---------------------|---------------------------------------------|-------------------------------------------------------------------------|------------------------------|
| `engine`            | `netgrif/application-engine-with-mcp:7.1.1` | Java 21 (Eclipse Temurin JRE), Spring Boot 4.1, Application Engine 7.1.1 | 8080                         |
| `frontend`          | `netgrif/application-engine-frontend:7.1.1` | The portal: Netgrif Components (Angular 17.3)                           | 4200                         |
| `builder`           | `netgrif/application-builder:2.1.1-local`   | The visual process editor (Angular 17.3)                                | 4300 (this machine only)     |
| `petriflow-mcp`     | `netgrif/petriflow-mcp:1.1.2`               | Petriflow knowledge and validation for the AI assistant                 | 3000                         |
| `nae-mongodb`       | `mongo:8.3.17`                              | MongoDB, single-node replica set `rs0`; limit 2 CPUs, 2 GB RAM          | 27017                        |
| `nae-elasticsearch` | `elasticsearch:9.5.7`                       | Elasticsearch, single node, security off; limit 1.5 CPUs, 1.5 GB RAM     | 9200, 9300                   |
| `nae-redis`         | `redis:8`                                   | Redis, cache and sessions                                               | 6379                         |
| `init`              | `alpine/openssl:3.5.9`                      | One-off job: owner of `logs` and `storage`, creates JWT keys once       | none                         |

**What you need:**

- **Docker** with Docker Compose v2 (Docker Desktop on Mac and Windows, Docker Engine on Linux), or Podman.
- **Memory and CPU:** at least 8 GB RAM and 4 CPUs for Docker. MongoDB and Elasticsearch alone may take up to 3.5 GB.
- **Disk:** about 1.7 GB of images to download on the first start, more once unpacked, plus your data and logs.
- **Network** on the first start, to pull the images from Docker Hub.

**On a server** (your company's Netgrif portal, a commercial licence for production):

- The same images run the same way. Change the admin password in `docker-compose.yaml` before the first start.
- The compose file publishes the database ports (27017, 9200, 9300, 6379) and the MCP port (3000) for local
  development. On a server, remove them or bind them to `127.0.0.1`, and put the portal behind HTTPS.
- The browser calls the engine at the address in `API_BASE_URL` of the `frontend` service (`http://localhost:8080/api`).
  On a server, set it to the public address of the engine.
- The engine runs with the Spring profile `local` and MCP impersonation on, so the assistant can test roles with
  test users. On a server, remove `spring.profiles.active` and `netgrif.engine.mcp.impersonation.enabled` from the
  `engine` service.
- On Linux hosts, Elasticsearch needs `vm.max_map_count` of at least 262144: `sudo sysctl -w vm.max_map_count=262144`.

### Folders and permissions

The stack needs Docker Compose v2 (`docker compose`, not `docker-compose`). The folders it shares with your machine:

- `processes/`: read and written by the builder. It must be owned by you, not by root.
- `nae/engine/logs/` and `nae/engine/storage/`: written by the engine, which runs as its own user. A short job
  (`init`) sets the owner when the stack starts. You can read the files, but deleting them needs elevated
  rights: `sudo rm -rf nae/engine/logs/* nae/engine/storage/*` with Docker, or
  `podman unshare rm -rf nae/engine/logs/* nae/engine/storage/*` with rootless Podman.
- `nae/engine/certificates/`: the key pair the engine uses to sign login tokens (JWT). The same `init` job creates it
  on the first start and never overwrites it, so you do not have to do anything. It stays on your machine and is
  not in git: never share or commit it. If you delete it, new keys are created on the next start and everyone has to
  log in again. Deleting needs the same elevated rights as above (`sudo rm -rf nae/engine/certificates/*`, or
  `podman unshare rm -rf nae/engine/certificates/*`).
- `nae/engine/modules/`: modules you build, read by the engine.

On Docker Desktop (Mac, Windows) the builder may report that it cannot write to `processes/`. Then copy
[`.env.example`](.env.example) to `.env` and set `PUID` and `PGID`.

## Licence and production use

This repository is under the **NETGRIF Community License 2.0**: source-available, not open source, for **development and
testing only**. See [LICENSE.txt](LICENSE.txt).

To run your applications in production in your company, you need a **commercial licence** for the Netgrif platform.

- **Buy a commercial licence now:** [contact our sales team](https://netgrif.com/contact-us/), they will be happy to
  help.
- **Prefer to buy it yourself?** We are building a customer portal where you will buy Netgrif commercial licences on
  your own. [Join the waiting list](https://netgrif.com/licence-waiting-list/) and we will let you know when it opens.
