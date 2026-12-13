# MFD Verification Strategy: TwitchySharp

**Draft, not approved; analysis only.** Template: `mfd-verification-strategy.md`.

> **Every declared feature proves its happy path at every applicable layer.**

TwitchySharp is a headless .NET library family (NuGet packages plus a console utility). The
user-facing surface is its public API, so the "consumer" layer means a program that installs or
references the package and calls it. Evidence labels follow
[f3-plan.md](f3-plan.md): **fixture** (stubbed, in-process or recorded) and **live** (real Twitch
or the real published package). A fixture result is never reported as live.

| Layer | Applicability and required proof | Evidence or Not-applicable reason | Not-applicable owner |
| --- | --- | --- | --- |
| Unit | Request contracts (URI, query, content, auth context, scopes), JSON deserialization of responses and notifications, `Result` and middleware behavior | `dotnet run --project tests/Unit/<project>` for the 8 unit projects. 383 passed on 2026-12-12 in a scratch copy with `net11.0` removed (fixture). Not yet automated. | n/a |
| Integration / contract | Module and network boundary: `TwitchClient` over HTTP against a local stand-in, token resolution middleware, webhook and websocket pipelines | `tests/Integration/**` (3 projects, `net11.0`, TestHost/Kestrel; fixture). Not run in this analysis: needs the .NET 11 SDK. | n/a |
| End-to-end / consumer | A consumer installs the package and sends a request or receives a notification. Two forms: (a) E2E suite against Twitch, (b) pack-and-install smoke in a throwaway project | (a) `dotnet run --project tests/E2E/TwitchySharp.Api.Tests.E2E` and `.../TwitchySharp.EventSub.Tests.E2E` (live; needs credentials, see below). (b) Does not exist yet: slice S10 in the F3 plan (fixture, then live against nuget.org). | n/a |
| Post-build live smoke (milestone promotion gate) | A runnable consumer against real Twitch with a built package | Live E2E subset on the maintainer's account: `get-channel-information` style read endpoints plus the websocket `channel.chat.message` test. **Needs credentials the analyst does not have.** Owner: maintainer. Status: unknown. | Maintainer |

## Credentials and ownership (names only)

The E2E layer reads a Twitch developer application and test accounts from user secrets or
environment variables: sections `Clients`, `Users`, `Extensions`, `Organizations`
(see `docs/testing.md` for key names). No values are recorded in this repository or in this
packet. Obtaining or creating them is the maintainer's decision; a contributor uses their own
developer application and accounts for contributor-side E2E runs and does not share them.

## Rules applied to this project

1. Every feature-shaped requirement maps to each applicable layer. For a Helix request the
   minimum is unit (contract) plus E2E where an account can exercise it; where it cannot (#81), the
   row records the gap and a fixture replacement, labelled as fixture.
2. A library requires unit plus consumer-contract/install proof. The install proof is slice S10;
   until it exists, the row for "installable package works" is **not proven** (reported only:
   packages are published, verified live by listing, but not installed and exercised).
3. The post-build live smoke runs at promotion (see the open branch-model decision), not on each PR.
4. Green CI or a unit test alone is not sufficient for a claim about live Twitch behavior.
5. A non-applicable layer names its reason, owner and replacement evidence.
6. "100%" means complete coverage of declared requirements and applicable happy paths, not a
   line-coverage target.

## Applicability by capability

| Capability | Unit | Integration | E2E / consumer | Live smoke | Replacement evidence / reason |
| --- | --- | --- | --- | --- | --- |
| Core / `Result` | yes | covered by Api integration | via Api consumer | n/a: no network surface | n/a. Owner: maintainer |
| Api client + middleware | yes | yes (Kestrel stand-in) | E2E suite; S10 | read-endpoint subset | none |
| Helix requests | yes (few types covered today) | partial | 105 E2E files, account-dependent | subset | recorded-response contract tests (S5, fixture) where E2E cannot run |
| Authentication | yes | yes | OAuth E2E | token refresh with a real test account | reactive-401 live run (S6) |
| EventSub webhooks and AspNetCore | yes | yes (`TestServer`) | none live today | a Twitch-signed delivery to a real endpoint | needs a public endpoint (unknown owner) |
| EventSub websocket | yes | yes | E2E fixture and one notification test | `channel.chat.message` live | none |
| Packaging | n/a | n/a | S10 pack-and-install | install of a released prerelease from nuget.org | n/a |

## Visibility QA and deploy revision evidence (MFD #219)

- User-facing or non-UI/headless: **non-UI/headless**. The consumer entry point is the public
  NuGet package API; the in-repo reference consumers are `examples/` (not in the solution, so not
  built) and `utils/AcquireUserAccessToken`.
- UI surface contract: not applicable, no graphical UI.
- Default entry point and steps: install a `TwitchySharp.*` package, construct `TwitchClient`, send a request (README "Api").
- Fixture-only access: false; default-off flag required: false.
- Screenshot/render evidence: not applicable, no UI.
- Deploy revision: not applicable. This repository does not deploy a service; "released" means a package version on nuget.org.
- Pending verification: install-and-call smoke (S10).

Closing an issue or setting a milestone does not claim the packages work for a consumer. This
analysis grants no deployment, release or secret-access authority.
