---
title: Mapped-Frontier Build Packet - TwitchySharp (existing-repo baseline)
status: draft
schema: 2
owner: Yoyoyopo5 (upstream maintainer; product owner)
issue: not created (analysis only; no upstream issue is opened by this document)
created: 2026-12-12
updated: 2026-12-12
---

# Mapped-Frontier Build Packet: TwitchySharp

**Draft, not approved; analysis only.** This packet describes the current state of
`Yoyoyopo5/TwitchySharp` at upstream `master` 933e2cc7 as read by a fork contributor
(`lancer1977`). The product owner is the upstream maintainer, Yoyoyopo5. The contributor is not the
approver, and nothing here changes the maintainer's process. Sections that the template
requires but that do not apply to a headless library say so with a reason.

Companion documents: [f3-plan.md](f3-plan.md) (maturity, gaps, slices) and
[verification-strategy.md](verification-strategy.md).

## Intent

- **Problem:** .NET developers need a typed, extensible wrapper for the Twitch Helix API, OAuth
  endpoints and EventSub (webhook and websocket transports). The Twitch API changes constantly.
- **Target users:** .NET applications and services that call Twitch (bots, relays, tools).
- **Desired outcome (maintainer's stated design priorities, `docs/design-priorities.md`):** immutable data, extensibility,
  type safety (invalid requests unrepresentable), functional-style composition.
- **Non-goals (from README and docs):** no UI; the core Api package does not include Authentication or Helix
  endpoints; not a hosting framework.
- **Measurable success:** not defined by the maintainer. Candidate measures (proposed, not agreed):
  unit tier green on every PR; every supported Twitch changelog entry reflected or explicitly deferred;
  a consumer can install a release and send a request.

## Current behavior

- Eight packages, `net8.0;net10.0;net11.0`, version `2.0.0-beta.3` (`Directory.Build.props`). Beta 1 to 3 are on nuget.org (live check, 2026-12-12).
- Layering: Core, then Api, then Api.Authentication / Api.Helix; Core, then EventSub, then Websocket / Webhooks, then Webhooks.AspNetCore. See `docs/architecture.md`.
- 148 Helix request records, 9 Authentication requests, 85 EventSub notification types.
- Test tiers: unit (8 projects), integration (3, `net11.0`), E2E (2, credential-gated).
- Process: GitHub issues, changelog tracking issue (#98), per-update checklist issues, PRs with `Refs #N`. No CI upstream.
- Gaps and evidence: see the maturity table in [f3-plan.md](f3-plan.md#1-maturity-assessment-per-capability).

## Baseline declaration

Mode: live-baseline

Rationale: the library exists and runs; the code, tests and published packages are the functional
authority. There is no UI to reconstruct. "Live" here means the real repository and the real
published packages, not a live Twitch session (that part is unverified, see f3-plan).

Current implementation evidence: upstream `master` 933e2cc7; 383 unit tests passed in a scratch copy
(fixture); nuget.org package listings (live); build fails on SDK 10.0.114 for `net11.0` (verified).

Historical evidence policy: git history and closed PRs (#124, #125, #127, #131, #132, #134) are context
only. They are not treated as proof of current behavior.

## Application surface inventory

For a library, the "surface" is the public package API and the in-repo consumers rather than routes.

| Surface | Route / entry point | Functional source | Roles | Disposition | Future proof |
| --- | --- | --- | --- | --- | --- |
| `TwitchySharp.Core` | `Result`, `Error`, primitives | `src/TwitchySharp.Core` | library consumer | retain | unit tests (exist) |
| `TwitchySharp.Api` | `ITwitchClient`, `TwitchClient` | `src/Api/TwitchySharp.Api` | library consumer | retain | unit, integration; consumer smoke (S10) |
| `TwitchySharp.Api.Authentication` | `UseAppAccessTokens`, `UseUserAccessTokens`, `UseExtensionJwts`; OAuth requests | `src/Api/TwitchySharp.Api.Authentication` | library consumer | retain; extend (#76, PKCE) | S6 |
| `TwitchySharp.Api.Helix` | 148 request types | `src/Api/TwitchySharp.Api.Helix` | library consumer | retain; extend (#133, #136 to #139) | unit contract tests, E2E, S5 |
| `TwitchySharp.EventSub` | `DeserializeNotification`, notification types | `src/EventSub/TwitchySharp.EventSub` | library consumer | retain; extend | unit tests |
| `TwitchySharp.EventSub.Websocket` | `EventSubWebsocketClient.Create`, `ProcessWebsocketMessage` | `src/EventSub/TwitchySharp.EventSub.Websocket` | library consumer | retain | integration, E2E |
| `TwitchySharp.EventSub.Webhooks` | `ProcessWebhookRequest` | `src/EventSub/TwitchySharp.EventSub.Webhooks` | library consumer | retain | integration |
| `TwitchySharp.EventSub.Webhooks.AspNetCore` | `AddTwitchEventSubWebhooks`, `MapTwitchWebhooks` | `src/EventSub/TwitchySharp.EventSub.Webhooks.AspNetCore` | ASP.NET host author | retain | integration; sample host (proposed) |
| `utils/AcquireUserAccessToken` | console tool | `utils/AcquireUserAccessToken` | maintainer / contributor running E2E | retain | n/a (developer tool) |
| `examples/` | two sample programs | `examples/*.cs` | library consumer | retain; make buildable (S9) | build in CI |

## Capability and proof coverage

| Capability | Source evidence | User outcome / behavior | Future surface | Proof / state | Disposition |
| --- | --- | --- | --- | --- | --- |
| Typed Helix requests | `src/Api/TwitchySharp.Api.Helix/Endpoints` | Consumer sends a well-formed request, gets `TwitchResponse<T>` | Api.Helix | implemented; verified at unit level for a subset (fixture); live E2E not run | covered |
| Result-based errors, no exceptions | `TwitchResponse.cs`, `Result.cs` | Failures arrive as `Error` | Api, Core | verified (fixture) | covered |
| Token resolution and proactive refresh | `UserAccessTokenResolution.cs` etc. | Authenticated requests work without manual token handling | Api.Authentication | implemented; integration tests (fixture, not run) | covered |
| Reactive `401` recovery | #76 | A rejected token is recovered | Api.Authentication | reported (not implemented) | gap |
| Webhook transport | `EventSub.Webhooks` | Verified, deduplicated notifications | EventSub.Webhooks | implemented; fixture | covered |
| Websocket transport with reconnect | `EventSub.Websocket` | Notifications over websocket | EventSub.Websocket | implemented; fixture; live E2E exists, not run | covered |
| Twitch API change tracking | #98, #99 | Library stays current | process | implemented manually; record stale (unknown) | gap |
| Packaging and release | `Directory.Build.props`; nuget.org | Consumers install packages | packaging | verified live (listing only); install not exercised | gap |
| E2E against live Twitch | `tests/E2E` | Maintainer verifies endpoints | tests | implemented; credential-gated; #81 open | gap |

## Behavior map

- **Send a request:** request record, then `TwitchClient`, then middleware, then resolver scope (content, identity, headers), then `HttpClient`, then `TwitchResponse<T>` with `Content` or `Error`. Recovery from a rejected token: not implemented (#76).
- **Authenticate:** declare token type on the request; client extension resolves, refreshes before expiry, caches, serializes concurrent resolution.
- **Receive a notification (websocket):** start function, then `ProcessWebsocketMessage` pipeline, then `DeserializeNotification`, then mapped handler.
- **Receive a notification (webhook):** HTTP request, header and body to `EventSubWebhookRequest`, then `ProcessWebhookRequest`, then hash validation, idempotency, mapped handler; callback verification answered by the ASP.NET Core wrapper.
- **Update for a Twitch change:** changelog entry, tracking issue with checklist, PR with request or type changes, unit tests (`docs/contributing.md`).
- **Boundaries and unhappy states:** `Error` types per failure; reconnect on Twitch `session_reconnect`; network drops are the websocket client's concern.

## Project type and starter set

Project type id: dotnet-api-wrapper

Shape catalog revision: lancer1977/workstation-kit `dev` @ 765517dffcf35f44cb5050c4350a7aa12b028933 (read 2026-12-12)

Change mode: existing-repo

Image set applicability: Not applicable. Reason: scope evidence checked was `src/` (class libraries only), `utils/` (one console tool) and `examples/` (console samples); the repository contains no graphical or media surface.

Starter-set evidence: `repo-shape check` was **not run** (the tool is not available on the analysis host). The list below is a manual comparison of the repository file list against the `baseline` and `dotnet-api-wrapper` entries in `shapes.yaml`. Treat it as unverified.

Why this type: `dotnet-api-wrapper` is the closest catalog entry (a .NET wrapper around a third-party API). Two catalog assumptions do not fit and are flagged for the packet owner rather than resolved here: the entry assumes `PolyhydraGames.*` naming and a `<Pkg>.sln` layout (this repo uses `TwitchySharp.*` and `TwitchySharp.slnx`), and TwitchySharp is eight packages, which under rule R2 could mean `multi-project`.

Existing-repo gaps:

| Gap | Kind | Required | Status | Plan |
| --- | --- | --- | --- | --- |
| `AGENTS.md`, `CLAUDE.md`, `GOAL.md`, `CONTEXT.md` | file | not for upstream | open | Workstation-kit house files. Not proposed upstream. If wanted, live only in the contributor's fork. |
| `CHANGELOG.md` | file | no | open | Maintainer decision; releases are currently tracked through issues and nuget.org. |
| `global.json` | file | no | open | Related to the test-runner question (open decision 2 in f3-plan). |
| `.github/workflows/ci.yml` | file | yes (baseline CI tier 1) | open | Propose CI as an issue first (f3-plan S1, S2). Upstream has no `.github/`. |
| `.github/ISSUE_TEMPLATE/`, `.github/pull_request_template.md` | dir, file | no | open | Maintainer decision; not proposed unprompted. |
| `.github/workflows/nuget-publish.yml` (from `dotnet-library`) | file | no | open | Maintainer's own TODO; f3-plan S11. |
| `NuGet.Config` | file | no | open | Not needed upstream; nuget.org is the default source. |
| `docs/images/*` | dir | n/a | resolved | Not applicable (no UI), see image set applicability. |
| `LICENSE` | file | yes | resolved | Present as `LICENSE.txt` (MIT). Name differs from the catalog. |
| `README.md`, `.editorconfig`, `.gitignore`, `Directory.Build.props` | file | yes | resolved | Present. |

Phase 0 gate: **not passed and not requested.** The packet is analysis only; no starter-set files are created in the repository.

## Project evidence package

Project ID / owning package: Not applicable. Reason: no application-level UI storyboard, screen inventory or design approval exists for a headless library.

Project membership and immutable package revision/digest: Not applicable. Reason: this packet is not part of a Polyhydra project package.

## UI proof

Declaration: not-applicable

Reason: scope evidence checked was `src/`, `utils/` and `examples/`; the repository contains only class libraries, a console utility and console samples, with no graphical or frontend UI.

Owner: Yoyoyopo5 (upstream maintainer)

Boundary (verbatim): Candidate proofs are not approved. Visual approval requires human review against the cited proof. Screenshots and schema checks do not prove behavior, accessibility, authorization, persistence, live health, or visual fidelity.

## Public-app Product Profile

Applicability: Not applicable. Reason: a library distributed as NuGet packages with no public-facing application.

Profile directory: Not applicable

Profile page: Not applicable

Immutable revision and digest: Not applicable

## Technical contract

- **Public API:** the eight NuGet packages; pre-release 2.0, "additional breaking changes are possible" (README).
- **Ownership:** upstream maintainer. Contributors submit PRs.
- **Dependencies:** `Yoyoyopo5.ValueWrapper`, `Microsoft.IdentityModel.JsonWebTokens`, `Microsoft.Bcl.Cryptography`, `Microsoft.IO.RecyclableMemoryStream` (`src/**/*.csproj`); test stack xUnit v3, `Websocket.Client`, `Microsoft.AspNetCore.TestHost 11.0.1`.
- **Auth model:** three bearer types (app, user, extension JWT), declared by each request (`docs/authenticating-requests.md`).
- **Observability:** `ErrorLoggingMiddleware` in the E2E toolkit; ASP.NET Core wrapper logs via `ILoggerFactory`. No library-level telemetry (not claimed).
- **Data and migration effects:** none; stateless apart from caller-supplied caches.
- **Secrets:** the library handles client secrets and tokens only in memory supplied by the caller. E2E reads credentials from user secrets or environment variables (key names in `docs/testing.md`). This packet contains none.

## Runner capability assessment

- Trust level: Pending (unknown; no CI exists to assess)
- Operating system and architecture: Pending
- Capabilities and resources: needs the .NET 11 SDK for a full build (verified: SDK 10.0.114 fails)
- Network and secret-access boundary: unit and integration tiers need no network or secrets; E2E needs Twitch network access and credentials and must not run on untrusted PR code
- Required runner labels: Pending
- Repository scope: Pending
- Selected runner or provisioning issue: Pending (maintainer decision)
- Availability evidence: Pending
- Offline or busy fallback: Pending
- Exact label-match validation: Pending

## Verification map

| Requirement | Scenario | Validation | Expected evidence |
| --- | --- | --- | --- |
| R1 Unit contract tier is runnable by a new contributor | Fresh clone with supported SDK | `dotnet run --project tests/Unit/<project>` for each of 8 projects | all pass (fixture); 383 on 2026-12-12 in a scratch copy |
| R2 Integration tier is runnable | .NET 11 SDK | `dotnet run --project tests/Integration/**` | pass (fixture); **unknown** |
| R3 Helix request contracts do not regress | PR touching a request | unit test per changed request (`docs/contributing.md`) | unit result (fixture) |
| R4 Reactive auth recovers a rejected token (#76) | `401` then refresh | integration test, then one live run | fixture then live; **not implemented** |
| R5 Packages install and work | Throwaway consumer | pack-and-install smoke (S10) | fixture, then live against nuget.org |
| R6 Live Twitch behavior | E2E on maintainer account | `dotnet run --project tests/E2E/...` | live; owner maintainer; **unknown** |

## Verification Strategy

Verification strategy page: `docs/mfd/twitchysharp/verification-strategy.md`

| Requirement / feature | Unit | Integration / contract | End-to-end / consumer | Post-build live smoke | Not-applicable reason / replacement evidence | Not-applicable owner |
| --- | --- | --- | --- | --- | --- | --- |
| R1 to R3 | `dotnet run --project tests/Unit/...` | `tests/Integration/...` | E2E suite | read-endpoint subset on maintainer account | none | n/a |
| R4 | new tests (S6) | scripted 401 sequence | live token-revoke run | same | none | n/a |
| R5 | n/a: packaging | pack to local feed | throwaway consumer | install released prerelease | unit not applicable to packaging; replaced by pack-and-install | Maintainer |
| R6 | n/a | n/a | E2E | the live run itself | needs credentials the analyst lacks | Maintainer |

## Demo Contract companion

Milestone dispositions / owner selection: not adopted. TwitchySharp has no milestones defined by the maintainer that this analysis could map; if adopted, the natural journey is "install the package, authenticate, send a request, receive a notification" (reference consumers: `examples/`, `utils/AcquireUserAccessToken`).

## Autonomy and verification matrix

| Requirement | Human decision | Agent authority | Automated proof | UI / live proof | Release authority | Rollback |
| --- | --- | --- | --- | --- | --- | --- |
| R1 to R3 | Maintainer accepts the PR | Contributor and agents draft code and docs inside the issue | unit tier | n/a (no UI) | Maintainer | revert the PR |
| R4 | Maintainer approves the auth design | Draft only after design | integration | live run by maintainer or with the contributor's own test account | Maintainer | revert the PR |
| R5 | Maintainer approves CI and release workflow | Draft only after decision | pack-and-install | n/a | Maintainer (publishing credentials are theirs alone) | disable workflow |
| R6 | Maintainer owns accounts and credentials | none | n/a | live E2E | Maintainer | n/a |

## Sub-plan reviews

Status: Not required

Rationale: analysis-only document with no implementation sub-packages.

| Sub-package | Requirements | Packet ID | Packet digest | Immutable report | Gate result | Valid analysts | Synthesis | Rejected alternatives | Unresolved decisions | Staleness | Reconciliation |
| --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- | --- |

## Per-project merge policy

**Not adopted.** No `.mfd/project.yaml` is added. The Polyhydra merge policy assumes an integration branch named `dev`; upstream uses `master` and has no CI, so a policy file would assert something the maintainer has not chosen. This is listed as open decision 4 in [f3-plan.md](f3-plan.md#5-open-decisions-for-the-maintainer).

- Required checks: none exist upstream (no CI)
- Integration branch: unknown (upstream default is `master`)
- Protected branch: unknown

| Test tier | Command | Required | CI job name |
| --- | --- | --- | --- |
| Unit | `dotnet run --project tests/Unit/<project>` (x8) | proposed: yes | none yet |
| Integration | `dotnet run --project tests/Integration/<...>` (x3) | proposed: yes | none yet |
| Automation | `dotnet run --project tests/E2E/<...>` | no (needs credentials) | none |

- [ ] Auto-deploy to dev: not applicable, no dev site; releases are NuGet publishes.

### Codex review

Not applicable to upstream. Whatever review process the maintainer uses applies.

### Merge policy override (optional)

None.

### Drift and replan

- Own-library auto-bump scope: none
- Auto-opened tracking issue: not applicable to this analysis
- Last reconciled version: `2.0.0-beta.3` (read 2026-12-12)

## Delivery map

| Order | GitHub issue / card | Requirement / scenario | Dependencies | Validation |
| --- | --- | --- | --- | --- |
| 1 | new: contributor docs (S0) | R1 | none | docs commands verified (fixture) |
| 2 | new: propose CI (S1, S2, S3) | R1, R2 | maintainer decision | CI run |
| 3 | #81 (S4, S5) | R3, R6 | S0 | skip reasons; recorded-response tests |
| 4 | #76 (S6) | R4 | design | R4 |
| 5 | #85 / PR #135 (S7) | R3 | maintainer decision | guard test |
| 6 | #98, #133 (S8) | tracking | maintainer agreement | issue bodies |
| 7 | #139, #136, #133 remainder, #138 (B1 to B4) | R3 | S2 preferred | unit tests |
| 8 | new: examples, install smoke, publish (S9 to S11) | R5 | S2 | R5 |
| 9 | #121 (B6) | design first | S6, maintainer design | n/a |

### Rollout and rollback

Contributions land through the maintainer's PR review. Rollback of any change is a revert of
the PR. Releases are the maintainer's NuGet publishes; nothing here authorizes a release.

### Risks and unresolved decisions

| Item | Owner | Resolution or escalation condition |
| --- | --- | --- |
| Build fails on a stock current SDK (needs .NET 11) | Maintainer | Document (done in `docs/contributing.md`) or relax; decide at open decision 1 |
| Most Helix breadth proven only by account-dependent live tests (#81) | Maintainer | Decide E2E strategy (open decision 3) |
| `#98` supported-version record may be stale | Maintainer | Confirm current value (open decision 5) |
| PKCE announced in #137, described as docs-only | Maintainer | Confirm scope (open decision 6) |
| Contributor assumptions about maintainer preferences | Contributor | Ask in an issue before any process PR |

## Acceptance criteria

Tests: not applicable to this document (analysis only). For the work it proposes, each slice names its tests in [f3-plan.md](f3-plan.md#3-sequenced-slice-plan).

- [ ] Criterion: the maintainer has read and answered the open decisions. Proof: Pending
- [ ] Criterion: a new contributor can build and run the unit tier from `docs/contributing.md`. Proof: Pending (verified once by the analyst in a scratch copy)

## Blockers

| Blocker | Owner | Unblock condition |
| --- | --- | --- |
| Maintainer has not seen or approved this packet | Maintainer | Contributor shares the relevant parts as an issue or discussion |
| Live Twitch credentials and accounts for E2E | Maintainer | Maintainer runs E2E, or contributor uses own developer application |
| .NET 11 SDK on the analysis host | Contributor | Install the SDK to run the integration tier |

## Future requirements

| Requirement | Kind | Owner | Needed by |
| --- | --- | --- | --- |
| NuGet publishing credentials for a tag-triggered workflow | secret (Infisical path not applicable; the maintainer's own store) | Maintainer | S11 |
| Runner with the .NET 11 SDK | infrastructure | Maintainer | S2, S3 |
| Twitch developer application and test accounts for E2E | access | Maintainer, or contributor's own | R6 |

## Open decisions

See [f3-plan.md section 5](f3-plan.md#5-open-decisions-for-the-maintainer) (nine questions). Summary:

| Decision | Options | Recommendation | Owner |
| --- | --- | --- | --- |
| Adopt CI | none / unit only / unit + integration | unit first | Maintainer |
| Test runner | `dotnet run` / MTP via `global.json` | maintainer's choice | Maintainer |
| E2E strategy | live only / plus recorded fixtures | ask | Maintainer |
| Branch model | `master` only / `dev` plus `master` | maintainer's choice | Maintainer |
| PKCE scope | next release / later | ask | Maintainer |

## Approval

- Product owner: Yoyoyopo5 (upstream maintainer)
- Decision: Pending. **Draft, not approved; analysis only.**
- Date: Pending
- Approved commit or immutable revision: Pending (analysis based on upstream `master` 933e2cc7)
- Approval evidence: Pending
- Approval brief: Pending

Approval of this packet by anyone other than the maintainer would not bind the upstream project.
Approval does not authorize deployment, release, secret access or rotation, issue closure, or
external communication.

## Deviations

| Date | Requirement / boundary | Decision | Approver | Follow-up |
| --- | --- | --- | --- | --- |
| 2026-12-12 | Template sections for UI, Product Profile and Project evidence package | Marked not applicable with reasons (headless library) | n/a (analysis) | none |
| 2026-12-12 | `.mfd/project.yaml` | Not created | n/a (analysis) | open decision 4 |

## Release controls and closeout evidence

- Target branch: not applicable to this document. Upstream default is `master`; the contributor works on a fork branch.
- Pull request: none opened.
- Required reviewers: Pending
- CI and validation evidence: none exists upstream; local unit run only
- Deployment authority: not applicable (maintainer publishes NuGet packages)
- Live verification: Pending, or not applicable with a reason per requirement (see verification map)
- Rollback evidence: not applicable
- Deferred follow-ups: everything in the F3 plan
