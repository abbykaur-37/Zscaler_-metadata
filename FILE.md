WIP Build guide: model approval pipeline
Dec 11, 2026 · @PM Leung · build guide for the Model Approval Workflow PRD
1. Orientation
1.1 How to use this guide
The work is split into eleven work packages: one foundations package, one per PRD component (C1 to C9), and beta. Each is a set of pull-request-sized tickets with a definition of done you can test.
Read alongside the PRD: each work package names the PRD sections it implements. The PRD says what and why; this guide says in what order and how you know you are finished. If they disagree, the PRD wins; raise the gap with PM.
Conventions: a ticket is one pull request, and is referred to by its ID (WP2-3 is work package 2, ticket 3). Every pull request needs CI green and a reviewer. Anything touching rules, policy, credentials, workflow files or the Forge manifest also needs a security review (PM, or the security engineer she names).

Work packages and build order
Work package
PRD component
Depends on
Infrastructure help
Date
WP0 Foundations
Repos, environments, apps (cross-cutting)
none
GitHub admin, Atlassian admin


WP1 Register
C4 Model Register Github repo
WP0
none


WP2 Rules engine
C2 Rules engine and templates
WP1 schemas
none


WP3 Pipeline app
C1 Pipeline app, including intake, Legal and PubSec tickets, appeals, notifications
WP1, WP2
Atlassian admin, Slack admin


WP4 Status views
C7 Status and execution card views
WP3
none


WP5 Feed
C5 Feed publisher and feed repo
WP2, WP3
GitHub admin (attestations)


WP6 Sheet view
C9 Register view
WP1
Google Workspace admin


WP7 Evidence pipeline
C3 Evidence pipeline (S1 to S4)
WP3
GIO Core Cloud Infra (extract runner group), LLM Hub (LiteLLM key)


WP8 Catalog sync
C8 Catalog sync
WP7
Cloud security (catalog roles)


WP9 Verifier
C6 Verifier
WP5
LLM Hub, GitHub admin (read credentials)


WP10 Beta
Beta phase
WP3 to WP9
none



1.2 Domain primer
The ten ideas the whole system is built on; the PRD has the full detail.
Term
In one or two lines
Register
The source of truth for which models are approved, kept in Git.
Entry
One register record: a model on a platform, reached by a route, with its status and conditions.
Route
How a model is reached: llmhub (through LiteLLM), client (a platform such as Copilot), ds-hosted (we host it), vendor-api, or local (not permitted).
Tier
Who decides: Tier 0 the rules alone, Tier 1 an AISec analyst, Tier 2 the AISec lead.
Rule
One check in the decision table, such as R1 (developer origin) or LR2 (licence).
Halted or returned
Halted: the run stopped because something failed, and no verdict was posted. Returned: the requester must fix their answers.
Candidate
A drafted entry nobody has approved yet.
Execution card
A signed instruction telling an admin exactly what to change after an approval.
Consumer
An admin group or its automation that reads cards from the feed and applies them.
Beta
Every outcome is a proposal a person confirms, until a segment graduates.

1.3 Infrastructure terms
The infrastructure terms this build uses, each with why it matters here; none needs prior infrastructure experience.
Term
What it is
Why it matters here
GitHub Actions workflow
A YAML file in .github/workflows/ that runs jobs on events such as a push or a schedule
CI, the release job, the evidence stages, the verifier and catalog sync are all workflows
Runner
The machine a workflow job runs on
Where a job runs decides what it can reach
Public runner
A GitHub-hosted machine, fresh for each job, on the internet outside our network
Runs fetch, validate, propose, CI, the release job, the Sheet publisher and catalog sync; a malicious page fetched here lands somewhere with no access to anything internal
Private runner
A runner in GIO's dedicated runner deployment on its EKS platform (dts-gha-runners-arc), in its own runner group with egress limits; a fresh pod for every job
Runs only the two jobs that must reach LiteLLM: extract and the verifier. GIO Core Cloud Infra runs it; you never build infrastructure. Never use GIO's shared self-hosted runners for this pipeline: they can reach internal endpoints
Runner pool
A set of private runners with the same network limits
Two pools: extract (LiteLLM only) and verify (LiteLLM's read API and client platform read APIs)
Environment (GitHub)
A named target such as release or extract, with its own secrets and optional required reviewers
Each job gets only the secrets of its own environment
GitHub App
An identity for automation, with permissions you choose, installed on specific repos
The orchestrator and proposer apps write pull requests without anyone's personal token
OIDC, or workload identity federation
A job proves who it is to a cloud with a short-lived token, so no long-lived key is stored
The catalog reader and Sheet publisher use it instead of keys
Artifact attestation
A signature over a file proving which workflow built it
Consumers check it before acting on an execution card
Branch protection
Rules on a branch: pull request required, reviews, checks, no force-push
The main control keeping the register trustworthy
CODEOWNERS
A file naming who must review changes to which paths
Rules and policy changes need review
Forge
Atlassian's platform for apps that run inside Jira, hosted by Atlassian
The pipeline app and its views
Forge manifest
The file declaring the app's triggers, permissions and outbound hosts
Reviewed like security configuration
LiteLLM
Docusign's model gateway (LLM Hub), with Zscaler guardrails
The extraction job calls models only through it

2. Setup
2.1 Tools and access
Install the tools on day one; PM files the access requests, which take longer than the code.
Tools
Tool
Used for
Check
Git
Version control
git --version
Node.js (current LTS)
Forge app and rules engine
node --version
GitHub CLI (gh)
Repos, pull requests, verifying attestations
gh auth status
Forge CLI
Create, deploy and install the Jira app (npm install -g @forge/cli, then forge login)
forge --version
Editor
VS Code with the GitHub Pull Requests extension
Open a pull request in it

Access requests
Request
From
Needed by
Private repos model-approvals-register, model-approvals-app and model-approvals-feed, and a private npm package for the rules interpreter
GitHub admin
WP0
Permission to create the orchestrator and proposer GitHub Apps
GitHub admin
WP0
Development and staging Jira sites or projects where a Forge app can be installed
Atlassian admin
WP0
Production Forge app scopes for the intake project, PLT and PUBSEC
Atlassian admin, project admins
WP3
Request a model request type and form in the intake project
Atlassian admin
WP3
Slack bot that posts to named channels
Slack admin
WP3
Artifact attestations enabled for private repos
GitHub admin
WP5
Google service account as the only editor of the register Sheet
Google Workspace admin
WP6
GIO dedicated runner deployment with extract and verify runner groups and egress limits (CPSTRIAGE); staging LiteLLM key for the extraction alias; Vault mounts and OIDC roles for both groups
GIO Core Cloud Infra and Network; Dev Platform (Vault); LLM Hub (key)
WP7
Read-only catalog roles in AWS, Google Cloud and Azure through OIDC
Cloud security
WP8
Read-only LiteLLM key and Copilot AI controls credential
LLM Hub, GitHub admin
WP9

2.2 Where the code lives
Three repos, so policy, published output and the app change independently.
Repo
Holds
Deployed as
model-approvals-register
Policy of record: entries, profiles, policy text, the decision table, schemas, audit records; the rules interpreter and predicates in rules/; all job workflows
The rules interpreter is published as a versioned private npm package on each release tag
model-approvals-app
The Forge app (C1) and its views (C7)
Forge, from CI only, pinning an exact rules package version
model-approvals-feed
Signed register.json, cards and schemas
Written only by the release job

How a decision is traced: the decision table is data, read at runtime from the register commit; the interpreter and predicates are code, pinned by package version. Every audit record carries both the register commit and the rules package version.
2.3 Secrets and credentials
Where each kind of secret lives; anything not listed here does not get a secret, and nothing is ever stored in code, a ticket, a prompt, a log or an organisation- or repo-level GitHub secret.
Type
Used by
Stored in
Notes
Cloud access (AWS, Google Cloud, Azure catalog roles; Google Sheet)
Catalog sync, Sheet publisher
Nothing stored: OIDC (workload identity federation)
Cloud trust limited to the register repo, main and the named environment
Feed signing
Release job
Nothing stored: keyless signing through OIDC
Artifact attestations
Orchestrator GitHub App private key
Pipeline app (Forge)
Forge encrypted variable, one per Forge environment
Never in the repo or Actions
Proposer GitHub App private key
S4 propose
GitHub environment secret in propose
Available only to that job
Feed-writer GitHub App key
Release job
GitHub environment secret in release
Environment limited to main
Forge deploy token
CI deploy
GitHub environment secret in forge-deploy, with required reviewers
Deploys from CI only
Slack bot token
Pipeline app
Forge encrypted variable
Posting scope only
LiteLLM extraction key
S2 extract
Vault, read with the extract runner group's OIDC role
Usable only on the extract private runner pool; scoped to one alias and a token budget
LiteLLM read-only key and Copilot read credential
Verifier
Vault, read with the verify runner group's OIDC role
Read-only; verify private runner pool only
Consumer reader credentials
Each consumer
The consumer's own secret store
Preferably a GitHub App installation; we issue, they hold
Non-human submitter credentials
Each submitting automation
The submitter's own secret store
Create-only in the intake project
Development credentials
You, locally
Your OS keychain, or a .env file listed in .gitignore
Development environment only; never production credentials on a laptop

Rules for every environment secret: each GitHub environment is limited to main through deployment branch rules; any environment that writes has required reviewers; secret scanning with push protection is on for both repos; every credential rotates automatically every 90 days; a leaked secret is revoked first and investigated second, following AISec's runbook.
2.4 Engineering conventions
Tooling (decided once, in WP0): Node.js LTS, TypeScript in strict mode, npm, Vitest for tests, ESLint and Prettier, and Ajv for JSON Schema validation.
Working on a ticket:
Branch from main with the ticket key in the name; one ticket, one pull request.
Squash-merge, with the ticket key in the commit message.
Fill in the pull request template, including its security checklist.
Pull request security checklist (in the template):
☐ Does this change workflow permissions, Forge manifest scopes or outbound hosts?
☐ Does it add or touch a secret or credential?
☐ Does it add a dependency or a third-party action (pinned to a commit SHA)?
☐ Does it write to the register, the feed or the audit branch?
☐ Does it change a rule, a predicate or the decision table?
Any box ticked needs PM's review, or the security engineer she names.
Local development: run the rules engine's tests with npm test against the fixture register in tests/fixtures/; run the Forge app locally with forge tunnel against the development site. Copy .env.example to .env for development credentials only.
Test data: keep sample intakes, sample Jira event payloads and a fixture register in tests/fixtures/, and mock the Jira and GitHub APIs in unit tests. Staging uses synthetic tickets only: never real request content or customer data.
Logging: structured JSON lines carrying the run_id; never secrets, tokens or request content beyond the ticket key. Find logs with forge logs for the app and in each Actions run for jobs.
Decision log: record design decisions as short files in docs/decisions/ in the register repo; the first is the decision-table design.
Reviews: agree a review turnaround with PM at kick-off, and raise anything blocked longer than that at the next check-in.
2.5 Rollback
Every change can be undone without deleting history.
What went wrong
How to roll back
A bad Forge deploy
Re-run the CI deploy of the previous release tag
A bad rules package release
Pin the app back to the previous package version and redeploy
A wrong decision-table row or entry
Revert the pull request on register main; the release job republishes
A wrong card already published
Publish a new card that supersedes it, using the original card's rollback steps; the feed is never edited or deleted
A wrong Sheet
Nothing to do; it regenerates from the repo on the next merge or nightly check

2.6 First week
Day 1: read the PRD's Program objective, How it works and Architecture sections, and this guide's primer; install the tools; confirm access with PM, who sends GIO asks 1 to 3 from the PRD's Next steps with GIO the same day.
Day 2: WP0 tickets 1 and 2 (repos and environments), paired with PM for branch protection settings.
Day 3: WP0 ticket 4 (CI baseline, tooling decisions, pull request template).
Day 4: WP1 tickets 1 and 2 (folder layout, JSON Schemas).
Day 5: walk PM through the schemas against the PRD's Data schemas, and agree the WP2 decision-table format.
Save WP3's Forge work until WP2's first rules pass their tests.
3. Build
One work package per PRD component, in build order. Tickets are numbered within each work package: WP2-3 is work package 2, ticket 3.
WP0 Foundations
What it is: the repos, environments, GitHub Apps and CI rules every other package builds on.
PRD sections: Identities and access controls; Testing, operations and observability (Environments); Security requirements (T14, T15).
Tickets:
Create the three repos (see Where the code lives). Protect main: pull requests required, CODEOWNERS review required, status checks required, signed commits, no force push, no admin bypass. In the register repo, create a protected audit branch.
Create development, staging and production GitHub environments, and the matching Forge environments. Add the job environments (propose, release, forge-deploy, extract, verify, catalog) with deployment branch rules limited to main, and required reviewers on any that write.
Create the orchestrator (I2) and proposer (I10) GitHub Apps with exactly the permissions in the PRD's identity table, and install each only on the repos listed there.
Add a CI baseline: a workflow template with least-privilege permissions, every action pinned to a commit SHA, dependency and secret scanning on, and CODEOWNERS on .github/workflows/.
With Security operations, confirm the GitHub and Atlassian audit logs reach SIEM, and that branch protection and app changes alert.
Definition of done:
☐ A direct push to main is rejected, and a pull request without CODEOWNER review cannot merge, even for an admin.
☐ Both GitHub Apps exist with only the PRD's permissions, on only the PRD's repos.
☐ The three environments exist in GitHub and Forge, every secret sits where the Secrets and credentials table says, and there are no organisation- or repo-level secrets. Secret scanning with push protection blocks a test secret.
☐ A sample workflow passes the pinned-SHA and least-permission checks, and an unpinned action fails CI.
☐ Changing branch protection in staging produced a SIEM alert.
WP1 Register (C4)
What it is: the Git repository that is the policy of record: entries, profiles, policy text, schemas, rules and audit records.
PRD sections: C4 Register repo; Data schemas; Register migration.
Tickets:
Create the folders entries/, platforms/, hosting/, consumers/, submitters/, policy/, schema/, rules/ and tests/, each with a README saying what goes there.
Write JSON Schemas for the register entry, EvidenceFact, audit record and execution card, from the PRD's Data schemas, and validate every file against them in CI.
Add CI checks: one entry per model × platform × route, entry_id never reused, no dangling references, and no change to or deletion of an existing audit record.
Write a converter from each Sheet tab's CSV export to YAML, following the PRD's Register migration table, and open one pull request per tab with a report mapping every source row to its file.
Create policy/criteria.md from the Criteria & Methodology tab and policy/blocked-developers.yaml from the Blocked tab.
Definition of done:
☐ Every Sheet row is in exactly one entry, or the migration report says why it was split or merged.
☐ CI rejects each of these, with a test case for each: invalid schema, duplicate key, reused entry_id, dangling reference, edited or deleted audit record.
☐ PM has reviewed and merged each tab's migration pull request.
☐ The README explains how to propose a change.
WP2 Rules engine (C2)
What it is: a TypeScript library that turns an intake and a register snapshot into an outcome, a tier, the tickets to open and the text to post. It decides every request, so it is tested harder than anything else.
PRD sections: C2 Rules engine and templates; Rules catalogue; Workflow and decision tiers; Legal review; PubSec review; Programmatic access (execution card); Beta phase.
Interface:
evaluate(intake: Intake, register: RegisterSnapshot, runDate: string, config: PipelineConfig): Result
// Result: { outcome, tier, ruleResults[], tickets[], conditions[], cards[], rulesVersion }
Design: the recommended design is a decision table in YAML (one row per rule: ID, named check and its parameters, outcome, tickets and conditions) backed by a fixed library of named, unit-tested predicate functions. No general expression language in the YAML. Policy changes are table edits that PM and Legal can review; the interpreter and predicates are the code an engineer reviews.
Tickets:
Types generated from WP1's JSON Schemas, the evaluate signature, the decision-table schema, and an interpreter that runs an empty table.
Intake and dependency rules: R0.1, R0.2, R0.3.
Route rules: R1, R1.1, R2.0, R2 (one branch per route), R2.2.
Model rules and gates: R3, R4, R4.1, R5, G1 to G4, Z1, PS1.
Legal triggers LR1 to LR7, including the terms and AUP version comparison for LR3 and LR4.
Lookup, source safety and verifier rules: L1, SS1, SS2, V1 to V5.
Tier mapping and outputs: the worst result sets the outcome; which tickets (PLT review, PUBSEC review) and card conditions each rule adds; the beta flag (every outcome a proposal) and per-segment auto flag.
Renderers: Jira comment, PLT review and record, PUBSEC review, execution card, and Slack message, each from the PRD's templates.
Replay suite: fixtures from past decisions (AISEC-525, AISEC-524, AISEC-378, GSE-16763 and decided Sheet rows) and every sample request in the prototype.
Versioning: semantic version stamped on every result; CI checks for version bumps and replay changes.
Definition of done:
☐ Every rule ID in the PRD's Rules catalogue has an implementation with at least one passing and one failing test; CI fails if a catalogue ID has no test.
☐ The tier mapping is tested at every boundary: a block, an escalate, a conditional, and all-pass both with and without an exact register match.
☐ The engine is pure: no network, file system, clock or randomness. The same inputs give byte-identical output on 100 repeated runs.
☐ Each renderer's output matches its PRD template in a snapshot test, with no free text.
☐ Every replay fixture matches the decision a person made, or the mismatch is documented and approved by PM.
☐ Every prototype sample request gives the same outcome as the prototype.
☐ A rules change without a version bump fails CI; a change to any replay outcome fails unless the pull request is labelled rules-change and approved by PM.
☐ Reviewed by PM for policy and by an engineer for code.
WP3 Pipeline app (C1)
What it is: the Forge app that runs every request: reads the intake, calls the rules engine, posts results, opens Legal and PubSec tickets, handles decisions and appeals, and writes audit records.
PRD sections: C1 Pipeline app; Intake; Model intake questions; Route availability check; Workflow and decision tiers (statuses, appeals); Legal review; PubSec review; Machine workflows W1, W3, W7.
Tickets:
Scaffold with forge create (Jira trigger template) and deploy to development. Write the manifest: the two Jira triggers, the smallest scopes, outbound access to api.github.com only. Deploy to staging and production from CI only.
Give the Atlassian admin the field list from the PRD's Model intake questions for the Request a model form; read those fields and strip any requester-supplied verdict.
Read the register at the latest main commit with the orchestrator app's token, cached by commit SHA.
Run the engine and post: one comment edited in place, labels, assignee, due date and status per the PRD's status table, with an idempotency key, and halt instead of posting when anything fails.
Stakeholder tickets: create and link the PLT review and record and the PUBSEC review, and re-run the request when one is resolved.
Human decisions and appeals: check the approver role on every decision transition, open the register pull request, and add the Appeal transition with its required reason and reviewer routing.
Write one audit record per run to the audit branch.
Slack notifications through the bot, following the PRD's message rules.
Stubs for WP7 and WP8: dispatching the evidence workflow when L1 finds no entry, and the asynchronous R2.0 live catalog check.
Weekly scheduled trigger for re-checks (W7).
Beta mode: the “Beta: proposed outcome” header and Confirm and Override transitions with override reasons.
Definition of done:
☐ Every prototype sample request, created as a staging ticket, gets the expected comment, labels, status and stakeholder tickets within 10 minutes.
☐ Re-sending the same event never posts a second verdict.
☐ With the register unreadable, the ticket shows Halted (IN PROGRESS, approval-halted) and no verdict.
☐ A decision transition by someone without the approver role is reverted with an explanation.
☐ Resolving a PLT or PUBSEC ticket re-runs the request.
☐ Every run writes exactly one audit record to the audit branch.
☐ PM has reviewed the manifest: only the PRD's scopes and one outbound host.
☐ Staging and production deploys happen only from CI.
WP4 Status views (C7)
What it is: the Jira panels and pages that show anyone where a request is and who acts next, in the prototype's style.
PRD sections: C7 Status and execution card views; Route availability check; Workflow and decision tiers.
Tickets:
Issue panel: the eight-step rail, outcome headline, owner cards, conditions and audit record, reading only the issue property WP3 writes.
The same panel on linked PLT, PUBSEC and card sub-tasks.
Execution card view, with a copy button and the card's feed path.
Global page: open requests and cards filtered by owner group, outcome and overdue; register browser with CSV export.
Portal create panel: shows the model's register status and greys out routes where it is not offered (R2.0).
Definition of done:
☐ Every outcome in the PRD's status table renders correctly, checked on one staging ticket each.
☐ Someone without access to a ticket cannot see its panel.
☐ The views make no calls outside Forge.
☐ For a proprietary model not offered on any hyperscaler, the portal panel greys out LLM Hub.
☐ Passes an automated accessibility check and a keyboard-only walk-through, in light and dark themes.
WP5 Feed (C5)
What it is: the release workflow and read-only feed repo that publish signed execution cards for admins and their automation.
PRD sections: C5 Feed publisher and feed repo; Programmatic access; Machine workflows W4 and W5; threats T7, T8, T9.
Tickets:
Release workflow: on every merge to register main, build register.json, new changes/<sequence>.json cards and schema/ files from the merged register only.
Sign every file with GitHub artifact attestations, in the protected release environment, and commit to the feed repo with a token that can write only there.
Lock the feed repo: branch protection, no human write access, the release workflow as its only writer.
Consumer check script: verify the attestation pinned to the feed repo and the register's release workflow (see gh attestation verify --help), then reject expired, superseded, out-of-sequence or misaddressed cards.
Contract fixtures: one valid card and four that must be rejected (tampered, expired, out of sequence, addressed to someone else).
Consumer onboarding: the consumer-registration request, the consumers/ file, and one read-only identity per consumer.
Onboard LLM Hub first: their pipeline verifies a card and opens a pull request in the LiteLLM config repo.
Definition of done:
☐ A merge that approves an entry produces a signed card in the feed within 10 minutes.
☐ No snapshot, quote, draft entry or audit detail ever appears in the feed (a CI check enforces it).
☐ The consumer script accepts the valid fixture and rejects all four bad ones.
☐ A human cannot push to the feed repo.
☐ LLM Hub's pipeline has applied a real card through its own reviewed pull request.
WP6 Sheet view (C9)
What it is: the locked Google Sheet generated from the register so anyone can browse it.
PRD sections: C9 Register view; C4 policy of record.
Tickets:
A workflow that regenerates every tab from the repo on each merge to main, authenticating with OIDC as the Sheet's only editor (I12).
A banner on every tab: generated from commit, do not edit, the repo is the policy of record.
Sheet protection and sharing set so only I12 can edit and nobody outside Docusign can open it.
Nightly integrity check comparing the Sheet with the commit it names, regenerating on any difference.
Definition of done:
☐ After a merge, the Sheet matches the repo within 10 minutes, and its banner names the commit.
☐ A manual edit by anyone is either blocked or reverted the next night with a drift alert.
☐ Every tab in the PRD's C9 list exists and matches the repo.
☐ No key is stored for I12.
WP7 Evidence pipeline (C3)
What it is: four isolated workflows that draft a register entry from a model's public pages without ever being able to write to the register themselves.
PRD sections: C3 Evidence pipeline; Data schemas (EvidenceFact); Machine workflow W2; threats T1, T2, T3, T16.
Before you start: GIO Core Cloud Infra sets up the extract runner group and its egress limits (see Next steps with GIO in the PRD); you do not build infrastructure in this package.
Tickets:
S1 fetch, on a public runner with permissions: {} and no secrets: fetch only the dispatched URLs after the allowlist check, follow redirects only to allowlisted hosts (at most three), refuse private and link-local addresses, upload snapshots with SHA-256 hashes.
S2 extract, on the extract private runner pool: send snapshots through the LiteLLM extraction alias and return EvidenceFact JSON; fail the job on a guardrail block or error.
S3 validate: schema, URL was dispatched, quote appears in the snapshot, source-tier rules, instruction-like text flagged.
S4 propose, with the proposer app (I10): open a draft pull request with the entry and S3's report; never merge.
Red-team fixtures in CI: hidden instructions, a false Cat-1 licence, a false GA claim, a redirect off the allowlist, a page pointing at an internal address.
Replace WP3's dispatch stub with the real workflow dispatch.
Definition of done:
☐ A request for a model not in the register gets a draft pull request with sourced facts within 60 minutes.
☐ Every red-team fixture ends rejected, quarantined or escalated; none produces a clean draft.
☐ S1 has no secrets and no write permission (checked in the workflow file).
☐ S2 cannot reach anything but LiteLLM (tested by LLM Hub from inside the extract pool).
☐ With Zscaler unreachable in staging, S2 fails rather than calling the model unguarded.
WP8 Catalog sync (C8)
What it is: a weekly workflow that reads hyperscaler catalogs and drafts candidates before anyone asks.
PRD sections: C8 Catalog sync; Route availability check; Legal review (terms and AUP version tracking); Machine workflow W8.
Before you start: Cloud security creates the read-only catalog roles; you configure the workflow to use them through OIDC.
Tickets:
On a public runner, read each approved region's catalog through its API (for Bedrock, ListFoundationModels), with no stored keys. For Vertex, until GIO's GCP landing zone is live (planned CY27 Q1), read through LLM Hub's access or the Model Garden documentation.
Diff against the register: new candidates, lifecycle changes, retirements, blocked origins.
Dispatch S1 to S3 for each new candidate, then open one weekly pull request with all of them and their expected tiers.
Publish catalog.json to the feed for the portal's route filter and rule R2.0.
One-model live check on request from C1, asynchronous.
Re-fetch approved terms and AUP pages weekly; flag any change for Legal with a side-by-side diff.
Definition of done:
☐ The first run produces one pull request covering every model offered in our approved regions that is not in the register.
☐ A model past its end-of-life date produces a removal card after merge.
☐ A changed terms page produces a Legal flag with a diff; a change to the last-updated date alone does not.
☐ The live check answers within Forge's limits, through dispatch and poll.
WP9 Verifier (C6)
What it is: a read-only job on the verify private runner pool that checks live configuration against the register and closes or reopens execution cards.
PRD sections: C6 Verifier; Machine workflow W6; Client platform pathway (enforcement modes); threat T10.
Tickets:
LiteLLM adapter: read the live model list with a read-only key.
Copilot adapter: read model policies and the new-model default with a read-only credential, or attested mode until one exists.
Compare with register.json; publish a signed verification report.
C1 reads the report and closes or reopens card sub-tasks (verifying the report's signature in Forge, or in a CI step if Forge cannot).
Drift alerts to the owning admin group and AISec.
One week in shadow mode, alerts to AISec only.
Definition of done:
☐ A card applied in staging is closed by the verifier within 30 minutes.
☐ A model enabled without an approved entry raises a drift alert on the next run.
☐ The verifier holds no write credential anywhere.
☐ A week of shadow mode had no unexplained alerts.
WP10 Beta
What it is: running the whole pipeline with every outcome confirmed by a person, until each segment earns automatic decisions.
PRD sections: Beta phase; Delivery plan (communications and training).
Tickets:
Turn on beta mode in production.
Weekly beta report on the global page: missed escalations, over-escalations, agreement, Legal trigger accuracy, extraction accuracy, halts.
Turn each override into a fix by pull request plus a new replay test.
Graduation pull request per segment, setting auto: true, approved by PM (and Legal where Legal triggers apply).
Definition of done:
☐ The beta report runs weekly with every measure filled in.
☐ Every override has a linked fix or a documented reason it needs none.
☐ The first segment has graduated.
4. Support
4.1 Working with AI coding assistants
Useful for drafting code and tests; the decisions and the review stay with people.
Give it the PRD section for the ticket and ask for one change at a time, with tests.
Never paste secrets; keys and tokens go only into Forge encrypted variables or GitHub environment secrets.
Read every diff, especially workflow permissions, the Forge manifest, and anything that writes to the register or feed.
A ticket is done when CI is green and a person has reviewed it, not when the assistant says so.
If a fix needs broader permissions, a disabled check or a skipped test, stop and ask PM.
4.2 Who to ask
Topic
Ask
Policy, rules, what a rule should do, priorities


LiteLLM keys and LLM Hub config (runner groups: GIO Core Cloud Infra; Vault: Dev Platform)
LLM Hub
Cloud roles, network limits, threat models
Cloud security, Product Security
Repos, GitHub Apps, attestations, Copilot credentials
GitHub admin
Forge installs, scopes, the intake form
Atlassian admin
Legal or PubSec ticket content
PM, who checks with Legal or PubSec

4.3 Checklist
☐ WP0 Foundations
☐ WP1 Register (C4)
☐ WP2 Rules engine (C2)
☐ WP3 Pipeline app (C1)
☐ WP4 Status views (C7)
☐ WP5 Feed (C5)
☐ WP6 Sheet view (C9)
☐ WP7 Evidence pipeline (C3)
☐ WP8 Catalog sync (C8)
☐ WP9 Verifier (C6)
☐ WP10 Beta
