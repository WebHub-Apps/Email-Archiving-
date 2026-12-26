# [Project name] · Master Blueprint

> [Who will use this, what can they do, and what improves for them?]

**WebHub Apps** · Project lead [name] · Current milestone [ID] · Status [stage]

## Product

| Question | Answer |
| --- | --- |
| Who has the problem? | [Describe one user and the moment they need help.] |
| What do they do today? | [Current workaround and its cost.] |
| What changes with this product? | [Describe a concrete result.] |
| How will we know it worked? | [Metric or observable behavior and target.] |
| How is it funded? | [Internal use, free, paid plans, or another model.] |

## First release

- **Core flow** — [Starting point] → [action] → [successful outcome].
- **Failure and recovery** — [Likely failure and how the user can recover.]
- **In scope** — [Smallest set of features that proves the idea.]
- **Deferred** — [Features intentionally left for a later milestone.]

## Architecture and data

| Area | Project choice |
| --- | --- |
| Client | [Platforms, framework, supported devices] |
| Server | [Runtime, API boundaries, external services] |
| Data | [Storage, access rules, retention, deletion] |
| Identity | [Roles and permissions] |
| Deployment | [Preview, production, rollback procedure] |
| Operating costs | [Usage limits and cost controls] |

## Run and verify

Open [Prototype 1](UI%20Prototypes/Prototype-1/index.html) or [Prototype 2](UI%20Prototypes/Prototype-2/index.html) locally in a browser. Both starter pages work offline with no installation. Replace each page and its notes as the designs evolve.

| Application task | Instructions to fill in during implementation |
| --- | --- |
| Prerequisites | [Runtime and package manager versions] |
| Install and run | [Installation command, development command, local URL] |
| Configure | [Required names in `.env.example` and local setup] |
| Verify | [Test, lint, type check, and build commands] |

Keep credentials out of prototypes, links, and handoffs. The ZIP includes a local `UI Prototypes/Prototype-1/.Env` placeholder. Git ignores it. After cloning, recreate it only if needed. The static pages do not read it.

## Team workflow

- Read [AGENTS.md](AGENTS.md) before starting work.
- Use [milestones](docs/MILESTONES.md) for scope, acceptance criteria, and evidence.
- Record lasting technical decisions in [docs/decisions/](docs/decisions/). Use `NNNN-short-title.md` with the date, context, choice, alternatives, and consequences.
- Exchange briefs and deliverables through [Uploads-Downloads](Uploads-Downloads/README.md).
- Replace the [license placeholder](LICENSE) with the approved terms for this project before distribution.
