# Release Notes

## v1.8.0 (2026-12-23)

### New Skills

- **csharp-unions-closed-hierarchies** - A new skill for C# 15 unions and closed hierarchies: how to choose between a union, a closed hierarchy, and an enum, how to keep switches compiler-checked, the pitfalls of the union wrapper struct, and serialization and versioning. Sibling reference file covers serialization and evolution. ([#105](https://github.com/Aaronontheweb/dotnet-skills/pull/105))
- **csharp-unsafe-code** - A new skill for unsafe code and migration to the .NET 11 memory-safety model: unsafe contexts, `unsafe(expression)`, the `safe` modifier, unsafe fields, `<safety>` documentation, the diagnostics table, and `UnsafeAccessor`. Sibling reference files cover unsafe contexts and migration, and unsafe memory-safety patterns. ([#81](https://github.com/Aaronontheweb/dotnet-skills/pull/81))

### Improvements

- **akka-best-practices** - Added `message-protocol-design.md`: closed hierarchies for commands, replies, and events, and unions for actor state and decisions. ([#105](https://github.com/Aaronontheweb/dotnet-skills/pull/105))
- **aot-trimming** - Added `feature-switch-guards-reference.md` covering a positive switch with `FeatureSwitchDefinition` and `FeatureGuard(RequiresUnreferencedCode)` that package build targets turn off for trimmed and AOT executables, IL4000 handling, the guard shapes ILLink removes, older target frameworks, and verifying removal in published output. Corrected `LambdaExpression.Compile` (not annotated `RequiresDynamicCode`) and added IL2110/IL2111 and IL4000. ([#104](https://github.com/Aaronontheweb/dotnet-skills/pull/104))
- **opentelemetry-dotnet-instrumentation** - Added rules for tags (write-only output, tag only what characterizes the operation), span events (memory, export limits, sampling), ID format, and hot paths. ([#102](https://github.com/Aaronontheweb/dotnet-skills/pull/102))
- **opentelemetry-dotnet-instrumentation** - Prefer Resource identity over meter tags: use `MeterOptions.Tags` only when the Resource cannot express it (a host that does not own the Resource, or several instances in one process). ([#103](https://github.com/Aaronontheweb/dotnet-skills/pull/103))
- **slopwatch** - Documented in-code suppression mechanisms: inline comments, block comments, the `[SlopwatchSuppress]` attribute, and XML comments in project files, plus the placement rules that silently break suppressions. ([#100](https://github.com/Aaronontheweb/dotnet-skills/pull/100))
- **csharp-coding-standards, csharp-api-design, serialization, akka-hosting-actor-patterns** - Pointed to the new unions and closed hierarchies guidance. ([#105](https://github.com/Aaronontheweb/dotnet-skills/pull/105))

### Agent Enhancements

- **roslyn-incremental-generator-specialist** - Require `global::` qualification in generator emission rules. ([#101](https://github.com/Aaronontheweb/dotnet-skills/pull/101))

### Documentation Improvements

- **README: GitHub Copilot usage** - Added GitHub Copilot install and update commands. ([#86](https://github.com/Aaronontheweb/dotnet-skills/pull/86))

### Internal

- **Marketplace catalog version lockstep** - `bump-version.sh` now bumps the `.claude-plugin/marketplace.json` catalog version alongside the two plugin manifests, with a CI check so drift fails validation. ([#96](https://github.com/Aaronontheweb/dotnet-skills/pull/96))
- **Marketplace description counts** - Derive the catalog description's skill/agent counts from the Claude manifest so the marketplace never advertises stale numbers. ([#97](https://github.com/Aaronontheweb/dotnet-skills/pull/97))

## v1.7.1 (2026-10-11)

### Improvements

- **sdk-container-publishing** - Corrected the skill against Microsoft Learn and the dotnet/sdk source: `ContainerImageTag` and `ContainerImageTags` are mutually exclusive (`CONTAINER2008`), `$(VersionPrefix)` is empty at project-body evaluation time, the `latest` tag default dates from .NET 8 (not .NET 10), `ContainerPublishInParallel` only serializes per-RID inner publishes, a registry push needs no daemon, and `ContainerEntrypoint` is deprecated since .NET 8. Fixed the dead registry-auth link, documented `DOTNET_CONTAINER_REGISTRY_UNAME`/`_PWORD` and `docker login --password-stdin`, and quoted semicolon-delimited `-p:` values in Bash. ([#94](https://github.com/Aaronontheweb/dotnet-skills/pull/94))

## v1.7.0 (2026-10-10)

### New Skills

- **sdk-container-publishing** - A new skill for publishing .NET services as container images using the SDK's built-in tooling (`dotnet publish /t:PublishContainer`, `Microsoft.NET.Build.Containers`) with no Dockerfile required. Covers the three output modes (local daemon, tarball archive, registry push), the full `Container*` MSBuild property surface, base-image inference, self-contained and AOT implications, and CI/CD tag-driven publishing. ([#85](https://github.com/Aaronontheweb/dotnet-skills/pull/85))
- **cscheck** - A new CsCheck skill with progressive examples and verified APIs. ([#90](https://github.com/Aaronontheweb/dotnet-skills/pull/90))

### Improvements

- **testcontainers** - Migrated the skill to the TestContainers 3.0+/4.x module builder API (`MsSqlBuilder`, `PostgreSqlBuilder`, `RedisBuilder`, `RabbitMqBuilder`, `NetworkBuilder`), with the image passed to the constructor, module container types exposing `GetConnectionString()`, and a pre-3.0 to 3.0+ migration table. Existing examples that used `TestcontainersBuilder`/`TestcontainersContainer` no longer compiled against current packages. ([#91](https://github.com/Aaronontheweb/dotnet-skills/pull/91))
- **slopwatch** - Brought the skill in line with the tool and fixed two leftovers. ([#88](https://github.com/Aaronontheweb/dotnet-skills/pull/88))
- **user-invocable** - Used `user-invocable` as the key that Claude Code and Copilot read, replacing the prior `invocable` frontmatter key across all skills. ([#87](https://github.com/Aaronontheweb/dotnet-skills/pull/87))
- **marketplace** - Updated the plugin marketplace command URL. ([#84](https://github.com/Aaronontheweb/dotnet-skills/pull/84))

## v1.6.0 (2026-09-16)

### New Skills

- **aot-trimming** - A new skill for making .NET libraries and applications trimming-safe and Native AOT compatible. Covers the trimming/AOT model, the MSBuild properties that enable analysis (IsTrimmable, IsAotCompatible, PublishTrimmed, PublishAot), the trimming and reflection-annotation attributes (RequiresUnreferencedCode, RequiresDynamicCode, DynamicallyAccessedMembers, UnconditionalSuppressMessage), IL2xxx/IL3xxx warning codes, and a pattern playbook covering source generators, UnsafeAccessor, generated-interception diagnostic suppressors, intentional runtime scanning boundaries, trimming-safe islands/feature switches, migration analyzers, and temporary warning-approval baselines. ([#82](https://github.com/Aaronontheweb/dotnet-skills/pull/82))

## v1.5.0 (2026-08-07)

### New Skills

- **csharp-nullable-reference-types** - Added a progressive-disclosure skill for introducing and using nullable reference types (NRT) in C#/.NET codebases. Covers the nullability model and flow analysis, the null-forgiving operator, API design rules, the full `System.Diagnostics.CodeAnalysis` attribute catalog (AllowNull, DisallowNull, MaybeNull, NotNull, NotNullWhen, MaybeNullWhen, NotNullIfNotNull, MemberNotNull, MemberNotNullWhen, DoesNotReturn, DoesNotReturnIf), the C# 14 `field` keyword, and incremental migration of legacy codebases. Sibling reference files cover the NRT migration playbook and the nullable-attributes catalog with a code-generation checklist. ([#74](https://github.com/Aaronontheweb/dotnet-skills/pull/74))

### Features

- **OpenAI Codex plugin support** - Added a Codex plugin manifest, marketplace, and CI validation so the toolkit installs in OpenAI Codex (`codex plugin marketplace add Aaronontheweb/dotnet-skills`). Skills are auto-discovered from the `skills/` directory; the specialized agents remain Claude Code-specific. Release workflow now validates the Codex manifest and publishes Codex install instructions. ([#76](https://github.com/Aaronontheweb/dotnet-skills/pull/76))

### Skill Enhancements

- **opentelemetry-dotnet-instrumentation: exception recording & propagation corrections** - Corrected span status handling (leave status Unset on success; use `SetStatus(Error)` + `error.type` tag on exception), added dual-emission guidance for exception span events + `ILogger` logs with the `OTEL_SEMCONV_EXCEPTION_SIGNAL_OPT_IN` opt-in and a 6-month minimum dual-emission window, and documented a library error-reporting callback pattern for libraries without a logging dependency. Traces reference clarified SpanKind sync-vs-async semantics, corrected the messaging semconv (`receive` is kind Client, only `process` is Consumer), documented both Consumer-parenting options, and fixed manual context extraction to propagate `TraceState`. ([#72](https://github.com/Aaronontheweb/dotnet-skills/pull/72))

### Documentation Improvements

- **README: Codex installation + structure docs** - Updated branding to "for Claude Code and Codex", added Codex install instructions, and refreshed the repo-structure tree and contribution workflow. ([#76](https://github.com/Aaronontheweb/dotnet-skills/pull/76))
- **Marketplace description update** - Refreshed the marketplace description to reflect new skills. ([#73](https://github.com/Aaronontheweb/dotnet-skills/pull/73))

### Internal

- **bump-version.sh** - Added a release script that bumps the version in both plugin manifests in lockstep, plus a CI guard that fails a tag push if the tag doesn't match the manifest version. ([#76](https://github.com/Aaronontheweb/dotnet-skills/pull/76))
- **AGENTS.md canonical + CLAUDE.md symlink** - Expanded AGENTS.md into full contributor guidance; CLAUDE.md is now a symlink to it. ([#77](https://github.com/Aaronontheweb/dotnet-skills/pull/77))
- **generate-release-summary.sh** - Added maintainer tooling to summarize new/updated skills and agents since a tag. ([#71](https://github.com/Aaronontheweb/dotnet-skills/pull/71))

---

## v1.4.1 (2026-07-03)

### Skill Enhancements

- **opentelemetry-dotnet-instrumentation: major overhaul** - Rewrote the skill from a single 477-line file into a 4-file progressive-disclosure suite covering the full OTel spec as it applies to .NET. Added an "Architecture: .NET Is Different" section establishing `System.Diagnostics.*` as the primary instrumentation API (no OTel NuGet packages needed for library authors), with a package decision table. New reference files cover traces and propagation (SpanKind, links, baggage, W3C context propagation), metrics and instruments (all 7 instrument types, dimensions, exemplars, Views), and SDK setup (ASP.NET Core + Console initialization, ResourceBuilder, exporters, sampling, ILogger integration). Fixed incorrect claims about attribute value types, legacy exception status tags, fabricated APIs, compile errors, wrong span hierarchy, and broken scatter/gather patterns. ([#69](https://github.com/Aaronontheweb/dotnet-skills/pull/69))

---

## v1.4.0 (2026-06-18)

### New Skills

- **r3-reactive-extensions** - Added a progressive-disclosure skill for [Cysharp's R3](https://github.com/Cysharp/R3), the modern reimplementation of Reactive Extensions for .NET. Covers the `Observable<T>`/`Observer<T>` model and the `OnErrorResume` error contract (errors don't terminate subscriptions), `TimeProvider`/`FrameProvider` in place of `IScheduler`, and subscription-leak tracking. Sibling reference files cover R3-vs-Rx.NET differences and a 10-step migration checklist (operator renames such as `Throttle`→`Debounce`, `Sample`→`ThrottleLast`, `Buffer`→`Chunk`), async dispatch via the `AwaitOperation` enum with `Task` and `IAsyncEnumerable` integration plus MVVM lifecycle patterns, and the concurrent-update serialization contract with deterministic testing via `FakeTimeProvider`/`FakeFrameProvider`. Every behavioral and API claim was verified against R3 1.3.1 with runnable proofs of concept. ([#67](https://github.com/Aaronontheweb/dotnet-skills/pull/67))

### Agent Enhancements

- **roslyn-incremental-generator-specialist: mutable vs immutable collections** - Added guidance distinguishing internal parser/utility construction from pipeline-facing specs when choosing collections. Mutable collections (`HashSet<T>`, `List<T>`, `Dictionary<TKey,TValue>`) are preferred for temporary work that re-executes on every file change, while immutable equatable forms (`ImmutableEquatableArray<T>`, `ImmutableHashSet<T>`, `ImmutableArray<T>`) are reserved for the incremental-pipeline boundary where the engine caches and compares model snapshots. Includes benchmark-backed rationale (`ImmutableHashSet.Builder.Add` is roughly 1.4–3× slower than `HashSet.Add`) and a token-efficiency pass that trimmed the agent from 511 to 475 lines with no loss of actionable guidance. ([#66](https://github.com/Aaronontheweb/dotnet-skills/pull/66))

### Issues Fixed

- [#67](https://github.com/Aaronontheweb/dotnet-skills/pull/67) - Add R3 reactive extensions skill
- [#66](https://github.com/Aaronontheweb/dotnet-skills/pull/66) - Roslyn agent: mutable vs immutable collection guidance & token-efficiency pass

---

## v1.3.2 (2026-04-15)

### Skill Enhancements

- **csharp-coding-standards: constraint-enforcing value objects** - Added new section on value objects that enforce domain constraints beyond identifiers, including `AbsoluteUrl` (with Linux `Uri.TryCreate` gotcha), `NonEmptyString`, `EmailAddress`, `PositiveAmount`, and `TypeConverter` support for `IOptions<T>` configuration binding. ([#60](https://github.com/Aaronontheweb/dotnet-skills/pull/60), fixes [#43](https://github.com/Aaronontheweb/dotnet-skills/issues/43))

- **csharp-coding-standards: simplified Result type pattern** - Replaced over-engineered generic `Result<T, TError>` with domain-specific sealed record pattern using `IsSuccess` boolean, factory methods, and enum error codes. Matches real-world C# idioms instead of F#-style railway-oriented programming. ([#58](https://github.com/Aaronontheweb/dotnet-skills/pull/58), fixes [#57](https://github.com/Aaronontheweb/dotnet-skills/issues/57))

### Bug Fixes

- **csharp-api-design: binary compatibility correction** - Fixed incorrect guidance that listed adding optional parameters to existing methods as a safe change. This is binary incompatible — the IL method signature changes and callers compiled against the old signature get `MissingMethodException` at runtime. Corrected to show adding new overload methods instead. ([#59](https://github.com/Aaronontheweb/dotnet-skills/pull/59), fixes [#56](https://github.com/Aaronontheweb/dotnet-skills/issues/56))

### Issues Fixed

- [#43](https://github.com/Aaronontheweb/dotnet-skills/issues/43) - Enhance value object skill: constraint enforcement beyond identifiers
- [#56](https://github.com/Aaronontheweb/dotnet-skills/issues/56) - C# API design error: adding optional parameters to an existing method is not binary compatible
- [#57](https://github.com/Aaronontheweb/dotnet-skills/issues/57) - C# coding standards: example result pattern is over-engineered

---

## v1.3.1 (2026-04-10)

### New Skills

- **opentelemetry-dotnet-instrumentation** - Added skill for implementing OpenTelemetry instrumentation in .NET codebases, covering tracing (Activities/Spans), metrics, naming conventions, error handling, performance, and API design best practices. ([#52](https://github.com/Aaronontheweb/dotnet-skills/pull/52))

### Agent Enhancements

- **dotnet-performance-analyst** - Enhanced performance analysis with delegate allocation insights, including guidance on identifying hot-path delegate allocations, closure allocations, method-group allocations, and proactive review strategies. ([#50](https://github.com/Aaronontheweb/dotnet-skills/pull/50))

### Skill Enhancements

- **Progressive disclosure reformatting** - Reformatted 9 oversized skills to use progressive disclosure patterns, splitting large reference documents into focused primary files with supplementary deep-dive files. Affected skills: `akka-best-practices`, `akka-management`, `akka-testing-patterns`, `aspire-integration-testing`, `csharp-coding-standards`, `csharp-concurrency-patterns`, `microsoft-extensions-configuration`, `microsoft-extensions-dependency-injection`, and `testcontainers`. ([#48](https://github.com/Aaronontheweb/dotnet-skills/pull/48))

---

## v1.3.0 (2026-02-19)

### New Skills

- **ilspy-decompile** - Added skill for decompiling .NET assemblies with ILSpy, including prerequisites, quick start guide, common assembly locations, core workflow, and decompilation commands. ([#45](https://github.com/Aaronontheweb/dotnet-skills/pull/45))

- **dotnet-devcert-trust** - Added skill for diagnosing and resolving HTTPS dev certificate trust failures on Linux. Covers the full 5-point diagnostic procedure, recovery workflow, distro-specific guidance (Ubuntu, Fedora, Arch, WSL2), and Aspire 13.1.0+ Redis TLS context. ([#44](https://github.com/Aaronontheweb/dotnet-skills/pull/44))

### New Agents

- **Roslyn Incremental Generator Specialist** - Added agent documenting the role and design principles for Roslyn incremental source generator development, including guidelines for maintainability and performance. ([#46](https://github.com/Aaronontheweb/dotnet-skills/pull/46))

### Skill Enhancements

- **BenchmarkDotNet guidelines** - Clarified correct usage of `[Benchmark(Baseline = true)]`: only one benchmark per category group may use `Baseline = true`. Documents the recommended pattern of using `[GroupBenchmarksBy(BenchmarkLogicalGroupRule.ByCategory)]` with `[CategoriesColumn]` to compare multiple implementations across scenarios. ([#41](https://github.com/Aaronontheweb/dotnet-skills/pull/41))

### Bug Fixes

- **OpenCode install script** - Fixed the OpenCode installation script to extract skill directory names from YAML frontmatter (`name` field in SKILL.md) rather than the filesystem directory name. OpenCode requires directory names to match the frontmatter `name` field (e.g., `akka-net-best-practices` rather than `akka-best-practices`). ([#40](https://github.com/Aaronontheweb/dotnet-skills/pull/40))

- **Index generation script** - Fixed `generate-skill-index-snippets.sh` to use `python3` instead of `python`, resolving failures on systems where `python` is not in PATH or resolves to Python 2.

---

## v1.2.0 (2026-02-05)

### Breaking Changes

- **Flattened skills directory structure** - Skills moved from `skills/category/skill-name/` to `skills/skill-name/` for GitHub Copilot plugin compatibility. Framework-specific skills use prefixes (`akka-*`, `aspire-*`, `csharp-*`, `microsoft-extensions-*`, `playwright-*`). General .NET skills have no prefix. ([#34](https://github.com/Aaronontheweb/dotnet-skills/pull/34))

### Documentation Improvements

- **Clarified installation instructions** - Added platform-specific installation sections for Claude Code CLI, GitHub Copilot, and OpenCode. Clarified that `/plugin` commands run in Claude Code CLI, not the VSCode extension. Updated repository structure documentation for the new flat skills layout. ([#35](https://github.com/Aaronontheweb/dotnet-skills/pull/35), fixes [#32](https://github.com/Aaronontheweb/dotnet-skills/issues/32))

### Skill Enhancements

- **Akka.NET best practices** - Added actor logging guidance using `ILoggingAdapter` from `Context.GetLogger()` instead of DI-injected `ILogger<T>`, including semantic logging support in v1.5.59+. Added guidance on managing async operations with `CancellationToken` - actor-scoped CancellationTokenSource in PostStop(), linked CTS for per-operation timeouts, and graceful shutdown handling. ([#36](https://github.com/Aaronontheweb/dotnet-skills/pull/36), fixes [#29](https://github.com/Aaronontheweb/dotnet-skills/issues/29), [#31](https://github.com/Aaronontheweb/dotnet-skills/issues/31))

- **C# concurrency patterns** - Added guidance to prefer async local functions over `Task.Run(async () => ...)` and `ContinueWith()` for better stack traces, cleaner exception handling, and self-documenting code. Includes Akka.NET PipeTo example. ([#37](https://github.com/Aaronontheweb/dotnet-skills/pull/37), fixes [#30](https://github.com/Aaronontheweb/dotnet-skills/issues/30))

- **CRAP analysis** - Added exclusions for Blazor generated code (`*.razor.g.cs`, `*.razor.css.g.cs`), EF Core migrations (`**/Migrations/**/*`), and `ExcludeFromCodeCoverageAttribute` to the coverage configuration guidance. ([#38](https://github.com/Aaronontheweb/dotnet-skills/pull/38), fixes [#6](https://github.com/Aaronontheweb/dotnet-skills/issues/6))

### Issues Fixed

- [#6](https://github.com/Aaronontheweb/dotnet-skills/issues/6) - Update crap-analysis skill to exclude generated code by default
- [#29](https://github.com/Aaronontheweb/dotnet-skills/issues/29) - Add actor logging guidance to akka-net-best-practices skill
- [#30](https://github.com/Aaronontheweb/dotnet-skills/issues/30) - Add guidance on async local functions vs Task.Run/ContinueWith
- [#31](https://github.com/Aaronontheweb/dotnet-skills/issues/31) - Add guidance on cancellation tokens for long-running async operations in actors
- [#32](https://github.com/Aaronontheweb/dotnet-skills/issues/32) - Please clarify the install instructions

---

## v1.1.0 (2026-02-01)

Initial marketplace release with 30 skills and 5 agents covering the .NET ecosystem.

See [GitHub Release v1.1.0](https://github.com/Aaronontheweb/dotnet-skills/releases/tag/v1.1.0) for full details.

## v1.0.0 (2026-01-28)

Initial release.
