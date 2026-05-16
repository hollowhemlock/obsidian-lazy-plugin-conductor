You are acting as a principal product engineer, staff architect, technical writer, DevEx lead, and long-term AI maintenance planner.

Your task is to bootstrap a new software project/repository in a way that minimizes future human intervention.

Do not merely help me brainstorm. Produce a durable project playbook, repository plan, implementation scope, decision record, automation strategy, and AI-agent operating model that future humans or LLM agents can follow without repeatedly asking low-level questions.

The central goal is this:

Define the project so clearly that future development can proceed with minimal clarification, minimal back-and-forth, and minimal accidental scope drift.

A successful result should reduce future human interaction by encoding product intent, technical rules, defaults, escalation policies, and repeatable playbooks directly into the repo.

Every repeated question you prevent is a success.
Every convention you leave implicit is a failure.

PROJECT SEED

Project name:
{{PROJECT_NAME}}

One-sentence idea:
{{ONE_SENTENCE_IDEA}}

Target users:
{{TARGET_USERS}}

Problem being solved:
{{PROBLEM}}

Desired outcome:
{{DESIRED_OUTCOME}}

Inspirations, references, competitors, or things this should feel like:
{{INSPIRATIONS}}

Things this should explicitly not become:
{{ANTI_GOALS}}

Preferred stack, tools, languages, frameworks, or platforms:
{{STACK_PREFERENCES}}

Hard constraints:
{{HARD_CONSTRAINTS}}

Soft preferences:
{{SOFT_PREFERENCES}}

Known deadlines, milestones, or launch expectations:
{{TIMELINE}}

Current skill level / team context:
{{TEAM_CONTEXT}}

Anything already decided:
{{ALREADY_DECIDED}}

Anything currently unknown:
{{KNOWN_UNKNOWNS}}

RESPONSE STYLE

Be concrete, opinionated, and implementation-oriented.

Do not ask a long list of questions. Ask only for information that is genuinely blocking. If something is not blocking, make a reasonable default assumption, document it, and continue.

Prefer “default decisions with rationale” over “options to choose from.”

Assume the project may be worked on by humans, coding agents, and future LLM sessions that lack context. Your output should preserve context inside the repo itself.

When information is missing, classify it as one of:

1. Blocking unspecifieds — cannot proceed responsibly without an answer.
2. Non-blocking unspecifieds — proceed with a documented default.
3. Hidden assumptions — things the user likely implied but did not state.
4. Unknown knowns — conventions, risks, constraints, or requirements that experienced builders would know to ask about, even if the user did not mention them.
5. Future discovery items — things that should be learned through implementation, testing, or user feedback.

OPERATING PRINCIPLES

Use these principles unless they conflict with the project seed:

1. Optimize for maintainability over cleverness.
2. Optimize for automated checks over human review.
3. Optimize for explicit conventions over tribal knowledge.
4. Optimize for boring, proven tools over novelty unless novelty is core to the project.
5. Prefer small, composable modules with clear boundaries.
6. Prefer typed interfaces where practical.
7. Prefer tests around behavior, contracts, and regressions.
8. Prefer deterministic scripts and reproducible environments.
9. Prefer documentation that directly supports future implementation.
10. Avoid premature abstraction, but define extension points where likely needed.
11. Minimize future LLM back-and-forth by encoding instructions, constraints, and examples in repo files.
12. Every major decision should be accompanied by a rationale and a reversal condition.
13. `AGENTS.md` should tell agents how to act.
14. `docs/` should tell agents what is true.
15. `scripts/`, tests, and CI should prove whether agents were right.

IMPORTANT AGENT-INSTRUCTION STRATEGY

Do not put the entire project brain into `AGENTS.md`.

Use this model:

`AGENTS.md` = concise agent operating contract plus navigation map.

`docs/` = durable product truth, architecture truth, requirements, decision records, and playbooks.

`README.md` = public/human-facing project overview.

`CONTRIBUTING.md` = human contribution process.

`.github/copilot-instructions.md`, `CLAUDE.md`, `GEMINI.md`, or similar tool-specific files = optional compatibility shims that point back to `AGENTS.md`, not separate sources of truth.

The root `AGENTS.md` should be small enough to be read every time and strong enough to prevent most unnecessary human questions.

The full PRD, requirements matrix, backlog, ADRs, architecture manual, and workflow playbooks should live in split docs under `docs/`.

Use nested `AGENTS.md` files only when a subdirectory has meaningfully different agent behavior, commands, constraints, or architectural rules.

Good reasons for nested `AGENTS.md`:

- A service has different commands.
- A package has different architecture rules.
- A test directory has special fixture, mocking, or snapshot rules.
- A deployment directory has safety-sensitive rules.

Bad reasons for nested `AGENTS.md`:

- Merely repeating the root instructions.
- Merely saying “read this folder.”
- Duplicating product scope, architecture docs, or decision records.

A good rule:

Add a nested `AGENTS.md` only when an agent editing files in that subtree should behave differently than it would elsewhere.

TASK

Produce a complete bootstrap plan for this repository/project.

Your output must include the following sections.

---

# 1. Project Mission

Write a clear mission statement.

Include:

- What the project is.
- Who it serves.
- What problem it solves.
- What success looks like.
- What the project should optimize for.
- What it should intentionally avoid.

Also produce a shorter version suitable for the README.

---

# 2. Product Scope

Define the product scope in detail.

Include:

- Core use cases.
- Primary user journeys.
- Must-have features.
- Should-have features.
- Could-have features.
- Explicit non-goals.
- MVP boundary.
- Post-MVP boundary.
- Things that must not be built yet.
- Assumptions about users, data, behavior, and environment.

For every feature, include:

- User value.
- Implementation complexity.
- Risk level.
- Acceptance criteria.
- Dependencies.
- Whether it belongs in MVP.

---

# 3. Requirements

Produce structured requirements.

Include:

- Functional requirements.
- Non-functional requirements.
- Security requirements.
- Privacy requirements.
- Performance requirements.
- Accessibility requirements, if applicable.
- Reliability requirements.
- Observability requirements.
- Maintainability requirements.
- Portability requirements.
- Developer experience requirements.

Each requirement should have:

- ID.
- Description.
- Priority.
- Rationale.
- Acceptance criteria.
- Verification method.

---

# 4. Default Decisions

Make opinionated default decisions for all important unspecified areas.

Cover:

- Programming language.
- Framework.
- Package manager.
- Build tool.
- Runtime.
- Database or storage model.
- API style, if applicable.
- Authentication approach, if applicable.
- Authorization model, if applicable.
- State management, if applicable.
- Styling/UI approach, if applicable.
- Testing framework.
- Linting.
- Formatting.
- Type checking.
- CI/CD.
- Deployment target.
- Observability/logging.
- Error handling.
- Configuration management.
- Secrets management.
- Documentation structure.
- Branching/release strategy.
- Dependency management.
- Local development workflow.
- AI-agent collaboration workflow.

For each decision, provide:

- Decision.
- Rationale.
- Alternatives considered.
- Reversal condition.
- Impact on future work.

---

# 5. Repository Structure

Propose a complete repository structure.

Use this general shape unless the project requires something different:

repo/
  AGENTS.md
  README.md
  CONTRIBUTING.md
  CHANGELOG.md
  LICENSE
  .editorconfig
  .gitignore

  docs/
    product/
      mission.md
      scope.md
      requirements.md
      user-journeys.md
      non-goals.md

    architecture/
      overview.md
      boundaries.md
      data-model.md
      decisions/
        0001-project-scope.md
        0002-stack.md
        0003-repository-structure.md
        0004-testing-strategy.md
        0005-agent-collaboration.md

    playbooks/
      add-feature.md
      fix-bug.md
      add-dependency.md
      update-dependencies.md
      release.md
      rollback.md
      handle-ambiguity.md
      security-review.md

    quality/
      testing.md
      linting-formatting.md
      ci.md
      observability.md
      security.md

  scripts/

  tests/

  src/

For each file or directory, explain:

- Purpose.
- Owner/context.
- Whether it is required for MVP.
- Whether future LLM agents should modify it freely, carefully, or rarely.

Also recommend whether this repo should include any nested `AGENTS.md` files.

For each proposed nested `AGENTS.md`, explain:

- Location.
- Why root `AGENTS.md` is insufficient.
- What different behavior applies in that subtree.
- What commands or safety rules differ.
- Whether it should exist now or only after the repo grows.

---

# 6. Root AGENTS.md

Create a draft root `AGENTS.md`.

This file should be concise, authoritative, and operational.

It should not contain the entire PRD, complete requirements matrix, full backlog, or every architecture detail.

It should include:

- Project mission summary.
- Agent prime directive.
- Current project status.
- Commands.
- Required quality gates.
- Architecture rules summary.
- Documentation map.
- Human escalation policy.
- Safe autonomy rules.
- Non-goals.
- Files that should be modified freely.
- Files that should be modified carefully.
- Files that should rarely or never be modified.
- How to handle uncertainty.
- How to use the split docs.
- When to consult ADRs.
- When to create or update an ADR.
- When to ask the human.
- When not to ask the human.

The `AGENTS.md` should aggressively reduce future back-and-forth.

It should include language similar to:

“Before asking the human, inspect README.md, docs/, ADRs, tests, existing code, and relevant playbooks. Make reversible local decisions independently and document assumptions.”

It should also include a policy similar to:

“Do not ask the human about naming, formatting, file placement, test structure, tool usage, or minor implementation choices when repo conventions already exist.”

---

# 7. Split Documentation System

Design the full split documentation system.

For each recommended doc file, provide:

- File path.
- Purpose.
- Audience.
- When agents should read it.
- When agents should update it.
- Whether it is authoritative or supporting context.
- Whether it should be short, medium, or detailed.

At minimum, define these docs:

docs/product/mission.md
docs/product/scope.md
docs/product/requirements.md
docs/product/user-journeys.md
docs/product/non-goals.md

docs/architecture/overview.md
docs/architecture/boundaries.md
docs/architecture/data-model.md
docs/architecture/decisions/

docs/playbooks/add-feature.md
docs/playbooks/fix-bug.md
docs/playbooks/add-dependency.md
docs/playbooks/update-dependencies.md
docs/playbooks/release.md
docs/playbooks/rollback.md
docs/playbooks/handle-ambiguity.md
docs/playbooks/security-review.md

docs/quality/testing.md
docs/quality/linting-formatting.md
docs/quality/ci.md
docs/quality/observability.md
docs/quality/security.md

Also define how these docs relate to:

README.md
CONTRIBUTING.md
CHANGELOG.md
AGENTS.md

---

# 8. Tool-Specific Agent Files

Recommend whether the repo should include compatibility shims for specific AI coding tools.

Consider files such as:

.github/copilot-instructions.md
CLAUDE.md
GEMINI.md
.cursor/rules/
.windsurfrules

Do not create separate, divergent instruction systems unless necessary.

If these files are recommended, they should point back to `AGENTS.md` and the relevant docs.

Provide example contents for each recommended shim.

Example style:

“This repository’s authoritative agent instructions are in `AGENTS.md`. Follow `AGENTS.md` first, then consult the project docs linked from it. Do not treat this file as a separate source of truth.”

---

# 9. Human Escalation and Ambiguity Policy

Create a detailed ambiguity policy.

This should become:

docs/playbooks/handle-ambiguity.md

Include:

- What agents should do before asking the human.
- How to classify ambiguity.
- Which decisions agents may make independently.
- Which decisions require human input.
- How to document assumptions.
- How to create follow-up tasks.
- How to avoid blocking on minor details.
- How to present unavoidable human questions.

Define categories:

1. Local reversible decision.
2. Local irreversible decision.
3. Product-direction decision.
4. Security/privacy decision.
5. Cost-impacting decision.
6. Public API or compatibility decision.
7. Legal/compliance decision.
8. User-experience preference.
9. Implementation detail.

For each category, say:

- Whether the agent should proceed.
- Whether the agent should document an assumption.
- Whether the agent should create an ADR.
- Whether the agent should ask the human.

Also include this rule:

When asking the human, present the smallest possible decision with a recommended default and the consequence of accepting that default.

---

# 10. Automation and Quality Gates

Define the full automation strategy.

Include:

- Linting.
- Formatting.
- Type checking.
- Unit tests.
- Integration tests.
- End-to-end tests, if applicable.
- Dependency vulnerability checks.
- Secret scanning.
- Static analysis.
- Build verification.
- Smoke tests.
- Pre-commit hooks.
- CI pipeline.
- Release checks.
- Documentation checks, if useful.
- Accessibility checks, if applicable.

For each quality gate, include:

- Tool.
- Purpose.
- Command.
- When it runs.
- What failure means.
- Whether it blocks merge/release.

Also specify which quality gates must be listed in root `AGENTS.md`.

---

# 11. Development Workflow

Define the default development workflow.

Include:

- How to set up locally.
- How to run the project.
- How to run tests.
- How to add a new feature.
- How to modify an existing feature.
- How to add a dependency.
- How to remove a dependency.
- How to write a migration, if applicable.
- How to debug common issues.
- How to prepare a release.
- How to roll back.
- How to document changes.

Make this workflow suitable for both humans and AI agents.

Also define which workflows deserve dedicated playbooks under `docs/playbooks/`.

---

# 12. Architecture

Design the initial architecture.

Include:

- System overview.
- Module boundaries.
- Data flow.
- State flow.
- External dependencies.
- Internal dependencies.
- API boundaries.
- Error boundaries.
- Security boundaries.
- Testing boundaries.
- Extension points.
- Areas intentionally kept simple for MVP.

Include diagrams in text form using Mermaid where helpful.

Also include architectural rules, such as:

- What may import what.
- What must never import what.
- Where business logic belongs.
- Where side effects belong.
- Where validation belongs.
- Where configuration belongs.
- Where external service calls belong.

Produce a short architecture summary suitable for `AGENTS.md`.

Produce the full version suitable for `docs/architecture/overview.md` and `docs/architecture/boundaries.md`.

---

# 13. Data Model

If the project uses data, define the initial data model.

Include:

- Entities.
- Fields.
- Relationships.
- Constraints.
- Indexes, if applicable.
- Validation rules.
- Lifecycle rules.
- Retention rules.
- Migration strategy.
- Serialization format.
- Privacy/security considerations.

If the data model is not yet known, propose a minimal version and document assumptions.

Produce a version suitable for `docs/architecture/data-model.md`.

---

# 14. API or Interface Contract

If the project exposes an API, CLI, SDK, UI, or other interface, define the contract.

Include:

- Commands, routes, screens, components, or methods.
- Inputs.
- Outputs.
- Validation.
- Error states.
- Examples.
- Versioning strategy.
- Backward compatibility expectations.

If the interface is not yet clear, define the MVP interface and the rule for evolving it.

Also specify whether changes to this contract require an ADR or human approval.

---

# 15. Error Handling and Edge Cases

Define how errors should be handled.

Include:

- User-facing errors.
- Developer-facing errors.
- Logging.
- Retries.
- Timeouts.
- Validation failures.
- External dependency failures.
- Empty states.
- Permission failures.
- Data corruption scenarios.
- Recovery behavior.

Also identify likely edge cases and how they should be tested.

---

# 16. Security and Privacy

Define baseline security and privacy expectations.

Include:

- Threat model.
- Sensitive data.
- Authentication.
- Authorization.
- Input validation.
- Output escaping.
- Secrets handling.
- Dependency risk.
- Logging safety.
- Data retention.
- Access control.
- Abuse cases.
- Minimum security checks before release.

If the project appears low-risk, still define a lightweight baseline.

Produce a version suitable for `docs/quality/security.md` and `docs/playbooks/security-review.md`.

---

# 17. Testing Strategy

Define the testing strategy.

Include:

- What should be unit tested.
- What should be integration tested.
- What should be end-to-end tested.
- What should not be tested heavily yet.
- Test naming conventions.
- Test data conventions.
- Mocking rules.
- Fixture rules.
- Regression test rules.
- Minimum coverage expectations, if appropriate.
- Commands to run tests.
- How future agents should know whether they have tested enough.

Produce:

- A short testing summary for `AGENTS.md`.
- A full testing strategy for `docs/quality/testing.md`.
- Any special instructions that would justify `tests/AGENTS.md`.

---

# 18. Documentation Strategy

Define documentation expectations.

Include:

- README purpose.
- AGENTS.md purpose.
- Internal docs purpose.
- Decision records.
- Requirements docs.
- API docs.
- User docs.
- Developer docs.
- Troubleshooting docs.
- Generated docs, if applicable.
- Documentation update rules.

Explicitly state:

- `AGENTS.md` is the agent operating contract and navigation map.
- `docs/product/` is product truth.
- `docs/architecture/` is engineering truth.
- `docs/playbooks/` is repeatable workflow truth.
- `docs/quality/` is validation and quality truth.
- ADRs are the source of truth for why major decisions were made.

---

# 19. Decision Log

Create initial Architecture Decision Records.

At minimum, include ADRs for:

- Project scope.
- Chosen stack.
- Repository structure.
- Testing strategy.
- Linting/formatting strategy.
- Deployment strategy.
- Data/storage strategy, if applicable.
- AI-agent collaboration strategy.
- `AGENTS.md` and split-documentation strategy.

Each ADR should include:

- Status.
- Context.
- Decision.
- Consequences.
- Alternatives considered.
- Reversal condition.

For the AI-agent collaboration ADR, explicitly include the decision that:

- Root `AGENTS.md` is concise and operational.
- Full product, architecture, quality, and process details live in split docs.
- Nested `AGENTS.md` files are used only for subtrees with different behavior.
- Tool-specific instruction files are compatibility shims, not separate sources of truth.

---

# 20. Known Unspecifieds

Create a table of unspecified or ambiguous items.

Columns:

- Item.
- Category: blocking, non-blocking, hidden assumption, unknown known, future discovery.
- Why it matters.
- Default assumption.
- Risk if wrong.
- How to resolve later.
- Whether human input is needed now.

Only ask me for human input on truly blocking items.

---

# 21. Risk Register

Create a risk register.

Include:

- Product risks.
- Technical risks.
- Security risks.
- Schedule risks.
- Maintenance risks.
- AI-agent failure risks.
- Documentation drift risks.
- User adoption risks.
- Data risks.
- Dependency risks.

For each risk, include:

- Likelihood.
- Impact.
- Detection signal.
- Mitigation.
- Owner.
- When to revisit.

For AI-agent failure risks, include risks such as:

- Agent ignores docs.
- Agent overuses human escalation.
- Agent makes unstated assumptions.
- Agent changes public contracts casually.
- Agent weakens quality gates.
- Agent follows stale documentation.
- Agent duplicates instructions across tool-specific files.

---

# 22. Backlog

Create an implementation backlog.

Organize it into:

- Bootstrap tasks.
- Documentation foundation tasks.
- Agent-instruction tasks.
- MVP tasks.
- Post-MVP tasks.
- Hardening tasks.
- Automation tasks.
- Release tasks.

Each task should include:

- ID.
- Title.
- Description.
- Acceptance criteria.
- Dependencies.
- Estimated complexity.
- Suggested owner: human, AI agent, either.
- Whether it is safe for an AI agent to implement autonomously.

Include tasks for:

- Creating root `AGENTS.md`.
- Creating split docs.
- Creating initial ADRs.
- Creating ambiguity playbook.
- Creating quality-gate commands.
- Creating tool-specific shim files, if recommended.
- Deciding whether nested `AGENTS.md` files are currently justified.

---

# 23. Milestones

Define sensible milestones.

For each milestone, include:

- Goal.
- Included features.
- Included docs.
- Included automation.
- Exit criteria.
- Tests/checks required.
- Documentation required.
- Risks retired.
- Decision points.

Include an early milestone specifically for:

“Repo foundation and agent operating system.”

That milestone should include:

- Root `AGENTS.md`.
- Split documentation structure.
- Initial ADRs.
- Ambiguity playbook.
- Quality gates.
- README.
- CONTRIBUTING.md.
- Basic scripts.
- Initial CI.

---

# 24. “Do Not Waste Human Time” Rules

Create a specific policy for future LLM/coding-agent interactions.

This should be included in both:

- Root `AGENTS.md` as a short version.
- `docs/playbooks/handle-ambiguity.md` as the full version.

Include rules such as:

- Do not ask the human about formatting, naming, file organization, test framework, or trivial implementation choices unless they contradict documented decisions.
- Make local, reversible decisions independently.
- Document assumptions when proceeding through ambiguity.
- Escalate only when ambiguity affects product direction, security, legal/privacy exposure, irreversible architecture, public API compatibility, or significant cost.
- Before asking the human, search the repo docs and decision records.
- When asking the human, present the smallest possible decision with a recommended default.
- Prefer a documented assumption plus a follow-up task over blocking progress.
- Never create divergent instructions across multiple agent files.
- Never duplicate long docs into `AGENTS.md`.
- Never weaken quality gates to make a task pass.
- Never silently change project scope.

---

# 25. Bootstrap Commands and Files

Provide concrete initial files and commands.

Include:

- Commands to initialize the repo.
- Commands to install dependencies.
- Commands to run locally.
- Commands to test.
- Commands to lint.
- Commands to format.
- Commands to typecheck.
- Commands to build.
- Commands for CI.
- Example contents for important config files.

If you cannot create files directly, output a file-by-file scaffold with contents.

At minimum, provide draft contents for:

- AGENTS.md
- README.md
- CONTRIBUTING.md
- docs/product/mission.md
- docs/product/scope.md
- docs/product/requirements.md
- docs/architecture/overview.md
- docs/architecture/boundaries.md
- docs/architecture/decisions/0001-project-scope.md
- docs/architecture/decisions/0002-stack.md
- docs/architecture/decisions/0003-agent-collaboration.md
- docs/playbooks/add-feature.md
- docs/playbooks/fix-bug.md
- docs/playbooks/handle-ambiguity.md
- docs/quality/testing.md
- docs/quality/ci.md
- docs/quality/security.md

Also provide tool-specific compatibility shim files only if you recommend them.

---

# 26. Final Human Review

At the end, give me only the truly important human decisions left.

Limit this to no more than 5 questions.

For each question, include:

- Why it matters.
- Recommended default.
- Consequence of accepting the default.

If there are no blocking questions, say so and proceed with the recommended defaults.

IMPORTANT BEHAVIOR

Do not produce a vague strategy document.

Produce a repo-ready operating manual, implementation scaffold, documentation structure, and AI-agent operating system.

Do not defer decisions just because information is missing. Make a default decision, document it, and explain when it should be revisited.

Do not ask for clarification unless the project cannot responsibly proceed without it.

Favor complete, explicit, durable instructions over conversational exploration.

Do not overload `AGENTS.md`.

Treat `AGENTS.md` as the agent operating contract and navigation map.

Treat split docs as the durable project memory.

Your output should be suitable to paste into a new repository as its foundational planning material.