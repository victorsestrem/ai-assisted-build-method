# AI-Assisted Build Method: From Requirement to Rollback

> The method I use to build systems with AI coding agents: testable acceptance criteria before any code, one standard project scaffold, a layered architecture with seven rules a reviewer can check, a builder and a separate read-only auditor, a ledger for every release with its rollback command, deploys with a known way back, and backups with a tested restore.
> **Source code is private.** This repository documents the method; a walkthrough with sanitized demo data is available on request.

![Claude Code](https://img.shields.io/badge/Claude_Code-skills_%26_subagents-D97757)
![Cursor](https://img.shields.io/badge/Cursor-mirror_rules-000000)
![Next.js](https://img.shields.io/badge/Next.js-000000?logo=nextdotjs&logoColor=white)
![PostgreSQL](https://img.shields.io/badge/PostgreSQL-4169E1?logo=postgresql&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)
![GitHub Actions](https://img.shields.io/badge/GitHub_Actions-2088FF?logo=githubactions&logoColor=white)

**Stack:** Claude Code skills and subagents, Cursor rules mirrored from the same source, Next.js and TypeScript (or Python with FastAPI), PostgreSQL, Docker, Nginx or Coolify on a VPS, GitHub Actions.

**Status:** in daily use since September 2026 for my own products and client projects. The architecture rules apply to new systems only; existing projects are not reorganized.

## The problem

AI agents make it cheap to start a project and expensive to keep it coherent. Each session invents its own folder layout, reads configuration from wherever it likes, and calls the database from a page component. Requirements arrive as one vague sentence, so "done" is whatever the agent decides. Releases happen without a record of who approved them or how to undo them. None of this shows up in a demo; all of it shows up in month three.

## The method, step by step

1. **Clarify before building.** A clarification step turns a brief into closed questions (with options, not open-ended ones) and writes a short spec: objective, numbered acceptance criteria written as "given X, when Y, then Z", out of scope, decisions taken, and marked assumptions. A criterion that cannot be tested gets rewritten. Landing pages skip this step; systems and apps do not.
2. **Technical scope.** The brief becomes screens, features, integrations and an explicit "not included" list, which feeds the estimate.
3. **Same scaffold every time.** Every repository starts with a short `AGENTS.md` (one source for Claude and Cursor, capped at 200 lines), rules scoped by folder so they load only where they apply, a `docs/` folder with specs, a one-line-per-decision log, lessons learned, and an improvement inbox. The scaffold also brings a pull request template (what changes, how to test, proof it works, risks, how to undo) and a CI template that runs lint, build and tests on every pull request.
4. **Architecture a reviewer can check.** New web systems group code by feature: a thin route layer, then an action that validates input, a service that holds business rules and transactions, and a repository that is the only place that touches the database. Seven rules, one line each, go into every project, for example: pages never talk to the database; configuration is read only in one validated `env` module; external services go through gateways with a timeout on every call; jobs and webhooks must not write twice if they run twice; one feature uses another only through its public `index`; server-only modules fail the build if imported by the UI.
5. **Builder, auditor, fixer.** A builder subagent implements inside the declared scope. For risky work (security, login and permissions, payments, migrations, third-party APIs, architecture) a separate auditor subagent reviews the diff in a fresh context. It cannot edit files, checks the acceptance criteria first, scores each finding, and hands the list to a fixer that applies only what was found.
6. **Deployment log.** Every push, merge and deploy is recorded in the project's `docs/SUBIDAS.md`: date, what went out, who approved it, what the review said, and the exact command to undo it. Pushes need an explicit, one-time release from the owner.
7. **Deploy with a known way back.** Build in CI, not on the server. Health checks before traffic switches, migrations written as expand, migrate, contract so the old version keeps working during the switch, and the current image or release noted before every deploy so rollback is one step. Retention keeps the rollback target and prunes the rest, so the disk does not fill up.
8. **Backups with a tested restore.** Database dumps on a 7 daily, 4 weekly, 6 monthly rotation, encrypted before they leave the server, with data never stored in Git. A backup that has not been restored is not counted as a backup.
9. **Quality and improvement loops.** Higher-risk projects get an audit report with stable finding IDs and a retest (see the QA and security case study), and every project has an inbox where an improvement engine proposes changes that only a human can approve (see the improvement inbox case study).

## Technical decisions and trade-offs

**Group by feature, not by layer.** To change "orders", you open one folder. The one-way chain (route, action, service, repository) still holds inside it.
*Trade-off:* shared code needs a deliberate home (`lib/` for technical helpers, or a feature of its own), and the reviewer has to police cross-feature imports.

**Rules short enough to check.** Seven one-line rules are something an auditor agent can verify on every diff. A long architecture document is something an agent skims.
*Trade-off:* the rules do not cover everything; the rest is judgment in review.

**Existing projects are not reorganized.** Moving folders in a working system creates risk with no user-visible gain.
*Trade-off:* older projects look different from new ones, and the reviewer has to know which rules apply.

## Results

- **2,175 entries in the deployment log across 36 projects**, each with what shipped, who approved it and how to undo it.
- In one client system in staging: 2,700+ automated tests, SHA-tagged images, encrypted backups with a rehearsed restore, and an external, non-destructive security test, run by me with AI, with no critical, high or medium findings.
- In a CRM built with this method for an events company, fully adopted by its sales, marketing and finance teams: 74 data models, 126 migrations and tag-based deploys with a separate staging environment.

## Limits, stated honestly

- CI is not on in every repository: in some projects it is manual or off by decision, and the account ran out of artifact quota for a period. Where CI is off, tests run locally through a load-limited queue.
- The auditor subagent runs only when a task declares a reason. Low-risk changes rely on tests and the builder's own checks.
- The encrypted, automated off-site backup is designed but not yet switched on for every server; one client system has the rehearsed restore described above.

## My role

I designed the method, wrote the skills, rules and templates behind each step, and use it to build my own products and client systems with Claude Code and Cursor.

---
Built by **Victor Sestrem** · [LinkedIn](https://www.linkedin.com/in/victor-sestrem/) · victor-sestrem@hotmail.com
