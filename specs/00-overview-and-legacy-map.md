---
role: authored
spec: CDX-0
status: accepted
sources:
  - arbol-codex-driver:research/v1-driver-inventory.md
---
# Codex Driver · 00 Overview and legacy map

The Codex Driver is the Arbol 2 [Driver](../../arbol/GLOSSARY.md#driver) for the `codex` command-line tool. This specification says what it is in one page and where every part of the version 1 code went: carried over, changed, moved to the caller or dropped. It matters because version 1 solved this route by taking the tool apart: it pinned one exact build, ran the tool's command executor as a second process behind a bridge of its own, and refused every approval question. Most of that answered problems the tool's current protocol no longer poses.

## Current qualification policy · 12 November 2026

The owner's correction requires only real existing profiles for current qualification and prohibits test profiles. Build and opt-in live checks select an already registered, signed-in real Subscription and its existing native state directly, verify that selection before inference, and preserve its native credential binding and normal vendor behavior. They never create or alias a profile, copy authentication or start sign-in. Full source/package gates, a genuine ready-message completion and actual usage observations remain required. Application/runtime and Build registries stay disposable. This supersedes the mandatory test-account selection in the earlier qualification prose and CDX-D26 for current runs; prior decisions, source/Build evidence and test-account results below retain their historical scope. See the [current shared qualification rule](../../arbol/driver-contract/05-conformance.md) and the code repository's `TESTS.md` for the existing real selection.

## Scope

Covered: what this Driver is, its requirements beyond [DRV-0](../../arbol/driver-contract/00-overview-and-boundary.md), the fate of each part of version 1, what the installed tool offers that version 1 did not use.

Not covered: behaviour in detail. Each row of the legacy map names the specification that carries it.

## What this Driver is

- One command-line program, `arbol-codex-driver`, written in typed Python on pinned CPython 3.14 (SYL-95). Its command line is its only interface, and Arbol holds none of its code (DRV-0).
- It serves one vendor family, `chatgpt` ([CDX-1](01-subscriptions.md)).
- The tool runs in its default home, `~/.codex`, as when the Leather Bag starts it by hand, and on the owner's own sign-in of `codex` ([DRV-0](../../arbol/driver-contract/00-overview-and-boundary.md#the-vendor-tools-home), decided 19 October 2026). Account operations and inference runs both go through `codex app-server`, started there and spoken to over standard input and output. Observed until 19 October 2026: every Subscription had a home of its own for the tool, in the state directory.
- A run is given what it needs in the request: system prompt text, working folders, conversation, and the Subscription, model and effort where the caller names them. What is left out comes from the Driver's settings file.
- It has no socket, no launch job, no database connection and no knowledge of Chat Sessions, routes or repositories.

## Python migration, 7 October 2026

SYL-95 ports the implemented base, Subscriptions, fresh runs, continuity and stopping/recovery to independent standard-library Python modules on pinned CPython 3.14. Strict mypy, Ruff and standard-library unittest replace active TypeScript development checks. The shared conformance wrappers retain their exact implemented scenario/part scopes. A standalone packaged development candidate includes its interpreter, modules, fixtures and checks; a fully working numbered Build remains pending SYL-92/SYL-94. Public CLI, recognized unimplemented refusals, clean account homes and compatible state format 1 are preserved and checked against the retained TypeScript baseline. CDX-D1 authentication is unchanged.

## SYL-92 verification, 7 October 2026

SYL-92 passed the complete 38-scenario shared registry for both Python Drivers. Codex also passed 128 unit methods, Ruff and strict mypy from source; its standalone CPython 3.14.8 development candidate passed the same units and all 38 scenarios, and its relocated copy passed metadata and unit checks under a minimal environment. A fresh packaged `dev probe` passed against codex-cli 0.159.2 with zero inference requests. The packaged build gate sent exactly one no-tools ready message through `test-chatgpt`; it completed and reported tokens and usage before/after. The extended five-turn `dev live-check` orchestration and refusal gates passed offline, but the extended vendor run was not requested. Contract and state format remain 1. The first numbered Codex Build is the separate SYL-94 task.

Current records and source/package provenance: `~/Artifacts/arbol-codex-driver/research/conformance-2026-10-07/verification.json`, `coverage-audit.json`, `packaged-probe.json` and `packaged-build-check.txt` in that folder. Dated migration and TypeScript evidence below remains historical; unobserved real vendor failures remain unobserved. The coverage audit retains every former Verified by cell before this update.

## SYL-94 numbered Build verification, 7 October 2026

Codex Build `1`, package version `1.0.0`, is the first working numbered Python
Build and the production default. It was built from a clean checkout of
`19fb51de21b074f62984fe28ad2450c3b1b09268`, using the repository's
`arbol-build.json` with locked uv setup, Ruff, strict mypy and standalone
packaging. The Build's own CPython 3.14.8 ran all 128 packaged unit tests; its
direct executable passed all 38 shared conformance scenarios, including
numbered `info` and `started` identity. The final `dev.build-check` passed with
exactly one no-tools ready request on `test-chatgpt`, using `gpt-5.6-luna` with
low effort. Its report retains actual tokens, tool/source/runtime provenance
and usage before and after. Contract and state format remain `1`.

Default and explicitly named launcher invocations both report Build `1` and
package version `1.0.0`. The direct executable also runs from an unrelated
folder with only HOME, PATH and LANG, without a source checkout or external
Python/uv/Node on PATH. Package and registry source records agree, and the
pinned standalone interpreter and packaged file digests passed verification.
The test state has no active run or temporary residue after the live gate.

An intentionally failing first check reserved Build `2`, retained its failed
record and log, and spent no inference quota. Build `1` stayed the default;
explicit selection of Build `2` was refused and listed only Build `1` as
available. The production build tool and launchers required no changes.
Extended vendor live checks were not run; previously unobserved real vendor
failures remain unobserved. Earlier candidate and migration records stay
historical.

Acceptance names and raw records:
`~/Artifacts/arbol-codex-driver/research/first-working-build-2026-10-07/verification.json`,
`coverage-audit.json`, `working-build.log`, `failed-build.log` and
`dev-build-check.json`. The numbered folder and launcher remain installed at
`~/Library/Application Support/Arbol/builds/arbol-codex-driver/1/` and
`~/.local/bin/arbol-codex-driver`.
Those places were retired on 1 December 2026 (ARC-5.12, ARC-5.14, ARC-D97):
Arbol writes the gated launcher to `~/.arbol/bin/arbol-codex-driver` and keeps
installed Builds in `~/.arbol/builds/`. The standalone Codex Driver installs
into `~/.arbol/tools/arbol-codex-driver/<build>/` with its command
`~/.arbol/bin/arbol-codex-driver-standalone`, instead of
`~/.local/lib/sylvan-stack/arbol-codex-driver/` and
`~/Applications/Arbol Codex Driver/bin/`. Nothing is linked from `~/.local/bin`.

## Requirements

| ID | The Codex Driver must… | Refines | Origin | Verified by |
|---|---|---|---|---|
| CDX-0.1 | find the `codex` executable from `toolPath` in its settings file or else on the search path, read its version by running it, and report both | DRV-0.6 | Changed | Codex Python: `C31`, `ConformanceState.test_version_cache_reuses_unchanged_tool_and_invalidates_path_size_and_mtime` |
| CDX-0.2 | work with every tool version from the oldest supported one upward, and judge compatibility by the tool's answers, never by the size or checksum of one build | DRV-0.6 | Changed | Codex Python: `C31`, `AppServerTests.test_handshake_version_and_effective_configuration_are_enforced` |
| CDX-0.3 | need nothing but the tool and its state directory to start: no database, no other Arbol service, no file from an Artifact Corpus | DRV-0.8 | Changed | Codex Python: `C6`, `C10`, `C32`, `Foundation.test_build_identity_ignores_cwd_and_rejects_invalid_metadata` |
| CDX-0.4 | take the system prompt as text in the request and add nothing to it | DRV-0.2 | Changed | Codex Python: `C10`, `Requests.test_request_precedence_private_input_and_opaque_labels` |
| CDX-0.5 | use a request the tool marks as experimental only where a specification names it and says why | DRV-0.6 | New | Codex Python: `C31`, `Continuity.test_native_history_and_visible_text_fallback_preserve_tools_images_and_system_prompt` |

## Legacy map

Fate is one of: **Kept** (same behaviour, rewritten), **Changed** (same purpose, different behaviour), **Caller** (the purpose remains and belongs to the Driver's caller), **Dropped**.

### Process, transport and recovery

| Version 1 part | What it did | Fate | Specified in |
|---|---|---|---|
| `__main__.py`, launch job `com.arbol.driver.codex`, socket `driver.codex.sock` | One resident process, framed JSON over a Unix socket | Dropped | DRV-0 |
| Build, instance and generation identity; admission sealing; retirement | Ran old and new Driver builds side by side during an upgrade | Dropped | DRV-0 |
| Dispatcher grants, attempt authority, launch receipts | Proved for every command and every published event that the caller still owned the turn | Dropped | DRV-0 |
| `state_main.py` and the state receiver | Second receiver for the state runtime | Dropped | none |
| `turn.execute`, `turn.cancel`, the `turn.events` stream | Start, stop and observe one turn | Changed: the run operations of the contract | DRV-2, CDX-2 |
| `turn.inventory`, `turn.describe`, `turn.attach`, `turn.ack`; the in-memory replay buffer | Let a restarted Root find running turns and replay their events | Caller | DRV-D2 |
| `manifest.json`: default for the transport, failover target, recovery seconds | Route properties declared by the installation | Caller | none |

### Starting the tool

| Version 1 part | What it did | Fate | Specified in |
|---|---|---|---|
| `executor.resolve_executable` and the identity checks | Accepted exactly one build of the tool, by file size and SHA-256, and one layout of its helper program. Any update of the tool failed every turn until the Driver was rebuilt | Dropped | CDX-0.2 |
| `session.control_argv` | Started `codex app-server` with 27 features switched off, 2 switched on and notification commands cleared, as command-line overrides | Changed. Decided 6 October 2026 (DRV-D26): the features stay as the tool ships them or as the owner set them. The Driver gives only the memory switch and housekeeping settings, as options on the command line of the run (CDX-D28). Observed until 19 October 2026: it wrote them into the configuration of the Subscription's home | CDX-1.5, CDX-2, CDX-3 |
| `session.validate_config` and the start refusals | Refused a turn when the Leather Bag's own configuration held anything Arbol could not represent: another model provider, a permission or network profile, saved environments, a start-up override file | Dropped. The owner's configuration is the run's own (DRV-D42), and the Driver refuses none of it | CDX-1.5 |
| The turn environment | The service's whole environment passed through, with two folders added to the search path | Changed: an allow-list | CDX-1.4 |
| A second process per turn: `codex exec-server`, the tool's own helper that carries out shell commands and file operations, started by Arbol and reached through Arbol's own bridge (`executor.py`, `tool_process.py`). It is a part of the `codex` tool and unrelated to the retired `universe` route | Made Arbol, instead of the app-server, the owner of the process that runs the agent's commands, and filtered every request between the two. Depends on requests the tool lists only as experimental, and accepted one version of the tool only | Dropped. Decided 5 October 2026 (CDX-D8): the app-server runs its tools itself, as it does for anyone who uses `codex` | CDX-3 |
| `system_prompt.py` and the instruction templates | Built the system prompt from template files in the Artifact Corpus | Caller. The Driver receives the finished text | CDX-0.4 |
| Default model `gpt-5.5` when none is named | Fixed fallback | Dropped. The model comes from the request or from the settings file, never from the Driver's code | DRV-0.2 |
| The seven thinking levels mapped to four efforts | `xhigh`, `max` and `ultra` all became `xhigh` | Dropped. The caller names an effort from the model catalog | DRV-1.21, CDX-2 |
| Fast mode | Accepted and ignored | Changed: a service tier where the catalog lists one for the model | CDX-2 |

### Conversation

| Version 1 part | What it did | Fate | Specified in |
|---|---|---|---|
| A new thread for every attempt, never resumed | The whole earlier conversation was sent again as one block of text inside the first input, after the system prompt. Tool calls and reasoning of earlier turns were not in it | Changed, following the Product Specification's default: Arbol's history stays the authority; the tool's own thread is resumed when it exists and matches that history, and rebuilt from the history otherwise, with the run saying which happened | CDX-2 |
| System prompt placed in the user's input | The tool's instruction fields were not used | Changed: passed as instructions | CDX-2 |
| `images.py` | Wrote image attachments to a temporary folder and passed them as local images. All images of earlier messages were attached again on every turn | Kept for the current message; earlier images are sent again only when the thread is rebuilt | CDX-2 |

Historical evidence (frozen version 1; ordinary locators, not Source Refs):

- `arbol_deprecated_v1:product-spec/12-lessons-and-invariants.md#Decisions for the successor's design`

### Reading the tool's output

| Version 1 part | What it did | Fate | Specified in |
|---|---|---|---|
| `app_server.exec_events` and `protocol.map_exec_event` | Rewrote each app-server notification into the record shape of the tool's retired non-interactive mode, then mapped that | Changed: notifications are mapped directly | CDX-2 |
| Text and reasoning only at the end of each item | No partial output; command output only when the command had finished | Changed: the tool's delta notifications are used | CDX-2 |
| Usage | Last input and output counts only; cached and reasoning counts dropped; the model reported was the one asked for, also after the tool rerouted | Changed | CDX-2 |
| File-change summary | Expected another shape than the tool sends and printed the raw list, diffs included | Changed | CDX-2 |
| `notification_spool.py` | A queue between reader and consumer that could grow on disk without limit | Dropped | none |
| `protocol.build_argv` and the sandbox helpers | The retired non-interactive route; called only by tests | Dropped | none |

### Tools and permissions

| Version 1 part | What it did | Fate | Specified in |
|---|---|---|---|
| Approval policy "never", full access, network on | Fixed for every turn. The route's "Full permissions" setting had no effect either way | Kept. Decided 6 October 2026 (DRV-D12): every run with tools is unrestricted, and the setting that had no effect is gone | CDX-3 |
| Approval requests from the tool | Never shown to anyone: declined, answered with an empty grant, or rejected as unsupported | Changed: none is expected. A command or file-change approval that arrives nonetheless is accepted, and any other request is answered with an error | DRV-3, CDX-3 |
| The feature profile and switched-off MCP servers | A fixed, known set of tools: shell and files | Dropped. Decided 6 October 2026 (DRV-D26): no part of the tool is switched off | CDX-3 |
| Commands that outlive the turn | Processes the executor started were left running on purpose when a turn ended or was cancelled | Dropped. Decided 5 October 2026 (DRV-D20): nothing a run started outlives it, on either Driver | DRV-0.10, DRV-2.19, CDX-2.16 |

### Failures and limits

| Version 1 part | What it did | Fate | Specified in |
|---|---|---|---|
| `rate_limit.py`: wording match | Classified a failure by phrases anywhere in its text, rate limit first, so a login failure mentioning a quota became a rate limit. The tool's structured error information and its rate-limit notifications were not read | Changed: structured information first, wording as the fallback | CDX-4 |
| Login failure by wording, with the hint to run the tool's login | No flag, no state change | Changed: one typed error, and the Subscription moves to `needs_attention` | DRV-1.7, CDX-4 |
| "Requires a newer version" hint | Told the Leather Bag to update the tool or pick another model; the version shown was always "unknown" | Kept as a typed error naming the installed version | CDX-4 |
| Two shapes of a failed turn | A failure reported by the tool closed the turn one way, a failure of the connection another | Changed: one terminal shape | DRV-2 |
| No time limit for a turn | A silent turn held its processes until cancelled | Changed: limits are settings of the request | CDX-4 |
| Cancel | Ended the app-server without asking the tool to stop the turn | Changed: `turn/interrupt` first, then the process | CDX-2 |

### Account code that lived outside the Driver

| Version 1 part | What it did | Fate | Specified in |
|---|---|---|---|
| `universe_import.py` | Copied the tool's login file into Arbol's Keychain | Dropped | CDX-D2 |
| `universe_usage.py` | Read usage from the ChatGPT backend with the copied token | Dropped: `account/rateLimits/read` | CDX-1.11 |
| `provider_models.py`: ChatGPT list | Read the model list from the ChatGPT backend, reporting a client version | Dropped: `model/list` | CDX-1.12 |
| `drivers/universe`, `universe_wire.py`, `universe_auth.py`, fixed network addresses | The direct ChatGPT backend route | Dropped with the retired route | none |
| `completion.py`, ChatGPT branch | One-shot prompts sent straight to the backend | Changed: a run without tools through the tool | CDX-2 |
| `rate_limit_tracker.py`, route selection | Cooldown per route, choice of route per turn | Caller | none |

## What the installed tool offers

Compared on 5 October 2026 with `codex-cli` 0.159.2. Nothing version 1 passes has disappeared, and the file sizes and checksums version 1 pins are those of this build.

| Version 1 does | The tool's protocol offers |
|---|---|
| Nothing about accounts | `account/read`, `account/login/start`, `account/logout`, `account/rateLimits/read`, `model/list` |
| A new thread per attempt | `thread/resume`, `thread/fork`, `thread/read` |
| Text at the end of each item | `item/agentMessage/delta`, reasoning deltas, `item/commandExecution/outputDelta` |
| Kills the process to cancel | `turn/interrupt` |
| Declines every approval | Decisions `accept`, `acceptForSession`, `decline`, `cancel` for commands and file changes; `item/tool/requestUserInput` for questions |
| System prompt inside the input | `baseInstructions` and `developerInstructions` on `thread/start` |
| Ignores fast mode | `serviceTier` on `thread/start` and `turn/start`; service tiers listed per model |
| Classifies failures by wording | `codexErrorInfo` on error notifications; `account/rateLimits/updated` |
| Its own executor through `environment/add` | That request exists only in the experimental part of the protocol |

The app-server itself is marked experimental by the tool. CDX-2 to CDX-4 are written against its generated schema and probes of the installed tool, and CDX-0.2 exists because that schema can change between versions.

## Python migration verification, 7 October 2026

SYL-95 verification is recorded in the requirement-level `~/Artifacts/arbol/driver-contract/python-migration-coverage-2026-10-07.json` and the Driver records `research/python-migration-2026-10-07/verification.json`. Python check names identify the copied standard-library unittest suites and the unchanged shared scenarios. Prior Driver unit/probe/live names refer to historical TypeScript evidence; unchanged shared build-tool and runner names remain active. Claude passes the complete 38-scenario suite; Codex passes its five original scoped groups (29 scenario invocations, with the same exclusions), and remains a development candidate. No historical live result is treated as fresh Python evidence, and previously unobserved vendor failures stay unobserved.

## Decisions

| ID | Question | Proposed default | Outcome |
|---|---|---|---|
| CDX-D26 | How do the packaged development commands prove the installed protocol and control quota? | `dev probe` checks the generated stable schema and actual no-prompt app-server/configuration/account/model/thread responses in disposable private homes, with optional signed account shapes only from `test-chatgpt`. Local browser sign-in parameters are checked by schema rather than starting its shared callback listener; device-code start/cancel is checked without reporting the code. Build and opt-in live checks refuse missing, unsigned or exhausted test accounts before inference, refresh usage before inference, use a small model and its lowest supported effort, and report the turns and usage change. The build check sends exactly the specified ready message without tools. Multi-turn live checks are never invoked by probes, units or conformance. Records contain protocol shapes and source/runtime/tool provenance, and are stored under the selected state directory’s `research/` | Decided 7 October 2026 during SYL-92, a technical choice. Starting a local sign-in would affect another pending login on port 1455 even in a separate home. The accepted CLI and state format stay at 1 |
| CDX-D13 | How does the base query the installed tool without using the owner's setup or leaving a child behind? | Run `codex --version` in a private temporary home with `HOME` and `CODEX_HOME` replaced and the short environment allow-list. Cache the stated version by path, size and modification time. The query has a 10-second bound; on cancellation, timeout or the query process ending, end its process group before removing the temporary home. No prompt or account is needed. Carry over the Claude Driver's CLI, settings, error, state and Build identity design wherever the contract is the same; neither Driver imports the other at run time | Decided 7 October 2026 during SYL-79, a technical choice. A synthetic version command ignoring SIGTERM showed that the ordinary Node abort mechanism alone could leave the invocation waiting |

## Tests as evidence

The version 1 unit tests pin the behaviours of this route: the order of events for success, rate limit and failure, the refusal texts, the image handling, the bridge's filtering. They are listed with what each pins in the [inventory](../research/v1-driver-inventory.md#13-tests-as-evidence). Many pin parts that are dropped here; those marked Kept or Changed in the map are the starting point for this Driver's test cases.
