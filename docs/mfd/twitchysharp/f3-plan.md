---
title: Functional Foundation First plan - TwitchySharp
status: draft
schema: 2
owner: Yoyoyopo5 (upstream maintainer)
analysis-by: lancer1977 (fork contributor)
created: 2026-12-12
updated: 2026-12-12
---

# Functional Foundation First plan: TwitchySharp

**Draft, not approved; analysis only.** This is a contributor's reading of the repository at
upstream `master` 933e2cc7, used to decide what to work on and in what order. Nothing here is
a commitment by the maintainer, and every item that needs a maintainer decision is phrased as a
question in [Open decisions](#5-open-decisions-for-the-maintainer). Paired documents:
[phase0-packet.md](phase0-packet.md) and [verification-strategy.md](verification-strategy.md).

Doctrine source (pinned): [Functional Foundation First](https://github.com/lancer1977/mapped-frontier-development/blob/6f56520903d0f9803a62f9efeca4311fa4b5a08f/docs/mfd/functional-foundation-first.md).
The points used here:

- Functional before breadth. Usable increments with a reference consumer.
- Implemented but inaccessible is not done.
- Completion evidence comes from the real journey; fixture and live evidence stay labelled.
- Prerequisites are named up front with an owner and a status; an unknown stays unknown.
- Claims are one of four states: *reported*, *implemented*, *verified*, *operationally proven*.
- Maturity levels per capability: 0 Exploration, 1 MVF, 2 Functional primitives, 3 Proof of composition,
  4 Product experience, 5 Continuous evolution.

Conventions in this document: **fixture** evidence is stubbed, in-process or recorded data;
**live** evidence is a run against the real Twitch API or a real published package.
A claim marked *unverified* was read from source or an issue and not run by the analyst.

## What was actually run

All on 2026-12-12, .NET SDK 10.0.114 (no .NET 11 SDK on the analysis host).

| Check | Result | Label |
| --- | --- | --- |
| `dotnet build TwitchySharp.slnx` on unmodified upstream | Fails: `NETSDK1045` (SDK cannot target `net11.0`) | fixture of the developer setup |
| Scratch copy with `net11.0` removed from `TargetFrameworks`, build of everything except the 3 integration test projects | Builds. The 3 integration projects fail restore: `NU1202`, `Microsoft.AspNetCore.TestHost 11.0.1` supports only `net11.0` | fixture |
| `dotnet run --project <each of 8 unit test projects>` in the scratch copy | 167 + 25 + 61 + 64 + 9 + 13 + 20 + 24 = **383 passed, 0 failed** | fixture |
| `dotnet test --project ...` without a `global.json` test-runner opt-in | Refused on .NET 10 SDK (Microsoft.Testing.Platform) | fixture |
| Integration tests, E2E tests | **Not run** (need .NET 11; need Twitch credentials) | unknown |
| `https://api.nuget.org/v3-flatcontainer/twitchysharp.{core,api,eventsub}/index.json` | `2.0.0-beta.1` to `2.0.0-beta.3` published (`TwitchySharp.Api` also has `0.0.0.5` and `1.0.0`) | live |

## 1. Maturity assessment per capability

"Level" is the highest level whose requirements are met by evidence the analyst could cite.
Unit-test counts are from the run above (fixture). Paths are relative to the repository root.

| Capability | Level | Evidence | Gap to the next level |
| --- | --- | --- | --- |
| **Core / `Result`** (`src/TwitchySharp.Core`) | 2 | 167 unit tests, `tests/Unit/TwitchySharp.Core.Tests.Unit` (fixture). Small contract, XML docs completed in merged PR #132. Used by every other package. | Level 3 needs a real workflow shown to depend on it: that is the Api client path below, so this rises with it. |
| **Api client + middleware** (`src/Api/TwitchySharp.Api`: `TwitchClient`, `TwitchRequest<T>`, `TwitchResponse<T>`, rate limiting) | 2 | 64 unit tests (fixture). Integration tests against a Kestrel stand-in for Twitch, `tests/Integration/Api/.../KestrelTwitchApiTestServer.cs` (fixture, **not run**: needs .NET 11). `examples/SendChatMessage.cs` exists but `examples/` is not in `TwitchySharp.slnx`, so nothing builds it (unverified). | Level 3: a reproducible real journey (send a request through the packaged client) that someone other than the maintainer can run. Today the live path is the E2E suite, which needs the maintainer's accounts. |
| **Helix request coverage** (`src/Api/TwitchySharp.Api.Helix`; 148 request records, 578 files under `Endpoints/`) | 1 | Breadth exists and is hand-maintained against the Twitch reference. 61 unit tests, few of them per request type (`Test_GetGamesRequest`, `Test_UpdateUserExtensionsRequest`, EventSub create/delete, pagination) (fixture). 105 E2E test files under `tests/E2E/TwitchySharp.Api.Tests.E2E/Tests/Helix` (live, credential-gated, **not run**). | Level 2 needs each request's contract (URI, scope, auth context, serialization) independently testable without Twitch. Most are covered only by live E2E, and #81 shows several E2E cases cannot pass on the maintainer's account. |
| **Authentication** (`src/Api/TwitchySharp.Api.Authentication`) | 2 | 25 unit tests (fixture). Integration tests for `UseAppAccessTokens`, `UseUserAccessTokens`, `UseExtensionJwts` (fixture, not run). OAuth E2E tests in `tests/E2E/.../Tests/Authentication` (live, not run). Proactive refresh implemented in `Client/UserAccessTokenResolution.cs`. | Reactive handling of `401` is absent (#76), so a token revoked or expired early is not recovered. Newly announced PKCE support (#137) is not in `src`. Level 3 needs the recovery path shown in a real journey. |
| **EventSub webhooks** (`src/EventSub/TwitchySharp.EventSub.Webhooks`) | 2 | 20 unit tests, hash validation and idempotency integration tests (fixture, not run). | No live evidence of a Twitch-signed delivery in this repository. Level 3 needs a real subscription delivering to a real endpoint. |
| **EventSub AspNetCore** (`src/EventSub/TwitchySharp.EventSub.Webhooks.AspNetCore`) | 1 | 13 unit tests and an in-process `TestServer` handler test (`tests/Integration/EventSub/.../WebhooksFixture.cs`) (fixture). README shows the two-call setup but no buildable sample app exists (unverified). | A reference consumer: a minimal ASP.NET host in `examples/` that builds and receives a delivery. |
| **EventSub websocket** (`src/EventSub/TwitchySharp.EventSub.Websocket`) | 2 | 24 unit tests (fixture); integration tests for reconnects, idempotency and message handling (fixture, not run); an E2E websocket fixture and a `channel.chat.message` notification test, `tests/E2E/TwitchySharp.EventSub.Tests.E2E` (live, **not run**). | Closest to level 3 of any capability, because a live notification test exists. It becomes level 3 once that E2E is shown to pass and is runnable by a contributor. Only 1 of 85 notification types has a live test. |
| **Test infrastructure incl. E2E** (`tests/`) | 1 | Unit tier is reproducible without secrets (383 passed, fixture). Layering is clear (see `docs/testing.md`). E2E uses user secrets, a `TestName` allow-list and `ResponseRecorder`; tests skip when no identity lists them. #81: 5 items still unchecked (Drops entitlements, Get Extension Live Channels, Get Released Extensions, Extension PubSub, Guest Star sessions) because of account privileges or state. | Reproducible on a fresh machine (SDK, test-runner opt-in, no CI), and an honest split between tests that prove the library and tests that depend on the maintainer's Twitch account state. |
| **API-change tracking** (#98, #99, PRs #124, #125, #127, #134) | 1 | The manual loop works: changelog entry becomes an issue with a checklist, then a PR (`Refs #N`). Four such PRs merged in 2026. | #98 states "Current API Version Supported 2026-02-05" although later updates were merged, so the tracking record is stale or its meaning is unclear (**unknown**). #133 still shows 2 of 53 boxes ticked after #134 merged. Automation is proposed in #99. |
| **Packaging / release / CI** (`Directory.Build.props`, per-project `PackageId`, no `.github/`) | 1 | Package metadata merged (PR #131). **Live:** `2.0.0-beta.1` to `beta.3` are on nuget.org. Version is set by hand in `Directory.Build.props` (`2.0.0-beta.3`). No CI workflow, no tag-triggered publish, no pack-and-install smoke in the repository. | CI that builds and runs unit tests on every PR (no secrets), a documented release step, and a consumer-install smoke. A tag-triggered publish workflow is on the maintainer's own TODO list (mentioned in the #121 thread by a contributor). |

Overall reading: the **libraries are well past exploration** and the primitives are good, but the
*proof* layer is the weak point. Most breadth is verified only by live tests that depend on one
person's Twitch account, and nothing runs automatically.

## 2. Foundation gaps, ranked F3-first

Rank 1 comes first because later items cannot be trusted without it. "Status" values are
`open`, `decided`, or `unknown`.

### F1. A reproducible baseline: build, unit tests, and CI

- **Why first:** every other claim of "verified" depends on someone being able to run the unit tier
  and see it pass automatically. Today it fails on a stock current SDK, and no automation exists.
- **Evidence:** the build failure and 383-test run above (fixture). No `.github/` upstream.
- **Prerequisites:**

| Prerequisite | Owner | Status |
| --- | --- | --- |
| Decision to adopt CI at all | Maintainer | open |
| Runner offering the .NET 11 SDK (hosted or self-hosted) | Maintainer | unknown |
| Decision whether tests move to Microsoft.Testing.Platform via `global.json`, or stay `dotnet run` | Maintainer | open |
| Which branch is the integration branch | Maintainer | open |

- **Not a prerequisite:** secrets. The unit and integration tiers need none.

### F2. E2E reliability and honesty (#81)

- **Why:** the E2E suite is the only live evidence for Helix, and a failing test is ambiguous
  between "library bug" and "account state".
- **Evidence:** #81 body and comments (reported); `tests/E2E/TwitchySharp.Tests.E2E.Toolkit/TwitchTestApplication.cs`
  (skip when no identity lists the test); `ResponseRecorder.cs` (attaches request and response).
- **Prerequisites:**

| Prerequisite | Owner | Status |
| --- | --- | --- |
| Organization-owned client for Drops entitlements | Maintainer / Twitch | open (reported blocker) |
| Test extension with a released version | Maintainer | open |
| Broadcaster in a live state for live-only endpoints | Maintainer | open |
| Twitch changed docs to return an empty list instead of 404 for Get Extension Live Channels (#133) | Twitch | decided (re-test needed) |
| Strategy: keep live-only E2E, add recorded-response contract tests, or both | Maintainer | open |

### F3. Reactive authorization (#76) before breadth

- **Why before #121 and the changelog slices:** every new endpoint inherits the auth pipeline.
  Recovery from a rejected token is a reliability property of the foundation; a bulk-subscription
  helper built on top of it would inherit the gap.
- **Evidence:** #76 describes the intended stages and lists challenges (reported). Proactive-only
  behavior is visible in `Client/UserAccessTokenResolution.cs` (implemented).
- **Prerequisites:**

| Prerequisite | Owner | Status |
| --- | --- | --- |
| Design: how middleware sees the `AccessTokenDetails` used for the request, and how to mark one invalid (#76 "Challenges") | Maintainer | open |
| Whether the project rename mentioned in #76 still applies | Maintainer | unknown |
| A way to test a `401` then success sequence | Contributor | unknown (not checked whether the Kestrel test server can script a 401 then 200 sequence) |

### F4. Per-request contract tests, then sealing (#85, PR #135)

- **Why:** 148 request records but only a handful have direct tests. Sealing 157 types (PR #135, open)
  changes the public surface; a guard test makes the rule durable instead of a one-time sweep.
- **Evidence:** test file inventory under `tests/Unit/Api/TwitchySharp.Api.Helix.Tests.Unit` (fixture); PR #135 body.
- **Prerequisites:** the maintainer's decision on #135 (scope: Helix only or also Authentication), owner Maintainer, status open.

### F5. Make API-change tracking trustworthy (#98, #99)

- **Why:** this is the project's main source of ongoing work. If the record of what is supported is
  stale, contributors cannot tell what is left.
- **Prerequisites:** which API version is actually supported (Maintainer, unknown); whether
  automation lives in a workflow or in `utils/` (Maintainer, open); F1 if it is a workflow.

### F6. Release and consumer proof

- **Why:** the packages are published, so a consumer path exists, but nothing proves a clean
  `dotnet add package` build works with the current release.
- **Prerequisites:** tag-triggered publish workflow (maintainer TODO, status open); NuGet publishing
  credentials are the maintainer's alone (owner Maintainer; never a contributor concern).

### Deliberately later

- **#121 subscription reconciliation:** breadth on top of the client. The maintainer's reply points to
  a batched-client abstraction and per-endpoint `Error` types first; that discussion should settle
  before code. Needs F3.
- **Product experience levels (4, 5):** not relevant to a headless library beyond XML docs and
  README quality.

## 3. Sequenced slice plan

Each slice is small enough for one PR that `Refs #N`. A slice proposing CI or process change is an
**issue or discussion first**, not a PR. The *reference consumer* is what a reviewer runs to see it work.

| # | Slice | Issue | Acceptance evidence (label) | Reference consumer | Depends on |
| --- | --- | --- | --- | --- | --- |
| S0 | Contributor docs: architecture, contributing (build, test, checklist), testing | new | Files exist; commands verified (fixture, this analysis) | a new contributor following `docs/contributing.md` | none |
| S1 | Propose CI for build and unit tests (issue only), including the .NET 11 SDK and test-runner questions | new | Maintainer's answers recorded in the issue | n/a | S0 |
| S2 | CI workflow, unit tier, no secrets | from S1 | Green run on a PR, with the 8 unit projects (fixture) | the PR itself | S1 decision |
| S3 | Integration tier in CI | from S1 | Green run of the 3 integration projects on `net11.0` (fixture) | the PR itself | S2, runner with .NET 11 |
| S4 | Label E2E tests by dependency: "needs live broadcaster", "needs org client", "needs released extension"; record the skip reason | #81 | Skip reasons visible in a run with no credentials (fixture); passing run on the maintainer's account (live) | `TwitchClientFixture` | S0 |
| S5 | Recorded-response contract tests for requests that #81 cannot cover live, fed by `ResponseRecorder` output | #81 | New unit tests deserialize recorded bodies (**fixture**, labelled as such, not as live proof) | the unit project | S4 decision on strategy |
| S6 | Reactive `401` handling, behind the existing middleware shape | #76 | Integration test: first response 401, refresh, second 200 (fixture). Then one live run with a revoked token (live) | `examples/UserAccessToken.cs` extended, or `utils/AcquireUserAccessToken` | F3 design agreed |
| S7 | Seal request records and add a guard test that all concrete `TwitchRequest` types are sealed | #85 / PR #135 | PR #135 merged; guard test green (fixture) | the unit project | maintainer decision on #135 |
| S8 | Reconcile #98 "Current API Version Supported" with merged updates; triage #133 into done, needs-code, doc-only | #98, #133 | Updated issue bodies (reported, then implemented where code is needed) | n/a | maintainer agreement |
| S9 | Make `examples/` build (solution entry or a smoke project) | new | Build is green in CI (fixture) | `examples/SendChatMessage.cs` | S2 |
| S10 | Package pack-and-install smoke | new | Pack to a local feed, restore in a throwaway consumer, build (fixture); after a real release, the same against nuget.org (live) | throwaway consumer project | S2 |
| S11 | Tag-triggered publish workflow | maintainer TODO | A published prerelease from a tag (live). Credentials are the maintainer's. | nuget.org package | S2, S10 |
| S12 | Automate changelog tracking | #99 | A generated issue from the RSS feed in a dry run (fixture) | `utils/` tool or workflow | S2, S8 |

### Breadth slices (after S2 at the earliest, since each wants CI feedback)

Source check on `upstream/master`: none of these four is implemented. `is_free_trial`, `mythic`,
`channel:manage:power_ups` and PKCE do not appear in `src/`.

| # | Slice | Issue | What it takes | Acceptance evidence | Falls where |
| --- | --- | --- | --- | --- | --- |
| B1 | `is_free_trial` on subscription responses and four EventSub notifications | #139 | Add nullable property to the response and event types; unit tests deserializing sample JSON | fixture; no live path without a free-trial subscription (unknown) | First breadth slice. Smallest, no new endpoint, no auth change. |
| B2 | Hype train `mythic` type value and AutoMod corrections | #136 | Add wrapper value definition(s); check AutoMod level and reason docs; deserialization tests | fixture | After B1. |
| B3 | Remaining #133 items | #133 | Run S8 triage first; most items are doc corrections that need a code change only where a type, required flag, enum value or parameter differs. The #134 notes mention one open follow-up: `user:manage:blocked_users` as an accepted scope for Get User Block List. | one PR per group (chat, moderation, guest star, ...) with fixture tests | Spread after S8; do not batch into one large PR. |
| B4 | Custom Power-up endpoints | #138 | New scope `channel:manage:power_ups` in `ScopeDefinitions.cs`; Create, Update, Delete requests; update Get Custom Power-up for app token and `only_manageable_rewards`; update `channel.custom_power_up_redemption.add` scope | fixture tests; live needs a beta-enabled account (unknown) | After B1 to B3, because it is the largest and its endpoint is in open beta. |
| B5 | PKCE-enhanced authorization code flow | #137 (body mentions it) | `AuthorizationCodeGrantUrl` and `AuthorizationCodeRequest` need a code challenge and verifier. Confirm with the maintainer: #137 is described as docs-only, but its body announces PKCE support. | fixture, then `utils/AcquireUserAccessToken` as live consumer | Needs an owner decision; may belong with F3 since it is auth. |
| B6 | EventSub subscription reconciliation | #121 | Design first (batched client abstraction, per-endpoint `Error`) | n/a until designed | Last. |

## 4. Contributing well

How to work with the maintainer, from the repository's own signals (README "Contributing", `docs/design-priorities.md`,
merged PRs):

- **Issue first, then a small PR.** README says to create an issue before a PR. Keep one PR to one
  issue or changelog entry. The merged #134 is the model: it lists what it covers and what it
  deliberately left out.
- **Use `Refs #N`** in the PR and the `... #N` suffix on commit subjects the maintainer already uses.
- **Match conventions**: `.editorconfig`, XML docs on public members, `record` types, wrapper types
  instead of primitives, avoid trimmer-unsafe reflection, reuse existing infrastructure.
- **Be transparent about AI use.** The README says AI is allowed but asks contributors not to flood
  the repository. Say in the PR how a change was produced and verified; keep PRs small enough to
  review by hand.
- **Process and infrastructure changes start as an issue or discussion**, not a PR: CI, test-runner
  configuration, release workflow, branch model. The maintainer owns those.
- **Do not propose** to move anything toward a Polyhydra layout. Keep the fork-only packaging overlay
  (the `polyhydra/publish` branch and any Polyhydra-specific feed, naming or workflow) out of upstream
  PRs, and keep this `docs/mfd/` directory out of them too. Upstream PRs come from branches cut from
  `upstream/master`, not from the fork's publish branch.
- **Respect the maintainer's voice** in docs: `docs/design-priorities.md` is first-person and
  opinionated and is the source of design intent.
- **Say what was not verified.** The integration and E2E tiers need things most contributors lack.
  A PR that was verified at the unit tier only should say so.

## 5. Open decisions for the maintainer

Phrased as questions. None is decided by this document.

1. Would you like CI on pull requests (build plus the unit tier first), and is a hosted runner with
   the .NET 11 SDK acceptable?
2. Do you want to keep `dotnet run` for the xUnit v3 projects, or opt in to Microsoft.Testing.Platform for
   `dotnet test` with a `global.json`?
3. Should E2E stay account-dependent, or would you accept recorded-response contract tests as a
   labelled fixture tier for endpoints the E2E account cannot exercise?
4. Is `master` the long-term integration branch, or do you want a `dev` branch with promotion to `master`
   for releases? (This affects whether an `.mfd/project.yaml` merge policy makes sense at all; none is
   proposed here.)
5. What should #98 say today for "Current API Version Supported", and may #133 be re-triaged so its
   checkboxes reflect what PR #134 delivered?
6. Is PKCE (announced in #137) in scope for the next release, and does it belong in
   `AuthorizationCodeGrantUrl` or a separate type?
7. Should the tag-triggered publish workflow live in this repository, and would you want help with it
   or prefer to write it yourself?
8. For #121: batched client abstraction first, or the reconciliation helper first? Where does it
   live (new project or `Api.Helix`)?
9. Do you want a guard test for sealed request types once #135 is settled, or is the sweep enough?

## Claim state summary

| Claim | State |
| --- | --- |
| 383 unit tests pass on the analysis host with `net11.0` removed in a scratch copy | verified (fixture) |
| The unmodified solution builds on the current SDK | not true: build fails (verified) |
| Integration tests pass | unknown (not run) |
| E2E tests pass against Twitch | unknown (not run; credential-gated) |
| Packages `2.0.0-beta.1` to `beta.3` are published | verified (live, nuget.org metadata read) |
| #136, #138, #139 and PKCE are not implemented in `src/` | verified by source search |
| #98 supported-version value is current | unknown |
