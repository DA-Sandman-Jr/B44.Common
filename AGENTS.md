> **Auto-generated from `CLAUDE.md`** — edit the sibling `CLAUDE.md` instead. Direct changes are overwritten by B44.Standards on the next synchronized build.

# B44.Common — Shared Engine-Free Primitives

<!-- B44 ORGANIZATION GUIDANCE: START -->
## B44 Organization Guidance

- `AGENTS.md` files are auto-generated on build; see the generated header for the source file to edit.
- Before editing or reviewing a file, read and follow every applicable `AGENTS.md` from the repository root through that file's directory. Nearer instructions override broader instructions.
- Analyzer severities live in the `B44.Standards` packaged globalconfig, never in a repository `.editorconfig`. Repository editorconfigs own style and whitespace only; tune analyzer policy upstream in the package.
- Public server/function and endpoint-owning projects set `<B44SecuritySensitive>true</B44SecuritySensitive>` in `Directory.Build.props`; B44.Standards then enables the complete SDK Security category at a target-level-pinned rule set.
- Fix shared behavior in the B44 package that owns it; do not fork or paste a local copy into a consumer repository.
- Use compatibility-bounded floating versions for internal B44 packages in every consumer, including production: pre-1.0 packages use `0.<minor>.*`, while stable packages use `<major>.*`. Package owners bump the excluded boundary for breaking changes, and consumers cross that boundary manually. Never use an unbounded `*`. Enforcement-expanding Standards changes bump the minor version and never enter an existing patch float. Those floats are the whole dependency policy: never enable NuGet lock files (`RestorePackagesWithLockFile`, locked restore or `NuGetLockFilePath`) or commit a `packages*.lock.json`, which would pin every float until someone refreshed it by hand.
- Treat roughly 350 physical lines as a review warning for production source files. New production files should normally stay at or below 500 lines; files above 650 lines require a clear cohesion-based reason.
- Existing oversized files must not grow unless the same change performs a real extraction and leaves the file smaller. Coordinators coordinate; do not evade the limit with cosmetic partial classes, one-method services, generic utility dumping grounds, or needless factories.
- `B44.Standards` fails the build on drift it can decide mechanically: an engine assembly or source generator reaching an engine-free project, a banned-symbol boundary whose analyzer is missing (which leaves the ban list inert), a `*.Tests` project that would discover no tests, a production reference to a test project, an unbounded `*` float on an internal B44 package, and — where the repository opts in — committed build debris, analyzer suppressions past its budget, and warnings that no longer fail the build. Each check names the property that turns it off; raise a budget or add an exemption in `Directory.Build.props` in the same change that needs it, so the decision is visible in review rather than silent.
- Generated guidance is verified, not trusted. Build with `-p:B44AgentSyncVerifyOnly=true` in CI so a stale `AGENTS.md`, managed `AGENTS.md` block, or `.b44/B44.Tooling.md` fails the build instead of being silently rewritten by whoever builds next. Hand-authored prose is a different thing and no build can check it: repository-local guidance that names types, counts, or responsibilities goes stale silently and actively misleads the next change, because guidance is read as instructions. Re-read the prose nearest the code you just changed.
- Use one working branch for a coherent body of related work. Commit and checkpoint locally as often as useful, but open one pull request only when the branch is a meaningful, independently landable integration unit. A finished subtask, checkpoint, agent turn, desire to run hosted CI, or desire for branch cleanup is not by itself a reason for another PR; keep tightly related implementation slices on the same branch when they are intended to land as one result.
- Hosted GitHub Actions validation is a deliberate checkpoint, never the development feedback loop. Validate locally with the repository's prescribed build, test, formatting, architecture, and engine or runtime checks throughout implementation, and report that evidence in the handoff or PR. In private repositories, routine commits, pushes, pull requests and merges do not launch hosted build, test, format, engine, or smoke validation: it is requested manually through `workflow_dispatch` after a meaningful feature, an Epic or cross-component integration change, or before a release, for an independent clean-runner proof; do not dispatch it unless asked. Public repositories, where standard GitHub-hosted runners are free, keep their automatic push and pull-request validation and any required status checks. Tag-triggered release and publication workflows stay automatic, and reusable `workflow_call` workflows stay callable.
- A separate PR before the larger body is complete remains appropriate when the result is independently useful and should land first, another repository genuinely depends on it, a package or release boundary requires it, hosted-only infrastructure must be exercised, a deliberate approval, clean-review, provenance, security, or human-decision process requires a distinct candidate, or separation materially lowers integration or rollback risk. Do not collapse genuine approval boundaries merely to save Actions usage.
- When approved work on a non-default GitHub branch is meant to land, merge it through its pull request rather than direct-merging the branch into its base. The PR remains the merge and branch-cleanup mechanism, and any explicit human-approval requirement still controls whether merge is allowed. After landing, verify both the merged PR and removal of the head branch when automatic head-branch deletion is configured; if repository rules or settings prevent deletion, report the residual branch explicitly. Never merge rejected, abandoned, or unapproved work merely to trigger cleanup.
- An architectural rule that can be stated as "this layer must not call these members" is cheap to enforce: put the members in a `BannedSymbols.<Rule>.txt` and register it with `B44BannedSymbols` on the projects the rule governs. Prefer that over leaving the rule to review forever. Rules that cannot be written as an exact list stay in the owning repository's own architecture tests.
- Extraction is judged on the capability, not on a headcount of repositories. A single real consumer is enough to extract a bounded reusable capability when it solves a recognizable reusable problem rather than a one-project quirk, its seam is small and coherent, its API stays natural and domain-facing without caller-specific assumptions, independent evidence says the reuse is real, and nothing speculative has to be built around it. That evidence can be another project, a genre or domain pattern, existing B44 work, donor or reuse findings already translated into neutral requirements, or established practice — a second consumer is one form of it, not a precondition. Keep behavior local instead when the reusable seam is unclear, when it is still strongly shaped by one project's rules, vocabulary, presentation, or implementation, or when extracting it would require machinery no caller needs yet.
- Recognizing a capability and choosing its home are separate decisions. Shared behavior belongs to the package that naturally owns it; nothing lands in `B44.Common` by default, and no package becomes a general utility dump. A primitive that turns up independently in a second repository does not by itself extract anything, but it is a strong ownership-review trigger and a reason to reconsider a shared home against a project-specific one: record both call sites in the relevant work item and settle ownership there. Nothing automates this: whether two near-identical functions are the same concept, or the same formula serving different intents, is a design judgement.
- Generalized infrastructure raises the bar rather than inheriting the bounded one. Cross-capability foundations, generalized orchestration, registries and schedulers, transaction or authority frameworks, plugin and policy architectures, portfolio-wide Standards rules, and abstractions that mostly serve hypothetical future consumers need concrete pressure from multiple independent real consumers — normally at least two — before they exist at all. The goal is a broad repertoire of useful bounded capabilities, not a universal game engine.
- Before automated analyzer fixes, baseline measurement, scripted bulk text rewrites, or consuming a freshly published package, read `.b44/B44.Tooling.md`.
- Godot writes a `.uid` file beside a script and uses it as that script's stable identifier. Commit every one Godot generates and never add `*.uid` to `.gitignore`: without a committed sidecar, references break as soon as the repository is cloned onto another machine, including a CI runner doing a fresh checkout. A sidecar Godot has not written yet is not a defect and not tracked debt — nothing requires one, no build or CI check reports a missing one, and a UID is never hand-written to satisfy a check, because a fabricated value looks authoritative and resolves to nothing. Godot generates sidecars for C# scripts under the project directory, including engine-free `Core` and test projects it never loads; those are committed too. What is checked is the sidecar that outlives its file: a tracked `.uid` or `.import` whose principal file is no longer tracked is orphaned debris and fails repository hygiene.
- Use ordinary modern .NET naming and structure; B44 has no house dialect and writes no analyzer to defend one. Use a file-scoped `namespace` that mirrors the file's folder path beneath the project root, `I`-prefixed interfaces, an `Async` suffix on production methods returning `Task` or `ValueTask`, and a file named for the type that owns it. Default the root namespace to the assembly name. A game Core may use the game root namespace so its domain namespaces remain stable across project boundaries. These stay prose because their exceptions are legitimate rather than rare: a polyfill must declare `System.Runtime.CompilerServices` wherever it sits, `Main` cannot take a suffix, and a small companion enum or interface belongs beside the type it serves rather than alone in a file of its own. One public type per file is not a rule — `MA0048` is off deliberately — and grouping unrelated public types is a review question. Packaged libraries document their public types with XML comments; applications do not, which is why `CS1591` sits in `B44AllowedNoWarn` portfolio-wide.
- A test project is named `*.Tests` and its classes end in `Tests`. That first half is load-bearing — the Standards test overlay and the test-integrity guard both key on the suffix — and the rest of a suite is the repository's own: test-method phrasing, test-double vocabulary (`Fake`, `Stub`, `Spy`, prefixed or suffixed), shared doubles in a `Fixtures/` folder or beside the test that needs them, and `src/` plus `tests/` folders or flat project directories. Each is consistent within a repository and deliberately not unified across the portfolio; do not rename an existing suite to match another one. Hand-written doubles are the default, and a mocking framework is the exception rather than the starting point.
- Each repository keeps a root `BACKLOG.md` for agreed-but-not-started work and known defects, with defects in their own section so they stay distinct from planned work. It is authored by hand, never generated and never gated by the build — an empty file written to satisfy a check is worse than no file. Cross-repository work has no mandated repository home. Keep its canonical plan with the work, respect repository visibility, and link each consumer's own tasks to it rather than duplicating the plan.
- Engine- or framework-coupled adapters have separate projects and packages and never enter an engine-free dependency graph. A separate repository is the default for an independently released adapter or a distinct licensing/publication boundary. An explicitly approved coordinated private package family may keep its adapters in the owning repository when project-level guards enforce engine isolation literally; document that ownership decision rather than inventing a folder-based exception to a global guard.
- Keep licensing boundaries explicit. Source governed by terms different from a repository's `LICENSE` belongs behind a separately documented repository/package boundary with its provenance and required notices intact.
<!-- B44 ORGANIZATION GUIDANCE: END -->

Source and release home for the `B44.Common` NuGet package. B44-wide build and
agent policy is independently versioned in the public `B44.Standards` package
and repository.

## Hard Rules

- **Engine-free forever.** No `using Godot`, no Godot/GodotSharp package or
  assembly references anywhere in this repo. Both projects enforce this
  through `B44.Standards`: the package sets `B44EngineFreeCore` and the test
  project sets `B44EngineFree`, and the shared guard reads the resolved
  reference graph — so an engine assembly is rejected however it arrives,
  including transitively through a project reference, and an engine source
  generator is rejected with it. Dropping either property drops the rule.
- **No game content.** Log categories, content catalogs, tuning values, save
  DTOs, and `*ActionResult` shapes stay in the games. This package ships
  mechanisms, not content.
- **Capability admission follows canonical organization guidance.** A bounded
  primitive may serve one real consumer when its natural owner is Common,
  its API is small and coherent, and independent evidence establishes reuse.
  A second occurrence triggers ownership review; broad infrastructure requires
  multiple independent consumers. Nothing enters Common by default.
- **No save backwards-compatibility is a PRE-RELEASE rule.** While a game is
  unreleased, unreadable saves throw `StoreException` and may be reset rather
  than format-migrated (after `AtomicJsonFileStore`'s automatic last-good
  `.bak` recovery). At each game's 1.0 this flips: released saves are a
  compatibility surface, and that game adds a versioned envelope + migration
  chain on top. The store itself stays format-agnostic either way.
- **Destructive policy is the game's call, never the factory's.**
  `RepositoryFactory.CreateWithFallback` takes a required
  `UnreadableSavePolicy`; there is no default. `Preserve` leaves unreadable
  bytes untouched and runs the session in memory, `Reset` deletes and stays
  file-backed. A shared factory must not decide on a game's behalf whether a
  player's save gets discarded — pre-release games may still choose `Reset`,
  but the choice has to be visible at the call site.
- **Determinism is API.** `SystemRandomSource` seeded sequences must match
  raw `System.Random` (tests pin this). Changing them breaks game test suites
  downstream.

## Target Frameworks — Decision Record & Sunset Condition

`netstandard2.1;net8.0`. **The older target is provisional and exists for one
reason with a known end date.**

Unity 6 runs a Mono profile whose API compatibility level is .NET Standard 2.1,
and cannot load a `net8.0` assembly at all: it references
`System.Runtime 8.0.0.0`, and the whole file is refused rather than one call
site failing. Every engine-free B44 package was `net8.0`-only, so none of them
could reach Unity — which made a Unity integration impossible to even prove.

**This does not make B44 a .NET Standard codebase.** Shared B44 is ordinary
modern portable .NET and stays that way. The rule this leaves behind:

- **Nothing else converts on this precedent.** Another shared library takes
  `netstandard2.1` only if it has its own concrete reason, not because this one
  did.
- **The source never bends to keep the target.** No reduced or per-target APIs,
  no duplicated implementations, no avoiding a modern BCL API this package
  genuinely wants. If a wanted API is unavailable at `netstandard2.1`, the
  correct response is to **drop the target**, not to work around it.
- **`TargetFrameworkParityTests` pins that**: no `#if` outside the compiler
  polyfill, so the public API cannot come to mean two different things
  depending on who restored the package.

**Sunset:** delete the `netstandard2.1` target once the modern CoreCLR Unity
line is the development baseline. That removes `Compat/IsExternalInit.cs`, the
conditional `System.Text.Json` reference, and the target-framework pin on the
repository-wide MSBuild targets in `Directory.Build.props` — the whole cost, in
one commit. `B44.Unity`'s AGENTS.md carries the matching checklist.

What the target costs while it exists:

- **`LangVersion` must be explicit.** `netstandard2.1` would otherwise default
  to C# 8, and `LogCategory` and `StructuredLogEvent` are record structs.
- **`System.Text.Json` is a package reference on `netstandard2.1` only**, since
  it is in-box from `net8.0`. The 10.x line is deliberate: its `netstandard2.1`
  assets leave `System.Memory`, `System.Buffers` and
  `System.Threading.Tasks.Extensions` to the platform, where the 8.x line drags
  `netstandard2.0` copies of all three alongside and duplicates types a .NET
  Standard 2.1 host already provides. `net8.0` consumers see no dependency
  change at all.
- **The repository-wide guidance-sync and ratchet targets are pinned to the
  `net8.0` inner build.** They run once per inner build, and letting both
  targets run them puts two concurrent writers on the same generated files.

## Persistence — Decision Record

`AtomicJsonFileStore` stays custom JSON-on-disk (reviewed against
LiteDB/SQLite/Akavache, 2026-07-16). One small human-readable document per
concern beats an embedded database here: no queries or partial updates exist;
JSON + System.Text.Json's tolerant deserialization makes additive save
evolution free and shape-breaking migrations a readable `JsonNode` transform;
and an embedded database adds a SECOND compatibility surface (LiteDB has
broken its own file format between majors) plus native-binary export friction
(SQLite). Durability concerns are answered in-store instead: flush-to-disk
before the rename, and `.bak` rotation with automatic recovery on load — the
tests pin all of it. Versioned-envelope/migration helpers land in this package
only when **two games need materially equivalent envelope behavior**, or a game
approaches released saves / 1.0. A game merely *having* a save version does not
trigger it — a local version field is game-owned and expected. (Refined
2026-07-30: the earlier wording keyed off a second game's envelope *existing*,
which a planned private consumer's local save version would satisfy
mechanically while proving nothing about shared behavior.)

**`AtomicFile` is the layer underneath (added 2026-09-22, 0.11.4).** The
durability mechanics — temp file, flush-to-disk, atomic replace with `.bak`
rotation, temp cleanup on failure, and backup recovery on read — live in
`AtomicFile` for bytes and UTF-8 text, and `AtomicJsonFileStore` is the typed
JSON layer over it with unchanged bytes on disk. It exists because games kept
re-deriving those mechanics for payloads that are not typed JSON: a
MessagePack save envelope whose hand-rolled replace deleted its own backup,
pre-serialized match/replay JSON written in place, a text level format, and a
temp-then-rename settings file without flush or backup. Reads take the caller's
parser because only the format can tell a corrupt file from a valid one: the
backup is tried when the main file is missing, empty, fails to parse, or parses
to null, and a main file that parses always wins, so a document the caller
later rejects (a wrong version, say) is never silently replaced by an older
one. Envelope and migration policy stays out of this layer, as above.

## Custom Logger — Decision Record & Flip Conditions

`StructuredGameLogger` stays custom (reviewed against MEL/Serilog/ZLogger,
2026-07-16). Rationale: logging frameworks decouple many producers from many
sinks across library boundaries; B44 games have one producer (their own
code), one sink (Godot — which already persists `GD.Print` output to
`user://logs/godot.log`), and zero log-emitting dependencies. The genuine
"wheel" here is ~60 lines, tested once in this package.

Revisit and swap to a standard framework if ANY of these appears:

1. A dependency that accepts/expects `Microsoft.Extensions.Logging.ILogger`
   → adopt MEL abstractions with a custom Godot provider.
2. A real second sink (crash reporting, telemetry, non-Godot file format)
   → Serilog with a custom `ILogEventSink`. (Sunset Guarantee weighs against
   remote telemetry — don't add a sink to justify the swap.)
3. Any component running outside the Godot engine (server, CLI tool)
   → MEL, since it loses the free Godot file sink.

Migration cost is deliberately contained: all call sites go through this one
type, so a swap is a package change + mechanical call-site updates.

## Analyzer Scope Review — All-B44 (2026-07-17) & Flip Conditions

Measured the non-game repos before generalizing (async/threading/culture
greps): they are async HTTP-client apps with ZERO threading primitives, zero
sync-over-async, zero ambient DateTime, zero culture-risky formatting. Hence:
`MA0040` (forward in-scope CancellationToken) added for that profile;
everything else unchanged. Rejected-with-evidence, revisit only on the flip:

1. **Microsoft.VisualStudio.Threading.Analyzers** — zero threading exists
   anywhere. Flip: any repo introduces `Task.Run`/locks/a UI sync-context.
2. **Culture rules (`MA0011`/`CA1305`)** — zero risky formatting call sites.
   Flip: a repo starts producing parsed or culture-sensitive user strings.
3. **Security analyzers** — flipped for public/server code after an endpoint audit
   (2026-07-21). `<B44SecuritySensitive>true</B44SecuritySensitive>` enables the
   complete built-in SDK Security category only for opted-in projects, pinned
   to their target-framework rule level. The initial server + endpoint-library
   baseline found one actionable CA5399 and no other diagnostics; games remain
   outside this profile to avoid irrelevant security-rule noise.
4. **PublicApiAnalyzers on B44.Common** — churn pre-1.0. Flip: first 1.0
   game ships against B44.Common as a released compatibility surface.

Adoption notes for the non-games: repos without a Core project (single-csproj
apps, servers) take the analyzer layer only — no `B44EngineFreeCore`;
`B44Deterministic=true` is free where measured (zero ambient time). Server
components (ASP.NET/Functions) keep their framework logging (MEL) — the
custom logger's decision record already scopes it to the games.

The Godot-C# ecosystem (Chickensoft et al., verified active as of 2026-04)
was surveyed alongside the mainstream libraries. Structural rule: anything
Godot-specific is definitionally unable to replace code behind the
engine-free wall — it can only compete with the thin Godot-side adapters.

- **Closest competitor:** `Chickensoft.Log` + `Log.Godot` — engine-free core
  with a Godot writer, same architecture as ours. Rejected on fit: string
  Print/Warn/Err vs our structured event-name+fields, per-category
  verbosity, and correlation scopes.
- **Chickensoft.Serialization / SaveFileBuilder:** headline feature is
  serializing Godot types — which B44 saves deliberately never contain.
  Worth re-reading for AOT/polymorphism design ideas when the 1.0
  versioned-envelope work happens; not a dependency to take.
- **Godot-side "buy, don't build" pointers** (future gaps, not package
  concerns): in-engine scene testing → GdUnit4 / GoDotTest +
  GodotTestDriver; node-binding boilerplate → `[Node]` source generators
  (GodotUtilities, Chickensoft AutoInject) as the alternative to the
  `*Paths.cs` convention.
- Caveat applying to all of these: small-org projects whose cadence is
  chained to engine releases — the "Godot-side code churns with engine
  versions" bar applies to Godot-side dependencies too.

## Versioning & Publish

- `0.x.y` while the API churns; breaking changes bump the minor version.
- Publish = push a `v*` tag (e.g. `git tag v0.1.0 && git push origin v0.1.0`);
  `release.yml` tests and packs `B44.Common`, then publishes to nuget.org
  through Trusted Publishing (OIDC; no long-lived API key).
- **The tag is the package version.** `release.yml` derives `VERSION` from the
  tag and passes `-p:Version=$VERSION` to build and pack. The `<Version>` in
  `B44.Common.csproj` is a local hint that the release overrides; keep it
  matching the next intended tag so it does not mislead. `B44.Standards` and
  `B44.Templates` release independently from the `B44.Standards` repository.
- After publishing a breaking change, bump each consumer's compatibility
  boundary deliberately. Compatible releases flow through bounded floats.

## Layout

- `B44.Common/` — the package. Root namespace `B44.Common`; sub-namespaces
  mirror the games' old folder names (`Diagnostics`, `Interfaces`,
  `Persistence`) so migration was/is a mechanical namespace swap. Source-size
  enforcement is a build-time gate owned by `B44.Standards` through the
  `B44VerifyRatchet` / `B44WriteRatchetBaseline` target pair. No analyzer
  implements relative-to-baseline no-growth, which is why that target remains
  custom.
- `B44.Common.Tests/` — xunit.v3 on Microsoft.Testing.Platform v2.
  `global.json` selects the platform runner for `dotnet test` on .NET 10.
- `Directory.Build.props` — consumes the bounded `B44.Standards` package and
  opts this repository into synchronized guidance and the source-size ratchet.

## Tests

```bash
dotnet test
```
