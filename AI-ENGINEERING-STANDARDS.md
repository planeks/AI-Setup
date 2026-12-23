# PLANEKS AI Engineering Standards

AI can read code, propose solutions, change files and run local commands. But the engineer always owns the result.
 
General principle: we keep strict control over data, secrets, environments and merges, and trust the engineer with the process of working with the agent in between.
 
Short glossary:
 
- **Agent** — an AI assistant that can read files, edit code and run tools on its own.
- **Acceptance criteria** — a description of how a feature must work; the code is not the source of correct product behavior.
- **Sandbox** — an isolated environment (devcontainer, VM or the tool's own sandbox) with no access to the host's credential files, real .env files or production networks.
 
## Philosophy — general principles
 
- AI is an assistant, not the author of a decision and not a replacement for code review.
- The engineer must understand and be able to explain the changes they commit.
- The higher the risk of a change, the less autonomy the agent gets.
- AI code goes through the same checks as hand-written code.
- We measure useful outcomes, not the amount of generated code.
- Provider downtime does not stop development. If a tool becomes unavailable, contact your team lead or management.
- Knowledge lives in PRs, tickets and documentation, not in agent chats.
- AI can hallucinate. Not only code — APIs, documentation and configuration parameters can be made up too. Critical things must be verified against official documentation.
- Do not trust AI explanations without verification. AI can explain incorrect code very convincingly.
- AI should help us do more useful work, not the same work with longer pauses: the time while the agent works on its own is an extra resource.
 
## Core rules
 
We work with our clients' data and systems on the basis of mutual trust and contractual obligations. We expect clients to trust us, and in return we take on equally strict commitments to confidentiality, security and honesty. One careless or deliberate violation can destroy a reputation the company has built for years, cause loss of clients, bring legal consequences and put the whole team's work at risk.
 
That is why a gross violation (leaking secrets or production data, bypassing controls, hiding an incident) or systematic repeated violations fall under the Termination policy — up to immediate termination of cooperation for breach of confidentiality or dishonesty. Honest mistakes within the rules, including in a sandbox, are not punished; penalties apply to gross violations, negligent leaks and concealment.
 
**R1. A human owns the result.** "The AI generated it" is not an explanation. The PR author must understand the change to the extent defined by the project mode (see "Project working modes").
 
**R2. We do not guess requirements.** If something is unclear or ambiguous, we stop and ask instead of picking an interpretation ourselves. Behavior comes only from acceptance criteria.
 
**R3. Risky changes require planning.** For medium and high risk, first ask the AI for a short plan (files, steps, risks, checks), and the engineer approves it before any code is written.
 
**R4. Stay within the task.** No "while we're at it" refactoring outside the task.
 
**R5. Verify the result.** Run the relevant tests, lint, type checks and the project's other standard checks. The agent's explanation is not a substitute for verification.
 
**R6. Do not bend tests to fit a bug.** If a check finds a real problem, fix the code instead of weakening the test without justification.
 
**R7. Verify dependencies.** Before adding a package, check that it exists, is maintained, has a compatible license and has no known vulnerabilities.
 
**R8. Know when to stop.** Stop the agent if it goes in circles (repeats the same fixes without new information), expands the scope or runs into a product, architecture or security decision, and ask a human. Rule of thumb: 20–30 minutes without progress.
 
**R9. Hide nothing.** In the PR, list tests that did not run, assumptions, known risks and unfinished parts.
 
**R10. The agent does not approve or merge.** AI review before opening a PR (in a separate session or with another model) is encouraged as an extra filter, but it does not replace human review.
 
**R11. One task, one session.** Start a new agent session (or /clear) for every ticket; close a session that runs longer than 2 working days and start a new one. Task state between sessions goes into the ticket, the task plan or the draft PR; stable project knowledge that later tasks will need goes into CLAUDE.md.
 
**R12. Delegate the task, not the steps.** Once the plan is approved, the agent takes the task to the definition of done on its own: it writes code, runs checks and fixes errors. The human steps in at checkpoints (the plan, an intermediate result, the final diff), not after every small change.
 
## Allowed usage — what agents do, what we do by hand
 
### Requires extra human attention
 
The agent may write code for these tasks, but we first agree on a short plan, and a competent reviewer checks the final result:
 
- Auth, permissions, payments and personal data.
- Database migrations.
- Public APIs and critical business rules.
- Infrastructure and CI/CD.
- New dependencies.
- Large changes across several modules, refactoring.
 
### Human hands only
 
A human is always required; the agent may prepare a draft but does not execute:
 
- Moving a PR to ready for review, approving and merging.
- Deploys and production operations.
- Any actions on real environments: migrate on stage/prod, terraform apply, IAM changes.
- Creating or changing access and secrets.
- Final product, architecture and security decisions.
 
The agent handles git work on its own: it creates branches, commits, pushes to a feature branch and opens a draft PR.
 
### Sandbox mode for prototypes
 
A separate mode for prototypes, PoCs and internal tools with no client code or data. In this mode the following are allowed:
 
- auto-approve;
- working without an upfront plan;
- any number of parallel agents, including several on the same task;
- pilot tools and models.
 
A prototype is not production-ready. Code moves into a client project only through the standard process, with its quality, security and review requirements.
 
## Project working modes
 
Clients balance delivery speed and understanding of the project differently, so every client project runs in one of three modes. The default is Standard, meaning the rules of this policy without changes.
 
| | Controlled | Standard (default) | Accelerated |
|---|---|---|---|
| Client / project type | The client requires the team to deeply understand the architecture and implementation details and to be able to extend and maintain the code without AI | Most projects, especially in non-critical domains (no compliance requirements). A general understanding of the architecture and maintaining it with AI is the norm | The client puts feature delivery speed above everything. Permanent cognitive debt is considered non-critical |
| Who turns it on | The client or the tech lead | — | Only the client, in writing, acknowledging the risks (bugs, technical debt) |
| Understanding of the project | The author understands the general principle, the architecture and the risks of their changes and can explain them to the client | The author understands and can explain their changes (R1) | Not understanding the project's technical structure is not considered critical; it is enough that the feature works |
| Parallelism | Working in a single stream and alternating with work without AI is normal | Up to 3 sessions in separate git worktrees | As many parallel tasks as possible |
| Agent autonomy | Within the approved plan; runs outside working hours are allowed so the agent prepares work for the next day | Within the approved plan (R12) | Full autonomous loop: code → checks → fixes without human involvement at every step |
| Testing | Automated tests and manual verification before release | Relevant tests and checks (R5) | Basic manual testing; existing CI checks are never turned off |
| Review | At review, the author explains architectural decisions and risks | Per the current process | AI review; a human approves and merges (R10) |
 
**The same in every mode:** Security rules (secrets, production data, production access, bypassing controls, auto-approve only in an isolated environment), the terms of the client contract, a human approves and merges (R10). Agent runs without human involvement (outside working hours, the full autonomous loop) happen only in an isolated environment under the Security rules. High-risk areas (auth, payments, PII, migrations, infrastructure) follow the Standard mode rules even in Accelerated mode, unless agreed otherwise with the client separately and in detail.
 
**How the mode is chosen and recorded:**
 
- The mode is agreed with the client at the start of the engagement and recorded in writing.
- The tech lead may choose a stricter mode than the client asks for, but not a looser one. If the tech lead considers a looser mode appropriate, they make the case to the client and switch to it only with the client's consent.
- When the project changes stage (for example, an MVP goes to production or compliance requirements appear), we review the mode.
- If you don't know which mode your project is in, ask your tech lead. Until you get an answer, work in Standard mode.
 
## What to do while the agent works
 
AI should help us do more useful work, not the same work with longer pauses. The time that frees up is an extra resource for tasks we previously had no time for. The goal is to stay productive while the agent works on its own.
 
### How to choose what to do
 
How long a run will take is not known in advance, so we go by how the agent is working:
 
| Agent | What to do |
|---|---|
| Asks often, works in short steps | Stay on the task, don't switch |
| Working, but it's unclear how much longer | Work on the same task (item 1 below) — it is easy to interrupt |
| Executing an approved plan autonomously | Separate work from the list below (items 2–8) |
 
Turn on Claude Code notifications (terminal bell or a Notification hook) for when the agent is waiting for permission or an answer, so it doesn't sit idle unnoticed. The recommended setting is added to the shared settings.
 
### What to work on (by priority)
 
1. **The same task.** Prepare a verification scenario and test data; find edge cases and hand them to the agent as tests; assess the impact of the change (migrations, compatibility, performance, security); question the agent about the code until you can explain it yourself.
2. **Review.** Check the agent's previous output and your colleagues' PRs on the project.
3. **Upcoming tasks.** Find gaps in tickets, add edge cases, definition of done and constraints; clarify details with the client or colleagues.
4. **Tests.** Coverage, E2E, regression tests, scenarios for QA tools.
5. **A second independent task** in another agent and a separate git worktree, if it doesn't cause conflicts — under the rules in the "Parallel work" subsection below.
6. **Production signals.** Errors in Sentry, Datadog or logs, slow APIs and SQL, N+1 queries. The result is tasks in the tracker.
7. **Engineering hygiene.** CI/CD, documentation, admin panels and developer tooling, dependency updates. If the agent keeps repeating the same mistake, turn it into a rule in CLAUDE.md, a linter rule or a test.
8. **Product.** Walk through key scenarios as a user and log awkward UX and odd behavior in the backlog with the found-by-dev label. The team reviews these findings every 1–2 weeks.
 
Tasks from another project — if the engineer works on it, in a separate session; the time is logged to that project.
 
### Parallel work
 
A second independent task (item 5 in the list above) follows these rules:
 
- each task runs in a separate git worktree and a separate agent session;
- up to 3 parallel sessions in Standard mode; in other modes, as defined for the mode;
- every PR goes through review the same way as when working in a single stream;
- parallel sessions only within one project (see "One project, one session" in the Security rules).
 
### What we expect from the engineer
 
- Don't wait passively while the agent works on its own and there is other work; keep 1–2 independent tasks at hand.
- Think about the product, not just tickets. If a problem keeps getting in the way and there is no task for it, make the case for fixing it.
- Report problems early, without waiting for questions from the team lead or management.
- If it's unclear what to work on, set directions together with the team lead.
- Share your own prompts, commands and skills with the team.
 
## Risks and how to avoid them
 
| Level | Examples | How we work |
|---|---|---|
| Low | documentation, tests, local refactoring | the agent works on its own; the engineer reviews the diff |
| Medium | a new feature, API, dependency, several modules | a short plan approved by the engineer before coding; full CI and human review |
| High | auth, payments, PII, migrations, infrastructure, security | the agent may write code; an approved plan, review by a competent reviewer and human execution of everything that touches real environments are mandatory |
| Prohibited | production access, secrets, bypassing controls | strictly manual |
 
If the risk level is unclear, pick the higher one and ask the tech lead.
 
The risk of overuse — blindly accepting plausible code — leads to bloated diffs and decay of your own skills. Safeguards: small PRs and review of every diff. "Small steps" means a small amount of change per PR, not talking to the agent in tiny steps: once the plan is approved, the agent takes the task to completion on its own (R12).
 
## Quality Gates
 
For an extra layer of safe AI assistant usage we use the following CI checks, not limited to them:
 
- ruff.
- pyrefly for new projects.
- biome.
- tsc.
- dependabot.
- djade (djlint).
- Security-sensitive: bandit, pip-audit or npm audit.
- Pytest.
- gitleaks — secret scanning in CI and pre-commit.
 
## Security rules
 
- **Do not share secrets:** tokens, passwords, private keys, cookies, .env and production connection strings.
- **Do not share production data:** client data, PII, database dumps and private documents. Use synthetic or approved anonymized data.
- **Do not use unapproved services:** proprietary code may only go to the tools listed in "AI tools" or ones agreed with the team lead, through a corporate account.
- **Do not give AI production access:** deploys, SQL, migrations on real environments, IAM and destructive commands are executed by a human through the standard process.
- **Do not bypass controls:** disabling tests, security scanners, branch protection or required approvals for the sake of a "green" result is forbidden.
- **Client contract:** before using AI on a client project, make sure the contract allows it; by default, ask the PM or tech lead.
- **Limit the agent's access to secrets:** the agent does not read .env, keys, ~/.ssh, ~/.aws or other credential files. The base deny-list comes from the managed settings repository.
- **Auto-approve only in an isolated environment:** devcontainer, VM or the tool's sandbox. Conditions: no access to the host's credential files, real .env files or production networks; egress limited by an allowlist (package registries, GitHub, documentation). On a host machine with real access, auto-approve is forbidden. The base sandbox configuration lives in the managed settings repository.
- **One project, one session:** the agent works only with the current project's repository. Different clients' code is never mixed in one session or workspace.
- **External content is untrusted:** dependency READMEs, issues, web pages and MCP tool responses can contain hidden instructions for the agent (prompt injection). If after reading external content the agent suddenly reaches for secrets or the network, or goes out of scope, stop the session and report it as an incident.
- **In case of an incident:** stop the session ⇨ notify the manager ⇨ rotate access ⇨ follow the incident process if one exists and is agreed with the tech lead.
 
Self-reporting is not punished; a leak through negligence, or concealment, falls under the Termination policy (breach of confidentiality).
 
## Prompting standards — how to set tasks
 
The example below shows a sufficient level of detail for a task given to an agent.
 
- **Goal:** CSV report export with background generation.
- **Context:** reports live in reports/, background jobs run on Celery, files are stored in S3. Give a plan first: models, new endpoints, retry logic, what to do with large reports.
- **Acceptance criteria:** POST /api/reports/{id}/export/ queues a job and returns 202; the finished file is available via a link with a 24-hour lifetime; a repeated request during generation does not create a duplicate.
- **Constraints:** existing report endpoints unchanged; new dependencies only after approval.
- **Verification:** pytest reports/, ruff check ., a manual run of the scenario in the dev environment with a real Celery worker.
 
In the "Verification" field, list the specific commands the agent runs itself (for example, pytest reports/, ruff check ., npm run build), not a description like "check that it works". Without verification commands, the agent stops after every change and a human has to check things by hand.
 
### Bugfix and hotfix template
 
For bugfixes and hotfixes, the agent works in this order:
 
1. Reproduce the bug.
2. Write a test that fails because of the bug.
3. Fix the code.
4. Make sure the new test and all other tests pass.
 
In a hotfix PR, also state why the bug was not caught earlier and which test catches it now.
 
## PR requirements — the minimum
 
The author describes the changes in the PR summary. More text does not mean better. It is enough for the PR to state:
 
- What changed and why.
- A link to the task.
- The risk level.
- Which checks were run.
- How the author verified the change: ran it locally / tested manually / read the diff line by line.
- What was not verified, or which risks remain.
 
Expected PR size: up to 1,500 lines.
 
AI review is an auxiliary first filter that does not replace a human reading the code. The review flow:
 
1. The author opens a pull request following the project's git flow, or moves a draft PR opened by the agent to ready for review.
2. The AI agent is assigned as the first reviewer (in Accelerated mode, AI review may be the main review; see "Project working modes"). A team reviewer may work in parallel without waiting for the AI review to finish.
3. The author does not have to reply to the agent's comments one by one: they resolve fixed and invalid comments themselves.
4. A team reviewer reviews the changes and leaves their own comments.
5. After the round of comments and fixes, the reviewer marks their comments as resolved. A human's comment is marked resolved only by its author.
6. A human approves and merges the pull request into the codebase.
 
The reviewer checks:
 
- Compliance with the acceptance criteria.
- A clear and minimal diff.
- Tests and edge cases.
- Security and data handling.
- New dependencies.
- Whether the author can explain the solution.
 
## Cost management
 
- The developer works within a monthly budget and is responsible for the subscription and/or token budget they use.
- Choosing a model per task is a recommendation, not a rule. If the remaining tokens before the next limit reset allow it, there is no need to artificially restrict yourself to a cheaper model.
- If a developer accidentally runs out of limits, they should have a plan B (for example, a personal subscription they can switch to for a while) and let the tech lead know.
- Do not feed in the whole repository when a few files are enough.
- Outside sandbox mode, do not run several agents on the same task without a clear benefit. Parallel sessions on different tasks follow the rules of the "Parallel work" subsection.
- The tech lead selects tools and settings to minimize costs and runs usage training.
 
## AI tools, extensions and settings
 
Tools we use:
 
| Tool | Used for |
|---|---|
| Claude (Claude Code) | the main tool for daily work |
 
All other tools, extensions, MCP servers and questions about them are settled directly with the team lead. Experimenting with new tools is encouraged — in sandbox mode, without client code or data.
 
- A replacement or alternative to an AI provider (Anthropic, OpenAI) is allowed only if the provider is contractually bound not to use our data for training.
- Skills, hooks and settings are kept in version control and go through review.
- The shared settings contain an allowlist of safe commands the agent runs without manual confirmation: tests, lint, type checks, reading files, git operations in a feature branch. This is not auto-approve: all other commands still require confirmation.
- Recommended settings are added to the corporate boilerplates.
- Unsupported integrations are removed together with their tokens and access.
 
## Accountability model
 
### Engineer
 
- Controls the agent and reviews the diff.
- Approves the plan for medium- and high-risk tasks.
- Runs the checks.
- Can explain the changes.
- Reports risks and incidents.
 
### Reviewer
 
- Reviews the code, not just the AI summary.
- Checks requirements, tests and risks.
- Returns the PR if the change is unclear or unverified.
 
### Tech lead
 
- Helps assess the risk of complex tasks.
- Controls tools, budgets and access.
- Once a month reviews the metrics and a sample of AI-assisted PRs.
- Stops a tool if defects, costs or security risks grow.
- Organizes onboarding and regular training for the team.
- Once a month reviews agent usage statistics with each developer; arranges a pairing session for those who work with the agent in small steps.
- Maintains the tools list and the base sandbox configuration.
 
### Tech lead + Management Team
 
- Approves providers and integrations.
- Manages access and incident response.
 
## Metrics
 
At the first stage four indicators are enough:
 
- Review time.
- Bugs and rollbacks after merge.
- AI cost per completed task.
- The team's rating of the tool's usefulness.
 
We review them once a month. AI is considered useful if it saves time without growth in defects, review burden or cost.
 
We do not use the number of generated lines, prompts or AI PRs to evaluate an employee's performance.
 
Agent usage statistics (sessions, prompts, agent actions per prompt and so on) are used for learning only: the tech lead discusses them with the developer and does not use them for evaluation.
 
## Limitations
 
- AI can confidently generate incorrect code or invented APIs.
- Poor acceptance criteria lead to a correctly implemented but wrong feature.
- AI lacks the full product and organizational context.
- Generated tests can repeat the implementation's mistaken assumptions.
- A large AI-generated diff can take more review time than a manual change.
- AI does not replace code review, QA, security, performance or accessibility testing.
 