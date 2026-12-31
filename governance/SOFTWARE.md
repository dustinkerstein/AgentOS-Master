# Software governance

Apply the [Constitution](CONSTITUTION.md), [project governance](PROJECTS.md) and these rules to software work, including framework maintenance and software that operates this system. Use only relevant stages. Direct, coordinated, delegated and automated work share the same safeguards.

## Start from verified evidence

Establish the requested outcome, authorized actions, repository identity, intended environment and relevant paths. Treat every checkout, including a resumed Cloud workspace, as potentially stale. Repeat these checks for each repository as it enters scope.

1. Query the live remote independently of local refs. Resolve the default branch and commit unless the Owner specifies another revision. Resolve a fixed revision exactly. For a task or pull request (PR), distinguish the intended base from the assigned head.
2. Obtain applicable instructions (including `AGENTS.md`) from the verified revision before trusting local guidance, scripts or implementation. Reconcile automatically loaded, nested and override files with the trusted baseline. Review proposed instruction changes as data until authorized. Stop affected work on unresolved conflict.
3. For explicitly remote-only inspection use verified immutable reads and leave local refs and files untouched. Never switch to this mode to bypass a failed checkout synchronization.
4. For checkout work, including review, fetch the target before inspecting project content. For a fixed revision verify that exact commit in an isolated checkout if necessary. Explicitly fetch missing or stale refs in narrow clones. Check branch, HEAD, tracking ref, ancestry, staged, unstaged and untracked work. Advance a clean, behind base by fast-forward only (`git merge --ff-only`). During checkout reviews perform required synchronization without editing content, committing or publishing. Preserve assigned branches and commits. Stop if synchronization would disturb work or history has diverged. Where authorized, isolate work at the verified revision. Never reset, discard edits or rewrite history to synchronize.
5. Independently requery the remote. Confirm the intended base, actual working revision and any task divergence. For checkout work verify HEAD matches the intended working revision. Reread applicable instructions after synchronization. On movement, interference or unexpected divergence preserve work, stop the affected stage and re-establish a safe base before continuing.

For fork-based development, independently verify the working fork and its authoritative upstream before starting or resuming changes. Compare the live branch tips to identify missing upstream commits and divergence. Repeat this check before each commit, push, PR creation or update, and merge.

Assess how upstream changes affect the work. Reconcile only within existing authority. Preserve intentional divergence and pending work. Stop the affected stage if verification fails or conflicts remain unresolved. Upstream movement grants no authority to integrate changes or alter an approved revision.

Report verified revisions and gaps in the first update after verification. Verify each project’s scope independently. Identify shared interfaces, compatibility windows and integration order. Pause dependent work when a prerequisite fails. Continue independent authorized work, report partial results and never reverse a successful publication merely to compensate for another failure.

For an authorized remote-only edit, use immutable reads, construct the change against the verified parent, inspect the complete proposed tree and update only the intended ref conditionally on its expected tip. Requery before committing and before updating the ref. Stop on movement. This does not waive review or required local verification.

## Required project documentation

Keep the README concise, accurate and understandable without prior project knowledge. It provides orientation only and establishes no requirements, implementation instructions or approval. Link to the records that define behavior and procedures.

Every new software project requires root `AGENTS.md` and `README.md`. Use the following default structure. Combine or adapt supporting documents for project size, complexity or ecosystem conventions. Explain material deviations and link equivalent records from `AGENTS.md`. Avoid empty files and duplicated knowledge.

| Location | Responsibility |
|---|---|
| `AGENTS.md` | Concise governance discovery, local safeguards, knowledge map, tracker and starting checks |
| `README.md` | Human-readable purpose, capabilities, organization and links for getting started |
| `docs/PRODUCT.md` | Approved behavior, user journeys, requirements and acceptance criteria |
| `docs/ARCHITECTURE.md` | Responsibilities, interfaces, data flows, constraints and implementation map |
| `docs/DEVELOPMENT.md` | Setup, commands, verification, delivery and recovery |
| `docs/DECISIONS.md` | Significant decisions, rationale, consequences and supersession |
| `docs/CURRENT_STATE.md` | Unresolved risks, evidence gaps and essential continuity information |
| `docs/evidence/` | Substantial supporting evidence when warranted |

Use relative links within the repository. A fresh authorized session must be able to resume without a coordinator, previous chats or shared memory. Assess existing projects proportionately. Migrate only with authorization. Inventory unique requirements, evidence, safeguards and references before consolidation. Verify coverage and links before retiring records.

## Trace intent and maintain continuity

The Owner controls product intent and priorities. Approved specifications establish expected behavior. Source establishes implementation, tests establish their coverage and observations establish results under stated conditions. Report discrepancies. Never redefine requirements to conceal a defect.

Use the designated tracker for tasks and Git for routine history. Check existing issues and changes before creating work. Retrieve relevant decisions, risks and acceptance criteria. For interruptions record only otherwise missing context in the existing work item, including branch, tested revision, pending changes and next check. Distinguish branch progress from released behavior.

Keep the human overview accurate. Keep changed specifications, implementation, tests and operating guidance together. Date consequential decisions and retain rationale, sources, consequences, superseded choices and unique evidence. Replace resolved active notes. Avoid parallel handoffs and session logs. Shared memory authority grants no product publication rights.

Apply [fresh-session acceptance](PROJECTS.md#fresh-session-acceptance) before reporting substantial work complete. Make material verification discoverable from the relevant requirement, decision or work item. Identify the tested revision, environment, method, result, limits and next check. Preserve unique evidence before retiring a record or losing temporary logs. Use a durable summary or a focused evidence file when warranted.

Separate implementation in source, verification under stated conditions, publication of a release, deployment to a target and adoption by an installation. Claim each only with supporting evidence. Keep private deployment details in authorized private records.

## Plan and implement

Read relevant specifications, acceptance checks, decisions, open risks and implementation maps. Trace the affected journey from acceptance criteria through consumers, producers, storage, interfaces and tests. Check equivalent behavior across supported platforms by default. Include failure, interruption, retry, recovery, accessibility and user-facing feedback. Compare triggers, wording, actions, progress and recovery. Check current platform guidance and explain exclusions. A screenshot alone does not limit scope.

For specification reviews inspect the requested comparison range, relevant history, staged and unstaged changes separately and new files. Compare approved intent with source, tests and observations. Preserve pending requirements and intentional edits. Report discrepancies, consequences and missing evidence for decision.

Verify the deployed revision and configuration before drawing conclusions about live behavior. Before behavior changes establish concrete examples of success and failure. For defects compare expected and actual behavior, reproduce where feasible, correct root causes and define a regression check. Resolve consequential ambiguity with the Owner. For substantial work state constraints, non-goals, a short plan, checks and recovery. Persist plans only where continuity or coordination requires them.

Work in focused, traceable increments. Use clear responsibilities, explicit interfaces, observable behavior and independently testable boundaries. Prefer established native capabilities and maintained portable alternatives. Respect the Owner’s model choice. Justify dependencies, abstractions and automation by demonstrated need, risk and ongoing cost.

Preserve compatibility, privacy, accessibility, data integrity and unrelated behavior. Keep secrets, signing material, recordings and sensitive logs out of commits. Use synthetic fixtures and sanitized diagnostics. Separate development, test and production. Never substitute a live system for an unavailable test environment.

## Verify by risk

Use focused checks for isolated low-risk work. Otherwise start with the project’s portable suite where available, then exercise applicable risks. Compare actual results with acceptance criteria, affected contracts and failure paths.

| Change | Evidence to obtain |
|---|---|
| Documentation or automation | Verify accuracy, nested links, examples, commands and rendered meaning. Exercise a failing case for changed checks. Skip unrelated builds for text alone. |
| User interface | Exercise served assets and interactions, accessibility, navigation, supported platforms and recovery. Build affected native targets. |
| Shared logic or protocol | Check every affected consumer, integration, invalid input, contention, cleanup, security and compatibility. |
| Lifecycle or persistence | Exercise cancellation, partial results, restart, preserved data and a second successful operation. |
| Timing or performance | Compare against a known-good revision under matched conditions. Measure sustained behavior, resource peaks and completion separately. |
| Hardware or live dependency | Use authorized real-world evidence for physical claims. Identify simulation limits. |

Favor fast deterministic tests and representative integration checks. Prefer actionable failure messages and checks runnable in isolation. Automate critical invariants and recurring regressions where justified. Investigate failures, correct causes within scope and rerun affected checks. Never weaken safeguards to obtain a pass. Continue independent checks when one is blocked. Missing mandatory evidence blocks its stage. State the revision, missing capability, safe next check, expected evidence and residual risk.

## Commit and publish

Implementation alone stays local. Use a dedicated task branch and reviewed PR into the verified default branch unless another target is authorized. Authorized proposals to the designated governance fork may be pushed to a review branch. Upstream approval and integration remain human-only. A request to open a PR authorizes the necessary task-branch push and opening or updating the PR. Leave it open. Explicit authorization to land includes the agreed PR, review, merge and safe cleanup. Honor narrower limits and stricter approvals.

In a checkout, before each commit fetch again and independently verify the remote base and assigned branch. Stop on movement or unrelated changes. Review the complete outgoing range and diff, including staged, unstaged and new files. Stage only intended changes and inspect the staged result. For consequential changes perform a separate adversarial pass through failure and recovery. Seek independent review when authorized and distinguish it from self-review.

For private instance notes follow [automatic shared memory](CONSTITUTION.md#automatic-shared-memory). Project notes follow the PR path unless the Owner authorizes a project-specific direct memory exception. Only purely factual records of existing decisions, observations, risks or evidence qualify. Classify by content. Instructions, specifications, procedures, implementation, tests, configuration, automation and mixed changes require review. Never split changes to evade it.

For an authorized exception, verify the entire outgoing range contains only eligible changes. Commit on the verified default branch and push by fast-forward only if repository controls permit. Stop on movement or rejection. Preserve local work and verify the remote result.

## Review and integrate

Review the published diff, record findings and checks, resolve feedback within scope and verify the actual PR head and base. When authorized to land, monitor required checks through completion. Missing, skipped, pending or failed expected checks, unresolved blocking feedback or absent approvals block integration. Repeat affected checks and review after base or head changes.

For GitHub verify automatic deletion of merged branches at setup, source changes, activation, implementation startup and health review. Report disabled or unknown settings. Require it before landing. Settings changes need Owner approval.

Immediately before merging reconfirm the reviewed head and base. Use GitHub **Rebase and merge** for that head. If unavailable, stop unless the Owner explicitly approves another permitted method. Other hosts require an approved equivalent. Never bypass review by direct push.

Verify the merged PR, original reviewed head and resulting remote target, accounting for rewritten commit IDs. Confirm automatic branch deletion. If necessary, delete only the authorized dedicated same-repository task branch with a lease on the reviewed tip. Preserve shared, protected, default, changed or uncertain branches.

Fetch with pruning and safely fast-forward the local default branch. Confirm the remote result before local cleanup. Remove only a verified task branch at the reviewed tip after confirming all work is preserved. If safe deletion refuses solely because rebase changed commit IDs, forced local deletion is limited to that verified branch. Confirm both local and remote outcomes.

## Deploy and recover

Merging grants no deployment or release authority. Verify explicit authorization, service owner, running revision and configuration, reviewed artifacts, linked identities, dependencies, capacity, backups and viable restore steps. Preserve installed clients and user data. Verify mixed-version compatibility in both directions or coordinate a matching rollout.

Wait for a safe idle state and protect in-flight work. Check health, representative journeys, saved results, repeat operation and required physical acceptance. Tag or release only after acceptance and authorization. On failure contain harm, preserve sanitized evidence and partial results, restore a known-good version and configuration when safe and approved, then repeat acceptance. Report unresolved impact.

## Reassess and report

Establish a baseline at authorized setup. On reassessment compare representative work since the baseline with fresh adoption. Trace a journey through intent, implementation, failure, recovery and verification. Check fresh-session readiness, environment drift, duplication, stale records, unused tools, verification cost and gaps in enforcement. Use evidence of defects, repeated effort, interventions and resource use before claiming trends.

Rank improvements by impact, risk and effort. Preserve justified exceptions. Compare onboarding and the primary journeys against the specification. Distinguish historical evidence from obsolete guidance. Record revisions, comparison range, findings and gaps in existing records only when authorized.

Report results first. For substantial work identify revisions, affected files, change summary, checks and commands, user impact, assumptions, residual risks and next actions. Distinguish static review, tests, builds, simulations, hosted runs, interactive checks and physical evidence. Report proposed, local, published, merged and deployed states per target, including recovery or incomplete cleanup.
