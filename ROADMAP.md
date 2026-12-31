# Auton Roadmap

Status: active product roadmap  
Updated: 2026-12-31

The 1.0–1.5 feature baseline is delivered. Version 2.0.2 is a [packaging-only release](docs/release-2.0.2.md). Version 2.0.1 requires [Sonicprobe 0.3.66 for outgoing mail headers](docs/release-2.0.1.md). Version 2.0.0 [requires authentication and explicit client-input permissions by default](docs/release-2.0.0.md). Version 1.3.7 adds an [offline migration check](docs/release-1.3.7.md). Version 1.3.6 adds [2.0 migration warnings](docs/release-1.3.6.md). Version 1.3.5 adds a [request body read deadline](docs/release-1.3.5.md). Version 1.3.4 adds [daemon and HTTP hardening](docs/release-1.3.4.md). Version 1.3.3 includes the bounded
OIDC exchange fix from 1.3.2, shared terminal primitives and corrected executable
version identities. Historical milestone descriptions below
are not a list of features still waiting for implementation. Registry and website
delivery are checked separately for every release.

Auton is evolving from a remote command helper into a complete distributed remote-execution product while keeping a clear separation between the **auton client** and the **autond daemon**.

This roadmap focuses only on Auton itself.

## Product direction

Auton should make it easy to:

- execute programs and command lines remotely;
- observe current and completed jobs;
- inspect outputs and failures;
- work with several `autond` instances from one client;
- run explicit multi-target operations;
- preserve safe execution and clear retry semantics;
- keep CLI usage lightweight while adding a richer operator interface;
- provide a dedicated public website and documentation entry point.

The product remains split into two responsibilities:

```text
auton
├── RemoteClient
├── CLI
└── TUI / ncurses
        │
        ├── autond-01
        ├── autond-02
        └── autond-03

autond
├── HTTP API
├── JobService
├── endpoint definitions
├── command execution
└── local job state
```

## Milestone 1 — Local daemon visibility

Extend `autond` so clients can inspect its state without changing the current execution model.

Implemented capabilities:

- list jobs;
- filter jobs by state and endpoint, with visibility restricted to the caller's own jobs;
- inspect detailed job status;
- list configured endpoints;
- expose daemon health;
- expose basic runtime statistics;
- preserve current authentication and ACL checks;
- keep existing `run` and `status` behavior backward compatible.

Implemented API routes:

```text
GET /jobs
GET /jobs/<endpoint>/<id>
GET /endpoints
GET /health
GET /stats
```

Endpoint discovery is implemented through the existing authenticated `/endpoints`
catalogue and current endpoint ACLs. Optional explicitly published descriptions
appear in TUI and web selection; private plugin configuration is never serialized.
Endpoints without metadata keep their previous response shape. Parameter schemas
and generated forms are implemented in the 1.2.0 release, with execution-time validation.

Exact routes remain implementation details and must respect existing HTTP conventions.

## Milestone 2 — Auton TUI

Initial read-only implementation: `auton --tui`. The **auton client** provides
a pinned `DaemonClient` visibility adapter alongside the execution `RemoteClient`,
a terminal-independent background monitor, and a curses presentation layer.
Single-daemon inspection is the default; Milestone 3 adds explicit aggregation.

The initial TUI provides:

- daemon selection;
- endpoint browsing;
- running jobs;
- queued jobs;
- completed jobs;
- stdout/stderr inspection;
- job details;
- live refresh;
- filtering/search;
- clear health/API errors for the selected daemon.

Interactive execution is implemented in a separate preparation screen (`e`):
select scoped targets/groups and scenarios/groups or one endpoint, inspect the
full preview, and confirm with `y`. Opening the TUI or applying startup filters
never submits work. Background execution uses OperationService/ScenarioService;
results show separate outputs and skipped/unknown outcomes. Stopping observation
does not cancel remote jobs. Live step progress and explicit private JSON result export are implemented.
Progress remains session-local; stopping observation does not stop remote jobs.
Real terminal screenshots are included in the README.

The TUI must remain a client interface. It must not move UI responsibilities into `autond`.

Example:

```text
AUTON

SERVER       STATUS   RUNNING   QUEUED   COMPLETED
autond-01    OK       2         0        48
autond-02    OK       1         2        36
autond-03    WARN     0         0        57

JOBS
SERVER       UID        ENDPOINT       STATE
autond-01    a827...    ansible        RUNNING
autond-02    b991...    backup         QUEUED
autond-03    c281...    curl           FAILED
```

## Milestone 3 — Multi-autond client view

Implemented: press `a` in the TUI to aggregate explicitly named `--daemon`
connections, or open the Daemons tab. `FleetMonitor` is callable independently
of the terminal and limits concurrent reads to four daemons. Snapshots arrive
incrementally, with visible partial coverage and per-daemon errors. Jobs and
endpoints retain daemon identity; detail/output is pinned to its source daemon.

Important rule:

> Existing multiple-URI behavior is failover, not broadcast.

The aggregated view must therefore distinguish:

- connection/failover configuration;
- read-only aggregation of daemon state;
- explicit multi-target execution.

The implementation is client-side and stateless, with no central persistence.

## Milestone 4 — Explicit multi-target execution

Implemented for 1.0.0: `OperationService` submits one independent
job per explicitly named target, with bounded parallelism and per-target results.
The CLI emits a final JSON operation summary, including output, exit codes,
observation duration, refusal and unknown outcomes. POST requests are not replayed.
Two authenticated daemons are exercised by integration tests. An explicit client
YAML inventory can declare named targets; `--target NAME` and `--daemon NAME`
select entries, and inline `NAME=URI` remains available for ad hoc connections.
Declaring entries never implies execution or broadcast.

Current CLI:

```text
auton --endpoint curl --target autond-01=https://node1 --target autond-02=https://node2 -a https://example.com
```

Never reinterpret existing failover URIs as broadcast targets.

Introduce two levels of identity:

```text
operation_id
  ├── job_id on autond-01
  ├── job_id on autond-02
  └── job_id on autond-03
```

An operation aggregates several independent jobs while preserving each daemon's local execution semantics.

The client should be able to display:

```text
operation deploy-42

✓ autond-01    completed
● autond-02    running
✗ autond-03    failed
```

## Milestone 5 — Operation UX and controls

Improve distributed-operation ergonomics:

- select one, several or all configured targets;
- show per-target state;
- aggregate final result without hiding individual failures;
- preserve raw stdout/stderr per target;
- provide cancellation where safely supported;
- make ambiguous network outcomes explicit;
- never silently replay a possibly accepted POST;
- show elapsed time and completion state per job;
- add filtering and grouping in TUI.

### Named scenarios and job sequences (implemented in CLI)

Keep one job as one command on one daemon. An operation can describe
several ordered steps, each producing a distinct job per selected target.

Provide named, declarative scenarios, initially described in a versioned YAML
file, preferably one file per scenario. A scenario lists ordered steps with a unique step name, endpoint and
arguments. Targets remain an explicit selection, with the same name/origin
validation as multi-target execution. Validate the entire scenario before any
submission. A typical scenario is `preflight -> deploy -> verify`.

Each invocation receives an operation ID; results retain target, step and job
identity, including skipped steps and unknown outcomes. Begin with linear
sequences and bounded concurrency across targets. Do not introduce arbitrary
Python/shell evaluation in the scenario format, a generic DAG engine, implicit
rollback, or a permanent scheduler. An endpoint may still execute a configured
remote script under its normal daemon authorization rules.

Implemented: version-1 scenario YAML, `-s/--scenario`, `-S/--scenario-group`,
validated flat imports and a neutral ScenarioService. One command per target
remains available without a scenario. Interactive preparation is also implemented.

Configuration layout:

- Client `targets.yml`: named daemon origins, selected explicitly at invocation.
- Client `scenarios/<name>.yml`: one versioned scenario and its ordered steps.
- Daemon `endpoints.yml`: optional separate endpoint definitions, command settings
  and endpoint ACLs, loaded by `autond` through root `import_endpoints` (implemented).
  Inline endpoints remain compatible. Catalogues cannot import catalogues; their
  endpoints may import terminal config, vars and users components, with paths
  relative to the declaring catalogue. Duplicate definitions fail startup.

A scenario references endpoint names, never installs endpoint definitions or
changes server permissions. Daemon authentication and endpoint authorization
remain authoritative. Separate client inventories/scenarios from daemon-owned
configuration; do not introduce a mandatory shared configuration service.

- Run steps sequentially on each target; stop that target's sequence on the
  first failed step by default and mark subsequent steps as skipped.
- Allow bounded concurrency across explicitly selected targets. A failed target
  does not stop independent targets by default.
- Preserve each step's job ID, exit code, stdout/stderr, timing and state, and
  provide an operation summary that exposes partial failure.
- Implemented in 1.2.0: explicit per-step `continue_on_error`; failures remain visible.
- A transport timeout means an unknown outcome, not proof of execution failure.
  Reconcile the known job before advancing; never automatically replay an ambiguous POST.
- Stopping a sequence does not roll back completed steps or cancel running jobs.
  Compensation and cancellation require separate explicit designs.
- The client application service is independent of CLI/TUI. Since 1.2.0, detached
  control-host workers can continue after client departure with durable observation
  checkpoints. The control host must remain alive; its loss does not imply automatic resume.

A remote script can already group commands into one job, but Auton then sees
the script's overall result rather than separate step results. This milestone
does not introduce a central scheduler or a generic workflow engine.

### Short CLI options

Provide short aliases for frequently used interactive CLI options while keeping
the explicit long forms for readable scripts and backwards compatibility.

| Long option | Short alias / status |
| --- | --- |
| `--config` | `-c` implemented |
| `--target` | `-t` implemented |
| `--target-group` | `-g` implemented |
| `--scenario` | `-s` implemented |
| `--scenario-group` | `-S` implemented |

Example of intended usage: `auton --tui -c targets.yml -g 'prod-*' -S 'maintenance-*'`.
Scenario aliases execute in CLI and restrict the catalogue in TUI. Check the parser before assigning
short flags; do not repurpose existing options such as `-a`, `-A`, `-e` or `-l`.
Short and long forms must share validation, repeated-selection and pattern
semantics. Cover equivalence in CLI tests and show both forms in `--help` and docs.

### Target groups and scenario selection

- Implemented: named target groups select an explicit, deduplicated union of destinations.
  Keep this separate from ordered failover; a group is not a replacement chain.
- Implemented in CLI: `--scenario NAME` and `--scenario-group NAME`.
  TUI startup selectors prepare the view and never submit jobs automatically.
- Implemented patterns follow monit-docker: `web-01` (literal), `web-*` (glob),
  `~web-[0-9]+$` (regex). No `glob:` or `regex:` prefixes. Quote shell arguments.
  Preserve inline `NAME=URI`. Match declared names, not URI strings or paths.
- Patterns apply to targets, target groups, scenarios and scenario groups.
  Match group names before expanding members. Use case-sensitive whole-name
  globs and start-of-name regex matching; `$` anchors the regex end. Identifier
  validation remains a separate full-match contract.
- Bound pattern length and matching work. Reject invalid/pathological patterns,
  unknown names and selectors with no matches before network or curses startup;
  never broaden a failed selection to all targets.
- Display the selected destinations and active filters in the TUI; scope changes
  must be explicit. Scenario filters initially restrict the catalogue, not jobs
  without scenario/operation metadata. Server authorization remains authoritative.
- CLI and TUI use shared application services. TUI selection and confirmation
  are implemented; YAML group members remain exact names.

### Single-level section imports

Implemented for client inventories: all four section imports follow
DWho's section-import naming convention. Local files contain the section mapping
itself; relative paths resolve from the main configuration directory. Only the
main file may import: no inclusion inside an inclusion, no silent overrides,
no remote URLs, and no custom `!include` tag. Bound file count and aggregate
input size, reject repeated files, and validate all definitions before selection.

Supported keys: `import_targets`, `import_groups`, `import_scenarios` and
`import_scenario_groups`, with complete reference validation. Imports organize configuration;
they do not select targets, submit work or change failover semantics.

### Scenario Group (implemented in CLI)

Add named, ordered groups of existing scenarios, distinct from target groups.
A target group selects where to execute; a scenario group selects what to run.

- CLI: `--scenario-group maintenance`, combined with explicit targets
  or a target group; preserve single-scenario and existing execution commands.
- Validate every scenario reference before submitting any job. Start with flat
  groups; reject duplicate members and nested group references.
- Run scenarios in declared order on each target, with bounded concurrency
  across targets. Stop the remaining scenarios on that target on failure or
  unknown outcome; independent targets may continue.
- Retain operation, target, scenario, step and job identities, with separate
  outputs, exit codes and explicit skipped/unknown states.
- Never replay an ambiguous POST, imply rollback or cancel running jobs.
- Keep execution in application services shared by CLI and TUI.

Interactive selection and explicit confirmation are implemented. Development remains focused on Auton;
shared terminology does not require a shared execution framework.

### Local daemon maintenance and pre-execution checks (implemented)

- Add an explicit local daemon maintenance state, separate from daemon health.
  Expose availability and an optional operator reason through the visibility API.
- Clients check maintenance before submission and show affected targets in CLI,
  TUI and scenario results. Never infer maintenance from a network failure.
- Enforce maintenance atomically at server-side admission, not only in the
  client: a direct POST or a race after the client check must still be refused
  with a stable, machine-readable maintenance reason.
- Running jobs continue by default; visibility and output reads remain available.
  Agreed policy: already admitted queued jobs wait and resume when maintenance
  ends, even if the client has left. Recheck availability and authorization
  before process launch; waiting jobs remain queued with no start timestamp.
- If no eligible configured failover origin remains, a maintenance refusal
  prevents scenario progression on that target, with an explicit blocked/skipped
  reason; independent targets may continue. Only the safe pre-admission failover
  rules below permit another submission; never replay an ambiguous POST.
- Implemented: authenticated `POST /maintenance`, explicit `maintenance_operators`,
  health availability metadata, client precheck and typed HTTP 503 refusal.
  State is in memory and initializes from YAML on restart.
- Restrict maintenance changes to explicitly authorized operators. Keep state
  local to each daemon, without Centrex or mandatory central coordination.
- Test admission races, queued/running behavior, direct HTTP enforcement,
  authorization and partial multi-target outcomes before delivering the feature.

### Ordered failover origins per target (implemented)

Extend the client inventory so one logical target can declare ordered replacement
daemons. Keep the existing `name: URI` form, inline `NAME=URI` and legacy repeated
`--uri` behavior compatible; no additional CLI flag is needed for this extension.

Supported YAML:

```yaml
targets:
  deploy:
    uris:
      - https://autond-01.example.com
      - https://autond-02.example.com
```

- `--target deploy` selects one logical destination with ordered failover origins.
  Multiple targets still mean explicit execution on each target; replacement
  origins are never implicitly broadcast destinations or a target group.
- Allow explicit references to individual declared targets in the ordered
  `uris` list, alongside literal URI strings, to reuse connection definitions.
  Example: `uris: [{target: node-01}, {target: node-02}]`, with both nodes declared
  using the existing `name: URI` form.
- Exclude target-group references from failover lists in the first version.
  Target groups select multiple execution destinations; they do not declare
  interchangeable daemons. Changing group membership must not silently alter
  a failover chain.
- Resolve references before network access; reject missing references and
  self/indirect cycles, bound expansion, and preserve declared order. Deduplicate
  normalized origins within a resolved chain, retaining their first occurrence.
- Validate the complete nonempty, bounded resolved URI list before execution,
  using the same origin checks as individual targets. Retain duplicate-origin
  protections across separately selected execution targets.
- An unavailable health precheck may move to the next origin before any POST.
  Try the next origin after POST only when connection failure proves no submission could
  have been accepted, or a trusted maintenance precheck/explicit daemon refusal
  establishes that no job was admitted. A generic HTTP 503 is not such proof.
- Do not fail over after an ambiguous POST, read timeout, lost response or known
  admission. Once admitted, pin status and output reads to the accepting daemon;
  expose unknown outcomes and the contacted origin for manual reconciliation.
- Record attempted origins, safe refusal/failure reasons and the accepting origin
  under the logical target result. Bound all attempts by the operation budget.
- Replacement daemons must be configured by the operator to perform equivalent
  work with appropriate endpoint permissions and shared dependencies. Do not
  assume another host can replace a command acting on a specific machine.
- Scenario affinity is implemented: the first successful step pins the accepting
  daemon for every remaining step/scenario in that invocation. Later failure or
  maintenance stops that target; no cross-host continuation is inferred.
- TUI execution shows chains and attempted origins. Monitoring now reads
  across all explicitly selected origins: `target` is the primary, `target@2` the
  second origin, and so on. Read aggregation is bounded and retains each physical
  origin; execution still selects one logical target, with no implicit broadcast.
- Cover maintenance/admission races, unreachable origins, exhausted lists,
  ambiguous responses, pinned observation and legacy compatibility in tests.

## Milestone 6 — Reliability and lifecycle

Continue product hardening:

Implemented: optional per-daemon JSONL lifecycle journal with size-based rotation,
bounded retention, execution identity and metadata-only records. Journal write
errors do not change command outcomes. This does not provide job restoration
or transactional durability. Real terminal captures are included in the README.

- Implemented in 1.2.0: periodic idle expiry under the configured result TTL;
- Implemented: optional local SQLite job snapshots, terminal output restoration,
  explicit interrupted/uncertain recovery without replay, independent of authentication;
- Implemented: reproducible wheel checks in the same build environment;
- Python 3.11–3.14 are covered by CI; newer interpreters need separate qualification;
- Implemented: HTTPS/auth deployment guidance (see the 1.0 gate below);
- Implemented: integration tests for two-daemon aggregation and explicit
  multi-target operations against authenticated daemons (`tests/test_http_integration.py`);
- preserve process-group cleanup and output limits;
- keep ACL checks both at admission and execution.

Persistent job storage is optional; the default remains in memory. Redis remains optional. Reuse `dwho.adapters.redis.DWhoAdapterRedis` for connections
and Redis operations; do not create a competing low-level adapter in Auton. Keep
job retention, recovery and ownership policy in Auton application services. Review
timeouts, atomicity, isolation and lifecycle before enabling the backend, with
independent auth/history configuration and mixed backends when supported.

## 1.0 gate — Authentication and local daemon web console

Before the public website, strengthen authentication and deliver an optional web
console served by autond. It uses the same application services and authorization
as the HTTP API. No central service is required.

- Safe local defaults and an explicit migration from historical route-based auth.
- Protect all configured routes in required mode; retain endpoint ACLs and ownership.
- Verify modern password hashing across supported packages and images.
- Implemented: HTTPS guidance, private token files and origin-bound client
  credential profiles, including failover, CLI/TUI and scenarios. Missing mappings
  fail before network access; profiles never fall back to another credential.
- Implemented: bounded login attempts and optional private, rotating JSONL refusal
  auditing with a global write limit. Logs contain only event/timestamp/count,
  never submitted identifiers, request content or credentials.
- Implemented: optional HTTPdis browser sessions with cookie rotation/revocation,
  same-origin JSON/CSRF policy, safe output rendering and security headers.
- Implemented console: daemon state, maintenance, allowed endpoints, jobs, output, search and
  confirmed single-endpoint execution. Targets and scenario orchestration remain
  client-side for this first console.
- Test permissions and browser flows before screenshots, recording and publication.
- Implemented: HTTPdis-backed persistent SQLite authentication, Argon2 accounts,
  expiring/revocable scoped tokens, local `autond-auth` administration and client
  `-k` token files for CLI/TUI. Required mode protects application routes; only the
  fixed optional browser login/assets are public. Endpoint ACLs,
  ownership and maintenance operator checks remain in force. Basic stays available
  as an explicit compatibility mode.
- Authentication state and optional local job history survive restart in separate
  SQLite files. Interrupted jobs are never replayed. The 1.2.0 release adds optional DWho-backed Redis job history;
  authentication remains a separate SQLite store.
- The 1.2.0 release implements opt-in OIDC browser SSO and native mTLS,
  with explicit local account authorization; see the working acceptance checklist.

## Milestone 7 — Website

Website deployed: **https://auton.run/**, with HTTPS and GitHub deployment from
the separate private `decryptus/auton-site` repository.

Create a dedicated **Auton website**, following the same product/documentation approach used for monit-docker.

The site should become the main public entry point for the project and explain the product before exposing implementation details.

Initial sections:

- product overview;
- auton vs autond architecture;
- installation;
- quickstart;
- CLI examples;
- TUI screenshots and usage once available;
- multi-autond usage;
- failover semantics;
- multi-target operations;
- security and deployment guidance;
- integrations and CI/CD examples;
- documentation;
- releases / changelog;
- GitHub and PyPI links.

The site should:

- have its own visual identity based on the existing Auton branding;
- be lightweight and mobile-friendly;
- keep documentation synchronized with releases;
- host screenshots locally rather than relying on GitHub image links;
- use galleries/lightboxes where useful;
- present real terminal recordings and local screenshots using disposable demo
  daemons; do not expose a public remote-execution daemon;
- provide a contact form with spam protection (recipient auton@doowan.net; delivery configuration
  to be supplied), alongside GitHub issue links;
- expose the current project version clearly;
- be deployable automatically from GitHub;
- keep the main documentation browsable directly on the site.

A public demo may be added only if remote execution can be demonstrated safely without exposing arbitrary command execution or insecure credentials.

## Milestone 8 — Documentation and release quality

Before a future major stable release:

- document client/daemon responsibilities;
- document failover vs multi-target execution;
- document operation IDs and job IDs;
- add TUI screenshots/examples;
- add multi-daemon examples;
- add CI/CD usage examples;
- document failure modes;
- document authentication and HTTPS deployment;
- maintain migration notes and backward compatibility expectations;
- ensure the website and repository documentation are generated or updated together.

## Compatibility principles

- preserve existing CLI behavior unless a change is explicitly versioned;
- preserve current failover safety semantics;
- keep `autond` usable without the TUI;
- keep `auton` usable as a simple command-line client;
- do not require a database for basic operation;
- do not make the richer UI mandatory for automation or CI/CD use;
- keep transport, application logic and presentation separated.

## Current priorities

Development checkpoint, 31 December 2026: `master` raises the minimum shared
libraries to Sonicprobe 0.3.68 (#118), HTTPdis 0.8.1 (#121) and DWho 0.3.71
(#125, client, daemon and Textual extra). **No Auton release includes these
floors yet**: 2.0.2 remains the latest release on PyPI, Docker Hub and auton.run,
and no new release or deployment is implied.
Tenant service accounts (#123, see the last section) are planned work, not an
existing feature.

Packaging checkpoint, 25 November 2026: **2.0.2 is published** (PyPI `auton`/`autond`,
Docker Hub `decryptus/auton:2.0.2`, GitHub release `v2.0.2`). The image is built
from the `autond` wheel without repository sources, and the sdists no longer ship
tests or development scripts; no functional change. auton.run follows 2.0.2. See the
[2.0.2 release notes](docs/release-2.0.2.md).

Maintenance checkpoint, 21 November 2026: **2.0.1 is published** (PyPI `auton`/`autond`,
GitHub release `v2.0.1`); it only raises the Sonicprobe floor to 0.3.66. See the
[2.0.1 release notes](docs/release-2.0.1.md).

Release checkpoint, 19 November 2026: **2.0.0 promotes the validated RC6 series**. Reproducible installed-package migration from 1.5.3 is covered by
the release gate, including copied SQLite authentication/history and rollback.
The operator check on a copy of retained 1.3.1 state also passed; the original
token required renewal only in the test copy. See the
[acceptance record and limits](docs/2.0-migration-acceptance.md).

The release includes required authentication and explicit client-input permissions
by default, terminal YAML imports, per-principal job identities and active-job
quotas. The 1.x release notes and immutable candidate tags remain available.
Publication of both packages, versioned images and the GitHub release, followed
by the bilingual website and regenerated captures, is verified independently
of this source change. The stopped reference installations remain retained;
this release does not reactivate their diagnostics or replace their state.

Client input policies ship in the 1.4.0 transition and the 2.0.0rc2 candidate,
using Sonicprobe 0.3.64. They support per-category allow/deny rules, regex/choice
validation, repeated options, fixed/variable arity and validated envfile
snapshots. Version 1.4.0 preserves implicit 1.x permissions with startup warnings;
2.0.0rc2 denies implicit additions. See the [migration guide](docs/client-input-policy.md).

The 19 November 2026 migration acceptance covers RC6's expanded defaults.
Stable 2.0 releases use the frozen series and publish through the master release
gates. Package/image publication and website deployment must be verified
independently of source merges; neither is implied by the acceptance outcome.

The original 1.2.0 scope is complete and published: report reconciliation, guided
parameters, owner-authorized cancellation, detached workers, explicit error
continuation, optional Redis history, browser OIDC, mTLS and Python 3.13 support.
See [the historical acceptance record](docs/next-release-work.md). The 1.3 line
adds the optional Textual presentation, its product palette and OIDC deadline
hardening; 1.3.3 reuses DWho terminal helpers without changing execution policy.

Maintenance delivery completed on 2026-11-02:

- [PR #40](https://github.com/decryptus/auton/pull/40) is merged and
  [1.3.3 is released](https://github.com/decryptus/auton/releases/tag/v1.3.3).
  Both PyPI packages have verified wheel and source distributions. Docker Hub
  tags `1.3.3` and `v1.3.3` identify the same tested Linux/amd64 image.
- [auton.run](https://auton.run/) serves the accepted release commit
  `7534644ccfd486e4753d592d90771bd00364aa57`: bilingual documentation, regenerated
  recorded demonstration and ten shared manual captures. Deployed pages and
  capture hashes were verified after publication.
- [PR #46](https://github.com/decryptus/auton/pull/46) replaces Docker Hub's
  historical overview and synchronizes future registry documentation from the
  repository. The published overview matches its validated source.

This closes the current maintenance scope. No existing daemon deployment was
upgraded automatically; the website demonstration uses disposable local fixtures.

Installed-package, Python matrix, Docker/Compose, real terminal, browser, Redis
and documentation checks remain mandatory for relevant changes. Recorded bounded
acceptance is not a production-capacity or long-duration stability guarantee.

## Later work — not required for the current maintenance release

- Qualify sustained load and operating budgets on the actual deployments that
  need them; retain explicit resource and lifecycle limits.
- Review additional Python versions and identity-provider integrations when
  supported dependencies and real integration needs justify them.
- Design control-host-loss recovery or broader orchestration separately if
  needed. Detached observation is not automatic cross-host workflow resumption;
  ambiguous external effects must never be silently replayed.
- A website contact form remains optional and requires a working delivery
  service. The existing `mailto:auton@doowan.net` contact remains usable.

No new functional workstream is implied by completing this maintenance release.

## Terminal configuration blocks (1.5.0 / 2.0.0rc3)

Implemented: six argument/environment block imports on endpoints or inside one
imported configuration. Configuration-to-configuration and block-to-anything imports
are rejected. Inline blocks replace imported blocks; imports are resolved before
plugin initialization. Validated locally and in the implementation PRs (#58 and #59), including real HTTP
admission/execution. The release PRs verify installed packages and publish the
versioned artifacts; registry and deployed metadata establish delivery.

## Multi-user job admission

Isolate job identifiers and active-job quotas by principal. See the [compatibility and upgrade notes](docs/release-2.0.0rc4.md).

## Tenant service accounts · planned 27 December 2026

Build on scoped bearer tokens, per-principal job history and optional JSONL journals. Bind run authority to the selected endpoint and allowed input policy. Separate run, result access and cancellation. Keep job deduplication effective across credential rotation. Never log command arguments.

Provision a distinct service identity per tenant, restricted to approved sites or to one instance on standalone installations. An administrator grants and revokes individual operations. A chat request alone does not establish the initiating user's identity.

Verify the calling workload and issue a short-lived credential bound to the requested operation and target. Enforce permissions on the server across API, CLI and Textual where supported. Test cross-tenant denial, expiration, revocation and replay against isolated fixtures.

Record UTC time, service identity, verified initiator when available, tenant, target, operation, request ID and outcome including denials. Exclude credentials and payloads. Reconcile uncertain results before retrying.
