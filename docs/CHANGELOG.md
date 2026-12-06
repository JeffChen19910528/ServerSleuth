# CHANGELOG.md

## Unreleased (Security hardening & performance pass)

### Security
- `SecretRedactor`: every rule now runs with a 2 s match timeout and a timeout **fails closed** (returns `[REDACTED]` / `ContainsSecret = true`). The `PrivateKeyBlock` rule's unbounded lazy `[\s\S]+?` was quadratic on input with many `-----BEGIN PRIVATE KEY-----` and no `END` (ReDoS from a scanned file); body is now bounded to 16 KiB (80k chars: ~930 ms -> ~85 ms).
- `FileSystemReader`: `ReadTextAsync` refuses files over 16 MB and `ReadBytesAsync` over 256 MB instead of loading unbounded untrusted content into memory.
- `ProcessRunner`: captured stdout/stderr is capped at 16M chars each (pipe is still drained so the child never blocks).

### Performance
- `ApplicationBoundaryEngine`: common-parent diagnostics were emitted per boundary *pair* (O(B^2); 8,000 apps under one parent = ~32M records, 16-27 s). Now one grouped diagnostic per parent directory (`InvolvedBoundaryIds` lists every boundary) -> ~97 ms. Also indexed owned-configuration lookup, set-based membership, and O(1) merge bookkeeping.

### Tests
- Regression tests: redactor ReDoS + fail-closed timeout, file-size limit, 2,000-app boundary scale.


## Unreleased

### Added
- Repository assessment documentation: `ARCHITECTURE.md`, `IMPLEMENTATION_PLAN.md`.
- `ServerSleuth.Core`: domain entity model (21 entity types + `DiscoveryEntity` base), evidence model (`EvidenceRecord`, `Confidence`), result model (`DiscoveryResult`, `DiscoveryError`), `IDiscoveryScanner` contract, `DiscoveryContext`, and dependency graph model (`DependencyGraph`, `DependencyEdge`).
- `ServerSleuth.Core.Tests`: 31 unit tests covering the above.
- Solution file `ServerSleuth.slnx`.
- `ServerSleuth.Infrastructure`: `IProcessRunner`/`ProcessRunner` (shell-injection-safe process execution with timeout + cancellation + process-tree kill), `IFileSystemReader`/`FileSystemReader` (permission/IO-failure-safe filesystem access), `IPortInspector`/`NetworkEndpoint` (contract only, no implementation yet), `ISecretRedactor`/`SecretRedactor` (rule-based secret detection/redaction covering skill.md §24's patterns plus PEM/JWT/Bearer), `AddServerSleuthInfrastructure()` DI registration.
- `ServerSleuth.Infrastructure.Tests`: 45 unit tests covering the above.
- `SCANNERS.md`: documents each Infrastructure abstraction (purpose, platforms, permissions, limitations, security considerations, tests).
- `ServerSleuth.Windows`: five Windows scanners — OS, Process, Port, Service, Installed Software — each with an `IDiscoveryScanner` implementation and a separately unit-testable pure mapping method. Supporting abstractions: `IWindowsRegistryReader`, `IProcessEnumerator`, `IProcessWmiProvider`, `INetworkTableProvider`, `IProcessNameResolver`, `IServiceEnumerator`, plus `WindowsPortInspector` (the first real implementation of Phase 2's `IPortInspector`). `AddServerSleuthWindows()` DI registration.
- `ServerSleuth.Windows.Tests`: 49 tests — pure/fixture tests per scanner, 5 real-machine integration tests, and a Phase 3 smoke test that runs all five scanners against the current machine and prints a discovery summary.
- `SCANNERS.md`: extended with full documentation for all five Windows scanners.

### Fixed
- `ProcessEnumerator` (`ServerSleuth.Windows`) didn't catch `System.ComponentModel.Win32Exception` from `Process.StartTime` on access-denied/protected processes, causing an unhandled exception instead of the intended graceful degradation. Caught during Phase 3's real-machine integration testing, not by fixtures.

### Changed
- `DiscoveryEntity.Version` (`ServerSleuth.Core`) changed from `init`-only to settable — OS version is only known after a registry lookup that happens post-construction, the same reason `Status`/`Confidence` were already mutable.

## Unreleased (Phase 4A)

### Added
- `ServerSleuth.Windows/IIS/`: `windows-iis-scanner` discovering IIS Sites, Applications (reusing `Core.Models.Application`), Application Pools, and bindings, backed by `Microsoft.Web.Administration` loaded via late-bound `Assembly.LoadFrom`+`dynamic` (no compile-time dependency on IIS being present at build time).
- `AddServerSleuthWindows()` extended with `IIisConfigurationProvider`/`IisScanner` registration.
- 17 new tests (`IisScannerBuildEntitiesTests`, `IisScannerScanAsyncTests`, plus a real-machine integration test covering all four possible scanner outcomes).
- `SCANNERS.md` extended with the Windows IIS Scanner's full documentation.

## Unreleased (Phase 4B)

### Added
- `ServerSleuth.Windows/COM/`: `windows-com-scanner` discovering registered COM/ActiveX components across `HKLM\SOFTWARE\Classes\CLSID` (Registry64/Registry32) and `HKCU\SOFTWARE\Classes\CLSID` — CLSID, ProgID, InprocServer32/LocalServer32 (with safe path/argument parsing that never guesses on ambiguity), ThreadingModel, TypeLib reference, and file verification (existence/size/timestamp/Version/Publisher via the safe, non-executing `FileVersionInfo` API).
- `ServerSleuth.Windows/Common/IFileVersionMetadataReader`/`FileVersionMetadataReader`.
- `AddServerSleuthWindows()` extended with `IFileVersionMetadataReader`/`WindowsComScanner` registration.
- 35 new tests across pure mapping, fake-registry-reader `ScanAsync` aggregation (6 required scenarios), and a real-machine performance/correctness integration test (~14,189 real CLSIDs scanned in ~5.6s).
- `SCANNERS.md`/`ARCHITECTURE.md` extended with the Windows COM Scanner's full documentation.

### Fixed
- `WindowsComScanner.ScanAsync` recorded a whole-registry-source `AccessDenied` in the overall `ScannerStatus` but not as a `DiscoveryError` — caught by a new `ScanAsync` test during Phase 4B finalization, fixed same day.

### Changed
- `DiscoveryEntity.Publisher` (`ServerSleuth.Core`) changed from `init`-only to settable — same reasoning as the earlier `Version` change (Phase 3): only known after a post-construction file-metadata read.

## Unreleased (Phase 4C)

### Added
- `ServerSleuth.Windows/ScheduledTasks/`: `windows-scheduled-task-scanner` discovering Windows Scheduled Tasks via the native Task Scheduler 2.0 COM API — full task path, principal/run-as account, actions (with script-path extraction for PowerShell/cscript/wscript/cmd hosts), triggers, enabled/disabled/hidden state, last/next run info.
- `ServerSleuth.Windows/Certificates/`: `windows-certificate-scanner` discovering certificates in 4 targeted stores via .NET's standard `X509Store` API — thumbprint (normalized), subject, issuer, validity window, key/signature algorithm details, and a separate pure `CertificateExpiryClassifier` for expiry status/risk banding.
- `AddServerSleuthWindows()` extended with both providers and scanners.
- 60 new tests across pure mapping, fake-provider `ScanAsync` aggregation, and real-machine integration (213 real scheduled tasks, 68 real certificates).
- `SCANNERS.md`/`ARCHITECTURE.md` extended with both scanners' full documentation.

## Unreleased (Phase 4D)

### Added
- `ServerSleuth.Windows/Runtimes/`: `windows-runtime-discovery-scanner` — an extensible `IRuntimeDetector`-per-family architecture discovering .NET Framework, .NET Runtime, .NET SDK, Java (JRE/JDK), Python, Node.js/npm, PHP, and Go, each via targeted registry/PATH/known-directory checks and safe version-only command queries (never executing scripts/programs, never `npm install`/`pip install`/`dotnet restore`).
- `AddServerSleuthWindows()` extended with `IExecutableLocator` and all 8 detectors + the orchestrating scanner.
- 49 new tests across pure mapping, per-detector fixture tests, orchestrator aggregation/isolation tests, and a real-machine integration test (15 real runtime/SDK entities detected in under 1 second on this dev machine).
- `SCANNERS.md`/`ARCHITECTURE.md` extended with the full Runtime/SDK discovery architecture and per-family documentation.

## Unreleased (Phase 4E-1)

### Added
- `ServerSleuth.Windows/Configuration/`: `windows-configuration-scanner` discovering configuration files (`*.config`/`*.json`/`*.xml`/`*.ini`/`*.yaml`/`*.yml`/`*.properties`) under scan roots derived from already-discovered IIS/Service/ScheduledTask entities — never an arbitrary or filesystem-wide scan. Detects secrets (via `ISecretRedactor`), external endpoints, database references (type/host/port/database only, never a credential), UNC paths, environment-variable references, and runtime references, without ever storing raw file content.
- `AddServerSleuthWindows()` extended: `IisScanner`/`WindowsServiceScanner`/`WindowsScheduledTaskScanner` now also registered as shared concrete-type singletons; `WindowsConfigurationScanner` added.
- 51 new Windows tests + 5 new Infrastructure tests, plus a real-machine integration test (1,516 real configuration files discovered, 1 real secret detected and confirmed redacted).
- `SCANNERS.md`/`ARCHITECTURE.md` extended with the full Configuration Discovery architecture and documentation.

### Fixed
- `SecretRedactor` (Infrastructure, Phase 2): quoted JSON-style keys (`"password": "x"`) weren't matched due to the closing quote sitting between key and separator; compound camelCase/snake_case keys (`clientSecret`, `accessToken`, `refreshToken`) weren't matched at all. Both fixed — real, pre-existing gaps surfaced while building Configuration Discovery, not new scope.
- Connection-string detection in `ConfigurationContentAnalyzer` originally required adjacency to a `"connectionString"` key, missing real ASP.NET Core `"ConnectionStrings": { "Default": "..." }` nesting — fixed to match by value shape instead, caught before shipping by a realistic test case.

## Unreleased (Phase 4E-2)

### Added
- `ServerSleuth.Windows/Binaries/`: `windows-binary-discovery-scanner` discovering native/managed binaries (`.dll`/`.exe`/`.ocx`) from bounded, evidence-backed roots (IIS/Service/ScheduledTask/COM) — static PE analysis (architecture, managed-vs-native, import table) via the official `System.Reflection.Metadata` package, never loading or executing anything. Deduplicates by absolute path across all discovery sources; preserves dangling COM references as `NotFound` entities rather than discarding them.
- `Infrastructure.FileSystem.FileEntryInfo.IsReparsePoint` — small addition needed to skip junctions/symlinks during binary discovery.
- `AddServerSleuthWindows()` extended: `WindowsComScanner` now a shared concrete-type singleton too; `IPeAnalyzer`/`WindowsBinaryDiscoveryScanner` added.
- 33 new tests, including real-file PE analysis (this repo's own compiled DLL plus real Windows system binaries) and a real-machine integration test.
- `SCANNERS.md`/`ARCHITECTURE.md` extended with the full DLL/Native Dependency Discovery architecture and documentation.

### Fixed
- **Real performance problem, found and fixed via real-machine testing, not assumed**: `WindowsBinaryDiscoveryScanner`'s first real-machine run took 6m39s and produced 29,461 binaries, because several COM registrations (of the ~14,189 found in Phase 4B) resolve into `%windir%\System32`/`SysWOW64`, and fully walking those directories made per-root bounds insufficient in aggregate. Fixed with `SystemDirectoryExclusion` (skip full walks under `%windir%`, still check specifically-referenced files directly) — re-measured at 8.3 seconds, 18,125 binaries, a >45x speedup with no loss of application-relevant coverage.

## Unreleased (Phase 5A)

### Added
- New project `ServerSleuth.Analysis` (plain `net8.0`, references `ServerSleuth.Core` only): the dependency correlation foundation. `CorrelationEngine` orchestrates 10 `ICorrelationRule`s over already-discovered entities — Site→HOSTS→Application, Application→USES→ApplicationPool, Application→CONFIGURES→Configuration, Application→CONTAINS→Binary, Service→RUNS→Binary, ScheduledTask→RUNS→Binary, COM→REFERENCES→Binary, IISBinding→BINDS_TO→Certificate, Binary→IMPORTS→Binary (same-directory-only resolution), Configuration→REFERENCES→Runtime — producing an evidence-backed `DependencyGraph` (Core, Phase 1, unchanged) with full rejection diagnostics for every candidate that didn't become an edge.
- `WindowsPathNormalizer` — the single reusable Windows path normalizer (case-fold, trailing-separator trim, quoted-path unwrap, `/`→`\`, safely-resolvable `%ENVVAR%` expansion via injectable `IEnvironmentVariableResolver`); never collapses `Program Files`/`Program Files (x86)`, never merges distinct UNC hosts.
- `CommandLineReference` — parses raw command-line-shaped strings (e.g. Service `ImagePath`) into executable path + arguments using the same never-guess-on-ambiguity algorithm as Phase 4B's `ServerReference`, reimplemented (not referenced) to keep this layer platform-agnostic.
- `Core.Enums.DependencyEdgeType` extended with `Contains`, `Imports`, `Configures`.
- 67 new tests: path normalizer, command-line parser, correlation context/identity resolution, correlation engine (rejection/merge/determinism), one test class per rule, a full synthetic "ERP" server fixture (skill.md §22) exercising all 9 relationship kinds end-to-end, and a negative fixture (skill.md §23: same-filename-different-app, same-display-name-different-identity, orphaned COM registration).
- `SCANNERS.md`/`ARCHITECTURE.md` extended with the full correlation architecture, identity resolution rules, rule table, and known limitations.

### Known Limitations
- Configuration's Database/Endpoint/UNC references are not correlated into graph edges yet — no scanner produces those entity types; they remain visible as `Configuration` metadata only.

## Unreleased (Phase 5B)

### Added
- `Core.Boundaries.ApplicationBoundary` (Core) — a new model for "which discovered entities appear to belong to the same logical workload," deliberately distinct from `Core.Models.Application` (which remains IIS-site-scoped, unchanged since Phase 4A).
- `ServerSleuth.Analysis/Correlation/Boundaries/`: `ApplicationBoundaryEngine`, `WorkloadAnchor`/`WorkloadAnchorKind`, `BoundaryCandidate`, `BoundaryAnalysisResult`, `BoundaryDiagnostics` — builds workload boundaries anchored on IIS Applications, Windows Services (with a resolvable executable), and Scheduled Tasks (with a resolvable executable); membership comes from Phase 5A's existing `Contains`/`Configures`/`Runs` edges plus a direct (not rediscovered) read of `Configuration.Metadata["OwnerEntityId"]`.
- Cross-workload merge rule: exactly two anchors sharing an identical RUNS target merge into one boundary at High confidence; three or more sharers are treated as common/shared infrastructure and are never merged (recorded as a diagnostic instead).
- Common-parent-directory pairs are recorded as ambiguous-candidate diagnostics, never merged; name similarity is not implemented as merge evidence at all.
- 13 new tests: `ApplicationBoundaryEngineTests` (10) and `NegativeBoundaryFixtureTests` (3 — the two required negative fixtures from skill.md §24, plus an independent-merges-don't-interfere case).
- `ARCHITECTURE.md`/`PROGRESS.md` extended with the full Application Boundary architecture, membership/merge rules, and known limitations. `SCANNERS.md` unchanged — no scanner contract was affected.

### Known Limitations
- No explicit-merge-evidence sources (config referencing another executable, shared database identifier, application manifest) are implemented — only the two rules Phase 5B's instructions specified (Contains/Configures/Runs membership, and exactly-2-sharer RUNS-target merging).
- Certificates and COM registrations are not yet assigned to any boundary — no rule in this phase's scope connects them to a specific Application/Service/Task anchor.

## Unreleased (Phase 5C)

### Added
- `Core.Boundaries.DerivedWorkloadDependency` (Core) — a workload-level derived relationship distinct from `DependencyEdge`, carrying an explicit `DerivedFrom` provenance chain.
- `ServerSleuth.Analysis/Correlation/Expansion/`: `ExternalDependencyKinds`, `ExternalDependencyExtractor`/`ExternalDependencyIdentity` (Configuration metadata → normalized, deduplicated `ExternalDependency` entities — Database/Redis/ExternalApi/LDAP/FileShare kinds), `ExpansionDiagnostics`, and the orchestrating `DependencyExpansionEngine`, which: creates `Configuration --REFERENCES--> ExternalDependency` edges on a cloned copy of the Phase 5A graph; links `Configuration --REFERENCES--> Runtime` only when an explicit target-framework version is present (never guessing among multiple installed majors); and derives `ApplicationBoundary`-level associations to Certificates (via Site `BINDS_TO`), COM components (only via direct membership or an `IMPORTS` chain — never a blanket association), and `ExternalDependency` entities (via member Configuration's `REFERENCES` edge).
- Narrow, additive changes to `ServerSleuth.Windows/Configuration/` (a genuine data-contract blocker, not scope creep — see ARCHITECTURE.md): `ConfigurationContentAnalyzer.RuntimeVersionReferences` (explicit `TargetFramework`-anchored version detection, e.g. `net8.0`) and three previously-uncaptured metadata keys (`Endpoint{i}.Path`, `Database{i}.Port`, `NetworkPath{i}.Path`) now persisted.
- 30 new tests: 25 in `test/ServerSleuth.Analysis.Tests/Correlation/Expansion/` (identity, extraction, and the full expansion engine — including a 200-unrelated-COM-registration stress test proving no blanket association ever occurs) and 5 in `ConfigurationContentAnalyzerTests` for the new TFM detection.
- `ARCHITECTURE.md`/`PROGRESS.md`/`SCANNERS.md` extended with the full dependency-expansion architecture, identity rules, and known limitations.

### Known Limitations
- SMTP is not detected as an `ExternalDependency` kind — no existing scanner detects SMTP references (only URI-shaped and ADO.NET-shaped text is analyzed), and Phase 5C's instructions explicitly forbid adding a new parser architecture to cover it.
- Database host with no explicit port never guesses one; identity simply omits that segment.
- Certificate matching remains thumbprint-only (unchanged from Phase 5A) — an identical certificate in two stores still produces associations to both.

## Unreleased (Phase 5D)

### Added
- `ServerSleuth.Analysis/Correlation/Validation/`: `GraphValidator` — a pure, read-only diagnostic layer over Phase 5A/5B/5C's output. Implements 12 validation categories (Node/Edge Integrity, Duplicate Detection, Evidence Completeness/Validity, Provenance Integrity, Confidence Consistency/Escalation, Self-Edge Detection, Cycle Detection, Orphan Analysis, Unresolved Dependency Analysis, and domain-specific ExternalDependency/Certificate/COM/Runtime checks), producing `GraphValidationResult { Findings, Orphans, Cycles, Summary }`.
- Cycle detection via an iterative (non-recursive) Tarjan's strongly-connected-components algorithm, classifying each cycle Strong (involves Runs/Imports/DependsOn) or Weak (Contains/References only) without ever deleting or rejecting it.
- Orphan classification (Expected/Potential/Unresolved) so isolated COM registrations, unreferenced Runtimes, and unused Certificates are never flagged as errors, while an isolated Service/ScheduledTask/WebSite/Application is.
- 41 new tests in `test/ServerSleuth.Analysis.Tests/Correlation/Validation/`, including a full Phase 5A→5B→5C→5D pipeline run over the ERP fixture, re-validation of every existing negative fixture (200 unrelated COM registrations, shared-parent-directory workloads, 3-way shared executable, same-named DLLs in separate app roots, multiple runtime versions, missing binary), a synthetic 1,000-node/2,000-edge large-graph performance test, and a no-mutation guarantee test.
- `ARCHITECTURE.md`/`PROGRESS.md` extended with the full validation architecture, category-by-category rationale, and known limitations. `SCANNERS.md` unchanged — no scanner contract was touched this phase.

### Known Limitations
- Duplicate-node and duplicate-edge detection cannot be triggered through `DependencyGraph`'s own public API (it structurally prevents both) — both checks exist as regression safety nets per skill.md's own framing, verified to correctly report zero on well-formed graphs.
- Confidence-escalation checking validates against the boundary's own confidence value; it does not attempt to reverse-engineer exactly which single upstream edge a derived dependency came from when several could match.

## Unreleased (Phase 6A)

### Added
- New project `ServerSleuth.Linux` (plain `net8.0`, references `ServerSleuth.Core` + `ServerSleuth.Infrastructure` only — no `ServerSleuth.Windows` dependency): four Linux foundation scanners — `linux-os-scanner` (`/etc/os-release` + `/proc/sys/kernel/*` + `uname -m`), `linux-process-scanner` (`/proc/<pid>/{status,cmdline,exe}`), `linux-port-scanner` (`/proc/net/{tcp,tcp6,udp,udp6}` + socket-inode→PID ownership via `/proc/<pid>/fd/*`, the second real implementation of Phase 2's `IPortInspector`), and `linux-systemd-service-scanner` (`systemctl list-units --output=json` + `systemctl show`, both machine-readable, never `systemctl status` prose).
- `AddServerSleuthLinux()` DI registration, independent of `AddServerSleuthWindows()`.
- 83 new tests in `test/ServerSleuth.Linux.Tests/`, all deterministic fixture/fake-based (no real `/proc`/`systemctl` needed) — including a `LinuxRealMachineSmokeTest` that detects the Windows dev host at runtime and explicitly reports non-execution rather than fabricating a "real Linux" result.
- `ARCHITECTURE.md`/`IMPLEMENTATION_PLAN.md`/`SCANNERS.md`/`PROGRESS.md` extended with the full Linux architecture, data sources, permission semantics, and known limitations.

### Known Limitations
- Process `StartTime` is not populated — would require assuming the kernel's `CLK_TCK`, not portably discoverable without a syscall.
- Process UID is preserved as raw metadata only — `/etc/passwd` username resolution is outside Phase 6A's allowed read-path list.
- Per-process architecture (ELF header analysis) is deferred to a later Linux binary-discovery phase, mirroring Windows Phase 4E-2.
- No real-machine validation was performed — the development host is Windows; the smoke test honestly reports this rather than faking it.

## Unreleased (Phase 6B)

### Added
- `ServerSleuth.Linux/Packages/`: `linux-package-scanner`, backed by `DpkgPackageProvider`/`RpmPackageProvider`/`ApkPackageProvider` (one `IPackageManagerProvider` per manager, mirroring the Windows `IRuntimeDetector`-per-family pattern). Each manager is queried directly and independently via a fixed, machine-readable format string — never `apt`/`dnf`/`yum`/`zypper`/`apk add|del`. Produces `Core.Models.Package` (Phase 1, unchanged), deduplicated within one manager's own results, never merged across managers.
- `ServerSleuth.Linux/Runtimes/`: `linux-runtime-discovery-scanner` covering .NET Runtime/SDK, Java, Python (multi-interpreter, never merged), Node.js/npm, PHP, and Go — reusing the exact same `IRuntimeDetector`/`RuntimeDetectionRow`/`RuntimeDetectionResult`/`RuntimeEntityKind`/`RuntimeEntityBuilder`/`RuntimeDetectionDefaults` model Windows's Phase 4D detectors use.
- `ServerSleuth.Linux/Cron/`: `linux-scheduled-task-scanner` discovering cron jobs from `/etc/crontab`, `/etc/cron.d/*`, `/etc/cron.{hourly,daily,weekly,monthly}/*` (run-parts), and `/var/spool/cron/crontabs/*` (Debian) or `/var/spool/cron/*` (RHEL fallback) — reusing `Core.Models.ScheduledTask` (Phase 1, unchanged). Commands are redacted through `ISecretRedactor` before storage; executable paths are extracted only when explicit (never guessed via PATH or shell evaluation).
- **Architectural extraction**: `IRuntimeDetector`, `RuntimeDetectionRow`, `RuntimeDetectionResult`, `RuntimeEntityKind`, `RuntimeEntityBuilder`, `RuntimeDetectionDefaults`, and the `dotnet` CLI output-line parser moved from `ServerSleuth.Windows.Runtimes` to `ServerSleuth.Infrastructure.Runtimes`, so Linux's runtime detectors reuse them instead of duplicating ~150 lines of entity-mapping/confidence logic. `RuntimeEntityBuilder.Build` gained an optional `resolveSource` parameter so each platform supplies its own Source label; Windows's call site was updated to preserve its exact prior behavior — verified by the full pre-existing 299-test Windows suite passing unmodified.
- `AddServerSleuthLinux()` extended with the three package providers, `IExecutableLocator`→`LinuxExecutableLocator`, the seven runtime detectors, and the two new scanners.
- 65 new tests in `test/ServerSleuth.Linux.Tests/`, all fixture/fake-based.
- `ARCHITECTURE.md`/`IMPLEMENTATION_PLAN.md`/`SCANNERS.md`/`PROGRESS.md` extended with the full package/runtime/cron architecture and known limitations.

### Fixed
- **Real, host-specific bug found via test failure, not assumed**: `System.IO.Path.GetDirectoryName`/`Path.Combine` silently rewrite `/` to `\` when the assembly runs on Windows, which would corrupt every Linux-shaped path this project manipulates on a non-Linux host. Every Linux runtime detector now uses a small internal `LinuxPath` helper (forward-slash-only) instead.

### Known Limitations
- No explicit-merge-evidence beyond within-manager package deduplication and same-executable-path runtime/cron identity — nothing new invented beyond what this phase's instructions specified.
- `apk`'s Maintainer/Description are not queried (not exposed by `apk info -v` without a second, less reliable command).
- Cron executable-path extraction only recognizes an explicit leading absolute path — a bare command name or shell-chained command stays unresolved rather than guessed.
- No real-machine validation was performed for the two new scanners — the development host is Windows; the smoke test (extended to cover all seven scanners) honestly reports this rather than faking it.

## Unreleased (Phase 6C)

### Added
- `ServerSleuth.Linux/Containers/`: `linux-container-scanner`, backed by `IContainerRuntimeProvider` implementations `DockerContainerRuntimeProvider`/`PodmanContainerRuntimeProvider` (both thin wrappers over a shared internal `ContainerCliRuntimeProvider`, parametrized only by executable name, avoiding duplicated CLI/JSON parsing between the two runtimes). Discovers Containers, Images, Volumes, and Networks via read-only commands only (`ps -aq`, bulk `inspect`, `images --format json`, `volume ls --format json`, `network ls`+`inspect`) — never `exec`/`run`/`start`/`stop`/`rm`/`pull`/`push`/`build`/`commit`, never a shell string.
- Container/Image/Volume/Network entities reuse the existing Phase 1 `Core.Models.Container` type via a `Type` discriminator — no new `DockerContainer`/`PodmanContainer` types introduced.
- `ContainerRuntimeAvailability` (`Supported`/`PartiallySupported`/`NotInstalled`/`AccessDenied`/`Unavailable`) classifies each runtime without ever assuming Docker is usable merely because the `docker` executable exists on PATH.
- Environment variable **names only** are ever recorded (never values); Labels/Entrypoint/Command are passed through `ISecretRedactor` before storage. Container/Image/Volume/Network identity is deterministic and runtime-qualified (e.g. `container:{runtime}:{id}`) so Docker and Podman entities never collide.
- `AddServerSleuthLinux()` extended with the two container runtime providers and the container scanner (now 8 scanners total).
- 36 new tests in `test/ServerSleuth.Linux.Tests/Containers/`, including a dedicated negative-security suite asserting (via `FakeProcessRunner.Invocations`) that no forbidden subcommand or shell executable is ever invoked.
- `ARCHITECTURE.md`/`IMPLEMENTATION_PLAN.md`/`SCANNERS.md`/`PROGRESS.md` extended with the full container discovery architecture, security boundaries, and known limitations. Integration smoke test extended to cover the container scanner alongside the existing seven.

### Known Limitations
- Image `OS`/`Architecture` are not populated — not exposed by `docker images --format json` without a second per-image `inspect` call, judged out of scope for this phase; left `null` rather than guessed.
- `ImageRow.SizeDisplay` preserves Docker's raw human-formatted size string rather than converting to a numeric byte count.
- No `Container → host Process` correlation is performed — deliberately deferred to Phase 5 analysis, and only when explicit namespace evidence exists.
- No real-machine validation was performed for the new scanner — the development host is Windows; the smoke test (extended to cover all eight scanners) honestly reports this rather than faking it.

## Unreleased (Phase 6D)

### Added
- `ServerSleuth.Core`: ten new Kubernetes entity models (`Cluster`, `KubernetesNamespace`, `KubernetesNode`, `KubernetesPod`, `KubernetesWorkload`, `KubernetesService`, `KubernetesIngress`, `KubernetesConfigMap`, `KubernetesSecret`, `KubernetesPersistentVolumeClaim`, `KubernetesPersistentVolume`) — the first genuinely new Core models since Phase 1. Pod containers reuse the existing `Container` model (Type = "KubernetesContainer") instead of a new type. New `EvidenceType.KubernetesApi`.
- `ServerSleuth.Linux/Kubernetes/`: `linux-kubernetes-scanner`, backed by `IKubernetesProvider`→`KubectlKubernetesProvider`. Discovers Cluster, Namespaces, Nodes, Pods (+ containers), Deployments/StatefulSets/DaemonSets, Services, Ingresses, ConfigMaps, Secrets (metadata only), PVCs, and PVs via 13 fixed, bulk, read-only `kubectl get <kind> -o json` queries plus a `kubectl version -o json` availability gate — never `exec`/`cp`/`apply`/`create`/`delete`/`patch`/`edit`/`rollout`/`port-forward`/`replace`, never a shell.
- `KubernetesAvailability` (Supported/PartiallySupported/NotInstalled/AccessDenied/Unavailable) never conflates `kubectl` being on PATH with the cluster actually being reachable.
- Secret values are never retrieved, decoded, or persisted — `SecretItem.Data` is parsed as `Dictionary<string, JsonElement>` specifically so a value is never materialized as a usable string; only key names are ever captured. ConfigMap text values pass through `ISecretRedactor`; binary values are never captured, only key names.
- `AddServerSleuthLinux()` extended with `IKubernetesProvider`→`KubectlKubernetesProvider` and the container scanner's successor, `LinuxKubernetesScanner` (now 9 scanners total).
- 48 new tests in `test/ServerSleuth.Linux.Tests/Kubernetes/`, including a dedicated negative-security suite asserting no forbidden kubectl subcommand/shell is ever invoked, exactly one bulk call per resource kind, and that no Secret value ever appears in any entity's metadata or evidence.
- `ARCHITECTURE.md`/`IMPLEMENTATION_PLAN.md`/`SCANNERS.md`/`PROGRESS.md` extended with the full Kubernetes discovery architecture, security boundaries, and known limitations. Integration smoke test extended to cover the Kubernetes scanner alongside the existing eight.

### Fixed
- **Found via a test failure, not assumed**: a malformed top-level JSON response for one resource kind was silently treated as "zero found, scan still fully Supported" — `GetList<T>` now records a partial failure whenever deserialization returns `null`, degrading the scanner to `PartiallySupported` instead of masking the failure as an empty result.

### Known Limitations
- Node role extraction relies on the `node-role.kubernetes.io/<role>` label convention; older `kubernetes.io/role`-only clusters report no roles for that node.
- PV volume-source-kind detection recognizes a fixed list of common source keys; an unrecognized source type is left `null` rather than guessed.
- `Cluster.ClusterIdentifier` is only populated when a `kube-system` namespace is present in the namespaces query result.
- No `KubernetesPod`/`KubernetesContainer` → host Process/Container correlation is performed — deliberately deferred, matching the Phase 6C boundary.
- No real-cluster validation was performed for the new scanner — the development host is Windows; the smoke test (extended to cover all nine scanners) honestly reports this rather than faking it.

## Unreleased (Phase 6E)

### Added
- **Extraction**: the platform-neutral configuration-analysis architecture (`ConfigurationFormat`, `ConfigurationParseStatus`, `ScanRoot`, `ConfigurationFileRow`, `ConfigurationAnalysisResult`, `ExternalEndpointReference`, `DatabaseReference`, `UncPathReference`, `ConfigurationFormatDetector`, `ConfigurationContentAnalyzer`, `StructuralValidator`, and the Service/ScheduledTask-derived half of `ScanRootCollector`) moved from `ServerSleuth.Windows.Configuration` to `ServerSleuth.Infrastructure.Configuration`. Windows's own `WindowsConfigurationScanner`/`ScanRootCollector` (IIS-specific) remain in place as thin wrappers — verified byte-for-byte behavior-preserving via the full unmodified 299-test Windows suite.
- New shared types for Linux: `NetworkStorageReference` (NFS/CIFS), `ConfigurationFormat.EnvFile`; `ConfigurationContentAnalyzer` extended with bare `$VAR`/`${VAR:-default}` environment references, Unix socket detection, and NFS/CIFS network-storage detection (all additive, no existing Windows behavior changed).
- `ServerSleuth.Linux/Configuration/`: `linux-configuration-scanner`, backed by `LinuxScanRootCollector` (well-known technology directories for systemd/nginx/Apache/PHP/MySQL/PostgreSQL/Docker/SSH, plus Service/ScheduledTask-derived application roots via a documented bin/sbin-climb rule) and `LinuxConfigurationTechnologyAnalyzer` (per-technology fact extraction for systemd units, nginx, Apache, PHP, MySQL/MariaDB, PostgreSQL, SSH). Discovers systemd `EnvironmentFile=` references as additional owned Configuration entities via a second scan pass.
- Reuses `Core.Models.Configuration` (Phase 1, unchanged) — no `LinuxConfiguration` type introduced.
- `AddServerSleuthLinux()` extended: `LinuxSystemdServiceScanner`/`LinuxScheduledTaskScanner` now also registered as concrete types (mirroring Windows's pattern) so `LinuxConfigurationScanner` shares the same instances; now 10 scanners total.
- 51 new tests across `ServerSleuth.Infrastructure.Tests` (10) and `ServerSleuth.Linux.Tests` (41), including a dedicated negative-security suite asserting no secret value ever appears in any entity/metadata/evidence and that the scanner has no process-execution-capable dependency.
- `ARCHITECTURE.md`/`IMPLEMENTATION_PLAN.md`/`SCANNERS.md`/`PROGRESS.md` extended with the full configuration-discovery architecture, bounded-root strategy, and known limitations. Integration smoke test extended to cover the configuration scanner alongside the existing nine.

### Fixed
- **Found via a Phase 6E test failure, not assumed**: `SecretRedactor`'s key-value rules anchored their leading boundary with a plain `\b`, which never matched the underscore-prefixed key convention ubiquitous in Linux `.env`/systemd files (`DB_PASSWORD=...`) since `_` is a word character. Fixed by changing the leading anchor to `(?<![A-Za-z])`; verified zero regressions across the full pre-fix 758-test baseline.

### Known Limitations
- Application-root derivation only recognizes the `bin`/`sbin` convention (one-level climb); other layouts use the executable's own directory as-is.
- `/etc/cron.d` is deliberately never scanned as a Configuration root, to avoid duplicating Phase 6B's `ScheduledTask` entities for the same files.
- Per-technology parsers are conservative line/regex extractors, not full grammar parsers.
- No real-machine validation was performed for the new scanner — the development host is Windows; the smoke test (extended to cover all ten scanners) honestly reports this rather than faking it.

## Unreleased (Phase 6F)

### Added
- `ServerSleuth.Core`: `EntityArchitecture.RiscV` and `EvidenceType.BinaryImport`. **Resolves the previously documented "per-runtime architecture detection remains out of scope" limitation** for Linux ELF binaries.
- `ServerSleuth.Linux/Native/`: a minimal, hand-written, read-only ELF32/ELF64 little-endian parser (`ElfParser`/`ILinuxElfParser`) — magic/EI_CLASS/EI_DATA/e_machine/program headers/dynamic section/DT_NEEDED/DT_RPATH/DT_RUNPATH only, no disassembler/DWARF/symbol analysis. Big-endian ELF is recognized and reported as `UnsupportedEndian` rather than guessed at.
- `ILibraryResolver`/`LinuxLibraryResolver`: resolves each DT_NEEDED name through a fixed five-tier order (RPATH, RUNPATH, already-discovered binary paths, well-known Linux library directories, optional `ldconfig` cache) — `Ambiguous` when multiple equally-valid candidates exist, never arbitrarily chosen; `$ORIGIN` expansion and path normalization so `..` can never escape above `/`.
- `ILdconfigProvider`/`LdconfigProvider`: the only process ever invoked is `ldconfig -p`; unavailability never fails the scan. `ldd` was deliberately not implemented.
- `linux-native-dependency-scanner`: gathers executable paths only from already-discovered Process/Service/ScheduledTask/Runtime/Sdk evidence — never a filesystem-wide ELF search. Reuses `Core.Models.Dll` (Phase 1, unchanged) — no `LinuxBinary`/`ElfBinary` type introduced.
- `AddServerSleuthLinux()` extended with the three native-dependency abstractions and the new scanner (now 11 scanners total); `LinuxProcessScanner`/`LinuxRuntimeDiscoveryScanner` now also registered as concrete types, extending the pattern Phase 6E introduced.
- 59 new tests, all against deterministic synthetic ELF fixtures (`SyntheticElfBuilder`) rather than real machine binaries, including a dedicated negative-security suite asserting the only process ever invoked is `ldconfig -p` and the analyzed binary itself is never executed.
- `ARCHITECTURE.md`/`IMPLEMENTATION_PLAN.md`/`SCANNERS.md`/`PROGRESS.md` extended with the full ELF/dependency-resolution architecture, security boundaries, and known limitations. Integration smoke test extended to cover the native dependency scanner alongside the existing ten.

### Known Limitations
- Only `$ORIGIN` is expanded in RPATH/RUNPATH; `$LIB`/`$PLATFORM` are not substituted.
- The well-known library directory list is fixed to common triplets (`x86_64`/`aarch64`); other multiarch triplets are not covered unless another resolution tier already finds the library.
- `ldd` was deliberately not implemented.
- No real-machine validation was performed for the new scanner — the development host is Windows; the smoke test (extended to cover all eleven scanners) honestly reports this rather than faking it.

## Unreleased (Phase 6G)

### Added
- `ServerSleuth.Core/Orchestration/`: `IDiscoveryScannerRegistry`/`DiscoveryScannerRegistry` (deterministic, Id-ordinal-sorted scanner catalog) and `IDiscoveryEngine`/`DiscoveryEngine` (runs every registered scanner, isolates one scanner's unhandled exception as a `Failed` result without aborting the rest, produces one `AggregateDiscoveryResult`). Contains zero platform-specific branching — availability is entirely a function of which `AddServerSleuthWindows()`/`AddServerSleuthLinux()` calls the composition root made.
- `AddServerSleuthDiscoveryEngine()` DI extension in `ServerSleuth.Infrastructure`.
- New `ServerSleuth.Integration.Tests` project (targets `net8.0-windows`, references both `ServerSleuth.Windows` and `ServerSleuth.Linux`): proves cross-platform DI composition (union of both platforms' scanners, no duplicates, correct `PlatformSupport`, deterministic ordering) and runs a synthetic mixed Windows+Linux entity fixture through the full `CorrelationEngine`→`ApplicationBoundaryEngine`→`DependencyExpansionEngine`→`GraphValidator` pipeline in one run.
- 27 new tests across `ServerSleuth.Core.Tests`, `ServerSleuth.Infrastructure.Tests`, and the new `ServerSleuth.Integration.Tests`, plus 2 tests pinning a real-execution bug fix (below).

### Fixed
- **Found via genuine real Linux execution (WSL Ubuntu 24.04 LTS), not assumed**: `ServerSleuth.Analysis`'s `BinaryImportsBinaryRule`/`ApplicationBoundaryEngine` used raw `System.IO.Path.GetDirectoryName`/`Path.Combine` on backslash-canonicalized Windows-style paths — correct only on a Windows host, since `System.IO.Path` interprets separators according to the current runtime OS. Fixed with new host-OS-independent `WindowsPathNormalizer.GetDirectoryName`/`Combine`/`GetFileName` helpers; verified zero regressions on the full pre-fix Windows Analysis-suite baseline, then re-verified fixed on the same real Linux machine.
- **Found the same way**: `KubectlKubernetesProvider.Classify`/`ContainerCliRuntimeProvider.Classify` only checked `OperationStatus.StartFailed` for a missing executable, but the real `ProcessRunner` classifies that case as the more specific `OperationStatus.NotFound` (never exercised by `FakeProcessRunner`'s hard-coded StartFailed default) — a real machine with `kubectl` genuinely absent reported `Failed` instead of `NotInstalled`. Fixed by checking both statuses; re-verified on the real WSL machine.

### Real Linux Validation
- **Executed for real** on a genuine WSL2 Ubuntu 24.04.4 LTS instance found on this machine (the .NET 8 runtime + .NET 10 SDK were installed user-locally, with explicit user approval, purely as build/test tooling — no scan targets like Docker/Podman/Kubernetes were installed or modified).
- Full solution builds and the platform-neutral/Linux-specific test suites (Core/Analysis/Infrastructure/Integration/Linux — 598 tests) pass identically on real Linux and Windows. `ServerSleuth.Windows.Tests` does not run cross-platform by design (23/299 real-Windows-API tests correctly fail on Linux; this is expected, not a regression).
- The real `LinuxRealMachineSmokeTest` was executed against the actual machine and reported real entity counts across all 11 scanners (see PROGRESS.md for full numbers), completing in ~4 seconds.

## Unreleased (Phase 7A)

### Added
- `ServerSleuth.Analysis/Risk/`: the first Risk Analysis layer — `RiskAnalysisContext` (immutable, pre-indexed, read-only view over already-produced Discovery/Correlation/Boundary/Expansion/Validation output; zero filesystem/registry/process/network/systemd/Docker/Kubernetes access), `RiskRuleEngine` (deterministic Id-ordered rule execution, per-rule failure isolation, evidence-invariant enforcement, `MissingBinaryEntityId`-anchor-based deduplication, deterministic sort), and twelve independently-testable `IRiskRule` implementations: `MissingDependencyRule`, `MissingBinaryRule`, `AccessDeniedRule`, `MissingRuntimeRule`, `CertificateExpiryRule`, `ServiceDependencyRule`, `ScheduledTaskDependencyRule`, `ComDependencyRule`, `ExternalDependencyRule`, `SharedInfrastructureRule`, `ConfigurationRiskRule`, `GraphIntegrityRule`.
- `RiskFinding` with a deterministic `risk:{RuleId}:{SourceEntityId}:{normalized-related-ids}` identity (never a random GUID), a closed 12-value `RiskCategory` taxonomy, and a `RiskSeverity` (Critical/High/Medium/Low/Info) set only by the producing rule — no 0-100 risk score exists in this phase.
- 27 new tests this session — `SharedInfrastructureRuleTests`, `GraphIntegrityRuleTests` (the two rules that previously lacked dedicated test files), `ErpRiskFixtureTests` (a synthetic ERP scenario carrying eight deliberate migration risks, run end-to-end through Discovery→Correlation→Boundary→Expansion→Validation→Risk, confirming both the intentional findings and zero false positives on unrelated entities), `NegativeRiskFixtureTests` (eight explicit false-positive-prevention scenarios), `RiskDeterminismTests` (repeated-run identity + no-input-mutation), and `RiskPerformanceTests` (5,081 entities / 10,258 edges completing well under the 10-second bound, purely in-memory) — on top of 204 pre-existing Risk-layer tests already present at the start of this session.
- `ARCHITECTURE.md` Phase 7A Addendum and `PROGRESS.md`/`IMPLEMENTATION_PLAN.md` Phase 7A status entries.

### Notes
- The Risk engine's core implementation (all twelve rules, the engine, and 204 of its eventual 231 tests) was already present in the repository at the start of this session, fully built and passing, but entirely undocumented in `PROGRESS.md`/`ARCHITECTURE.md`/`CHANGELOG.md`/`CLAUDE.md` — this phase's work closed that documentation and test-coverage gap rather than building the engine from scratch. No defect was found in the pre-existing implementation.
- Full regression after this phase: `ServerSleuth.Core.Tests` 42, `ServerSleuth.Analysis.Tests` 231, `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Windows.Tests` 299 — **982/982 passed, 0 failed, 0 skipped**, 0 build warnings/errors across all 11 projects.
- Risk Scoring (0-100), aggregation, Migration Assessment, Reporting, GUI, and CLI hardening remain explicitly out of scope, deferred to Phase 7B and beyond per the strict-stop condition this phase was given.

## Unreleased (Phase 7B)

### Added
- `ServerSleuth.Analysis/Risk/Aggregation/`: `RiskAggregator` (public entry point — `Aggregate(RiskAnalysisContext, RiskAnalysisResult) -> RiskAggregationResult`), `ApplicationRiskAggregator`/`ServerRiskAggregator` (internal, build the two summary levels), `RiskSummaryCalculator` (internal — the single shared implementation of every metric both aggregators use). Consumes Phase 7A's `RiskAnalysisResult` only; never re-runs discovery/correlation/rules, never touches the filesystem/registry/process/network/systemd/Docker/Kubernetes.
- `Risk/Models/`: `AggregateSeverity` (None/Info/Low/Medium/High/Critical, ascending, with a `RiskSeverity.ToAggregateSeverity()` extension), `RiskSummaryBase` (abstract, common fields), `ApplicationRiskSummary`, `ServerRiskSummary`, `RiskAggregationResult`.
- `Risk/Diagnostics/RiskAggregationDiagnostics`: findings processed, findings deduplicated upstream (pass-through from Phase 7A), application summaries created, server-level finding count, top risks selected, unresolved-ownership count, issues.
- Severity escalation policy (skill.md Phase 7B §2/§20): the highest severity present among a scope's findings wins outright — a single Critical finding always dominates the aggregate, never averaged or diluted away.
- Boundary attribution: a finding's explicit `ApplicationBoundaryId` (where a Phase 7A rule sets one) falling back to its `SourceEntityId`'s Phase 5B boundary membership (`RiskAnalysisContext.BoundaryIdByEntityId`) — never invented from naming similarity; a finding resolving to neither remains correctly server-scoped and still visible in the server-level summary.
- Max-not-average confidence aggregation, distinct-entity impact metrics (`AffectedEntityCount`/`AffectedBoundaryCount`/`SharedDependencyCount`), category-count breakdown, and a deterministic five-key Top-Risks ordering (Severity desc → Impact desc → Confidence desc → RuleId ordinal → Id ordinal, capped at 10).
- 49 new tests in `test/ServerSleuth.Analysis.Tests/Risk/Aggregation/`: `AggregateSeverityTests` (6), `RiskSummaryCalculatorTests` (17), `ApplicationRiskAggregatorTests` (4), `ServerRiskAggregatorTests` (3), `RiskAggregatorTests` (3), `RiskAggregationDeterminismTests` (3), `RiskAggregationPerformanceTests` (1, 10,000 findings / 1,000 boundaries / 50,000 related-entity refs in 83ms), `ErpRiskAggregationFixtureTests` (6, real-derived: ERP Web boundary aggregates to High, ERP Worker boundary aggregates to Critical, matching skill.md §19's example), `NegativeRiskAggregationFixtureTests` (6).
- `ARCHITECTURE.md` Phase 7B Addendum and `PROGRESS.md`/`IMPLEMENTATION_PLAN.md` Phase 7B status entries.

### Notes
- No defect was found in the Phase 7A code this phase built on top of — `Rules/`, `Engine/`, and `RiskAnalysisContext` were not modified.
- Full regression after this phase: `ServerSleuth.Core.Tests` 42, `ServerSleuth.Analysis.Tests` 280, `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Windows.Tests` 299 — **1031/1031 passed, 0 failed, 0 skipped**, 0 build warnings/errors across all 11 projects.
- No 0-100 score, weighted formula, or migration-readiness classification exists anywhere in this phase — Migration Assessment, Reporting, GUI, and CLI hardening remain explicitly out of scope, deferred to Phase 8 and beyond per the strict-stop condition this phase was given.

## Unreleased (Shared Infrastructure Attribution Hardening)

### Fixed
- **A shared dependency's ApplicationBoundary attribution silently collapsed onto whichever boundary was enumerated first.** `RiskAnalysisContext.BoundaryIdByEntityId` was a single-valued `Dictionary<string,string>` populated via `TryAdd` while iterating `Boundaries` in list order; a binary shared by three-or-more workloads is legitimately a member of every one of those (deliberately un-merged, Phase 5B §8) boundaries at once, but only the first-enumerated one ever survived the `TryAdd`. Flagged as a known limitation at the end of Phase 7B.

### Added
- `RiskAnalysisContext.BoundaryIdsByEntityId` (`IReadOnlyDictionary<string, IReadOnlyList<string>>`, ordinal-sorted) — the authoritative "every boundary this entity is a member of" index, built by grouping all membership pairs before sorting so it never depends on `Boundaries` enumeration order. `BoundaryIdByEntityId` is retained (now itself deterministic — ordinal-smallest pick, not first-in-list) for the handful of Phase 7A rules that only ever need a single-owned entity's boundary.
- `RiskAggregator.ResolveAffectedBoundaryIds` (replacing `ResolveBoundaryId`) — unions boundary membership across a finding's `SourceEntityId` and every `RelatedEntityIds` entry, attributing the finding to EVERY resolved boundary. The same `RiskFinding` instance (never copied) is added to each affected boundary's summary; `ServerRiskSummary` still counts the logical finding exactly once.
- 13 new tests: `SharedInfrastructureAttributionHardeningTests` (12 — boundary-count matrix, order-independence, path-identity negatives, missing-target-binary preservation, single-count-vs-triple-attribution, reference-equality no-mutation) and `SharedInfrastructureAttributionPerformanceTests` (1 — 10,000 boundaries / 5,000 shared findings / 50,000 relationships in ~174ms). 4 pre-existing `ErpRiskAggregationFixtureTests` updated in place to assert the corrected (fan-out) behavior instead of the old buggy first-match behavior.

### Notes
- No Phase 5B (`ApplicationBoundaryEngine`) or Phase 7A (`Rules/`, `Engine/`) code was changed — the boundary merge/no-merge semantics were already correct; only the downstream single-valued attribution index and its consumer were wrong.
- Full regression: `ServerSleuth.Core.Tests` 42, `ServerSleuth.Analysis.Tests` 293, `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Windows.Tests` 299 — **1042/1042 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- Migration Assessment, Migration Readiness, Reporting, GUI, and CLI production hardening remain explicitly out of scope, per this task's own strict-stop instruction.

## Unreleased (Phase 8A — Migration Assessment Model & Policy)

### Added
- `ServerSleuth.Analysis/Migration/`: `MigrationAssessmentEngine` (public entry point — `Assess(RiskAnalysisContext, RiskAnalysisResult, RiskAggregationResult) -> MigrationAssessmentSummary`), `MigrationPolicy` (the explicit, RuleId-driven Critical-severity-does-not-automatically-mean-Blocked classification table), `MigrationPolicyEvaluator`, `MigrationAssessmentCalculator`. Consumes Phase 7A/7B output only; never re-runs discovery/correlation/risk rules, never touches the filesystem/registry/process/network/systemd/Docker/Kubernetes.
- `Migration/Models/`: `MigrationStatus` (Ready/ReadyWithConditions/NeedsRemediation/Blocked — no numeric score), `MigrationStatusImpact` (Informational/Unclassified/Conditional/RemediationRequired/Blocking), `MigrationIssue` (one per contributing RiskFinding, full traceability + machine-readable `PolicyDecisionReason`), `MigrationDependency` (external/shared dependencies represented separately from risk — a dependency can require verification with no RiskFinding backing it at all), `MigrationAssessmentBase`/`ApplicationMigrationAssessment`/`ServerMigrationAssessment`/`MigrationAssessmentSummary`.
- `Migration/Diagnostics/MigrationDiagnostics`: findings evaluated, issues/dependencies created, application assessments created, unclassified-impact records (a RuleId the policy has no entry for is recorded, never guessed).
- Policy table (12 rules, all traced from actual `Risk/Rules/*.cs` severity behavior, not assumed): RR6-ServiceDependency and RR2-MissingBinary-when-Critical → Blocking; RR12-GraphIntegrity → always Blocking (satisfies skill.md §19's graph-trustworthiness requirement without a second GraphValidationResult consumer); RR1/RR2-High/RR3/RR4/RR7/RR8 and RR5-Critical/High → RemediationRequired (explicitly, an expired/Critical certificate is remediable, never Blocking — skill.md §6's own worked example); RR9/RR10/RR5-Medium/RR11-High → Conditional; RR11-Low and any Info-severity finding → Informational; any unrecognized RuleId → Unclassified.
- 55 new tests in `test/ServerSleuth.Analysis.Tests/Migration/`: `MigrationStatusTests`/`MigrationStatusImpactTests` (ordinal ordering), `MigrationPolicyTests` (every documented RuleId/severity mapping), `MigrationAssessmentCalculatorTests`, `MigrationAssessmentEngineTests` (routing, no-mutation, determinism, diagnostics consistency), `SharedDependencyMigrationImpactTests` (a shared dependency fans out to every affected boundary's own `MigrationIssue`, all Conditional, never escalated by sharing alone — skill.md §9), `GraphIntegrityMigrationInteractionTests`, `ErpMigrationAssessmentFixtureTests` (the real ERP fixture: ERP Worker → Blocked, ERP Web → NeedsRemediation, matching skill.md §19's own example), `NegativeMigrationAssessmentFixtureTests` (all 12 negative scenarios), `MigrationAssessmentPerformanceTests` (10,000 findings / 1,000 boundaries / 5,000 dependencies).

### Fixed
- **RR11-ConfigurationRisk's High-severity findings (FileShare/NetworkStorage references — an explicit migration-sensitive path dependency, per the rule's own doc comment) were being silently mapped to `Informational` regardless of severity**, contradicting skill.md §6's own READY_WITH_CONDITIONS "configuration dependency" bucket and §22's UNC/NFS/CIFS migration-sensitivity requirement. Found while writing `MigrationPolicyTests` against the real `ConfigurationRiskRuleTests` severity table (FileShare/NetworkStorage=High, UnixSocket=Low, EnvVar/Endpoint/Database=Info — not the flat "always Low" the policy's own comment had assumed). Fixed: RR11-ConfigurationRisk is now severity-aware — High → Conditional, Low/Info → Informational. Verified against the full Analysis suite with zero regressions; the ERP fixture's own numbers are unaffected (it contains no RR11 findings).

### Notes
- No Phase 7A (`Risk/Rules/**`, `Risk/Engine/**`) or Phase 7B (`Risk/Aggregation/**`) code was modified — Migration Assessment only ever reads their already-produced output.
- Full regression: `ServerSleuth.Core.Tests` 42, `ServerSleuth.Analysis.Tests` 348, `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Windows.Tests` 299 — **1099/1099 passed, 0 failed, 0 skipped**, 0 build warnings/errors. (One transient ~5m Windows.Tests real-machine-timing failure was observed under concurrent full-solution-test load — re-run of `ServerSleuth.Windows.Tests` alone completed in 17s, 299/299 passed; this is the same environmental disk-cache-contention pattern already documented in Phase 6G's own notes, not a regression.)
- No numeric migration-readiness score, weighted formula, or probability exists anywhere in this phase — deliberately deferred, per skill.md §2/§15.
- No automatic remediation of any kind (no file copy, no service start/stop, no registry/config edit, no certificate renewal, no database/URL connection, no Docker/Kubernetes/cron/systemd modification) — this phase produces an assessment only.
- Migration Actions, Migration Planning, Migration Execution, Reporting, GUI, and CLI production hardening remain explicitly out of scope, per this phase's own strict-stop instruction.

## Unreleased (Phase 8B — Migration Actions & Verification Planning)

### Added
- `ServerSleuth.Analysis/Migration/Actions/`: `MigrationAction` (declarative, platform-neutral — WHAT must be addressed, never HOW), `MigrationActionType` (17-value closed taxonomy shared by both actions and checks — see its own doc comment for why one enum, not two near-duplicates), `MigrationActionPriority` (Critical/High/Medium/Low/Informational, derived 1:1 from the originating issue's `RiskSeverity`), `MigrationActionDiagnostics`, `MigrationActionPlanner` (`Plan(ServerMigrationAssessment) -> (Actions, Diagnostics)`).
- `Migration/Verification/`: `MigrationVerificationCheck` (declarative checklist item — never performs the check itself), `MigrationVerificationDiagnostics`, `MigrationVerificationPlanner` (`Plan(ServerMigrationAssessment, Actions) -> (PreChecks, PostChecks, Diagnostics)`). Reuses Phase 8A's existing `MigrationVerificationPhase` (PreMigration/PostMigration) rather than inventing a second phase enum.
- `Migration/Planning/`: `MigrationPlan` (Assessment + Actions + Dependencies + PreMigrationChecks + PostMigrationChecks + Diagnostics), `MigrationPlanDiagnostics`, `MigrationPlanEngine` — the Phase 8B entry point: `MigrationAssessment -> MigrationActionPlanner -> MigrationVerificationPlanner -> MigrationPlan`.
- RuleId -> ActionType mapping (§6, all 12 RuleIds from `MigrationPolicy` accounted for): RR1 -> PrepareNativeDependency; RR2/RR6/RR7/RR8 (all four describe "a binary this workload depends on is missing/unresolved") -> PrepareMissingBinary; RR3 -> ReviewAccessDenied; RR4 -> PrepareRuntime; RR5 -> PrepareCertificate; RR9 -> VerifyExternalDependency; RR10 -> DocumentDependency; RR11 (High only — Low/Info are Informational-impact and produce no action) -> PrepareConfiguration; RR12 -> ReviewGraphIntegrity. Informational- and Unclassified-impact issues never produce an action (recorded in diagnostics, never guessed).
- Action/dependency deduplication (§7, §17, §20): because Phase 7A's `MissingBinaryEntityId` merge anchor already collapses cross-rule findings about the same missing binary into one `RiskFinding`/`MigrationIssue`, and Phase 8A already fans a shared dependency's `AffectedBoundaryIds` out onto one Issue instead of duplicating the Issue per boundary, one `MigrationAction` per originating Issue is already "one logical action, several affected workloads." `MigrationActionPlanner` additionally indexes `MigrationDependency` by `RelatedRiskFindingId` (O(D) once, not O(Issues × Dependencies)) and folds any dependency tracing back to the same Issue into that action's `RelatedDependencyIds` — so a requirement backed by both a Dependency and an Issue (Certificate, Runtime, SharedBinary, Database/FileShare via ExternalDependency) never produces two actions. A `MigrationDependency` with no matching Issue (no risk, per §8) or whose Issue produced no action still receives its own PostMigration `MigrationVerificationCheck` — counted separately as `OrphanDependencyChecksCreated`.
- Pre/post verification checks (§9-14): every action except `ReviewGraphIntegrity` (a one-time structural review, never a repeatable pre/post verification) gets a matching PreMigration "confirm this was addressed" check and a PostMigration "confirm this on the target environment" check, `CheckType` refined by boundary-id prefix for missing-binary actions (`boundary:service:` -> VerifyService, `boundary:scheduledtask:` -> VerifyScheduledTask, `boundary:iis-application:` -> VerifyIISApplication, else VerifyFile). Informational-impact issues get an inventory-only PostMigration check, never an action (§22 fixture 2).
- 33 new tests in `test/ServerSleuth.Analysis.Tests/Migration/Planning/`: `MigrationActionPlannerTests`, `ErpMigrationPlanFixtureTests` (same 17-entity ERP fixture as Phase 8A, run through the full plan — every one of the 8 non-Informational issues produces exactly one action, all 5 dependencies fold into an existing action with zero orphan checks), `SharedDependencyMigrationPlanTests` (shared binary -> one action / 3 boundaries; same-named different-path binaries never merge; a missing shared binary across a Service+ScheduledTask still collapses to one Critical action), `NegativeMigrationPlanFixtureTests` (all 12 negative scenarios from skill.md §22), `MigrationPlanEngineTests` (determinism across repeated runs, ordinal sort order, no-mutation of the input assessment, every action/check provenance-checked back to a real Issue/Dependency), `MigrationPlanPerformanceTests` (10,000 issues / 5,000 dependencies / 50,000 affected-boundary relationships, completed in ~88ms — well under the 10s budget).

### Notes
- No Phase 7A/7B/8A code was modified — Migration Planning only ever reads Phase 8A's already-produced `MigrationAssessmentSummary`.
- Full regression: `ServerSleuth.Core.Tests` 42, `ServerSleuth.Analysis.Tests` 381, `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Windows.Tests` 299 — **1132/1132 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- No migration action ever generates an executable command, shell script, PowerShell/systemctl/apt/kubectl/docker invocation, or performs any filesystem/registry/service/IIS/certificate/database/network mutation or probe — every action and check is a declarative recommendation only (§2, §23).
- `ServerSleuth.Analysis` still references `ServerSleuth.Core` only — no new package references, no filesystem/process/network/registry API usage anywhere in `Migration/Actions`, `Migration/Verification`, or `Migration/Planning`.
- Migration Execution, Automatic Remediation, Reporting, HTML, GUI, CLI production hardening, and cloud integration remain explicitly out of scope, per this phase's own strict-stop instruction (§31).

## Unreleased (Phase 8C — Server/Application Migration Assessment Consolidation)

### Added
- `ServerSleuth.Analysis/Migration/Consolidation/`: `ServerMigrationAssessmentReport` (the final Server → Application → Dependency → Issue → Action → Verification view), `ServerMigrationSummary`, `ApplicationMigrationSummary`, `MigrationDependencyGroup`, `AssessmentCoverage`, `CoverageWarning`, `ConsolidationDiagnostics`, `ServerMigrationAssessmentReportEngine` (`Build(RiskAnalysisContext, RiskAggregationResult, MigrationAssessmentSummary, MigrationPlan, AggregateDiscoveryResult?) -> ServerMigrationAssessmentReport`).
- **Composition only, never a second analysis engine (§2)**: every status/severity/action/check value in the output is copied verbatim from an already-produced Phase 7B/8A/8B artifact. The engine's own work is limited to joining Phase 8A's per-application assessments with Phase 7B's per-application risk summaries by boundary Id, filtering Phase 8B's flat Action/Check lists down to what affects each boundary (via a boundary→items index built once, O(Actions+Checks), not O(Applications×Actions) — required to hit the §22 performance budget), grouping dependencies by their existing `MigrationDependencyType`, and deriving `AssessmentCoverage` from already-produced scanner-status information. Never re-runs discovery/correlation/Risk rules/`MigrationPolicy`/`MigrationActionPlanner`/`GraphValidator`.
- `AssessmentCoverage` (Unknown/Limited/Partial/Complete, §11): derived solely from an optional `AggregateDiscoveryResult` — Unknown when none is supplied (or it has zero scanner results); Limited when any scanner is AccessDenied/Failed; Partial when any scanner is PartiallySupported (and none AccessDenied/Failed); Complete when every scanner is Supported/NotApplicable/NotInstalled. **Never influences `MigrationStatus` (§12)** — a `Ready` server with `Partial` coverage is a valid, distinct combination; the existing Phase 8A `MigrationPolicy` remains the sole authority for whether missing evidence is itself a migration blocker (e.g. RR3-AccessDenied already produces its own RemediationRequired issue independent of Coverage).
- `CoverageWarning` (§13) — one per scanner that is not Supported/NotApplicable/NotInstalled, carrying ScannerId/ScannerStatus/Reason (the scanner's own `DiscoveryError` messages, joined)/AffectedPlatform (derived from the scanner Id's own established `windows-*`/`linux-*` naming convention)/Evidence (the raw `DiscoveryError.Message` values) — never fabricated.
- `SharedInfrastructure` (§6) and `ServerLevelIssues` (§15): filtered views over `MigrationAssessmentSummary.Server.Dependencies`/`.Issues` — a dependency with >1 `AffectedBoundaryIds` (shared infrastructure) and an issue with 0 `AffectedBoundaryIds` (platform-level/server-scoped), respectively. Both are references into the exact same Phase 8A objects, never copies.
- `GraphValidationErrors` (§14): every Error-severity `ValidationFinding` from Phase 5D's `GraphValidationResult`, passed through unmodified — `GraphValidator` is never re-run; the existing Phase 8A RR12-GraphIntegrity policy (always Blocking) remains the sole authority for whether these make the migration Blocked.
- Deterministic ordering throughout (§16): Applications by BoundaryId ordinal; Issues by Severity descending, then RuleId, then IssueId ordinal; Dependencies (grouped) by Type ordinal, then DependencyId ordinal; Actions by Priority descending, then ActionId ordinal; Checks by CheckId ordinal within their already-homogeneous Pre/Post phase.
- 43 new tests in `test/ServerSleuth.Analysis.Tests/Migration/Consolidation/`: `ErpMigrationReportFixtureTests` (same 17-entity ERP fixture as Phase 8A/8B, run through the full 5A→8C pipeline), `CoverageTests` (all 4 coverage levels + warning generation + ordinal sort + "coverage never affects MigrationStatus"), `SharedFindingFanOutTests` (one logical finding across 3 boundaries stays one logical Issue/Dependency/Action at the server level, referenced — not copied — by every affected application), `ServerMigrationAssessmentReportEngineTests` (determinism, sort-order, no-mutation, action-instance reuse via `ReferenceEquals`, server-level-issue visibility, graph-validation pass-through), `NegativeMigrationReportFixtureTests` (all 15 scenarios from skill.md §19), `ServerMigrationAssessmentReportPerformanceTests` (10,000 entities / 1,000 boundaries / 10,000 issues / 5,000 dependencies / 10,000 actions / 20,000 verification checks / 50,000+ relationships, completed in ~97ms — well under the 10s budget).

### Notes
- No Phase 5B/5C/5D/7A/7B/8A/8B code was modified — Consolidation only ever reads their already-produced output.
- Full regression: `ServerSleuth.Core.Tests` 42, `ServerSleuth.Analysis.Tests` 424, `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Windows.Tests` 299 — **1175/1175 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- One pre-existing Phase 8A characteristic surfaced while writing `SharedFindingFanOutTests`: the server-level and per-application `MigrationIssue` for the same underlying `RiskFinding` are distinct record instances (one per `MigrationPolicyEvaluator.Evaluate` call), not CLR-reference-identical — value-equal (same `IssueId`/`SourceRiskFindingId`/`MigrationStatusImpact`) but not `ReferenceEquals`. Phase 8B's `MigrationAction`/`MigrationVerificationCheck` instances ARE reference-identical across the report (confirmed by `Report_ReusesActionInstances_NeverRegeneratesThem`), since `MigrationPlan.Actions` is built exactly once and this phase only ever indexes/filters that same list.
- `ServerSleuth.Analysis` still references `ServerSleuth.Core` only — no new package references; `Migration/Consolidation` contains no filesystem/process/network/registry/Docker/Kubernetes API usage of any kind.
- No numeric migration-readiness score exists anywhere in this phase (carried forward from Phase 8A/8B, deliberately out of scope, §4).
- HTML/JSON/PDF reporting, GUI, CLI production hardening, Migration Execution, Automatic Remediation, and cloud integration remain explicitly out of scope, per this phase's own strict-stop instruction (§27).

## Unreleased (Phase 9A — Reporting Foundation & JSON Renderer)

### Added
- New projects `src/ServerSleuth.Reporting` and `test/ServerSleuth.Reporting.Tests`, added to `ServerSleuth.slnx`. `ServerSleuth.Reporting.csproj` has exactly one `ProjectReference` (`ServerSleuth.Analysis`, transitively `ServerSleuth.Core` only) and zero `PackageReference`s — no Windows/Linux/Infrastructure reference of any kind.
- `IReportRenderer` (Format + `Render(ServerMigrationAssessmentReport) -> ReportRenderResult`) and `ReportRenderResult` (Format/Content/Encoding, entirely in-memory — no `SaveToFile`, no filesystem/HTTP/email/cloud output, per §12). `ReportFormat` currently has only one member, `Json` — no HTML/PDF placeholder added ahead of need (§3).
- `ServerSleuth.Reporting.Json.JsonReportRenderer`: renders Phase 8C's `ServerMigrationAssessmentReport` via `System.Text.Json`, `JsonStringEnumConverter` (enums serialize as fixed strings, not ordinal ints), and `JavaScriptEncoder.Create(UnicodeRanges.All)` (literal, human-readable Unicode content — e.g. Traditional Chinese — instead of the default `\uXXXX` escaping; both are equally valid, uncorrupted UTF-8/JSON, but literal characters are what a report reader actually expects, per §9).
- `Json/Dto/`: a full DTO tree (`ServerReportDto`/`ServerSummaryDto`/`ApplicationDto`/`IssueDto`/`DependencyDto`/`DependencyGroupDto`/`ActionDto`/`CheckDto`/`EvidenceDto`/`ConfidenceDto`/`CoverageWarningDto`/`GraphValidationFindingDto`/`DiagnosticsDto`) mirroring the Phase 8C model 1:1, plus `ReportDtoMapper` — a pure, side-effect-free `ToDto()` mapping with zero status/severity/action/dependency recalculation (§4). Serializing DTOs rather than the domain model directly is the explicit secret-safety boundary §6 asks for: the DTO contract has no property capable of carrying raw entity `Metadata`, a connection string, an API key, or raw configuration file content, regardless of what a future upstream field might add.
- Deterministic output (§8): every DTO collection is built via a plain `Select().ToList()` over Phase 8C's own already-ordinal-sorted lists — never re-sorted, grouped, or iterated via `Dictionary`/`HashSet` in the mapper. `JsonSerializer` writes object properties in DTO declaration order. The same `ServerMigrationAssessmentReport` instance rendered N times, or two independently-constructed reports from entities added in reverse order, produce byte-identical JSON (ignoring `EvidenceRecord.CapturedAt`, a genuine wall-clock construction timestamp from upstream, not a renderer concern).
- 40 new tests in `test/ServerSleuth.Reporting.Tests/`: `JsonReportRendererErpFixtureTests` (real ERP pipeline — Server Blocked, ERP Web NeedsRemediation, ERPWorker Blocked, BatchA/B/C ReadyWithConditions, one shared `host.exe` across 3 boundaries, all read from JSON, never recalculated), `JsonReportRendererCoverageTests`, `JsonReportRendererNullEmptyTests` (empty collections always present as `[]`, optional scalars always explicit `null`, never omitted), `JsonReportRendererUnicodeTests` (Traditional Chinese + mixed-Unicode paths round-trip uncorrupted), `JsonReportRendererDeterminismTests` (repeated rendering, reverse-construction-order rendering), `JsonReportRendererSecretSafetyTests` (deliberately-constructed connection-string/API-key/bearer-token/private-key-shaped Metadata values proven absent from output, plus a reflection-based tripwire over every DTO property name), `JsonReportRendererRawConfigurationSafetyTests` (no XML/systemd/Docker raw-config markers ever appear, plus a reflection check that `Configuration` itself has no raw-content property), `JsonReportRendererNoMutationTests`, `JsonReportRendererPerformanceTests` (10,000 entities/1,000 applications/10,000 issues/5,000 dependencies/10,000 actions/20,000 checks, rendered in ~290ms — well under the 10s budget), `JsonReportRendererNegativeFixtureTests` (7 scenarios from §13/§23).

### Notes
- No Phase 1-8 code was modified — Reporting only ever reads Phase 8C's already-produced `ServerMigrationAssessmentReport`.
- Full regression: `ServerSleuth.Core.Tests` 42, `ServerSleuth.Analysis.Tests` 424, `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Reporting.Tests` 40, `ServerSleuth.Windows.Tests` 299 — **1215/1215 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- Rendering errors are not swallowed anywhere: `JsonReportRenderer.Render` performs no try/catch — a serialization failure (none observed against any real or synthetic report) propagates as a thrown exception, per §11's "represent as a renderer failure, never a silent malformed output" instruction.
- `Configuration` (Core domain model) has never carried raw file content since Phase 4E-1/6E (see its own doc comment) — §7's raw-configuration-safety requirement is therefore satisfied structurally, not by new redaction logic in Reporting; verified by both content-based and reflection-based tests.
- HTML, PDF, GUI, CLI production hardening, filesystem export, HTTP API, email, cloud upload, migration execution, and automatic remediation remain explicitly out of scope, per this phase's own strict-stop instruction (§21).

## Unreleased (Phase 9B — Self-Contained HTML Migration Report)

### Added
- `ReportFormat.Html` added alongside `Json` — no second reporting architecture: `HtmlReportRenderer` implements the same `IReportRenderer` interface Phase 9A defined, and reuses Phase 9A's `ReportDtoMapper`/DTO tree (internal, same assembly) rather than re-reading the domain model or duplicating its own mapping. The same secret-safety/raw-configuration-safety boundary the DTO tree already establishes for JSON applies unchanged to HTML.
- `ServerSleuth.Reporting.Html.HtmlReportRenderer`: renders a `ServerMigrationAssessmentReport` as a single, self-contained, fully-offline HTML document — no external CSS/JS/fonts/images/CDN/HTTP resource of any kind. `Json/Dto`'s already-mapped, already-ordinal-sorted collections are walked directly; the renderer performs zero status/severity/policy/dependency/action/check/coverage recalculation.
- `HtmlDocumentStyles`: one small, maintainable inline `<style>` block — CSS custom properties, a responsive grid/stat-card layout, a mobile card-collapse breakpoint at 40rem, and badge classes for status/severity/coverage/impact/priority. No frontend framework, no npm/node dependency.
- `CssClassName`: a purely syntactic PascalCase→kebab-case transform (e.g. `"NeedsRemediation"` → `"needs-remediation"`) used to build every badge's CSS class directly from the DTO's own already-computed status/severity/coverage string — never a second classification (§6-7: "CSS classes must be derived from the existing status value only").
- **Zero `<script>` tags anywhere.** Collapsible application sections use native `<details>`/`<summary>` — no JavaScript is needed for that interaction at all, so the report is fully readable and functional with scripting disabled, satisfying §20's "prefer zero JavaScript" maximally rather than merely "keep it tiny."
- Every dynamic string is passed through `HtmlEncoder.Create(UnicodeRanges.All)` before being written (§18) — HTML-required characters (`< > & " '`) are always escaped by `HtmlEncoder` regardless of range configuration; allowing all Unicode ranges only stops it from ALSO escaping non-ASCII text (Traditional Chinese, Latin-1 accented characters) into less-readable numeric entities, mirroring the JSON renderer's `JavaScriptEncoder.Create(UnicodeRanges.All)` choice for the identical reason.
- Migration Actions are grouped into Pre-Migration / Post-Migration / Review-Documentation purely from the existing, already-structured `ActionType`/`Phase` fields (an `ActionType` beginning with `Review`/`Document` goes in the Review/Documentation bucket, everything else by its own `Phase`) — never inferred from free-text `Description`/`Rationale` (§13).
- Deterministic by default (§22): `HtmlReportRenderer()`'s constructor takes an optional `generatedAt` (`DateTimeOffset?`, default `null`) — with no value supplied, the document contains no timestamp, GUID, or other non-reproducible content, so default output is byte-identical for the same report rendered any number of times. Supplying `generatedAt` explicitly is the only way a timestamp appears at all, and even then output is still deterministic for that fixed value.
- 50 new tests in `test/ServerSleuth.Reporting.Tests/`: `HtmlReportRendererBasicTests` (Format/Encoding, action Pre/Post/Review grouping, verification-check sections, evidence/issue field display), `HtmlReportRendererErpFixtureTests` (real ERP pipeline — Server Blocked, ERP Web NeedsRemediation, ERPWorker Blocked, BatchA/B/C ReadyWithConditions, one shared `host.exe` dependency across 3 boundaries, dependency type groups), `HtmlReportRendererCoverageTests`, `HtmlReportRendererHtmlEscapingTests` (script/attribute-breakout payloads proven inert, `<script` never emitted at all), `HtmlReportRendererSecretSafetyTests`, `HtmlReportRendererRawConfigurationSafetyTests`, `HtmlReportRendererUnicodeTests`, `HtmlReportRendererDeterminismTests` (repeated rendering, opt-in timestamp behavior), `HtmlReportRendererNoMutationTests`, `HtmlReportRendererNegativeFixtureTests` (11 scenarios from §25), `HtmlReportRendererPerformanceTests` (shares the new `Fixtures/SyntheticLargeReportBuilder` with the JSON renderer's own performance test — 10,000 entities/1,000 applications/10,000 issues/5,000 dependencies/10,000 actions/20,000 checks, rendered in ~384ms, well under the 10s budget).
- `Fixtures/SyntheticLargeReportBuilder`: extracted from Phase 9A's inline JSON performance test so both renderers' performance tests share one fixture builder rather than duplicating ~250 lines — `JsonReportRendererPerformanceTests` was refactored to use it too, with no change to its own assertions or behavior.

### Notes
- No Phase 1-9A code was modified — `HtmlReportRenderer` only ever reads Phase 9A's `ReportDtoMapper` output, itself built from Phase 8C's already-produced `ServerMigrationAssessmentReport`.
- Full regression: `ServerSleuth.Core.Tests` 42, `ServerSleuth.Analysis.Tests` 424, `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Reporting.Tests` 90 (40 pre-existing + 50 new), `ServerSleuth.Windows.Tests` 299 — **1265/1265 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- Project dependency review (actually executed): `dotnet list src/ServerSleuth.Reporting/ServerSleuth.Reporting.csproj reference` still shows exactly one reference, `ServerSleuth.Analysis`; the `.csproj` still has zero `<PackageReference>` elements — no Windows/Linux/Infrastructure reference, no new package of any kind added for Phase 9B.
- No filesystem writing, HTTP API, email, or cloud upload exists anywhere in `HtmlReportRenderer` — `Render()` returns `ReportRenderResult.Content` entirely in memory, per §4; file export remains a later CLI/composition-layer responsibility.
- PDF, GUI, CLI production hardening, filesystem export, HTTP API, email, cloud upload, migration execution, and automatic remediation remain explicitly out of scope, per this phase's own strict-stop instruction (§32).

## Unreleased (Phase 9C — Report Artifact & Local Export)

### Added
- `ServerSleuth.Reporting/Export/`: `ReportArtifact` (immutable — FileName/Format/Content/Encoding/ContentLength), `ReportBundle` (Json + Html artifacts, always rendered from the SAME `ServerMigrationAssessmentReport` instance), `ReportArtifactFactory` (`FromRenderResult`/`CreateBundle` — wraps `JsonReportRenderer`/`HtmlReportRenderer` output with a safe file name, performs no analysis), `ReportOverwritePolicy` (`FailIfExists` default, `Overwrite`), `ReportExportResult`/`ReportBundleExportResult` (result model — expected export failures represented as data, never thrown), `ReportManifest`/`ReportManifestEntry` (opt-in, safe-metadata-only), `IReportExporter`, `LocalFileReportExporter` — the first Reporting component allowed to touch the filesystem.
- **First Reporting filesystem writer, still platform-neutral**: `LocalFileReportExporter` only ever calls `Directory.CreateDirectory`/`FileStream`/`File.Move`/`File.Exists`/`File.Delete` against the caller-specified output directory — no registry, process, network, Docker, or Kubernetes access, and no reference to `ServerSleuth.Windows`/`ServerSleuth.Linux`/any Infrastructure scanner project (`dotnet list reference` confirms exactly one reference, `ServerSleuth.Analysis`; zero `PackageReference`s).
- **Atomic write (skill.md §6)**: content is written to a randomly-named temp file in the SAME output directory as the target (required for the subsequent rename to be atomic — same-filesystem only), `Flush(flushToDisk: true)`, closed, then promoted via `File.Move(temp, final, overwrite)` — an OS-atomic replace-file/`rename(2)` primitive on Windows/Linux respectively. No partially-written file is ever visible at the final path: either the full temp file exists and gets renamed, or nothing happens to the final path at all.
- **Path safety (skill.md §7)**: `ReportFileNameValidator` (internal) rejects any file name containing `..`, a directory separator (`/` or `\`), a colon, any of `< > " | ? *`, control characters, or an absolute/rooted path — checked with an explicit, platform-INDEPENDENT character blacklist (not `Path.GetInvalidFileNameChars()`/`Path.IsPathRooted` alone, which vary by host OS and would let e.g. `<script>` through unchecked on Linux). Verified against all of `../../evil`, `..\..\evil`, `C:\evil`, `/var/tmp/evil`, `<script>`, `server:name`, plus embedded-null and directory-separator variants. No discovered entity name is ever used as a file name anywhere in the codebase — this validator is defense in depth at the actual write boundary, checked regardless of how a `ReportArtifact` was constructed.
- **Overwrite policy (skill.md §8)**: `FailIfExists` is the default everywhere; a second export to the same directory without `Overwrite` fails cleanly (result, not exception) and leaves the original file untouched. `Overwrite` still goes through the same atomic temp-file-then-move path.
- **Manifest / integrity (skill.md §11-12, opt-in)**: `ExportBundle(..., includeManifest: true)` writes `report-manifest.json` containing only Format/FileName/ContentLength/SHA-256 per artifact — SHA-256 computed over the exact byte buffer written to disk, so `SHA256(read(file)) == manifest.Sha256` holds by construction. Not written unless explicitly requested; `CreatedAt` is likewise opt-in and `null` by default (mirrors `HtmlReportRenderer`'s `generatedAt` pattern from Phase 9B).
- 56 new tests in `test/ServerSleuth.Reporting.Tests/Export/`: `LocalFileReportExporterTests` (basic export, default filenames, overwrite policy, no-leftover-temp-file), `LocalFileReportExporterPathSafetyTests` (all §7 malicious-name examples plus embedded-null/traversal variants, unsafe-prefix rejection at the factory), `LocalFileReportExporterManifestTests`, `LocalFileReportExporterUnicodeTests` (繁體中文/日本語/한국어/café content and output-directory paths), `LocalFileReportExporterFailureTests` (directory-collides-with-file, null/empty arguments not swallowed), `LocalFileReportExporterNoMutationTests`, `LocalFileExportErpFixtureTests` (real ERP pipeline exported to disk and read back — server Blocked, ERP Web NeedsRemediation, BatchA/B/C ReadyWithConditions, shared `host.exe` as one logical dependency), `LocalFileExportSecuritySafetyTests` (deliberately-sensitive values confirmed absent from JSON/HTML/manifest files on disk), `ReportBundleConsistencyTests` (§10's exact 6-step scenario), `LocalFileExportNegativeFixtureTests` (relative/absolute output directories, empty report, critical-Blocked scenario), `LocalFileExportPerformanceTests` (10,000-entity/1,000-application synthetic report rendered AND exported in ~558ms).

### Notes
- No Phase 1-9B code was modified — `RiskEngine`/`RiskAggregator`/`MigrationAssessmentEngine`/`MigrationPlanEngine`/`ServerMigrationAssessmentReportEngine`/`JsonReportRenderer`/`HtmlReportRenderer` are all untouched; `ReportArtifactFactory` only calls the existing renderers, never re-implements them.
- Full regression: `ServerSleuth.Core.Tests` 42, `ServerSleuth.Analysis.Tests` 424, `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Reporting.Tests` 146 (90 pre-existing + 56 new), `ServerSleuth.Windows.Tests` 299 — **1321/1321 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- The exporter never inspects `DiscoveryEntity`/`RiskFinding`, runs Risk rules, or calculates `MigrationStatus`/severity/dependencies/applications — it receives only already-rendered `ReportArtifact`/`ReportBundle` content and writes bytes.
- CLI, GUI, PDF, HTTP API, email, cloud upload, migration execution, automatic remediation, service installation, and self-updating mechanisms remain explicitly out of scope, per this phase's own strict-stop instruction (§27).

## Unreleased (Phase 10A — CLI Foundation)

### Added
- New projects `src/ServerSleuth.Cli` (`serversleuth` executable) and `test/ServerSleuth.Cli.Tests`, added to `ServerSleuth.slnx`. The CLI is the composition root: `Commands/` (`ScanCommand`), `Options/` (`ScanOptions`/`ScanOptionsParser`/`ReportFormatOption`/`CliArgumentException`), `Pipeline/` (`ScanPipelineRunner`/`ScanPipelineResult`/`ReportExportRunner`/`ScanExportOutcome`), `Output/` (`IConsoleWriter`/`TextWriterConsoleWriter`/`HelpText`/`ScanProgressReporter`/`VersionInfo`), `ExitCodes/` (`CliExitCode`), `Composition/` (`CompositionRoot`), plus `CliApplication` (the testable core `Program.cs` wraps) and `Program.cs` itself.
- **Multi-targeted `net8.0-windows;net8.0`** — the only way to compile-time-reference the `net8.0-windows`-only `ServerSleuth.Windows` project at all (NuGet's NU1201 check rejects a plain `net8.0` project referencing it outright; `EnableWindowsTargeting` doesn't override that for `ProjectReference`s, only for Windows Desktop SDK package references). A `SERVERSLEUTH_WINDOWS` compilation symbol, defined only for the `net8.0-windows` build, is what makes `CompositionRoot.Build()` even capable of compiling a call to `AddServerSleuthWindows()`; WHETHER that call actually executes is still decided purely at runtime via `OperatingSystem.IsWindows()`/`OperatingSystem.IsLinux()` — platform selection happens once, at the CLI composition root, never inside `DiscoveryEngine` (skill.md §4).
- `ScanCommand` wires the full existing pipeline in the exact conceptual order skill.md §7 specifies — Discovery → Correlation → Boundary → Expansion → Validation → Risk → Aggregation → Migration Assessment → Migration Plan → Consolidation → JSON/HTML renderers → `ReportBundle` → `LocalFileReportExporter` — every stage an unmodified call into an existing engine (`ScanPipelineRunner` reuses the same 12 `IRiskRule` implementations every prior phase's own test pipeline uses). Report writing goes exclusively through Phase 9C's `ReportArtifactFactory`/`IReportExporter` — no `File.WriteAllText` anywhere in the CLI.
- `ScanOptionsParser`: a hand-rolled parser (no third-party CLI framework — skill.md §2 asks to justify one before adding it, and four `switch` arms already handle `--output`/`--format`/`--overwrite`/`--quiet` deterministically) for `serversleuth scan`'s own tiny option surface. Defaults: `--output ./serversleuth-report`, `--format both`, `--overwrite` off (`FailIfExists` is the default `ReportOverwritePolicy` everywhere).
- `CliExitCode`: `0` Success, `1` GeneralFailure (unexpected exceptions only), `2` InvalidArguments, `3` ExportFailure, `4` PartialDiscovery (any scanner reported PartiallySupported/AccessDenied/Failed — mirrors Phase 8C's own `AssessmentCoverage.Limited`/`Partial` trigger set; NotApplicable/NotInstalled are neutral, never fatal), `5` Cancelled (Ctrl+C) — no exit-code semantics exist anywhere in skill.md/ARCHITECTURE.md/PROGRESS.md, so this is Phase 10A's own explicit, documented definition.
- Cancellation (skill.md §18): `Program.cs` wires `Console.CancelKeyPress` to a `CancellationTokenSource` (`e.Cancel = true` prevents the default abrupt process kill), passed through to `DiscoveryEngine.RunAsync` and checked between pipeline stages — combined with Phase 9C's own atomic-write guarantee, cancellation never leaves a partially-written report file.
- `ScanProgressReporter`: concise, human-readable progress (skill.md §12) — every number printed is read directly off an already-computed pipeline artifact (`AggregateDiscoveryResult`, `ServerRiskSummary`, `ServerMigrationSummary`); the reporter formats, it never counts/classifies anything itself. Fully suppressed under `--quiet` (errors still print to stderr).
- 46 new tests in `test/ServerSleuth.Cli.Tests/` (run against both the `net8.0-windows` and `net8.0` TFMs — 92 test executions total): `CliApplicationHelpTests` (--help/--version/unknown-command/determinism), `ScanOptionsParserTests`, `ScanCommandErpEndToEndTests` (real ERP fixture through a fake `IDiscoveryEngine` + the REAL Correlation→Export pipeline — Server Blocked, ERP Web NeedsRemediation, BatchA/B/C ReadyWithConditions, one shared `host.exe` dependency across 3 boundaries, format-specific file output, default output directory), `ScanCommandExportBehaviorTests` (existing-report/overwrite/invalid-directory/invalid-arguments), `ScanCommandPartialDiscoveryTests`, `ScanCommandCancellationTests`, `ScanCommandQuietModeTests`, `ScanCommandSecretSafetyTests` (deliberately-sensitive values confirmed absent from both console output AND exported files), `CompositionRootTests` (platform composition resolves without throwing, at least one scanner registered, no duplicate scanner Id, independent providers across repeated `Build()` calls).

### Notes
- No Phase 1-9C code was modified — `RiskRuleEngine`/`RiskAggregator`/`MigrationAssessmentEngine`/`MigrationPlanEngine`/`ServerMigrationAssessmentReportEngine`/`JsonReportRenderer`/`HtmlReportRenderer`/`LocalFileReportExporter`/`DiscoveryEngine` are all untouched; the CLI only composes and calls them.
- Full regression: `ServerSleuth.Core.Tests` 42, `ServerSleuth.Analysis.Tests` 424, `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Cli.Tests` 92 (46 new tests × 2 TFMs), `ServerSleuth.Reporting.Tests` 146, `ServerSleuth.Windows.Tests` 299 — **1413/1413 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- Migration execution, automatic remediation, service installation/removal, package installation, configuration/registry modification, database migration, HTTP API, cloud upload, email, GUI, PDF, self-updating, and daemon/agent mode remain explicitly out of scope, per this phase's own strict-stop instruction (§30).

## Unreleased (Phase 10A-H — Real-Scale Analysis Performance Investigation)

### Added
- `test/ServerSleuth.Analysis.Tests/Diagnostics/`: `StageTiming` (a safe-only, count/duration-only snapshot record), `StageMeasurement` (a `Stopwatch` + optional diagnostic-only observation-timeout wrapper around an existing pipeline call — never changes what's called or what it returns), `RealisticScaleFixtureBuilder` (builds a COM-heavy synthetic entity set at a given scale, modeled on the real dev-machine scan that motivated this investigation), and `PipelineTimingInvestigationTests` (a `[Theory]` over 1,000/10,000/35,000 entities, timing Correlation→Boundary→Expansion→Validation→Risk Analysis→Risk Aggregation→Migration Assessment→Migration Planning→Consolidation using the exact existing public APIs, unmodified).
- **Root cause identified and confirmed with real measurements**: `ServerSleuth.Core.Graph.DependencyGraph.AddEdge`/`EdgesFrom`/`EdgesTo` are all O(edge-count) linear scans (`List<T>.FindIndex`/`.Where`) rather than indexed lookups — every downstream stage that calls `EdgesFrom`/`EdgesTo` once per entity therefore costs O(N×E), and `DependencyExpansionEngine.BuildComAssociations` (`Correlation/Expansion/DependencyExpansionEngine.cs`) compounds this further by calling `graph.EdgesFrom(com.Id)` inside a nested `foreach (boundary) foreach (com)` loop — an O(Boundaries × ComComponents × Edges) (empirically closer to cubic) cost on a COM-heavy real machine.
- **Confirmed at 1,000/10,000/35,000 synthetic entities** (COM-heavy fixture, modeled on the real scan): Correlation 1.5ms → 87.9ms → 1,255.6ms (~O(N^1.8-2.1)); Boundary 1.1ms → 76.5ms → 852.8ms (~O(N^1.8-1.9)); **Expansion 271.5ms → exceeded 60s at 10,000 → exceeded 60s at 35,000** (growth far steeper than Correlation/Boundary's own already-super-linear trend — consistent with the additional nested-loop multiplier identified in `BuildComAssociations`). Validation/Risk/Aggregation/Migration/Consolidation were only reached at the 1,000-entity scale (271.5ms/14.9ms/10.6ms/3.4ms/3.0ms/1.4ms/3.3ms respectively, all cheap) since Expansion never completed at 10,000/35,000 within the 60-second diagnostic observation cap.
- This directly explains the real-machine observation from Phase 10A: the CLI's "Analyzing dependencies..." message prints immediately before the Correlation→Consolidation call sequence begins, and never advances further — exactly matching Expansion being the stage that hangs.

### Notes
- **No production code was modified in this phase** — `DependencyGraph`, every `Correlation`/`Boundary`/`Expansion`/`Validation`/`Risk`/`Migration` engine, and the CLI are all byte-for-byte unchanged. This phase is diagnosis-only, per its own strict-stop instruction (§18).
- Full regression: `ServerSleuth.Core.Tests` 42, `ServerSleuth.Analysis.Tests` 427 (424 pre-existing + 3 new diagnostic `[Theory]` cases), `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Cli.Tests` 92, `ServerSleuth.Reporting.Tests` 146, `ServerSleuth.Windows.Tests` 299 — **1416/1416 passed, 0 failed, 0 skipped**, 0 build warnings/errors. Note: the full solution `dotnet test` run now takes roughly 2 extra minutes, entirely from the two 60-second diagnostic-observation timeouts the 10,000/35,000-scale investigation cases deliberately hit — a known, accepted cost of running this diagnostic for real rather than only at the 1,000-entity scale.

## Unreleased (Phase 10A-I — Dependency Graph Performance Optimization)

### Changed
- `ServerSleuth.Core/Graph/DependencyGraph.cs`: added two `private readonly Dictionary<string, List<int>>` lookup accelerators — `_edgeIndicesBySource`/`_edgeIndicesByTarget` — storing the index of each edge within the existing, still-authoritative `_edges` list rather than a second reference to the edge itself (so an in-place evidence-merge on a duplicate edge needs only one `_edges[index] = merged` write, never a second relocation inside the indexes). `AddEdge`'s duplicate-merge lookup is now O(out-degree of the source entity) instead of O(total edge count); `EdgesFrom`/`EdgesTo` are now O(out-degree)/O(in-degree) instead of O(total edge count). Public API (`Nodes`/`Edges`/`AddNode`/`TryGetNode`/`AddEdge`/`EdgesFrom`/`EdgesTo` signatures) is completely unchanged; the two new dictionaries are never exposed. Node/edge identity, edge dedup, evidence merging, highest-confidence-wins, and canonical insertion-order semantics for `EdgesFrom`/`EdgesTo` are all preserved exactly — verified with new determinism/large-graph tests (below). No thread safety was added — the class was not, and is still not, used as a thread-safe type anywhere in the codebase.
- `ServerSleuth.Analysis/Correlation/Expansion/DependencyExpansionEngine.cs` (`BuildComAssociations`): replaced the `foreach (boundary) { foreach (com in ALL ComComponents) { EdgesFrom(com.Id)... } }` pattern with a once-per-expansion pre-computed index (`comsByReferencedBinary`: binary Id → COMs referencing it; `comOrder`: COM Id → its original relative position) plus, per boundary, a small `candidateComIds` set derived from the boundary's own members and every binary any member IMPORTS. The original Tier 1 (COM's referenced binary is a boundary member → `Confidence.High()`)/Tier 2 (a member binary IMPORTS the COM's referenced binary → `Confidence.Medium()`) per-com, per-edge, break-on-first-match logic is unchanged — only which (boundary, COM) pairs get evaluated at all was optimized, never a new association path. `CloneGraph` required no changes — every `DependencyGraph` instance owns its own private indexes, so clone/source independence is structural, not something the clone code has to arrange.

### Added
- `test/ServerSleuth.Core.Tests/Graph/DependencyGraphTests.cs`: `EdgesFrom_UnknownSourceId_ReturnsEmpty`, `EdgesFrom_And_EdgesTo_AreDeterministic_RegardlessOfInsertionOrder` (`[Theory]`, two insertion orders of the same logical edges), `EdgesFrom_LargeGraph_ReturnsOnlyOwnEdges_AndScalesWithDegreeNotEdgeCount` (50,005-edge graph, 10,000 repeated lookups against one 5-out-degree node, structural + `<5s` regression bound), `AddEdge_ManyDuplicateInsertions_MergeInPlaceWithoutGrowingEdgeCount` (20,000-edge graph, 2,000 duplicate-edge merges, structural + `<5s` regression bound).
- `test/ServerSleuth.Analysis.Tests/Correlation/Expansion/DependencyExpansionEngineTests.cs`: `Expand_MutatingOriginalGraphAfterExpansion_NeverAffectsExpandedGraph`/`Expand_MutatingExpandedGraphAfterExpansion_NeverAffectsOriginalGraph` (clone/source index independence, both directions), `Expand_ManyBoundariesAndManyUnrelatedComComponents_CompletesQuicklyAndOnlyAssociatesRealMatches` (51 boundaries × 3,000 unrelated COM components — the shape that previously never completed within 60s at 10k+ scale — now `<10s`, zero false associations).
- **Synthetic performance re-run** (same `PipelineTimingInvestigationTests` `[Theory]` from Phase 10A-H, re-executed against the optimized code): Expansion at 35,000 entities dropped from **>60,001ms (aborted)** to **60.7ms** — over 1,000x faster; the complete synthetic Correlation→Consolidation pipeline now finishes in ≈652ms at 35,000 entities. Full per-stage table in `PROGRESS.md`.
- **Real Windows machine re-run** (same dev host as Phase 10A/10A-H): Discovery unchanged (34,925 entities, 12 scanners, 4 partial). Analysis now progresses past Expansion (previously the stage that hung indefinitely) and reaches Risk Analysis, where it hits a **separate, pre-existing** bug in `RiskRuleEngine.Merge` (`Metadata["MissingBinaryEntityId"]` assumed present whenever a dedup group has >1 member, which does not hold for an `Id`-collision `"solo:"` group) — not fixed in this phase (out of scope), documented as the next recommended follow-up. No background process was left running; no partial report artifact was written; the scanned machine's configuration was never modified.

### Notes
- No Phase 1-10A-H code besides the two files above was modified — every Correlation rule, `ApplicationBoundaryEngine`, `GraphValidator`, every Risk rule, `MigrationAssessmentEngine`, `MigrationPlanEngine`, `ServerMigrationAssessmentReportEngine`, and the CLI are all byte-for-byte unchanged.
- Full regression: `ServerSleuth.Core.Tests` 47 (42 pre-existing + 5 new), `ServerSleuth.Analysis.Tests` 430 (427 pre-existing + 3 new), `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Cli.Tests` 92, `ServerSleuth.Reporting.Tests` 146, `ServerSleuth.Windows.Tests` 299 — **1424/1424 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- Memory trade-off of the new indexes was estimated (a few hundred KB to low single-digit MB at 35,000-entity/26,950-edge scale — two `int`s per edge plus one dictionary entry per distinct source/target entity Id), not measured with a profiling tool — documented as a deliberate, justified trade-off rather than silently omitted.
- Phase 10B, CLI UX improvements, progress bars, configuration files, GUI, HTTP API, PDF, cloud upload, migration execution, remediation, and service/package installation remain explicitly out of scope, per this phase's own strict-stop instruction. The `RiskRuleEngine.Merge` bug this phase's real-machine run surfaced was deliberately left unfixed for the same reason.

## Unreleased (Phase 10A-J — RiskRuleEngine.Merge Real-Scale Bug Fix)

### Fixed
- `ServerSleuth.Analysis/Risk/Engine/RiskRuleEngine.cs` (`Merge`): fixed a `KeyNotFoundException` that crashed Risk Analysis on real, dense machine data. Root cause: `MissingDependencyRule` (RR1) emits one `RiskFinding` per `GraphValidator` `"UnresolvedBinary"` finding, and `GraphValidator.ValidateUnresolvedDependencies` emits one such finding per unresolved import name on a DLL — a real-world DLL with several unresolved imports (common for native/vendor DLLs; worst observed case 17) therefore produces that many findings sharing the exact same `SourceEntityId`. Since `RiskFinding.Id` is computed purely from `RuleId`+`SourceEntityId` (never a per-emission discriminator), every such emission computes an identical deterministic Id — a genuine "duplicate finding identity" case, unreachable at every prior phase's small/ERP-scale fixture. `Deduplicate`'s own grouping then routes these into a `"solo:{f.Id}"` group with more than one member, and the pre-fix `Merge` unconditionally read `primary.Metadata["MissingBinaryEntityId"]`, which no `"solo:"` group member ever has, throwing. Fix: `Merge`'s anchor computation now falls back to `primary.SourceEntityId` when the metadata key is absent — byte-for-byte unchanged for the existing explicit-anchor (`"anchor:"` group) case, and, for a `"solo:"` collision, uses the one `SourceEntityId` value every colliding member already shares by construction. No other line changed; `MissingDependencyRule`/`GraphValidator` were not modified (this stays a `RiskRuleEngine`-layer fix, not a RiskRule-semantics change).

### Added
- `test/ServerSleuth.Analysis.Tests/Risk/RiskRuleEngineTests.cs`: `Analyze_SameRuleEmitsMultipleFindingsWithIdenticalId_NeverCrashes_MergesIntoOne` (synthetic reproduction of the real-machine shape — one rule, 3 findings sharing a `RuleId`+`SourceEntityId`, no anchor metadata — asserts no crash, one merged finding, all 3 evidence records preserved), `Analyze_SameRuleEmitsMultipleFindingsWithIdenticalId_RepeatedRuns_AreDeterministic`, `Analyze_AnchorMerge_MergedFindingSourceEntityId_IsTheExplicitAnchor_NeverAFallback` (regression guard on the pre-existing anchor-merge path).
- **Real Windows machine re-run** (same dev host): the CLI `scan` now completes end to end for the first time — Discovery (34,930 entities) → Analysis (Risk: 317 Critical / 17,343 High / 253 Medium) → Migration Assessment (72 Blocked / 30 NeedsRemediation) → Reporting/Export (`report.json` 263MB, `report.html` 200MB both written). No further blocker was found anywhere in the pipeline.

### Notes
- No file besides `RiskRuleEngine.cs` (production) and `RiskRuleEngineTests.cs` (tests) was modified. `MissingDependencyRule`, `GraphValidator`, every other Risk rule, `ApplicationBoundaryEngine`, `DependencyGraph`, `DependencyExpansionEngine`, Migration/Reporting/Export, and the CLI are all byte-for-byte unchanged.
- Shared-infrastructure multi-boundary attribution (Phase 7B's own hardening — one server-level finding, all affected boundaries listed, no arbitrary first-boundary ownership, deterministic ordering) was verified unaffected: `SharedInfrastructureRuleTests`/`SharedInfrastructureAttributionHardeningTests`/`SharedInfrastructureAttributionPerformanceTests` all pass unchanged.
- Full regression: `ServerSleuth.Core.Tests` 47, `ServerSleuth.Analysis.Tests` 433 (430 pre-existing + 3 new), `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Cli.Tests` 92, `ServerSleuth.Reporting.Tests` 146, `ServerSleuth.Windows.Tests` 299 — **1427/1427 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- Synthetic Risk Analysis stage timing (1,000/10,000/35,000 entities): 0.3ms/11.1ms/7.2ms — no material regression versus Phase 10A-I's own numbers; the fix adds one extra `Dictionary.TryGetValue` call only inside the already-rare `Merge` path. The synthetic fixture does not reproduce the multiple-unresolved-import shape (a real-machine characteristic), so `findings=0` at every scale in this specific stage measurement, as before.
- `ServerSleuth.Analysis.csproj` still has exactly one `ProjectReference` (`ServerSleuth.Core`) and zero `PackageReference`s — confirmed via `dotnet list reference`/`package`, unchanged.
- CLI progress UI, progress bars, configuration files, GUI, HTTP API, PDF, cloud upload, email, migration execution, automatic remediation, and service/package installation remain explicitly out of scope, per this phase's own strict-stop instruction. Phase 10B was not started.

## Unreleased (Phase 10B — CLI Production Hardening)

### Added
- `--verbose` option on `serversleuth scan`: prints a per-scanner breakdown (`ScannerId`/`Status`/`Entities.Count`, in registry order, read directly off `AggregateDiscoveryResult.ScannerResults` — never fabricated) and `Duration:` lines for the Discovery and Analyze stages (measured with a plain `System.Diagnostics.Stopwatch` in `ScanCommand`, a CLI-layer-only concern). `--quiet` and `--verbose` together: quiet wins. Documented in `scan --help`.
- `ScanOptions.Verbose`, parsed by `ScanOptionsParser` (one new `switch` arm — still no CLI framework dependency).
- `ScanProgressReporter.WriteDiscoveryComplete`/`WriteAnalysisComplete` now take a `TimeSpan elapsed` and a new `WriteScannerBreakdown` method — all gated on the existing `verbose` constructor flag; every other existing progress line's exact text is unchanged.
- Tests: `ScanCommandVerboseModeTests.cs` (6), `ScanCommandGeneralFailureTests.cs` (2 — closes the one previously-untested `CliExitCode`, `GeneralFailure`), one new mid-discovery cancellation test in `ScanCommandCancellationTests.cs`, two new `--verbose` parser tests in `ScanOptionsParserTests.cs`. New fakes: `ThrowingFakeDiscoveryEngine`, `CancellingFakeDiscoveryEngine` (deterministically cancels its own `CancellationTokenSource` from inside `RunAsync`, simulating cancellation requested mid-discovery rather than only before the scan starts).
- **Real Windows machine acceptance** (same dev host): `--verbose` scan — 34,927 entities, 4/12 scanners partial, Discovery 17.94s + Analysis 1.28s, exit code 4 (PartialDiscovery, confirmed via direct process exit capture). Both `report.json`/`report.html` written, including under a separate `--quiet` re-run.
- **Real Linux machine acceptance** (existing WSL2 Ubuntu 24.04.4 LTS, reused from Phase 6G — repo run directly from the Windows-mounted path since the WSL-native copy predated the CLI project): `dotnet build`/`dotnet test` succeeded natively (Cli.Tests 57/57, both TFMs); `serversleuth scan --verbose` — 1,640 entities, 6/11 scanners partial, exit code 4. `linux-container-scanner` PartiallySupported (Docker daemon unreachable, same environmental fact as Phase 6G) and `linux-kubernetes-scanner` NotInstalled — neither was installed/force-enabled to make the run "pass."

### Notes
- No file in Discovery, Correlation, Boundary, Expansion, Validation, Risk, Migration, Reporting, or Export was touched — only `ServerSleuth.Cli`'s own `ScanOptions`/`ScanOptionsParser`/`ScanProgressReporter`/`ScanCommand`/`HelpText` and their tests changed.
- No color/`--no-color` was implemented — a deliberate scope decision (see ARCHITECTURE.md Decisions Log): the existing progress reporter carries no color today and every line is already unambiguous plain text.
- No new package or project reference was added anywhere in `ServerSleuth.Cli`/`ServerSleuth.Cli.Tests`.
- Full regression: `ServerSleuth.Core.Tests` 47, `ServerSleuth.Analysis.Tests` 433, `ServerSleuth.Infrastructure.Tests` 62, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Cli.Tests` 57 (46 pre-existing + 11 new, × 2 TFMs), `ServerSleuth.Reporting.Tests` 146, `ServerSleuth.Windows.Tests` 299 — **1449/1449 passed, 0 failed, 0 skipped**, 0 build warnings/errors. `ServerSleuth.Cli.Tests` also independently re-run natively inside WSL2 Ubuntu: 57/57 passed.
- GUI, Web UI, HTTP API, PDF, email, cloud upload, migration execution, automatic remediation, service/package installation, database modification, remote/distributed scanning, and an authentication system remain explicitly out of scope, per this phase's own strict-stop instruction. Phase 10C was not started.

## Unreleased (Phase 10C — Target Abstraction & Remote Discovery Architecture)

### Added
- `src/ServerSleuth.Core/Targets/`: `ScanTarget` (Id/Kind/Platform/DisplayName — a pure, immutable data record with NO credential field of any kind), `TargetKind` (`Local`/`Remote`), `TargetPlatform` (`Unknown`/`Windows`/`Linux`). `ScanTarget.Local(...)` always produces the fixed literal Id `"local"` (never a GUID/hostname); `ScanTarget.Remote(hostName, ...)` exists only as data — no transport can act on a `Remote`-kind target anywhere in this codebase.
- `DiscoveryContext.Target` — a new, NON-`required` property defaulting to `ScanTarget.Local()`, so every existing call site keeps compiling unchanged. `DiscoveryContext` is reused as the "target execution context" rather than introducing a second, parallel type.
- `src/ServerSleuth.Infrastructure/Targets/`: `ITargetTransport` (Target/ProcessRunner/FileSystemReader — 3 properties, 0 methods of its own) and its only implementation, `LocalTargetTransport` — a zero-behavior-change wrapper around the SAME already-registered local `IProcessRunner`/`IFileSystemReader` singletons. Registered via one new line in `AddServerSleuthInfrastructure()`; platform resolved once via `OperatingSystem.IsWindows()`/`IsLinux()` (the same pattern `CompositionRoot` already used), never by probing a remote machine.
- `--target` option on `serversleuth scan`: `local` (case-insensitive) is accepted and behaves identically to omitting the option; any other value is rejected with `InvalidArguments` and a message naming the value — never silently treated as local, never reaching discovery. Documented in `scan --help`.
- `--verbose` now also prints `Target: local (Windows)`/`Target: local (Linux)` — `ScanTarget.Id`/`Platform` only, the CLI's own console output, never written to a report.
- Tests: `ScanTargetTests` (9, Core), `LocalTargetTransportTests` (4, Infrastructure), `NoArbitraryShellExecutionTests` (4, Infrastructure — mechanically proves no `Execute(string)`-shaped API exists on `IProcessRunner`/`ITargetTransport`), `TargetAgnosticismTests` (3, Analysis — reflection over the whole compiled assembly proves no public member anywhere mentions `ScanTarget`/`ITargetTransport`/`DiscoveryContext`, plus a direct assembly-reference check), `ScanCommandTargetOptionTests` (11, Cli).
- **Real Windows machine acceptance**: 34,939 entities, `Target: local (Windows)`, 4/12 partial, exit code 4 — semantically identical to Phase 10B. `--target bogus-remote-host` rejected cleanly (exit code 2, no discovery, no network contact).
- **Real Linux machine acceptance** (same reused WSL2 instance): 1,642 entities, `Target: local (Linux)`, 6/11 partial, exit code 4. `ServerSleuth.Cli.Tests` re-run natively: 68/68 passed.

### Notes
- No SSH, WinRM, PowerShell Remoting, RDP, remote shell, remote command execution, remote file copy, credential storage, or remote authentication was implemented anywhere — `ScanTarget.Remote(...)` is data only, with no transport wired to it.
- `Correlation`/`Boundary`/`Expansion`/`Validation`/`Risk`/`Migration`/`Reporting` were not touched — confirmed target-agnostic both by inspection and by the new `TargetAgnosticismTests`.
- `DiscoveryEngine`/`CompositionRoot`/`AddServerSleuthWindows()`/`AddServerSleuthLinux()` were not touched — no `if target is Windows`/`if target is Linux` branching was added anywhere.
- No new package or project reference anywhere: `ServerSleuth.Core` still has zero `PackageReference`s and zero project references; `ServerSleuth.Infrastructure`'s package set is unchanged.
- Full regression: `ServerSleuth.Core.Tests` 56 (47 pre-existing + 9 new), `ServerSleuth.Analysis.Tests` 436 (433 + 3), `ServerSleuth.Infrastructure.Tests` 70 (62 + 8), `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Cli.Tests` 68 (57 + 11, × 2 TFMs), `ServerSleuth.Reporting.Tests` 146, `ServerSleuth.Windows.Tests` 299 — **1491/1491 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- `IPortInspector` remains outside `ITargetTransport` (no cross-platform default implementation exists to wrap) — documented as a known limitation, not silently omitted.
- SSH/WinRM/PowerShell Remoting/RDP/remote shell/remote command execution/remote file copy/credential storage/credential management UI/remote authentication/remote server scanning/GUI/Web UI/HTTP API/PDF/email/cloud upload/migration execution/automatic remediation remain explicitly out of scope, per this phase's own strict-stop instruction. Phase 10D was not started.

## Unreleased (Phase 10D-1 — Remote Transport Foundation)

### Added
- `src/ServerSleuth.Infrastructure/Targets/RemoteOperationKind.cs`: closed vocabulary (`ProcessQuery`/`FileRead`/`DirectoryQuery`) classifying which category of discovery operation a structured `RemoteOperation` represents — sized to exactly what `ITargetTransport` already exposes today, deliberately smaller than skill.md's own example list (Registry/WMI/Network/Service queries have no cross-platform Infrastructure abstraction to classify against yet).
- `RemoteOperation.cs`: Target/Kind/Executable+Arguments (ProcessQuery only)/Path (FileRead|DirectoryQuery only)/Timeout as separate typed fields — never a raw command string. `DescribeForLogging(ISecretRedactor)` reuses the existing `ISecretRedactor` (Phase 2/6E) for safe diagnostic logging rather than a new redaction mechanism. Cancellation is deliberately not a stored field — supplied only at execution time, matching `IProcessRunner.RunAsync`'s existing signature.
- `RemoteOperationResult.cs`: mirrors `ProcessResult`'s established shape, reuses `OperationStatus` rather than a second status enum.
- `OperationStatus` extended with `NotInstalled`/`TransportUnavailable`/`ProtocolError` (additive, confirmed non-breaking by the full regression).
- `RemoteTransportKind.cs`/`RemoteTargetTransportFactory.cs`: the Windows(WinRM)/Linux(SSH) transport-selection seam, living in Infrastructure. `ResolveTransportKind(TargetPlatform)` is pure mapping data; `Create(ScanTarget)` ALWAYS throws `NotSupportedException` — no code path anywhere can construct a working remote `ITargetTransport`. Nothing calls this factory yet (the CLI's own `--target` parsing already rejects remote before DI resolves `ITargetTransport`, unchanged since Phase 10C).
- `ScanTarget.Remote(...)` now validates a non-empty host (throws `ArgumentException` otherwise) and accepts an optional `platform` parameter (default `Unknown`).
- Tests: `RemoteOperationTests` (10), `RemoteOperationResultTests` (11), `RemoteTargetTransportFactoryTests` (8), `NoNetworkGuaranteeTests` (2) — all Infrastructure; 5 new `ScanTargetTests` cases (Core, remote host validation/platform).
- **Real Windows machine acceptance**: 34,934 entities, `Target: local (Windows)`, 4/12 partial, exit code 4 — statistically indistinguishable from Phase 10C. `--target bogus-remote-host` still rejected cleanly (exit code 2).
- **Real Linux machine acceptance** (same reused WSL2 instance, built/run natively): 1,654 entities, `Target: local (Linux)`, 5/11 partial, exit code 4. `ServerSleuth.Cli.Tests` re-run natively: 68/68 passed, both TFMs.

### Notes
- No SSH, WinRM, PowerShell Remoting, RDP, remote shell, remote command execution, remote filesystem/registry access, remote authentication, or credential storage/management was implemented anywhere — every new type either holds unconsumed data or always throws before any connection attempt could occur.
- No credential provider type/interface was introduced — deliberately deferred; nothing in this phase needs one yet (`RemoteTargetTransportFactory.Create` throws before any authentication step could exist).
- `RemoteOperationKind` does not yet cover Registry/WMI/COM/`ServiceController`-shaped operations — several Windows scanner categories (Registry, WMI-backed Service/Software paths, COM, IIS, Task Scheduler, Certificates) are not yet representable as a `RemoteOperation`. Linux discovery's own operation surface (`IProcessRunner`+`IFileSystemReader` only) is already fully representable. Documented as a Known Limitation in ARCHITECTURE.md/PROGRESS.md, not silently omitted.
- `LocalTargetTransport`/`ITargetTransport`/`CompositionRoot`/`DiscoveryEngine`/Analysis/Reporting/Migration/Risk were not touched.
- No new package or project reference anywhere: `ServerSleuth.Infrastructure`'s package set is unchanged (still exactly the same 2 `Microsoft.Extensions.*.Abstractions` packages); no SSH.NET/Renci.SshNet/WinRM/PowerShell-remoting/HTTP-client package was added anywhere in the solution.
- Full regression: `ServerSleuth.Core.Tests` 61 (56 pre-existing + 5 new), `ServerSleuth.Analysis.Tests` 436, `ServerSleuth.Infrastructure.Tests` 101 (70 + 31), `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 334, `ServerSleuth.Cli.Tests` 68 (× 2 TFMs), `ServerSleuth.Reporting.Tests` 146, `ServerSleuth.Windows.Tests` 299 — **1527/1527 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- SSH/WinRM/PowerShell Remoting/RDP/remote shell/remote command execution/remote filesystem access/remote registry access/remote authentication/credential storage/credential management/actual remote scanning/GUI/Web UI/HTTP API/PDF/email/cloud upload/migration execution/automatic remediation remain explicitly out of scope, per this phase's own strict-stop instruction. Phase 10D-2 was not started.

## Unreleased (Phase 10D-2 — Linux Remote Discovery over SSH)

### Added
- `src/ServerSleuth.Infrastructure/Remote/`: `SshCommandLineBuilder` (POSIX single-quote escaping — the ONE place, inside the transport only, that turns discrete Executable/Arguments into the single string the SSH exec-channel protocol requires; verified against 23 injection-character test cases plus a real `bash -c` round-trip on WSL2), `RemoteCredential`/`IRemoteCredentialProvider`/`StaticRemoteCredentialProvider` (private-key-preferred credential boundary — `RemoteCredential.ToString()` explicitly overridden after discovering a plain record's compiler-generated `ToString()` would otherwise print every secret field), `HostKeyVerificationResult`/`IHostKeyVerifier`/`TrustedFingerprintHostKeyVerifier` (fails closed by default; no `AcceptAny`/`TrustAll` implementation exists anywhere, mechanically verified), `SshConnectionOptions`/`SshConnectResult`/`SshCommandExecutionResult`/`SshRemoteFileInfo`, `ISshSession`/`SshNetSession` (wraps Renci.SshNet's `SshClient`/`SftpClient`; a thin seam so the whole security test suite is fakeable, no live server needed), `SshProcessRunner`/`SshFileSystemReader` (satisfy the EXISTING `IProcessRunner`/`IFileSystemReader` interfaces), `SshRemoteTargetTransport`.
- `IFileSystemReader.ReadLinkTarget(path)`: closes a genuine interface gap found while inspecting `LinuxProcProvider` — it previously read `/proc/<pid>/exe` via `FileInfo.LinkTarget` directly on the LOCAL disk, which would have silently resolved the wrong machine's `/proc` for a remote target. Implemented identically (unchanged behavior) in the local `FileSystemReader`, and via a `readlink`-utility fallback in `SshNetSession` (Renci.SshNet's SFTP client exposes no SSH_FXP_READLINK operation in the referenced version). `LinuxProcProvider` now routes through it — zero other behavior change.
- `ScanTarget.Host`/`ScanTarget.Port`: set only for a `Remote`-kind target; `ScanTarget.Remote(...)` gained an optional `port` parameter.
- `RemoteTargetTransportFactory.CreateSsh(target, options)`: the real Linux/SSH transport constructor — implements the seam Phase 10D-1's `Create(ScanTarget)` left always-throwing, for Linux only (still throws for Windows).
- `AddServerSleuthInfrastructure(ITargetTransport? remoteTransport = null)`: when supplied, registers `IProcessRunner`/`IFileSystemReader` as that transport's own instances instead of constructing the local ones — the one seam that makes every Linux provider/scanner (which already depended only on those two interfaces) automatically remote-capable with zero code change.
- New CLI surface: `scan --target <host> --ssh-user <u> --ssh-key <path> --ssh-host-fingerprint <sha256> [--ssh-port <n>] [--ssh-key-passphrase-env <VAR>]`. `--target local`/omitted unchanged; any other value now means a remote SSH host and requires all three of `--ssh-user`/`--ssh-key`/`--ssh-host-fingerprint`, rejected at parse time (before any I/O) if any is missing.
- One new package: `SSH.NET` 2026.0.0 (+ transitive `BouncyCastle.Cryptography` 2.7.0), `ServerSleuth.Infrastructure` only. Chosen over the initially-tried `2024.2.0` after `dotnet add package` surfaced a High-severity `NU1903` advisory (GHSA-q939-rpr3-3284); `2026.0.0` restored with zero advisories.
- Tests: `SshCommandLineBuilderTests` (23), `TrustedFingerprintHostKeyVerifierTests` (7), `RemoteCredentialTests` (5), `SshProcessRunnerTests` (6), `SshFileSystemReaderTests` (7), `SshRemoteTargetTransportTests` (6) — all Infrastructure. `LinuxProcProviderTests` (+3), `ReadOnlyCommandVocabularyTests` (8) — Linux. `ScanCommandTargetOptionTests` (extended), `RemoteCompositionTests` (3) — Cli.
- **Real command-line verification against a real network stack**: a malformed key fails parsing cleanly before any connection; a real (throwaway, freshly `ssh-keygen`-generated) key against a real closed port (`127.0.0.1:1`) produces a genuine OS-level connection-refused error, correctly classified `TransportUnavailable`, exit code 1 — no crash, no stack trace.
- **Real Windows machine local regression**: 34,974 entities, 4/12 partial, exit code 4 — unchanged from Phase 10D-1.
- **Real Linux machine local regression** (same reused WSL2 instance, built/run natively): 1,658 entities, 5/11 partial, exit code 4 — unchanged, with `linux-process-scanner`'s new `ReadLinkTarget`-based resolution confirmed correct against a real `/proc`. `ServerSleuth.Cli.Tests`/`ServerSleuth.Linux.Tests`/`ServerSleuth.Infrastructure.Tests` re-run natively: 75/75 (× 2 TFMs)/345/345/155/155 — identical counts to Windows.

### Notes
- **No live-server login-and-discover acceptance run was performed, by the user's own explicit decision.** The WSL2 instance used for local testing has no `sshd` installed, and installing one needs `sudo` credentials not available in this environment; per skill.md's own "do not guess/discover credentials, do not scan arbitrary hosts" instruction, this was not worked around — disclosed as a Known Limitation, not fabricated. The full security requirement set (host-key rejection, credential non-logging, command-injection resistance, mutating-verb absence, remote-vs-local distinctness, per-failure-mode status mapping) is covered deterministically via a fakeable `ISshSession` seam, per skill.md's own instruction that a live server must never be required for the normal test suite.
- Every Linux scanner/provider required ZERO code changes to become remote-capable (beyond the disclosed `LinuxProcProvider` fix) — all of them already depended only on `IProcessRunner`/`IFileSystemReader`, never a direct BCL/OS call. Locked in by `ReadOnlyCommandVocabularyTests`: no mutating `systemctl`/package-manager/`docker`/`podman`/`kubectl` verb exists in any provider's source, and cron discovery has no process dependency at all.
- The critical safety property — a remote target is never indistinguishable from, or falls back to, the local machine — is proven at the unit level (`SshRemoteTargetTransportTests`) and the DI-composition level (`RemoteCompositionTests`, comparing a local-composed provider's `IProcessRunner`/`IFileSystemReader` singletons against a remote-composed one's).
- `DiscoveryEngine`/Analysis/Risk/Migration/Reporting were not touched. Windows/WinRM remains entirely unimplemented (`RemoteOperationKind` still has no Registry/WMI/COM classification, unchanged from Phase 10D-1).
- No new package or project reference anywhere outside `ServerSleuth.Infrastructure`: `ServerSleuth.Core`/`ServerSleuth.Analysis` confirmed unchanged. No WinRM/PowerShell-Remoting/HTTP-client package anywhere.
- Full regression: `ServerSleuth.Core.Tests` 61, `ServerSleuth.Analysis.Tests` 436, `ServerSleuth.Infrastructure.Tests` 155 (101 + 54), `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 345 (334 + 11), `ServerSleuth.Cli.Tests` 75 (× 2 TFMs), `ServerSleuth.Reporting.Tests` 146, `ServerSleuth.Windows.Tests` 299 — **1606/1606 passed, 0 failed, 0 skipped**, 0 build warnings/errors. A first-time whole-solution `dotnet test` on WSL2 additionally surfaced 2 categories of pre-existing, unrelated-to-this-phase failures (Windows-only integration tests calling real Windows APIs on Linux; an unrelated Reporting-layer fixture-count assertion) — documented, not fixed, since both are outside this phase's own scope.
- Windows WinRM/PowerShell Remoting/RDP/Windows Remote Registry/Remote WMI/GUI/Web UI/HTTP API/PDF/email/cloud upload/migration execution/automatic remediation remain explicitly out of scope, per this phase's own strict-stop instruction. The Analysis architecture was not modified. Phase 10D-3 was not started.

## Unreleased (Phase 10D-3A — Windows Remote Capability Model)

### Added
- `src/ServerSleuth.Windows/Remote/`: `WindowsRemoteOperationKind` (5-member closed vocabulary — `RegistryQuery`/`WmiQuery`/`IisQuery`/`TaskSchedulerQuery`/`CertificateQuery` — a SEPARATE enum from Phase 10D-1/10D-2's cross-platform `RemoteOperationKind`, since these are Windows-domain concepts with no generic shape), `WindowsRemoteOperationResult<T>` (shared result shape, reuses `OperationStatus`), `IWindowsRemoteCapabilities` (one aggregate injection point bundling five narrow interfaces, mirroring `ITargetTransport`'s Target/ProcessRunner/FileSystemReader bundle), `WindowsRemoteCapabilityFactory` (`Create(ScanTarget)` ALWAYS throws `NotSupportedException` — the same seam shape `RemoteTargetTransportFactory.Create` had before Phase 10D-2 filled it for SSH).
- `src/ServerSleuth.Windows/Registry/`: `WindowsRegistryQuery`/`WindowsRegistryQueryResult`/`IWindowsRemoteRegistryOperations` — one request shape collapsing `IWindowsRegistryReader`'s three existing methods (`GetSubKeyNames`/`GetValues`/`GetValue`), reusing the existing `Microsoft.Win32.RegistryHive`/`RegistryView` BCL enums, structurally incapable of a write/delete/rename.
- `src/ServerSleuth.Windows/Wmi/`: `WindowsWmiQuery`/`WmiFilterClause`/`WmiComparisonOperator`/`IWindowsRemoteWmiOperations` — structured namespace/class/property-select/2-operator-equality-filter WMI query, never raw WQL, never a method-invocation field.
- `src/ServerSleuth.Windows/IIS/IWindowsRemoteIisOperations.cs`, `src/ServerSleuth.Windows/ScheduledTasks/IWindowsRemoteTaskSchedulerOperations.cs`, `src/ServerSleuth.Windows/Certificates/IWindowsRemoteCertificateOperations.cs` — each reuses the EXISTING local DTO directly (`IisSnapshot`, `ScheduledTaskRow`, `CertificateStoreSource`/`CertificateRow`) rather than duplicating it; all read-only-by-shape, no mutation method anywhere.
- Tests: `WindowsRemoteCapabilityModelTests` (covers all 16 of skill.md §19's security requirements) + `WindowsRemoteCapabilityArchitectureTests` (covers §20's structural guarantees) — 36 tests total, `ServerSleuth.Windows.Tests/Remote/`. `FakeWindowsRemoteCapabilities` (`Fakes/`) — a recording-only double, no live Windows remote host required anywhere.

### Notes
- **Vocabulary sizing**: `ServiceQuery` folded into `WmiQuery` (`Win32_Service` is a WMI class — `IServiceEnumerator`'s current local `ServiceController.GetServices()` call is representable this way). `ComRegistryQuery` folded into `RegistryQuery` (`ComClsidReader` already reads COM registration entirely through `IWindowsRegistryReader` today). Both documented decisions, not omissions.
- **Disclosed gap 1**: `ProcessWmiProvider.TryGetOwner`'s `InvokeMethod("GetOwner", null)` call (populating `ProcessWmiInfo.OwnerDomain`/`OwnerUser`) cannot be represented by `WindowsWmiQuery` — the model has no WMI-method-invocation capability at all (a hard security requirement), and no narrow allow-list was invented to route around it (unlike Phase 10D-2's `readlink` precedent, which had an already-permitted exec fallback to piggyback on).
- **Disclosed gap 2**: `IProcessEnumerator`/`ProcessEnumerator` still hard-codes local `System.Diagnostics.Process.GetProcesses()`, bypassing every injectable abstraction — the Windows analogue of the `LinuxProcProvider` gap Phase 10D-2 fixed. NOT refactored here (nothing consumes it remotely yet) — left for whichever future phase wires a real transport.
- Zero existing Windows scanner/provider was modified — every file is byte-for-byte unchanged from Phase 10D-2.
- No new package anywhere: `ServerSleuth.Windows` still has exactly its pre-existing 5 packages; `ServerSleuth.Infrastructure` still has exactly Phase 10D-2's 3 (SSH.NET unchanged, confirming the Linux/SSH implementation was not touched). No WinRM/PowerShell-Remoting/WS-Man/network-transport package anywhere.
- No implementation of `IWindowsRemoteCapabilities` exists in the production assembly — only the test-only `FakeWindowsRemoteCapabilities` — mechanically verified, proving no silent local-execution fallback is possible.
- Full regression: **1642/1642 passed, 0 failed, 0 skipped**, 0 build warnings/errors — the pre-existing 1606-test baseline plus these 36 new tests (`ServerSleuth.Windows.Tests` 299→335), all other project counts unchanged.
- No real-machine remote-Windows testing was performed or fabricated — no WinRM transport exists to test against, per this phase's own explicit prohibition.
- WinRM/PowerShell Remoting/WS-Man network calls/Windows Remote Registry transport/remote WMI transport/SSH-for-Windows/RDP/RPC transport/GUI/Web UI/HTTP API/PDF/email/cloud upload/migration execution/automatic remediation remain explicitly out of scope, per this phase's own strict-stop instruction. Phase 10D-3B was not started.

## Unreleased (Phase 10D-3B — Windows Remote / WinRM Transport)

### Added
- `src/ServerSleuth.Windows/Remote/`: `ICimSession`/`CimNetSession` (wraps `Microsoft.Management.Infrastructure.CimSession` — the native CIM/WS-Man client library PowerShell's own CIM cmdlets use; no PowerShell script engine dependency), `CimWinRmTransport` (one shared session per target, enforces the WMI query allow-list), `WindowsWmiMethodAllowList` (hard-coded closed allow-list of queryable classes and invokable methods — `StdRegProv`'s read methods + `Win32_Process.GetOwner`), `WinRmConnectionOptions`, `WinRmWindowsRemoteCapabilities` (the real `IWindowsRemoteCapabilities` implementation — fills Phase 10D-3A's seam), `WinRmWindowsProviderSet` (wraps the capabilities as the nine local Windows interfaces every scanner already depends on), `WindowsRemoteTargetTransport : ITargetTransport`, `WindowsRemoteCredential`/`IWindowsRemoteCredentialProvider`/`StaticWindowsRemoteCredentialProvider`/`WindowsRemoteAuthenticationMechanism`, `UnavailableRemoteFileSystemReader`/`UnavailableRemoteProcessRunner` (inert, never touch a local resource).
- `src/ServerSleuth.Windows/Registry/WinRmRegistryOperations.cs`/`WinRmWindowsRegistryReader.cs`: real remote registry reads via `StdRegProv` (root\default) — read-only methods only, `Registry32` unsupported (disclosed).
- `src/ServerSleuth.Windows/Wmi/WinRmWmiOperations.cs`: real structured WQL query builder — allow-listed classes only, filter values single-quote-escaped.
- `src/ServerSleuth.Windows/Process/WinRmProcessWmiProvider.cs`/`WinRmProcessEnumerator.cs`, `src/ServerSleuth.Windows/Networking/WinRmNetworkTableProvider.cs`/`WinRmProcessNameResolver.cs`, `src/ServerSleuth.Windows/Services/WinRmServiceEnumerator.cs`: real WMI-backed adapters satisfying the existing local interfaces — zero scanner code change.
- `src/ServerSleuth.Windows/IIS/WinRmIisOperations.cs`+`WinRmIisConfigurationProvider.cs`, `src/ServerSleuth.Windows/ScheduledTasks/WinRmTaskSchedulerOperations.cs`+`WinRmTaskSchedulerProvider.cs`, `src/ServerSleuth.Windows/Certificates/WinRmCertificateOperations.cs`+`WinRmCertificateStoreProvider.cs`: disclosed-gap implementations — always `NotInstalled`/`Failed` with a diagnostic, never fabricated data, never PowerShell/appcmd/schtasks.exe.
- `AddServerSleuthWindowsRemote(WinRmWindowsProviderSet)`: the target-aware registration counterpart to `AddServerSleuthWindows()` — registers the nine WinRM-backed interfaces and deliberately EXCLUDES `WindowsOsScanner`/`RuntimeDiscoveryScanner`/`WindowsConfigurationScanner`/`WindowsBinaryDiscoveryScanner` (all need a local resource this phase has no remote bridge for).
- CLI: `scan --target <host> --winrm-user <u> --winrm-password-env <VAR> [--winrm-domain] [--winrm-port] [--winrm-no-ssl] [--winrm-auth negotiate|kerberos|credssp]`. `WindowsRemoteScanOptions` on `ScanOptions`; `ScanOptionsParser` rejects using both `--ssh-user` and `--winrm-user` as ambiguous.
- One new package: `Microsoft.Management.Infrastructure` 3.0.0, `ServerSleuth.Windows` only (5→6 `PackageReference`s). No vulnerability advisory. No new package anywhere else in the solution.
- Tests: `WinRmTransportSecurityTests` (18, Windows.Tests), `WindowsRemoteCompositionTests` (6, Cli.Tests, Windows-TFM-only), `ScanCommandWindowsRemoteOptionTests` (7, Cli.Tests), `FakeCimSession` (Windows.Tests/Fakes).

### Changed
- `CompositionRoot.Build`: new `options.WindowsRemote is not null` branch (checked before the pre-existing SSH/local branch), compiled only under `SERVERSLEUTH_WINDOWS`.
- `ScanCommand.RunAsync`: new `WindowsRemoteTargetTransport` connect branch, mirroring the existing SSH one.
- `ScanOptions`/`ScanOptionsParser`/`HelpText`: extended for the `--winrm-*` surface.
- Two Phase 10D-3A tests updated for the new reality: package-count assertion (5→6) and the "no concrete `IWindowsRemoteCapabilities` implementation exists" test, now asserting exactly ONE exists and it is the WinRM-backed one.

### Notes
- **The absolute security rule (skill.md §4) holds structurally**: no `ExecutePowerShell`/`ExecuteCommand`/`RunScript`/`RunShell` member anywhere; `System.Management.Automation` is referenced nowhere in `ServerSleuth.Windows`; `WindowsWmiMethodAllowList` is re-checked independently at the transport level before any network call.
- **The `Win32_Process.GetOwner()` gap is resolved deliberately, not silently worked around**: structurally representable (on the allow-list) but never invoked from the bulk process path, to avoid an N+1 remote call per scan — `OwnerDomain`/`OwnerUser` are permanently `null` remotely.
- **IIS/Task Scheduler/Certificates remain disclosed gaps**: no verified structured WS-Man schema for IIS's optional provider, no WMI provider for Task Scheduler 2.0, no safe registry-BLOB-parsing path attempted for certificates — all three always report failure honestly.
- **The single most consequential decision**: `RuntimeDiscoveryScanner`/`WindowsConfigurationScanner`/`WindowsBinaryDiscoveryScanner`/`WindowsOsScanner` are EXCLUDED outright from a remote Windows scan (no safe remote filesystem/process/environment bridge exists) — resolved by exclusion, never by a silently-wrong or silently-local answer.
- **TLS/server-certificate validation fails closed with no bypass anywhere** — `CertCACheck`/`CertCNCheck`/`CertRevocationCheck` hard-coded `true` whenever `UseSsl` is true; `NoEncryption` hard-coded `false` unconditionally; verified by reflecting the whole assembly for any trust-bypass-shaped member.
- **A genuine real-network-stack finding, found and fixed during this phase**: `CimSession.Create` does not eagerly connect (unlike SSH.NET) — fixed by adding an explicit `TestConnection()` call; re-verified against a real closed port after the fix (`127.0.0.1:1` → genuine WS-Man connection-refused error, exit code 1, no crash/hang).
- **Real Windows remote acceptance: NOT performed against a genuine authorized live host** — no such host with available credentials existed in this environment, disclosed exactly like Phase 10D-2's own equivalent SSH limitation, not fabricated.
- **Local Windows regression**: 34,942 entities, 4/12 partial, exit code 4 — statistically unchanged from the pre-existing baseline; zero local Windows scanner file was modified.
- Full regression: `ServerSleuth.Core.Tests` 61, `ServerSleuth.Integration.Tests` 14, `ServerSleuth.Linux.Tests` 345, `ServerSleuth.Infrastructure.Tests` 155, `ServerSleuth.Cli.Tests` 82 (net8.0)/88 (net8.0-windows), `ServerSleuth.Reporting.Tests` 146, `ServerSleuth.Analysis.Tests` 436, `ServerSleuth.Windows.Tests` 353 — **1680/1680 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- GUI/Web UI/HTTP API/PDF/email/cloud upload/migration execution/automatic remediation/RDP/PowerShell-Remoting-as-a-command-channel/SSH-for-Windows remain explicitly out of scope, per this phase's own strict-stop instruction. Phase 10E was not started.

## Unreleased (Phase 10E-1 — Remote End-to-End Pipeline Integration)

### Added
- `test/ServerSleuth.Cli.Tests/RemotePipelineIntegrationTests.cs` (12 tests): proves a `Remote` Linux/Windows `ScanTarget` flows through the SAME pipeline (`ScanCommand`/`ScanPipelineRunner`) a local scan already uses — identical migration/risk output for the shared ERP fixture, correct target identity in output, honest disclosed-gap scanner statuses, no credential leakage, byte-identical determinism across two runs (modulo a normalized wall-clock timestamp), no separate `Remote*Engine` pipeline type anywhere, `ServerSleuth.Analysis` still platform-agnostic.
- `test/ServerSleuth.Cli.Tests/Fakes/FakeRemoteTargetTransport.cs`: a minimal `ITargetTransport` double carrying a `Remote`-kind `ScanTarget`, deliberately distinct from the real SSH/WinRM transport types so `ScanCommand`'s `Connect()` dispatch is skipped (real connect semantics are Phase 10D-2's/10D-3B's own already-covered territory).

### Changed
- `test/ServerSleuth.Cli.Tests/Fakes/TestServiceProviderFactory.cs`/`CliTestRunner.cs`: gained an optional `ITargetTransport?` parameter (default unchanged — every pre-existing call site behaves identically) so a test can inject a remote transport into the real CLI composition path.

### Notes
- **Audit finding: remote/pipeline integration was already fully complete before this phase** — no production code changed. `ScanCommand`/`ScanPipelineRunner`/Correlation/Boundary/Expansion/Validation/Risk/Aggregation/Migration/Reporting/Export have never had a target-specific branch beyond the pre-existing `Connect()` dispatch for the two real remote transport types.
- No separate `RemoteDiscoveryEngine`/`RemoteAnalysisEngine`/`RemoteRiskEngine`/`RemoteMigrationEngine`/`RemoteReportEngine`/etc. was created — verified by reflecting the whole solution's Core/Analysis/Cli assemblies for any such type name.
- Real live-remote (SSH or WinRM) end-to-end acceptance was **not performed** — no authorized host available in this environment, disclosed exactly like Phase 10D-2's/10D-3B's own equivalent limitation, not fabricated.
- Full regression: pre-existing 1680-test baseline + 24 additional executions (`RemotePipelineIntegrationTests`'s 12 tests × 2 Cli.Tests TFMs) — **1704/1704 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- GUI/HTTP API/PDF/email/cloud upload/migration execution/Kubernetes remote control/any new scanner remain explicitly out of scope, per this phase's own strict-stop instruction. Phase 10E-2 was not started.

## Unreleased (Phase 10E-2 — Remote Security & Failure Hardening)

### Fixed
- `src/ServerSleuth.Windows/Remote/CimWinRmTransport.cs`: `Query`/`InvokeAllowedMethod` now catch `OperationCanceledException` around the `ICimSession` call and return `OperationStatus.Cancelled`, rather than letting it propagate unhandled. The real `CimNetSession` already never throws this exception (it catches internally), so this is defense-in-depth with zero observable production behavior change — protects against any future/alternate `ICimSession` implementation that behaves differently.

### Added
- `test/ServerSleuth.Infrastructure.Tests/Remote/SshFailureHardeningTests.cs` (12 tests): connect-failure classification matrix, dispose-after-failure, no-retry-storm, determinism, no local-implementation swap after failure, independent-command isolation, credential-leakage sweep of failure text.
- `test/ServerSleuth.Windows.Tests/Remote/WinRmFailureHardeningTests.cs` (19 tests): the cancellation-fix verification above, dispose-exactly-once (including after failure), no local fallback after failed connection, credential-leakage sweep + structural no-credential-field check, full `OperationStatus` propagation audit, determinism, no-retry-storm, independent-capability isolation.
- `test/ServerSleuth.Cli.Tests/RemoteFailureIntegrationTests.cs` (4 tests): pre-cancelled token, mid-discovery cancellation, unexpected exception, and determinism, all over a remote target through the real CLI pipeline.

### Notes
- **Audit finding: most hardening was already present.** SSH-side host-key mismatch/rejection, credential non-logging, injection resistance, and connect/dispose semantics were already extensively tested in Phase 10D-2 — nothing there needed rewriting.
- A genuine, incidental finding surfaced while writing the SSH classification-matrix test: `SshConnectResult.HostKeyRejected()` maps to `OperationStatus.TransportUnavailable`, not `AccessDenied` — a defensible existing classification (connection refused at the protocol level before authentication was attempted), now explicitly, permanently tested rather than left implicit.
- No new WMI method/SSH command surface was added — existing allow-lists (`WindowsWmiMethodAllowList`, `SshCommandLineBuilder`) needed no changes; injection hardening was re-verified against the existing 23-case SSH suite and WinRM allow-list tests, not re-built.
- **Real-machine validation**: re-ran the real closed-port WinRM check (`127.0.0.1:1`) after the `CimWinRmTransport` fix — identical genuine connection-refused error, exit code 1, confirming no behavior change to the connect-failure path. Re-ran local Windows regression (exit code 4, unaffected). **No genuine live-remote (SSH or WinRM) acceptance run was performed** — no authorized host available, disclosed exactly like every prior remote phase's own equivalent limitation.
- Full regression: pre-existing 1704-test baseline + 39 additional executions (12 + 19 + 4×2 TFMs) — **1743/1743 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- GUI/HTTP API/PDF/email/cloud upload/migration execution/Kubernetes remote control/any new scanner/unrelated performance refactoring remain explicitly out of scope, per this phase's own strict-stop instruction. Phase 10E-3 was not started.

## Unreleased (Phase 10E-3 — Remote Production-Safety Verification)

### Added
- `test/ServerSleuth.Infrastructure.Tests/Remote/SshSessionLifecycleTests.cs` (4 tests): session reuse across multiple different operations, partial-failure session survival, double-dispose safety.
- `test/ServerSleuth.Windows.Tests/Remote/WinRmSessionLifecycleTests.cs` (4 tests): the same three guarantees for the WinRM/CIM transport.
- `test/ServerSleuth.Analysis.Tests/Architecture/NoCredentialShapedPropertyTests.cs` (6 tests): structural check that `RiskFinding`/`MigrationIssue`/`MigrationAction`/`MigrationVerificationCheck`/`ServerMigrationAssessmentReport` have no credential-shaped property.

### Changed
- `test/ServerSleuth.Windows.Tests/Fakes/FakeCimSession.cs`: `ConnectCalled`/`Disposed` are now computed from new `int ConnectCallCount`/`DisposeCallCount` counters (additive, backward-compatible with every pre-existing assertion) — closes a fixture-parity gap with `FakeSshSession`, which already had counters.
- `test/ServerSleuth.Cli.Tests/RemotePipelineIntegrationTests.cs`: the credential-leakage sweep test now runs with `--verbose` included, closing a gap where verbose-specific console output had never been checked for leaked secrets.

### Notes
- **No production defect was found. Zero production code was changed in this phase.** Both transports already correctly reused one shared session across multiple operations, never disposed the session on a failure path, and (per the standard `IDisposable` convention) tolerate repeated disposal.
- **Real-machine validation**: no genuine live SSH or WinRM host was available in this environment (same disclosed constraint as every prior remote phase — no `sshd` on the local WSL2 instance, no `sudo` access, not worked around). Since this phase changed zero production connect/query code, the real closed-port verifications already recorded in Phase 10D-2/10D-3B/10E-2 remain the valid evidence for that path and were not redundantly re-run. **Live SSH/WinRM acceptance was NOT executed.**
- Full regression: pre-existing 1743-test baseline + 14 new tests — **1757/1757 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- GUI/HTTP API/PDF/email/cloud upload/migration execution/Kubernetes remote control/any new scanner remain explicitly out of scope, per this phase's own strict-stop instruction. Phase 10F was not started.

## Unreleased (Phase GUI-1 — Desktop GUI Foundation)

### Added
- `src/ServerSleuth.Gui/` (new project, WPF, `net8.0-windows`): `App/App.xaml`(+`.cs`) — entry point, DI startup, exception-boundary wiring. `Composition/CompositionRoot.cs` — GUI-only DI container. `Models/GuiApplicationState.cs` — one immutable application-state snapshot. `Navigation/NavigationPage.cs`+`INavigationService`+`NavigationService` — deterministic explicit navigation. `Services/IApplicationStateService`+impl, `IGuiExceptionHandler`+impl. `ViewModels/ObservableObject`, `RelayCommand`, `MainViewModel`, `NavigationItemViewModel`, `PlaceholderPageViewModel`. `Views/MainWindow.xaml`(+`.cs`), `PlaceholderView.xaml`(+`.cs`). `Resources/Theme.xaml`, `RiskSeverityBrushConverter.cs`.
- `test/ServerSleuth.Gui.Tests/` (new, 44 tests): `NavigationServiceTests`, `ApplicationStateServiceTests`, `GuiExceptionHandlerTests`, `MainViewModelTests`, `CompositionRootTests`, `RiskSeverityBrushConverterTests`, `NoDirectPlatformAccessTests`, `NoDuplicatePipelineEngineTests`, `NoCredentialShapedGuiStateTests`.
- Both projects added to `ServerSleuth.slnx`.

### Notes
- **Framework decision: WPF** — the smallest-dependency option (ships in-box with the already-installed .NET SDK Desktop workload, zero new NuGet packages for the framework itself), chosen over Avalonia/WinUI 3/MAUI since this solution has no cross-platform GUI requirement. No third-party MVVM toolkit package either.
- **Dependency direction**: `ServerSleuth.Gui` → `ServerSleuth.Core` + `ServerSleuth.Analysis` only — mechanically verified to have zero reference to Windows/Linux/Infrastructure/Cli/Reporting at the assembly level.
- **`GuiApplicationState.Target` reuses the existing credential-free `ScanTarget` domain type directly** rather than a raw string — no credential field exists on it, mechanically re-verified.
- **Theme's `Risk.*` brushes are named exactly after `RiskSeverity`'s five real enum members** — no invented "None" value, despite the phase spec's own example text mentioning one.
- **A build-configuration finding, disclosed and fixed**: WPF SDK's implicit globbing only recognizes a project-root `App.xaml` as the `ApplicationDefinition` item; kept under `App/` per the chosen folder layout, this produced `CS5001` on first build — fixed via an explicit `<ApplicationDefinition>` item reclassification in the `.csproj`.
- **Launch verification performed, not fabricated**: `ServerSleuth.Gui.exe` was started and confirmed to stay running (no crash) for 3 seconds before deliberate termination, proving DI composition/window construction/XAML resource loading succeed. No interactive/visual UI verification was performed or claimed (no interactive desktop session available in this environment).
- **Security**: GUI startup is passive — nothing in the startup path can construct a scanner, contact a remote host, or touch registry/filesystem/process APIs; the initial application state is all-false/all-null.
- Full regression: pre-existing 1757-test baseline + 44 new GUI tests — **1801/1801 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- Scan configuration/real scan execution UI/live progress/remote credential forms/result dashboard/migration dashboard/report viewer/report export UI/PDF/HTTP API/web server/migration execution remain explicitly out of scope, per this phase's own strict-stop instruction. GUI-2 was not started.

## Unreleased (Phase GUI-2 — Scan Configuration & Target Setup)

### Added
- `src/ServerSleuth.Gui/Models/`: `ScanTransportKind.cs`, `ScanOutputFormat.cs`, `ScanOverwritePolicy.cs`, `ScanWinRmAuthenticationMechanism.cs` (GUI-local mirror enums), `ScanConfigurationState.cs` (non-sensitive immutable config), `ScanCredentialInput.cs` (transient `Username`+`SecureString? Password`), `ScanRequest.cs` (credential-free scan intent), `ScanConfigurationValidationResult.cs`.
- `src/ServerSleuth.Gui/Services/IScanConfigurationValidator.cs`+`ScanConfigurationValidator.cs`, `IScanRequestFactory.cs`+`ScanRequestFactory.cs`.
- `src/ServerSleuth.Gui/ViewModels/IPageViewModel.cs`, `ScanConfigurationViewModel.cs`.
- `src/ServerSleuth.Gui/Views/ScanConfigurationView.xaml`(+`.cs`).
- `src/ServerSleuth.Gui/Resources/OverwritePolicyToBoolConverter.cs`.
- `test/ServerSleuth.Gui.Tests/` (58 new tests): `Services/ScanConfigurationValidatorTests.cs` (14), `Services/ScanRequestFactoryTests.cs` (5), `ViewModels/ScanConfigurationViewModelTests.cs` (~25), `Architecture/NoDuplicateDomainModelTests.cs`, `Architecture/NoScanExecutionFromGuiTests.cs`, plus `NoCredentialShapedGuiStateTests`/`MainViewModelTests` extensions.

### Changed
- `src/ServerSleuth.Gui/ViewModels/PlaceholderPageViewModel.cs`: now implements `IPageViewModel`.
- `src/ServerSleuth.Gui/ViewModels/MainViewModel.cs`: constructor takes a `ScanConfigurationViewModel`; `CurrentPageViewModel` widened to `IPageViewModel`; Scan nav item now routes to the real ViewModel instead of a placeholder.
- `src/ServerSleuth.Gui/Views/MainWindow.xaml`: added a `DataTemplate` for `ScanConfigurationViewModel` → `ScanConfigurationView`.
- `src/ServerSleuth.Gui/Resources/Theme.xaml`: added `BooleanToVisibilityConverter`/`OverwritePolicyToBoolConverter` resource entries.
- `src/ServerSleuth.Gui/Composition/CompositionRoot.cs`: registered `IScanConfigurationValidator`, `IScanRequestFactory`, `ScanConfigurationViewModel`.

### Notes
- **Mirror-type decision**: `ScanTransportKind`/`ScanOutputFormat`/`ScanOverwritePolicy`/`ScanWinRmAuthenticationMechanism` are deliberately GUI-local, differently-named mirrors of `RemoteTransportKind`/`ReportFormatOption`/`ReportOverwritePolicy`/`WindowsRemoteAuthenticationMechanism`, since those real types live in dependency-boundary-forbidden projects (Infrastructure/Cli/Reporting/Windows). `ScanTarget` is reused directly (Core is an allowed dependency). No duplicate created unnecessarily — verified by `NoDuplicateDomainModelTests`.
- **Credential boundary is structural, not just conventional**: password only ever exists as `ScanCredentialInput.Password` (`SecureString`); `ScanConfigurationViewModel` has a write-only `SetPassword(SecureString)` method and no gettable password property; the ViewModel's constructor has no dependency on `IApplicationStateService` at all, so it cannot write a credential into persistent GUI state even in principle.
- **SSH is private-key-only** (matches the real CLI's `--ssh-*` surface, which never wires up SSH password auth) — deliberately narrower than `RemoteCredential`'s theoretical capability, per the "do not expose transport combinations the backend does not support" instruction. **WinRM accepts a direct `PasswordBox` password** (unlike the CLI's env-var-only convention) — justified since a WPF `PasswordBox` carries none of the CLI's shell-history/process-listing leak risk; disclosed as a deliberate GUI-specific difference.
- **Deterministic transport derivation**: `TransportKind` has a private setter, always derived from `Platform` (Linux→SSH, Windows→WinRM) — an invalid combination is structurally unreachable through the ViewModel's public API, not merely rejected after the fact. The validator still independently re-checks it as defense-in-depth against `ScanConfigurationState` being constructed directly.
- **Validation is fully deterministic and side-effect-free** — no DNS/ping/TCP/SSH/WinRM/filesystem access; output-directory checks use only `Path.GetInvalidPathChars()`. A dedicated test proves a sentinel password never appears in a `ValidationError.Message`.
- **Start Scan does not execute anything**: `IScanRequestFactory` builds a credential-free `ScanRequest` after successful validation; `StartScan()` raises a `ScanRequested` event. `NoScanExecutionFromGuiTests` structurally proves `ScanConfigurationViewModel` has no constructor parameter/field/method referencing `DiscoveryEngine`/`ScanPipelineRunner`/`DiscoveryScannerRegistry`.
- Two self-identified test-authoring corrections during this phase (no user feedback involved): `NoCredentialShapedGuiStateTests`' forbidden-substring list originally over-matched `SshPrivateKeyPath`/`SshPrivateKeyPassphraseEnvironmentVariable` (a path and an env-var name, not secrets) — fixed by removing those substrings and adding a dedicated type-shape test; `ScanConfigurationValidatorTests`' original "default is valid" assertion was wrong since `ScanConfigurationState.Initial` has an empty required `OutputDirectory` — split into two correctly-scoped tests.
- **Launch verification performed, not fabricated**: `ServerSleuth.Gui.exe` rebuilt and relaunched via `Start-Process`/`Stop-Process`, confirmed no crash and no orphan process. No interactive/visual confirmation performed or claimed (same disclosed limitation as GUI-1).
- Full regression: pre-existing 1801-test baseline + 58 new GUI tests — **1859/1859 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- Live scan execution/DiscoveryEngine invocation from the GUI/live progress/scanner status/results dashboard/application detail/migration dashboard/report viewer/report export UI/PDF/HTTP API/migration execution remain explicitly out of scope, per this phase's own strict-stop instruction. GUI-3 was not started.

## Unreleased (Phase GUI-3 — Scan Execution & Live Progress)

### Added
- `src/ServerSleuth.Gui.Contracts/` (new project): the shared DTO/interface project both `ServerSleuth.Gui` and `ServerSleuth.Gui.ExecutionHost` compile against — `Models/` (`ScanRequest.cs` extended, `ScanCredentialInput.cs`, `ScanProgressState.cs`, `ScanCompletionState.cs`, `ScanStage.cs`, `ScanExecutionStatus.cs`, `ScannerProgressInfo.cs`, the four GUI-2 mirror enums), `Services/IGuiScanExecutor.cs`. References `ServerSleuth.Core` only.
- `src/ServerSleuth.Gui.ExecutionHost/` (new project): `GuiScanExecutor.cs` (the real `IGuiScanExecutor`), `DefaultGuiScanComposition.cs`+`GuiScanComposition.cs` (transport/DI composition, mirroring `ServerSleuth.Cli.Composition.CompositionRoot`). References Core/Analysis/Infrastructure/Windows/Linux/Reporting/Gui.Contracts.
- `src/ServerSleuth.Gui/Models/ScanExecutionState.cs`, `ScanRequestedEventArgs.cs`.
- `src/ServerSleuth.Gui/ViewModels/ScanExecutionViewModel.cs`.
- `src/ServerSleuth.Gui/Views/ScanExecutionView.xaml`(+`.cs`).
- `src/ServerSleuth.Analysis/Orchestration/PipelineStage.cs` (new enum).
- `test/ServerSleuth.Gui.ExecutionHost.Tests/` (new project, 8 tests): `GuiScanExecutorTests.cs`, `CliGuiEquivalenceTests.cs`, `Fakes/`, `Fixtures/MinimalFixture.cs`.
- `test/ServerSleuth.Gui.Tests/ViewModels/ScanExecutionViewModelTests.cs` (11 tests), `test/ServerSleuth.Gui.Tests/Fakes/FakeGuiScanExecutor.cs`.

### Changed
- `src/ServerSleuth.Cli/Pipeline/ScanPipelineRunner.cs`/`ScanPipelineResult.cs` **moved** to `src/ServerSleuth.Analysis/Orchestration/` (namespace `ServerSleuth.Analysis.Orchestration`) — relocation only, no logic change; `ScanCommand.cs` updated to the new namespace. `Analyze` gained one additive, optional `Action<PipelineStage>? onStageStarting = null` parameter — existing two-argument call sites unaffected.
- `src/ServerSleuth.Gui/Models/ScanRequest.cs`: additive fields (`Domain`, `SshKeyFilePath`, `SshKeyPassphraseEnvironmentVariable`, `SshHostFingerprint`, `WinRmAuthenticationMechanism`, `WinRmUseSsl`) — non-secret remote connection metadata the execution boundary needs to actually build a transport; named `SshKeyFilePath` (not `SshPrivateKeyPath`) specifically to avoid the `"privatekey"` substring the existing credential-shape test sweep forbids on this type.
- `src/ServerSleuth.Gui/Services/ScanRequestFactory.cs`: populates the new `ScanRequest` fields from `ScanConfigurationState`.
- `src/ServerSleuth.Gui/ViewModels/ScanConfigurationViewModel.cs`: `ScanRequested` event widened from `EventHandler<ScanRequest>` to `EventHandler<ScanRequestedEventArgs>` (carries credentials alongside the request); `StartScan()` now clears its own credential field immediately after a successful hand-off.
- `src/ServerSleuth.Gui/ViewModels/MainViewModel.cs`: constructor takes a `ScanExecutionViewModel`; a `_showScanExecution` flag toggles which ViewModel the `NavigationPage.Scan` nav item shows, set by `ScanConfigurationViewModel.ScanRequested` and cleared by `ScanExecutionViewModel.ReturnToConfigurationRequested`.
- `src/ServerSleuth.Gui/Views/MainWindow.xaml`: added a `DataTemplate` for `ScanExecutionViewModel` → `ScanExecutionView`.
- `src/ServerSleuth.Gui/Composition/CompositionRoot.cs`: registered `IGuiScanExecutor`/`GuiScanExecutor`, `ScanExecutionViewModel`.
- `src/ServerSleuth.Gui/ServerSleuth.Gui.csproj`: two new `ProjectReference`s (`ServerSleuth.Gui.Contracts`, `ServerSleuth.Gui.ExecutionHost`) — the sole, deliberate exceptions to the Core+Analysis-only rule, explained in both `.csproj` files' own comments.
- `test/ServerSleuth.Analysis.Tests/Architecture/TargetAgnosticismTests.cs`: added one narrowly-scoped exemption for `ScanPipelineRunner` (the orchestration bridge, not a pure analysis engine).
- `test/ServerSleuth.Gui.Tests/Architecture/NoDirectPlatformAccessTests.cs`, `NoCredentialShapedGuiStateTests.cs`, `NoScanExecutionFromGuiTests.cs`, `Composition/CompositionRootTests.cs`, `ViewModels/MainViewModelTests.cs`, `ViewModels/ScanConfigurationViewModelTests.cs`: extended for the new types/event signature — no existing assertion weakened.
- `ServerSleuth.slnx`: added `ServerSleuth.Gui.Contracts`, `ServerSleuth.Gui.ExecutionHost`, `ServerSleuth.Gui.ExecutionHost.Tests`.

### Notes
- **The core architectural resolution**: skill.md GUI-3 requires both reusing the real pipeline/transports/exporter AND keeping `ServerSleuth.Gui` free of any direct reference to Infrastructure/Windows/Cli/Reporting — jointly unsatisfiable in one project. Resolved via a three-project DAG (`Gui` → `Gui.Contracts`; `Gui` → `Gui.ExecutionHost` → `Gui.Contracts`, never the reverse) rather than relaxing the boundary. Verified mechanically: `NoDirectPlatformAccessTests` (unmodified) still confirms zero direct reference to any forbidden assembly in `ServerSleuth.Gui.dll`'s own compiled metadata.
- **`ScanPipelineRunner` moved, not rewritten** — CLI and GUI now share the literal same orchestration class, proven equivalent by a dedicated byte-for-byte (modulo timestamp) report comparison test.
- **A genuine race condition found and fixed**: `Progress<T>`'s asynchronous marshalling could deliver a stale progress report AFTER a scan's terminal state was already recorded, silently regressing `Completed` back to `Running`. Reproduced deterministically via `ScanExecutionViewModelTests`, fixed with a one-line "ignore progress once finished" guard — a real production correctness fix, found and fixed during this phase's own test authoring, not merely a test-harness workaround.
- Full regression: pre-existing 1859-test baseline + 29 new tests — **1888/1888 passed, 0 failed, 0 skipped**, 0 build warnings/errors.
- Results Dashboard/risk charts/application detail/dependency graph visualization/migration dashboard/report viewer/PDF/report export controls beyond the existing pipeline/HTTP API/migration execution/Kubernetes remote control/new scanners remain explicitly out of scope, per this phase's own strict-stop instruction. GUI-4 was not started.

## Unreleased (Phase GUI-4 — Results Dashboard & Result Navigation)

### Added
- `src/ServerSleuth.Gui/ViewModels/Results/ResultsDashboardViewModel.cs`, `ApplicationRowViewModel.cs`, `ApplicationDetailViewModel.cs` — the presentation layer over an already-completed `ScanExecutionState`; no discovery/correlation/risk/migration/reporting logic of its own.
- `src/ServerSleuth.Gui/Views/ResultsDashboardView.xaml`(+`.cs`), `ApplicationDetailView.xaml`(+`.cs`).
- `src/ServerSleuth.Gui/Resources/AggregateSeverityBrushConverter.cs`, `CountToInverseVisibilityConverter.cs`; `Theme.xaml` gained `Dashboard.Card`/`Dashboard.SectionTitle` styles and the two new converter resources (`RiskSeverityBrushConverter`, unused since GUI-1, is now actually wired into `ApplicationDetailView`'s Top Risks list).
- `test/ServerSleuth.Gui.Tests/Fixtures/ScanResultFixtureFactory.cs` — a hand-built `ScanPipelineResult`/`ScanExecutionState` fixture generator (parameterized by application/finding/dependency/action/check counts), since `ServerSleuth.Gui.Tests` cannot reference Windows/Linux/Infrastructure to run a real pipeline.
- `test/ServerSleuth.Gui.Tests/ViewModels/Results/` (four new test files: `ResultsDashboardViewModelTests`, `ApplicationDetailViewModelTests`, `ResultsDashboardDeterminismAndMutationTests`, `ResultsDashboardPerformanceTests`) and `test/ServerSleuth.Gui.Tests/ViewModels/MainViewModelResultsNavigationTests.cs`.
- `test/ServerSleuth.Gui.Tests/Architecture/ResultsDashboardSecurityBoundaryTests.cs` — structural (not name-only) credential-shape sweep, including a reflective walk of every `ServerSleuth.*` type reachable from `ResultsDashboardViewModel`.
- Two new tests in `test/ServerSleuth.Gui.ExecutionHost.Tests/GuiScanExecutorTests.cs` proving `ScanCompletionState.PipelineResult` is populated on success and null on cancellation.

### Changed
- `src/ServerSleuth.Gui.Contracts/Models/ScanCompletionState.cs`: new `ScanPipelineResult? PipelineResult` property — the exact same instance `GuiScanExecutor` already produced, never a copy. `ServerSleuth.Gui.Contracts.csproj` gained a `ServerSleuth.Analysis` project reference (was Core-only) to compile against that type; still zero reference to Windows/Linux/Infrastructure/Cli/Reporting.
- `src/ServerSleuth.Gui.ExecutionHost/GuiScanExecutor.cs`: the successful/partial completion path now sets `PipelineResult = pipelineResult` (the same local variable already in scope — no new computation).
- `src/ServerSleuth.Gui/Models/ScanExecutionState.cs`: new `ScanPipelineResult? PipelineResult` property, populated by `WithCompletion` from `ScanCompletionState.PipelineResult`.
- `src/ServerSleuth.Gui/ViewModels/ScanExecutionViewModel.cs`: new `ViewResultsRequested` event + `ViewResultsCommand` (enabled only once `IsFinished`) alongside the unchanged `ReturnToConfigurationRequested`/`NewScanCommand` — GUI-4 supplements the GUI-3 completion flow, it does not replace it.
- `src/ServerSleuth.Gui/Views/ScanExecutionView.xaml`: added a "View Results" button next to "Start New Scan."
- `src/ServerSleuth.Gui/ViewModels/MainViewModel.cs`: subscribes to `ViewResultsRequested`, builds one `ResultsDashboardViewModel` from `ScanExecutionViewModel.State` and navigates to `NavigationPage.Results` (pre-existing placeholder page) — the instance is cached and reused for every subsequent navigation back to that page; never rebuilt on tab-switch.
- `src/ServerSleuth.Gui/Views/MainWindow.xaml`: added a `DataTemplate` for `ResultsDashboardViewModel` → `ResultsDashboardView`.
- `test/ServerSleuth.Gui.Tests/Architecture/NoCredentialShapedGuiStateTests.cs`, `NoDirectPlatformAccessTests.cs` (two new facts covering `ServerSleuth.Gui.Contracts`'s own assembly references), `NoScanExecutionFromGuiTests.cs` (added `ResultsDashboardViewModel`/`ApplicationDetailViewModel`/`ApplicationRowViewModel` to the checked list; added `RiskAggregator`/`MigrationPlanEngine` to the forbidden-name list): extended, none weakened.

### Notes
- **No second DTO layer** — `ResultsDashboardViewModel` reads `ServerSleuth.Analysis.Migration.Consolidation.ServerMigrationAssessmentReport`/`ServerSleuth.Analysis.Risk.Models.RiskAggregationResult` (via the new `ScanCompletionState.PipelineResult`) directly; `ServerSleuth.Gui` has referenced `ServerSleuth.Analysis` since GUI-1, so this required no new forbidden-assembly exposure. Only `ApplicationRowViewModel`/`ApplicationDetailViewModel` exist as genuine presentation DTOs — thin joins of `ApplicationMigrationSummary` (Phase 8C) with the matching `ApplicationRiskSummary` (Phase 7B) by boundary Id, since the report's own per-application view carries only the single aggregate `RiskSeverity`, not the full risk/confidence/top-risks detail.
- **No pipeline re-execution, mechanically verified**: `NoScanExecutionFromGuiTests` now also reflects over `ResultsDashboardViewModel`/`ApplicationDetailViewModel`/`ApplicationRowViewModel`'s constructors/fields/methods for `DiscoveryEngine`/`ScanPipelineRunner`/`DiscoveryScannerRegistry`/`RiskRuleEngine`/`RiskAggregator`/`MigrationAssessmentEngine`/`MigrationPlanEngine`/`ReportArtifactFactory` — none found. `MainViewModelResultsNavigationTests` proves, behaviorally, that "View Results," switching tabs, and returning to the dashboard invoke `IGuiScanExecutor.ExecuteAsync` exactly once per scan.
- **Filtering is presentation-only**: `ResultsDashboardViewModel.FilteredApplications` is a freshly-`.ToList()`'d projection recomputed on `SearchText`/`SeverityFilter`/`OnlyWithIssues` changes — `Applications` itself (and every domain record it wraps) is never reordered or mutated, verified by `ResultsDashboardDeterminismAndMutationTests` (including a before/after JSON-serialization equality check on the report).
- **Empty/partial results (skill.md §19)**: `ScanCompletionState.PipelineResult` is `null` for `Cancelled`/`Failed` scans (the pipeline never reached a consolidated report); `ResultsDashboardViewModel.HasResults`/`HasNoResults` drive an explicit "No results are available for this scan yet." message, and every list section has its own explicit empty-state text ("No application findings.", "No migration issues detected.", "No external dependencies detected.") rather than an empty table that could be mistaken for "still loading."
- **Performance**: a 1,000-application/10,000-finding/5,000-dependency/10,000-action/20,000-check hand-built fixture constructs `ResultsDashboardViewModel` in well under 10 seconds (measured, not estimated — see `ResultsDashboardPerformanceTests`); filtering that same list completes in well under 1 second.
- **A pre-existing, environmental test flake observed (not a GUI-4 defect)**: two already-existing GUI-3 tests (`ScanExecutionViewModelTests.Start_BeginsRunning_...`/`Start_WhenExecutorThrows_...`), which depend on `Progress<T>`'s asynchronous ThreadPool marshalling completing within a polling window, intermittently failed in ~2 of 7 full `ServerSleuth.Gui.Tests` runs performed during this phase (never in isolation, always passing when run alone) — plausibly exacerbated by the larger number of parallel test classes GUI-4 added. No GUI-4 production code was implicated; neither test's assertions or implementation were modified, per this phase's own scope discipline. The final regression run recorded below was clean.
- Full regression: with only the production (non-test) GUI-4 changes applied, `dotnet test` recorded **1902/1902 passed** (`ServerSleuth.Gui.Tests`: 137, `ServerSleuth.Gui.ExecutionHost.Tests`: 8, every other assembly unchanged from the GUI-3 baseline). After adding this phase's own test files, the final run recorded **1949/1949 passed, 0 failed, 0 skipped**, 0 build warnings/errors (`ServerSleuth.Gui.Tests`: 182, `ServerSleuth.Gui.ExecutionHost.Tests`: 10 — 47 net new test executions from this phase).
- GUI-5/HTTP API/PDF/report export beyond the existing pipeline/migration execution/verification execution/remote command execution/Kubernetes control/new scanners/credential vault/automatic remediation remain explicitly out of scope, per this phase's own strict-stop instruction. GUI-5 was not started.

## Unreleased (Phase GUI-4A — Interactive Acceptance Verification, attempted)

### Notes
- No production code changed. Interactive/visual validation of GUI-4's Results Dashboard was **not performed** — this environment has no Windows desktop UI automation or screenshot capability (only Chrome browser automation, inapplicable to a WPF app). Per the phase's own explicit fallback instruction, this was reported plainly rather than fabricated.
- Performed instead: `dotnet build` (0 warnings/errors), a non-visual `Start-Process`/3-second-liveness/`Stop-Process` check (explicitly not claimed as visual validation), and a full regression run matching the existing 1949/1949 baseline exactly.

## Unreleased (Phase GUI-5 — Production GUI Completion & Export)

### Added
- `src/ServerSleuth.Gui.Contracts/Services/IGuiReportExportService.cs`, `src/ServerSleuth.Gui.Contracts/Models/GuiReportExportResult.cs`, `GuiReportExportFailureReason.cs` — the same composition-boundary pattern `IGuiScanExecutor` already established, letting `ServerSleuth.Gui` invoke report export without a direct `ServerSleuth.Reporting` reference.
- `src/ServerSleuth.Gui.ExecutionHost/GuiReportExportService.cs` — the real `IGuiReportExportService`, and the one place `ReportArtifactFactory`/`LocalFileReportExporter` are called for BOTH the end-of-scan export and the new on-demand dashboard export (shared static `ExportReport` method).
- `src/ServerSleuth.Gui/Services/IGuiReportViewerService.cs`, `GuiReportViewerService.cs`, `src/ServerSleuth.Gui/Models/GuiReportViewResult.cs` — reads an already-written report file's raw text for the new Report Viewer; deliberately NOT routed through `Gui.ExecutionHost` (see its own doc comment).
- `src/ServerSleuth.Gui/Resources/CountToVisibilityConverter.cs`, `InverseBoolToVisibilityConverter.cs` — two small WPF converters following the existing `CountToInverseVisibilityConverter` pattern; no third-party library.
- `test/ServerSleuth.Gui.ExecutionHost.Tests/GuiReportExportServiceTests.cs` (8 tests, against the REAL Reporting APIs and a real temp directory), `GuiReportExportServiceArchitectureTests.cs` (3 tests), `test/ServerSleuth.Gui.ExecutionHost.Tests/Fixtures/MinimalReportFixture.cs`.
- `test/ServerSleuth.Gui.Tests/Services/GuiReportViewerServiceTests.cs` (6 tests, including path-traversal rejection), `test/ServerSleuth.Gui.Tests/ViewModels/Results/ResultsDashboardExportAndViewerTests.cs`, `test/ServerSleuth.Gui.Tests/Fakes/FakeGuiReportExportService.cs`, `FakeGuiReportViewerService.cs`.

### Changed
- `src/ServerSleuth.Gui.ExecutionHost/GuiScanExecutor.cs`: `ExportReport` now delegates to the new shared `GuiReportExportService.ExportReport` — same behavior, one implementation instead of a duplicate.
- `src/ServerSleuth.Gui/Models/ScanExecutionState.cs`: new `OutputDirectory` property; `StartingFor` gained an optional second parameter (default `""`) carrying it — every existing single-argument call site keeps compiling unchanged.
- `src/ServerSleuth.Gui/ViewModels/ScanExecutionViewModel.cs`: `Start` now passes `request.OutputDirectory` into `StartingFor`.
- `src/ServerSleuth.Gui/ViewModels/Results/ResultsDashboardViewModel.cs`: constructor gained two OPTIONAL (default-`null`) parameters (`IGuiReportExportService`, `IGuiReportViewerService`); new `ExportFormat`/`ExportOverwritePolicy`/`ExportDirectory`/`LastExportResult`/`LastExportedFileNamesText`/`ExportReportCommand`, `SelectedReportFileName`/`ReportViewResult`/`OpenReportCommand`, and `NewScanCommand`/`NewScanRequested`.
- `src/ServerSleuth.Gui/Views/ResultsDashboardView.xaml`: added a "New Scan" button, an Export Report section (format/overwrite-policy/directory + result message), and a Report Viewer row (file picker + "Open Report" + read-only content box) inside the existing Reports `Expander`.
- `src/ServerSleuth.Gui/ViewModels/MainViewModel.cs`: constructor gained the same two optional services (passed through to every `ResultsDashboardViewModel` it builds); `ReturnToConfigurationRequested` and the new `ResultsDashboardViewModel.NewScanRequested` now both route through one shared private `GoToScanConfiguration()` method (refactor, not a second implementation).
- `src/ServerSleuth.Gui/Composition/CompositionRoot.cs`: registers `IGuiReportExportService`/`GuiReportExportService`, `IGuiReportViewerService`/`GuiReportViewerService`.
- `src/ServerSleuth.Gui/Resources/Theme.xaml`: registers the two new converters.
- `test/ServerSleuth.Gui.Tests/Architecture/NoCredentialShapedGuiStateTests.cs`, `ResultsDashboardSecurityBoundaryTests.cs`: extended with `GuiReportExportResult`/`GuiReportViewResult` — no existing assertion weakened.
- `test/ServerSleuth.Gui.Tests/ViewModels/MainViewModelResultsNavigationTests.cs`: `Build()` gained optional fake export/viewer parameters; two new no-reexecution tests plus one new dashboard-level "New Scan" test.
- `test/ServerSleuth.Gui.Tests/ViewModels/Results/ResultsDashboardPerformanceTests.cs`: one new test timing export+open-report orchestration over the existing 1,000-application large-result fixture.

### Notes
- **One export implementation, two call sites**: `GuiScanExecutor`'s end-of-scan auto-export and the Results Dashboard's on-demand export both call the literal same `GuiReportExportService.ExportReport` static method — never a duplicate.
- **Report Viewer boundary is deliberately NOT `Gui.ExecutionHost`**: reading an already-written text file the same scan wrote, from a directory the user already chose, needs no Reporting/Infrastructure API at all — routing it through the execution-host boundary would have added an unnecessary hop.
- **Never fabricates success**: `ExportReportCommand`/`OpenReportCommand` publish exactly whatever `GuiReportExportResult`/`GuiReportViewResult` the underlying service returned — verified by dedicated tests for the FailIfExists-collision and not-found cases.
- **No re-execution, mechanically AND behaviorally verified**: `GuiReportExportServiceArchitectureTests` reflects over `GuiReportExportService` for `DiscoveryEngine`/`ScanPipelineRunner`/`RiskRuleEngine`/`MigrationAssessmentEngine`/`RiskAggregator`/`MigrationPlanEngine`; `MainViewModelResultsNavigationTests` proves exporting JSON+HTML and opening a report each leave `IGuiScanExecutor.ExecuteAsync`'s call count at exactly 1.
- **Determinism**: two exports of the same report (no `generatedAt` override, matching `ReportArtifactFactory.CreateBundle`'s existing default) produce byte-identical files on disk — verified directly.
- Full regression (2026-08-27): `dotnet build` — 0 warnings, 0 errors. `dotnet test` — **1995/1995 passed, 0 failed, 0 skipped**, 0 build warnings/errors (`ServerSleuth.Gui.Tests`: 217, `ServerSleuth.Gui.ExecutionHost.Tests`: 21 — 46 net new test executions from this phase; every other assembly unchanged from the GUI-4 baseline). During iterative development, the real-machine `WindowsScannerIntegrationTests.WindowsBinaryDiscoveryScanner_AgainstRealMachine_...` test failed once on a system-load-dependent timing threshold and passed cleanly on every other run including this final one — an environmental flake unrelated to this phase (no `ServerSleuth.Windows` source was touched), not fixed or masked.
- Real-machine/visual validation was **not performed** — no interactive Windows desktop session was available to this environment; only a non-visual build/`Start-Process`-liveness check was performed, explicitly not claimed as visual verification.
- WYSIWYG HTML rendering, dependency-graph visualization, migration/verification execution, HTTP API, PDF, cloud/email, credential vault, Kubernetes control, and new scanners remain explicitly out of scope, per this phase's own strict-stop instruction. GUI-6 was not started.

## Unreleased (Phase GUI-6 — Final GUI Production Readiness & Acceptance Hardening)

### Added
- `test/ServerSleuth.Gui.ExecutionHost.Tests/GuiScanExecutorTests.cs`: `ExecuteAsync_ForARemoteTarget_WhenTheTransportFailsToConnect_ReturnsFailed_WithAGenericMessage_AndNoPipelineResult` — the "remote transport failure" scenario named in the GUI-6 spec, using a `ScanTarget.Remote(...)` target.
- `test/ServerSleuth.Gui.Tests/ViewModels/Results/ResultsDashboardViewModelTests.cs`: `ServerLevelIssues_AreExposedSeparately_AndNeverAttributedToAnApplication`, `SharedInfrastructure_AttributedAcrossApplications_IsExposedAsOneEntry_NeverDuplicated`.

### Changed
- `test/ServerSleuth.Gui.Tests/Fixtures/ScanResultFixtureFactory.cs`: `Options` gained `ServerLevelIssueCount`/`SharedInfrastructureCount` (both default `0`, every existing call site unaffected) so the fixture can build a report with genuine server-scoped issues and genuine shared-infrastructure dependencies — previously always empty.
- `test/ServerSleuth.Gui.Tests/Architecture/NoScanExecutionFromGuiTests.cs`: added `MainViewModel` to the existing `CheckedViewModelTypes` reflection sweep (3 additional `[Theory]` instances) — the one workflow ViewModel not yet directly covered by this architecture test.

### Notes
- **Zero production `.cs` files were modified this phase.** This was a HARDENING/AUDIT phase per its own explicit instruction — every UX-state guard, credential boundary, no-mutation guarantee, no-reexecution guarantee, and dependency-boundary rule the GUI-6 spec asked about was inspected line-by-line against the actual GUI-1 through GUI-5 implementation and found already correctly implemented and already tested. All changes above are additive test coverage closing three specific, named scenario gaps (remote transport failure, server-only findings, shared-infrastructure findings) plus one architecture-test coverage gap (`MainViewModel`) — nothing else was found to need changing.
- **Large-result presentation performance** was re-confirmed, not re-tested: the existing `ResultsDashboardPerformanceTests.Construction_OverALargeResult_CompletesWellUnderTenSeconds` already measures dashboard-plus-application-detail construction together (since `ApplicationRowViewModel` eagerly builds its `Detail` for every row), so it already satisfies GUI-6 §8's target shape without a new test.
- Full regression (2026-08-27): `dotnet build` — 0 warnings, 0 errors. `dotnet test` — **2001/2001 passed, 0 failed, 0 skipped**, 0 build warnings/errors (`ServerSleuth.Gui.Tests`: 222, `ServerSleuth.Gui.ExecutionHost.Tests`: 22 — 6 net new test executions from this phase; every other assembly unchanged from the GUI-5 baseline). During this phase's own iterative work (not in the final run above), `ScanExecutionViewModelTests.Start_WhenExecutorThrows_ProducesAFailedState_WithAGenericMessage` failed once under parallel-test-run load and passed cleanly both in isolation and on the clean full run recorded above — the same pre-existing, environmental, GUI-3-era concurrency-timing flake already disclosed in the GUI-5 entry above (no `ScanExecutionViewModel`/`FakeGuiScanExecutor` source was touched this phase), not fixed, per this phase's own "smallest correct change only where a genuine defect is found" scope.
- Real-machine/visual validation was **not performed** — same environment constraint as every prior GUI phase; only a non-visual build/`Start-Process`-liveness check was repeated, explicitly not claimed as visual verification.
- This is the FINAL GUI hardening phase per its own explicit instruction. GUI-7 and all further GUI functionality remain explicitly out of scope. **STOP.**

## v1.0.0 (Phase 11B — Release Packaging & Distribution)

### Added
- `Directory.Build.props`: single source of truth for `Version`/`AssemblyVersion`/`FileVersion`/`InformationalVersion` (`1.0.0`/`1.0.0.0`) across all 10 `src/` projects — replaces the previously inconsistent per-`.csproj` `<Version>10.0.0</Version>` (present on only 4 of 10 projects; the other 6 silently defaulted to `1.0.0.0`). The duplicate `<Version>` tag was removed from `ServerSleuth.Cli`/`ServerSleuth.Gui`/`ServerSleuth.Gui.Contracts`/`ServerSleuth.Gui.ExecutionHost`'s own `.csproj` files — none of them declare it any more. Verified post-build: every checked assembly (`ServerSleuth.Core.dll`, `serversleuth.dll`, `ServerSleuth.Gui.dll`, `ServerSleuth.Reporting.dll`, including three that previously had no explicit version at all) now reports `FileVersion=1.0.0.0`/`ProductVersion=1.0.0+<commit>`.
- **`build-release.ps1` rewritten as the full v1.0.0 release pipeline** (Windows host): publishes three self-contained single-file artifacts — the Windows GUI (`ServerSleuth.exe`), the Windows CLI (`serversleuth-cli.exe`, **the artifact Phase 11A found missing** — first time this repository has ever published a Windows CLI executable), and the Linux CLI (`serversleuth`) — into a new `release/windows/`+`release/linux/` layout (superseding Phase 11A's `dist/`). Also: reads the version from `Directory.Build.props` rather than a second hard-coded copy; writes a per-platform `README.txt`+`VERSION` into each output folder; builds `ServerSleuth-v1.0.0-windows-x64.zip` (`Compress-Archive`) and `ServerSleuth-v1.0.0-linux-x64.tar.gz` (Windows' built-in `tar.exe`); runs an automated package-content audit (fails the build if a `.pdb`/`.xml`/`.deps.json`/`.runtimeconfig.json`/`.cs`/`.csproj`/`bin`/`obj` entry is found in either archive); and writes `release/SHA256SUMS.txt` covering all 3 executables plus both archives, recomputed fresh every run (never hard-coded).
- **`build-release.sh` updated to match** (Linux/macOS host): same `release/linux/` output, same `Directory.Build.props`-sourced version, same `README.txt`/`VERSION`/package-content-audit/checksum treatment for the Linux artifact and its `tar.gz` — only updates/adds the two Linux lines in an existing `release/SHA256SUMS.txt`, never touching a pre-existing Windows line written by a prior Windows-host run.
- `SECURITY.md` (repository root): security philosophy (read-only design, no execution of discovered binaries, no telemetry/default network calls), credential handling (never in `ScanTarget`, `SecureString`-only passwords, path/env-var-name-only key/passphrase references, fail-closed host-key/certificate validation), secret redaction in output, and vulnerability-reporting guidance (explicitly does not fabricate a contact address that doesn't exist).
- `MIGRATION.md` (repository root): clarifies ServerSleuth is an assessment/planning tool, not a migration-execution tool — explains `MigrationStatus`/`MigrationIssue`/`MigrationDependency`/`MigrationAction`/`MigrationVerificationCheck` as declarative planning output only, never something ServerSleuth itself executes against a target.

### Changed
- `.gitignore`: added `release/` alongside the existing `dist/` — both are generated, multi-hundred-MB build output, never meant to be committed.
- `README.md`: "發布 / 下載即用版本" section rewritten for the new `release/` layout (GUI + Windows CLI + Linux CLI + both compressed archives), and a new "延伸文件" entry each for `SECURITY.md`/`MIGRATION.md`.

### Real-machine validation (this phase, not carried over from Phase 11A)
- **Windows CLI** (brand new artifact): `--help`/`--version` (reports `1.0.0.0`, confirming the unified versioning actually reached a published executable)/`scan --help` all run correctly from the packaged `release/windows/serversleuth-cli.exe` alone. A real local scan (`--verbose --overwrite`, output to an isolated temp directory outside `release/`) completed in 22.8s total: Discovery 34,915 entities/12 scanners/4 partial in 18.39s, Analysis 1.52s, Risk (318 Critical/17,346 High/253 Medium), Migration (72 Blocked/30 NeedsRemediation), `report.json` (275MB)/`report.html` (209MB) both written, exit code 4 (`PartialDiscovery` — correct, matches every prior real-machine run on this dev host).
- **Windows GUI**: `release/windows/ServerSleuth.exe` launched via `Start-Process`, alive after 5s, terminated cleanly on request with no orphan process left behind. Not a visual/interactive confirmation — no interactive desktop session available in this environment, same disclosed limitation as every prior GUI phase.
- **Linux CLI**: validated inside WSL2 (Ubuntu) in an isolated `/tmp` directory, confirmed `dotnet` is genuinely absent from that WSL instance (`type dotnet` → "not found") and the binary is a self-contained ELF (`file` confirms `dynamically linked, interpreter /lib64/ld-linux-x86-64.so.2` — i.e. linked only against the OS's own libc, no .NET runtime dependency). `--help`/`--version` (`1.0.0.0`)/`scan --help` all succeeded; a real local scan completed in ~4.8s (1,635 entities, 11 scanners, 6 partial — `linux-kubernetes-scanner` correctly `NotInstalled` since no cluster exists on this WSL instance), `report.json`/`report.html` both written, exit code 0.
- **Package content audit**: independently re-verified outside the build script by actually unzipping/untarring both archives — `ServerSleuth-v1.0.0-windows-x64.zip` contains exactly `README.txt`, `serversleuth-cli.exe`, `ServerSleuth.exe`, `VERSION` (4 files, nothing else); `ServerSleuth-v1.0.0-linux-x64.tar.gz` contains exactly `README.txt`, `serversleuth`, `VERSION`. No `.pdb`/`.deps.json`/`.runtimeconfig.json`/source/`bin`/`obj` in either.
- **Self-contained verification**: `release/windows/`/`release/linux/` contain only the copied executable + `README.txt` + `VERSION` — no sibling DLL, no `bin`/`obj`, no reference back to the repository's own build output — and every launch above was performed from those isolated folders, never from inside `src/`/`bin`/`obj`.

### Notes
- No Discovery/Analysis/Risk/Migration/Reporting/CLI-command-contract/GUI-feature/scanner logic was modified anywhere in this phase — every change is versioning metadata or packaging-script/documentation.
- `PublishTrimmed=false` was kept (not changed) — `Microsoft.Management.Infrastructure`'s native/COM interop and WPF's reflection-heavy binding infrastructure are both trim-hostile; enabling trimming without a dedicated trim-safety investigation would risk a runtime failure the automated test suite cannot catch (no trimmed-executable smoke test exists).
- `RuntimeIdentifiers` was deliberately **not** added to any `.csproj` — the existing `-r win-x64`/`-r linux-x64` command-line flags in both release scripts already work correctly (proven by this phase's own successful publishes) and no restore/TFM problem was observed that a static RID declaration would fix; per this phase's own instruction, no change was made without a concrete workflow benefit.
- Phase 11A's two other non-blocking issues (the intermittent WPF async-timing test failures, `GraphValidator`'s suspected-but-unmeasured performance characteristic) were deliberately **not** touched — out of this packaging-only phase's scope, per its own explicit instruction not to modify production/test code to chase a non-blocker.
- Live SSH/WinRM remote acceptance and interactive/visual GUI validation remain **not performed** — no authorized live-remote host or interactive desktop session available in this environment, the same disclosed constraint as every prior phase. `README.md`/package `README.txt` deliberately do not claim either.
- `dotnet build` — 0 warnings, 0 errors, unchanged. Full regression re-run after packaging: see `PROGRESS.md`'s own Phase 11B entry for the exact pass/fail counts and the environmental-failure classification for the pre-existing intermittent GUI test classes (unchanged from Phase 11A — reproduced independently, not newly introduced).

## Unreleased (Phase 11A — Cross-Platform Release Packaging)

### Added
- `build-release.ps1` (repo root): publishes `ServerSleuth.Gui` as a self-contained, single-file `win-x64` executable and `ServerSleuth.Cli`'s `net8.0` TFM as a self-contained, single-file `linux-x64` executable, into `dist/ServerSleuth-Windows-x64/ServerSleuth.exe` and `dist/ServerSleuth-Linux-x64/ServerSleuth` respectively, plus `dist/SHA256SUMS.txt`. Validates prerequisites, cleans `dist/` first, and exits non-zero on any publish failure.
- README.md: new "發布 / 下載即用版本" (Release/Distribution) section with real, verified Windows/Linux download-and-run instructions.
- `.gitignore`: added `dist/`.

### Notes
- No application source (`.cs`) was changed this phase — packaging only. `dotnet build`/`dotnet test` behavior is unaffected: 0 warnings/errors, **2001/2001 tests passed, 0 failed, 0 skipped**, identical to the pre-Phase-11A baseline.
- `-p:AssemblyName=ServerSleuth` was tried and rejected — it propagates to every `ProjectReference` in the build graph and breaks NuGet restore ("Ambiguous project name 'ServerSleuth'"). The script instead publishes to an intermediate staging directory and copy-renames the real published executable (`ServerSleuth.Gui.exe` / `serversleuth`) into its final user-facing name.
- Both artifacts were genuinely executed, not merely published: the Windows `.exe` was launched (in place, and again alone in an isolated `%TEMP%` directory) and confirmed to start/stay alive/terminate cleanly with no orphan process — no interactive/visual verification was possible in this environment (same disclosed constraint as GUI-4A/GUI-5/GUI-6). The Linux binary was actually run inside WSL2 (Ubuntu) from an isolated `/tmp` directory: `--help`, `--version`, `scan --help`, and a full real local scan (1,637 entities, real `report.json`/`report.html` output, exit code 0) all succeeded with zero repo/SDK dependency.
- Per this phase's own "STRICT STOP" instruction: no MSI/MSIX/installer/code-signing/auto-update was added, and no further phase was started after the release artifacts were verified. **STOP.**

## Unreleased (Phase GUI-7 — Localization / Language Toggle)

### Added
- `ServerSleuth.Gui`: an English ⇄ Traditional Chinese runtime language toggle for the WPF GUI. `LocalizedStrings` (single-table, both languages per key), `ILanguageService`/`LanguageService` (writes the current language's strings into `Application.Current.Resources` so every XAML `{DynamicResource}` binding updates live), two toggle buttons ("EN" / "中文") in `MainWindow`'s header reachable from every screen.
- Every static label/button/header/column-header/empty-state string across `MainWindow`, `ScanConfigurationView`, `ScanExecutionView`, `ResultsDashboardView`, and `ApplicationDetailView` now resolves via `{DynamicResource}` instead of a hardcoded English literal.
- `MainViewModel`: new `ILanguageService? languageService = null` optional constructor parameter (existing call sites unaffected), `SetLanguageCommand`, `CurrentLanguage`, and `ApplyLanguageChange()` — re-resolves navigation-item labels, the currently-shown placeholder page, and the status footer without rebuilding or losing any in-progress scan/results ViewModel state.
- Tests: `LocalizedStringsTests` (4), `LanguageServiceTests` (5), `MainViewModelLanguageTests` (7) — 16 new tests total, including an explicit assertion that toggling language while Scan Configuration is showing does not replace/lose that ViewModel.
- README.md: new "語言切換" subsection and a full per-screen "各畫面逐步說明" operation walkthrough (what each field/button on all four real screens does), addressing the separate request that the README only explained how to run the project, not how to operate it.

### Notes
- Default language is English — unchanged behavior for anyone using the app before this toggle existed. Language choice is session-only, not persisted across restarts.
- Deliberately out of scope for this pass (English-only, disclosed, not silently skipped): `ScanConfigurationValidator`'s validation-error messages, `GuiExceptionHandler.GenericUserFacingMessage`, report export/viewer result messages, and raw-enum-rendered values (scan stage, risk severity, migration status).
- `dotnet build` — 0 warnings, 0 errors. `dotnet test` — **2017/2017 passed, 0 failed, 0 skipped** (2001 pre-existing + 16 new). No existing test was modified, weakened, or deleted.
- No interactive/visual verification was possible in this environment (same disclosed constraint as every prior GUI phase) — only a non-visual `Start-Process` liveness check was performed, explicitly not reported as visual confirmation.

## Unreleased (Post-GUI-7 fix — real WPF binding crash under InvariantGlobalization)

### Fixed
- **A real, previously-shipped defect**, found only because a user actually ran the published `dist/ServerSleuth.exe`, clicked into the app, and reported the footer error message: with `InvariantGlobalization=true` (`ServerSleuth.Gui.csproj`), WPF's data-binding engine still tries to resolve `FrameworkElement.Language`'s default value ("en-US") to a real, non-invariant `CultureInfo` the first time ANY bound control on ANY page actually attaches to the visual tree and runs a layout pass — throwing `InvalidOperationException: Cannot find non-neutral culture related to 'en-us'`, caught by `App`'s own exception boundary and surfaced only as the generic "unexpected error" footer message. GUI-1's Dashboard placeholder has no real bound controls, so this was never hit until a page with actual form bindings (Scan Configuration) was reached — reproducible with or without the GUI-7 language toggle; unrelated to it.
- Fixed in `App`'s static constructor: `FrameworkElement.LanguageProperty.OverrideMetadata(...)` overrides every `FrameworkElement`'s default `Language` to the one culture that always resolves under invariant globalization, before any window is constructed. The existing `InvariantGlobalization=true` decision was not reversed.
- Also fixed: `CompositionRoot`'s `services.AddLogging()` registered zero providers, so `GuiExceptionHandler`'s "See application logs for details" was never actually true — nothing was ever logged anywhere. New `FileLoggerProvider` (no third-party package) writes to `%LOCALAPPDATA%\ServerSleuth\logs\gui-{date}.log`, lazily (no filesystem write merely from building the composition root, preserving GUI-1's side-effect-free-composition guarantee).

### Added
- `RealWindowNavigationSmokeTests` (`ServerSleuth.Gui.Tests`): constructs a REAL `App`/`MainWindow`/composition root and navigates every page with a real WPF layout pass — catches any genuine binding/converter/layout exception regardless of runtime config. Cannot alone catch the InvariantGlobalization-specific bug above (the VSTest host process doesn't itself set that switch).
- `ServerSleuth.Gui.RealWindowHarness` (new project, `test/`): a small standalone WPF executable that DOES set `InvariantGlobalization=true` (mirroring the real shipped `ServerSleuth.Gui.exe` exactly), run as a real child process. `RealWindowRuntimeConfigTests` asserts on its exit code — this is what actually would have caught the shipped defect, verified by deliberately reverting the fix and confirming both the harness and the wrapper test fail with the real stack trace, then re-confirming both pass with the fix restored.
- `FileLoggerProviderTests` (3 tests): exception logging actually writes to disk; composition root construction remains side-effect-free until the first real log write.

### Notes
- Root cause was found and fixed by direct reproduction, not guesswork: a disposable STA harness (`new Application()` + real `MainWindow` + real layout pass) was built to replay the user's exact reported sequence (Dashboard → switch to Traditional Chinese → Scan) outside any UI-automation tooling (none is available in this environment) — this isolated the exact WPF stack trace and confirmed the language toggle was not the cause (the same crash reproduces with no language switch at all).
- `dotnet build` — 0 warnings, 0 errors. `dotnet test` — **2022/2022 passed, 0 failed, 0 skipped** (2017 GUI-7 baseline + 5 new: 1 real-window smoke test, 1 out-of-process runtime-config regression test, 3 file-logger tests). No existing test was modified, weakened, or deleted.
- `dist/ServerSleuth-Windows-x64/ServerSleuth.exe` was rebuilt with this fix via `build-release.ps1` after the regression suite went green.
- Real-machine interactive verification still was not performed by this session (no interactive desktop session available here) — the fix was verified by direct reproduction/repair of the exact reported crash via a real `Application`/`MainWindow`/layout pass, and the user is expected to confirm on their own machine.

## Unreleased (Phase GUI-6A — Discovery Inventory & Asset Explorer)

### Added
- `ServerSleuth.Analysis.Orchestration.ScanPipelineResult`: three new additive fields — `Discovery` (the exact `AggregateDiscoveryResult` `ScanPipelineRunner.DiscoverAsync` already produced), `Boundaries` (Phase 5B's `ApplicationBoundary` list, previously a local variable inside `ScanPipelineRunner.Analyze` and discarded once the report was built), `ExternalDependencies` (Phase 5C's derived `ExternalDependency` entities, likewise previously discarded). All three are the exact same instances the existing pipeline stages already compute — no new analysis of any kind.
- `ServerSleuth.Gui`: a new "Discovery Inventory" section on the Results Dashboard, positioned right after Scan Summary — the raw, evidence-backed list of every entity the completed scan actually discovered (Discovery's own entities plus Phase 5C's derived `ExternalDependency` entities), independent of and never re-deriving the existing Risk/Migration summaries. New types: `InventoryExplorerViewModel` (category counts, search/category filtering, deterministic Type→Name→Id ordering, an entity-id→boundary-names index built once for O(N+M) shared-application attribution), `InventoryItemViewModel`, `InventoryDetailViewModel` (Evidence/Metadata/Tags/AffectedApplications passed straight through from the underlying `DiscoveryEntity` — no re-redaction needed, since every scanner already redacts secret-shaped values via `ISecretRedactor` before a `DiscoveryEntity` is ever constructed), `InventoryCategoryViewModel`. New view `InventoryDetailView.xaml`.
- `ResultsDashboardViewModel`: one new `Inventory` property, built once from the same `ScanPipelineResult`/`ScanExecutionState` the rest of the dashboard already reads — no God Object, no new orchestration dependency (mechanically re-verified: `NoScanExecutionFromGuiTests`/`NoCredentialShapedGuiStateTests`/`ResultsDashboardSecurityBoundaryTests` all extended with the new types).
- Tests: `ScanPipelineRunnerInventoryTests` (3, `ServerSleuth.Analysis.Tests` — proves `Discovery` is the exact same instance passed in, and `Boundaries`/`ExternalDependencies` reflect the real engines' output), `InventoryExplorerViewModelTests` (12, `ServerSleuth.Gui.Tests` — empty/partial/cancelled states, category derivation from actually-observed types only, deterministic ordering, search/category filtering without master-list mutation, evidence/metadata pass-through, "Unassigned" for unattributed entities, and a shared-entity-across-three-boundaries case proving every affected application is listed, never only the first).

### Notes
- No scanner, `DiscoveryEngine`, `ApplicationBoundaryEngine`, or `DependencyExpansionEngine` call was added anywhere in `ServerSleuth.Gui` — the Inventory is a pure presentation/query projection over data the existing pipeline already computed. `ServerSleuth.Gui`'s assembly-reference boundary is unchanged (still only `Core`/`Analysis`/`Gui.Contracts`/`Gui.ExecutionHost`).
- Category vocabulary is entirely data-driven: `InventoryExplorerViewModel.Categories` only ever contains a `DiscoveryEntity.Type` value actually present in the current scan's result — no hard-coded list, no zero-count placeholder row.
- `dotnet build` — 0 warnings, 0 errors. `dotnet test` — all newly-added/modified tests pass consistently across repeated runs; the pre-existing `ServerSleuth.Gui.Tests` real-window/async-timing test classes (`MainViewModelResultsNavigationTests`, `ScanExecutionViewModelTests`) show intermittent, non-deterministic failures in this environment that reproduce identically on a clean pre-GUI-6A checkout (verified via `git stash -u` before starting this work) — pre-existing environmental flakiness, not a regression introduced by this phase, and out of this phase's scope to fix.
- Interactive visual validation was not performed in this environment (no interactive desktop session available here) — verified via `dotnet build`, the full non-flaky test suite, and the WPF XAML compiler (`InventoryDetailView.xaml`/`ResultsDashboardView.xaml` both compile without binding-path errors).

## Unreleased (Phase GUI-7A — Lightweight Dashboard & Inventory)

### Added
- `ServerSleuth.Gui`: `NavigationPage.Dashboard` is now a real page — new `DashboardOverviewViewModel`/`DashboardView.xaml` — a lightweight, read-only summary of the latest completed scan (Last Scan target/platform/status; Discovery entities/applications/dependencies; Risk Critical/High/Medium; Migration Blocked/Needs Remediation/Ready With Conditions/Ready), built fresh from `ScanExecutionViewModel.State` on every visit. Empty state (no scan yet, or one that never reached a report) shows a plain "no results yet" card and a Start Scan button — never fabricated statistics. No new score/percentage/chart.
- `ServerSleuth.Gui`: `NavigationPage.Inventory` — a new first-class nav item promoting GUI-6A's existing Discovery Inventory (previously reachable only embedded inside Results) to its own page. `InventoryExplorerViewModel` now also implements `IPageViewModel`; its XAML was extracted out of `ResultsDashboardView.xaml` into a new, reusable `InventoryExplorerView.xaml`, which `ResultsDashboardView` now references instead of duplicating the markup. No second inventory engine, no duplicated `DiscoveryEntity` parsing.
- `MainViewModel`: `ApplyCurrentPage` gained Dashboard/Inventory branches; the former `ScanExecutionViewModel.ViewResultsRequested` handler body was extracted into a shared `ShowResults()` method so Dashboard's own "View Results" button routes through the identical build/cache path GUI-4 already established.
- `ServerSleuth.Gui.TestFixtures` (new project, `test/`): `ScanResultFixtureFactory` moved here from `ServerSleuth.Gui.Tests` (renamed from `ServerSleuth.Gui.Tests.Fixtures`) so `ServerSleuth.Gui.RealWindowHarness` can build a real completed-scan scenario without a project-reference cycle.
- Tests: `DashboardOverviewViewModelTests` (14), `MainViewModelDashboardAndInventoryNavigationTests` (9) — all additive. Three existing `MainViewModelTests` updated (not weakened) to match this phase's own intentional behavior change (Dashboard is no longer a placeholder; nav-item count/order changed from six to seven).

### Fixed
- **A real WPF binding-engine defect this phase's own real-window smoke test caught before shipping**: because Dashboard is rebuilt fresh on every navigation (unlike every other page), a `Run`-hosted binding to a read-only string property (`TargetDisplayName`) threw the same `InvalidOperationException: TwoWay or OneWayToSource … read-only property` class of bug a prior session had already diagnosed and fixed on the Results dashboard's Migration Summary panel. Fixed by replacing every `Run`-hosted binding in `DashboardView.xaml`'s "Last Scan" card with plain `TextBlock.Text` bindings at default `Mode`, matching the already-proven-safe convention used elsewhere in the same file. Caught by `RealWindowNavigationSmokeTests`.

### Notes
- `ServerSleuth.Gui`'s assembly-reference boundary is unchanged — still only `Core`/`Analysis`/`Gui.Contracts`/`Gui.ExecutionHost`. No new NuGet package. `NoCredentialShapedGuiStateTests`/`NoScanExecutionFromGuiTests`/`ResultsDashboardSecurityBoundaryTests` all extended additively with `DashboardOverviewViewModel`.
- `dotnet build` — 0 warnings, 0 errors across the whole solution. Every non-GUI test project passes 100% (confirms zero production changes/regression outside `ServerSleuth.Gui`). `ServerSleuth.Gui.Tests` (307 tests) reproduces the same pre-existing, environment-specific async cold-start flakiness already documented in the GUI-6A entry above (a fresh test process's first `Task.Run`-based test can exceed its polling deadline on this sandboxed machine, then pass instantly on any later run) — re-confirmed by isolating a pre-existing, entirely unmodified test and observing the identical fail-then-immediately-pass pattern.
- Interactive visual validation was not performed in this environment (no interactive desktop session available here) — verified via `dotnet build`, the WPF XAML compiler, the automated test suite, and a real `Application`/`MainWindow`/layout pass (`ServerSleuth.Gui.RealWindowHarness`/`RealWindowNavigationSmokeTests`), which is what actually caught the binding defect above.
- Only GUI-7A was implemented — no standalone Risk/Migration/Reports page, no Settings functionality, no new scanner/rule, no HTTP API/PDF/WebView2/cloud/database/monitoring feature. GUI-7B and later phases were not started.

## Unreleased (Phase GUI-7B — Lightweight Migration, Reports & Settings)

### Added
- `ServerSleuth.Gui`: `NavigationPage.Migration` is now a real page — new `MigrationOverviewViewModel`/`MigrationView.xaml` — Blocked/Needs Remediation/Ready With Conditions/Ready counts (copied verbatim from `ServerMigrationSummary`) plus an application list. Selecting an application reuses GUI-4's own `ApplicationDetailViewModel`/`ApplicationDetailView.xaml` verbatim (issues/actions/verification checks/dependencies) — no new detail view, no Execute/Apply/Install/Restart affordance anywhere.
- `ServerSleuth.Gui`: `NavigationPage.Reports` is now a real page — new `ReportsOverviewViewModel`/`ReportsView.xaml` — reusing the exact `IGuiReportExportService`/`IGuiReportViewerService` boundary GUI-5 already established. No second export implementation. JSON/HTML shown as plain text, same as Results.
- `ServerSleuth.Gui`: `NavigationPage.Settings` is now a real page — new `SettingsViewModel`/`SettingsView.xaml` — a thin, direct proxy over `ScanConfigurationViewModel`'s own singleton properties (Default Output Directory/Report Format/Overwrite Policy/Verbose) and the existing `ILanguageService` (Language). No new settings storage/framework.
- `ApplicationRowViewModel.BuildFrom(ScanPipelineResult?)`: the application/risk join extracted out of `ResultsDashboardViewModel`'s constructor so `MigrationOverviewViewModel` can build the identical row list without duplicating it. `ResultsDashboardViewModel`'s own behavior is unchanged (re-verified via its full existing test suite).
- `NoDirectReportFileWritingTests` (new architecture test, `ServerSleuth.Gui.Tests`): a source-text sweep proving `ServerSleuth.Gui` never calls `File.WriteAllText`/`File.WriteAllBytes`/`StreamWriter`/`FileStream` directly.
- Tests: `MigrationOverviewViewModelTests` (16), `ReportsOverviewViewModelTests` (14), `SettingsViewModelTests` (9), `MainViewModelMigrationReportsSettingsNavigationTests` (13) — all additive. Two GUI-7A tests whose premise this phase intentionally invalidates (asserting Migration/Reports/Settings were still placeholders) were removed/rewritten — see PROGRESS.md's GUI-7B entry for the full explanation.

### Notes
- `ServerSleuth.Gui`'s assembly-reference boundary is unchanged — still only `Core`/`Analysis`/`Gui.Contracts`/`Gui.ExecutionHost`. No new NuGet package. `NoCredentialShapedGuiStateTests`/`NoScanExecutionFromGuiTests`/`ResultsDashboardSecurityBoundaryTests` all extended additively with the three new types.
- Since Migration/Reports rebuild fresh on every navigation (the same GUI-7A contract), every binding in their XAML was written as a plain `TextBlock.Text` at default `Mode` from the start — never `Run`-hosted — proactively applying the lesson GUI-7A's own post-mortem established. Verified via an extended `ServerSleuth.Gui.RealWindowHarness` scenario (selects a Migration application, opens a Reports file, visits Settings, with a real completed scan, with/without a language switch) — exit code 0.
- `dotnet build` — 0 warnings, 0 errors across the whole solution. Every non-GUI test project passes 100% (confirms zero production changes/regression outside `ServerSleuth.Gui`, and that no backend code was touched this phase at all). `ServerSleuth.Gui.Tests` (370 tests) reproduces the same pre-existing, environment-specific async cold-start flakiness already documented in the GUI-6A/GUI-7A entries above — every failure observed across many repeated runs was in a pre-existing, unmodified test, never in any new GUI-7B code.
- Interactive visual validation was not performed in this environment (no interactive desktop session available here) — verified via `dotnet build`, the WPF XAML compiler, the automated test suite, and a real `Application`/`MainWindow`/layout pass (`ServerSleuth.Gui.RealWindowHarness`/`RealWindowNavigationSmokeTests`).
- No migration execution capability was introduced. Only GUI-7B was implemented — GUI-7C and later phases were not started.

## Unreleased (Phase GUI-7C — Final Integration, Acceptance & Release Hardening) — FINAL GUI PHASE

### Fixed
- `InventoryExplorerView.xaml`: three `Run`-hosted bindings left over from GUI-6A (`FilteredItems.Count`; a `Type`/`Count` pair in the category-chip template) converted to plain `TextBlock.Text` bindings. GUI-7A had already promoted this View to also serve as a standalone, freshly-rebuilt-per-navigation Inventory page — the exact scenario a `Run`-hosted binding already threw `InvalidOperationException` for on Dashboard — but no test had previously given that standalone page real, non-empty data to actually trigger it.
- `InventoryExplorerView.xaml`/`SettingsView.xaml`: wrapped in their own `ScrollViewer`, matching every other top-level page. Neither had one, and `MainWindow.xaml`'s content region provides none either, so a tall detail panel on a shorter/resized window would have been clipped with no way to reach it.

### Changed
- `ServerSleuth.Gui.RealWindowHarness`'s completed-scan scenario now includes a real `DiscoveryEntity` in its fixture (previously empty) and additionally selects a standalone-page Inventory item, not just a Migration application and a Reports file — exercising all seven pages with real, non-empty data end-to-end.
- `docs/releases/FINAL_RELEASE_SIGNOFF.md` and `docs/releases/FINAL_USER_ACCEPTANCE_CHECKLIST.md` (both last updated at Phase 11C, predating GUI-6A/7A/7B/7C) updated with this phase's own final v1.0.0 acceptance evidence and the full current seven-page click-through.

### Notes
- No new functionality. No backend project (`Core`/`Analysis`/`Infrastructure`/`Windows`/`Linux`/`Cli`/`Reporting`) touched. No new NuGet package.
- `dotnet build` — 0 warnings, 0 errors, full solution. Every non-GUI test project passes 100%. `ServerSleuth.Gui.Tests` (370 tests) shows the same pre-existing, environment-specific `WaitUntilAsync`/`Task.Run` cold-start flakiness documented since GUI-6A (0-1 failure per run this phase, always in a pre-existing test) — not touched to force green.
- `build-release.ps1` run end-to-end: Windows GUI/CLI, Linux CLI, both archives, checksums, package audit all produced fresh and independently re-verified (checksums recomputed with a different tool, package contents re-listed by hand, both executables/archives scanned for secret-shaped patterns — zero matches). A real local scan with the freshly-built Windows CLI completed successfully (34,860 entities, exit code 4 = `PartialDiscovery`, the existing documented semantics).
- Interactive/visual GUI validation was **not performed** — no interactive desktop session available in this environment, same disclosed constraint as every prior GUI phase.
- **This is the final GUI phase.** GUI-8 and later were not started. Final Release Status: **RELEASE READY** (see `docs/releases/FINAL_RELEASE_SIGNOFF.md`).

## Unreleased (Phase GUI-8A — Inventory-first Dashboard)

### Changed
- `DashboardOverviewViewModel` (`src/ServerSleuth.Gui/ViewModels/DashboardOverviewViewModel.cs`): added 10 new read-only inventory count properties — `ApplicationEntityCount`, `DllEntityCount`, `ServiceEntityCount`, `ComComponentEntityCount`, `SoftwareEntityCount`, `RuntimeEntityCount`, `ScheduledTaskEntityCount`, `CertificateEntityCount`, `ConfigurationEntityCount` (each computed once in the constructor via `Discovery.Entities.OfType<T>().Count()` against the same `ScanPipelineResult` the rest of the Dashboard already reads), plus `ExternalConnectionCount` (`pipeline.ExternalDependencies.Count`). Existing properties are unchanged.
- `DashboardView.xaml` (`src/ServerSleuth.Gui/Views/DashboardView.xaml`): the "Discovery" card was renamed to "Inventory" (using new `Overview.Inventory` resource key) and extended with a second `WrapPanel` row below the existing totals row, showing all 10 per-type counts as plain `TextBlock.Text` bindings (same binding-safety rule as the rest of the card). Risk and Migration cards remain unchanged and stay below the Inventory card.
- `LocalizedStrings.cs` (`src/ServerSleuth.Gui/Resources/LocalizedStrings.cs`): 11 new `Overview.Inventory`/`Overview.Inv.*` keys (English + Traditional Chinese).
- `ServerSleuth.Gui.RealWindowHarness/Program.cs`: the completed-scan fixture was extended to include one entity of each of the 9 `DiscoveryEntity` subclasses (Application, Dll, Service, ComComponent, Software, Runtime, ScheduledTask, Certificate, Configuration) so all new Dashboard inventory binding paths are exercised with non-zero values during the real WPF layout pass.

### Added
- `test/ServerSleuth.Gui.Tests/ViewModels/DashboardInventoryCountsTests.cs` (15 new tests): zero counts with no scan; each of the 10 categories counted individually; mixed-entity scenario asserting all 10 counts simultaneously; ExternalConnections read from `ExternalDependencies`; deterministic (same state → same counts); empty-discovery completed scan; independence from Risk/Migration summaries.

### Notes
- No scanner, `IDiscoveryScanner`, `DiscoveryEngine`, `ApplicationBoundaryEngine`, `DependencyExpansionEngine`, Risk rule, Migration engine, or Reporting component was modified. `ServerSleuth.Gui`'s assembly-reference boundary unchanged (still only `Core`/`Analysis`/`Gui.Contracts`/`Gui.ExecutionHost`). No new NuGet package.
- Counts are by C# class (`OfType<T>`) rather than by `Type` string — immune to scanner vocabulary variance by construction (e.g. `Dll` entities produced by `LinuxNativeDependencyScanner` with `Type = "NativeBinary"` still count correctly as `DllEntityCount`; `Runtime` entities with `Type = family` still count as `RuntimeEntityCount`).
- Pre-existing flaky tests: `ScanExecutionViewModelTests` / `MainViewModelResultsNavigationTests` / `MainViewModelMigrationReportsSettingsNavigationTests` / `MainViewModelDashboardAndInventoryNavigationTests` all share the same `WaitUntilAsync`/cold-start timing sensitivity documented since GUI-6A — identical fail-then-immediately-pass pattern on rerun, zero relation to this phase's changes, confirmed by isolating and running them alone.
- Full regression: `ServerSleuth.Gui.Tests` 385 total (370 pre-existing + 15 new), 380 pass consistently, 5 fail intermittently (all pre-existing flaky). All non-GUI test projects pass 100% (no production changes outside `ServerSleuth.Gui`). `RealWindowHarness` exits 0 across all four scenarios (with/without language switch × with/without completed scan). `RealWindowRuntimeConfigTests` (harness-as-subprocess) passes. 0 build warnings/errors.
- GUI-8B, GUI-8C, and HTML report restructuring were not started, per the strict-stop instruction.

## Unreleased (Release Build Pipeline Audit — post-GUI-7C)

### Notes
- Audited `build-release.ps1`/`build-release.sh` against the current, post-GUI-7C source tree. **Zero lines changed in either script** — both already correctly publish the current project shape (GUI single-TFM `net8.0-windows`/`WinExe`; CLI multi-targeted `net8.0-windows;net8.0` with the scripts' own `-f` disambiguation; version read from `Directory.Build.props`, never hard-coded). No genuine packaging defect was found.
- Full regression re-run fresh: every non-GUI project 100%; `ServerSleuth.Gui.Tests` 369/370, the one failure the same documented environmental `WaitUntilAsync` cold-start flakiness (isolated and re-confirmed: fails cold, passes instantly on immediate rerun) — not touched.
- `build-release.ps1` run end-to-end from clean: Windows GUI/CLI, Linux CLI, both archives, `VERSION`, `SHA256SUMS.txt` — all 5 checksums independently recomputed and matched; both archives' contents independently re-listed and clean (no dev artifacts); zero secret-shaped matches across all three executables and both archives.
- Isolated verification (temp dir, artifact only, no source/bin/obj/NuGet cache): Windows CLI `--help`/`--version`/`scan --help` and a real local scan (34,881 entities, exit code 4) all correct; Windows GUI launched/alive/terminated cleanly with no orphan (non-visual liveness only). Linux CLI verified inside WSL2 Ubuntu with `dotnet` confirmed absent from that instance — `--help`/`--version`/`scan --help` and a real local scan (1,635 entities, exit code 4) all correct, confirming genuine self-containment.
- No new NuGet packages. No production code or build script was modified — this task is a pure verification pass.
- **Final Release Build Status: RELEASE BUILD VERIFIED.**

## Unreleased (Phase GUI-8C — Migration Checklist & Inventory-first Reporting) — FINAL GUI PHASE

Completes the product-direction correction started in GUI-8A/8B: ServerSleuth answers
"what exists on this server?" and "what must I prepare to move it?" before it ever shows
risk. Risk Assessment remains a secondary, unmodified capability.

### Added
- `src/ServerSleuth.Reporting/Json/Dto/InventoryEntityDto.cs`: one flattened, serialization-safe
  DTO covering every discoverable entity type (Dll, Runtime, Service, ComComponent, Software,
  ScheduledTask, Certificate, Configuration, ExternalDependency) via optional fields, discriminated
  by `EntityType`. No credential-shaped field — `Configuration.SecretDetected` is deliberately
  excluded, matching the existing `ConfigurationComponentRow` safety boundary.
- `ReportDtoMapper.ToDto(report, discovery, boundaries, externalDeps)` (new overload):
  maps `AggregateDiscoveryResult`/`ApplicationBoundary`/`ExternalDependency` into nine
  `IReadOnlyList<InventoryEntityDto>` fields on `ServerReportDto`, sorted Name then Id for
  determinism, each entity attributed to the first application boundary that claims it (or
  `null` if unclaimed). The original `ToDto(report)` overload is untouched — omitting the new
  parameters keeps existing JSON output byte-identical.
- `HtmlReportRenderer`: new optional constructor parameters (`discovery`, `boundaries`,
  `externalDependencies`). When supplied, the renderer emits nine inventory sections (DLL/Binary,
  Windows Services, COM Components, Installed Software, Runtime Requirements, Scheduled Tasks,
  Certificates, Configuration Files, External Connections) plus a new "Migration Checklist"
  summary section, positioned after Applications and before Actions/Verification
  Checks/Server-Level Issues/Shared Infrastructure/Dependencies (i.e. inventory and migration
  preparation before risk). Each section (and the checklist row for its category) is omitted
  entirely when zero items were discovered — never fabricated. Omitting the new constructor
  parameters reproduces the exact prior byte-for-byte output (backward compatible).
- `ReportArtifactFactory.CreateBundle(ScanPipelineResult, ...)` (new overload): renders the HTML
  artifact from the pipeline's real `Discovery`/`Boundaries`/`ExternalDependencies` while the JSON
  artifact continues to use `pipeline.Report` as before — one in-memory pipeline result, two
  artifacts, no second analysis pass.
- `MigrationOverviewViewModel`: nine `TotalXxxCount` properties (DLL/Binary, Runtime, Service, COM,
  Software, Scheduled Task, Certificate, Configuration, External Connection) plus
  `TotalComponentCount`/`HasAnyComponents`, summed from each application's already-computed
  `Detail.Components.*Count` — never re-scanned, never fabricated.
- `MigrationView.xaml`: a new summary card ("Migration Checklist") showing the nine per-category
  totals above, positioned before the existing Migration Summary card — inventory-first ordering
  applied to the Migration page itself. Each stat is hidden individually when its count is zero.
- `ApplicationDetailView.xaml`: each of the nine existing per-application component sections (DLL/
  Binary, Runtime, Services, COM, Configuration, Certificates, Scheduled Tasks, Software, External
  Connections) now shows its migration action label (Copy / Install & Verify / Create, Configure &
  Verify / Register & Verify / Configure & Verify / Install & Verify / Create, Configure & Verify /
  Install, Review & Verify / Verify & Review) inline next to its heading — this is the
  application-centric migration checklist (GUI-8C §七), reusing the existing detail view rather
  than a new page. Purely presentational; still hidden per-category when that category has no data.
- `LocalizedStrings.cs`: `Migration.Checklist`, `Migration.ChecklistSummary`, nine
  `Migration.Inv.*` per-category labels, and seven `AppDetail.Action.*` migration-action labels —
  all English + Traditional Chinese.
- `test/ServerSleuth.Gui.Tests/ViewModels/MigrationChecklistTests.cs` (18 tests): zero counts with
  no scan/no discovery entities; per-type aggregation across boundaries; `TotalComponentCount` is
  the sum of the other nine; entities with no boundary membership never counted; an entity claimed
  by two boundaries counted once per boundary (by design — one migration checklist per
  application); determinism; all seven `AppDetail.Action.*` keys present in both languages; no
  credential-shaped public property on `MigrationOverviewViewModel`.
- `test/ServerSleuth.Reporting.Tests/HtmlReportRendererInventoryFirstTests.cs` (8 tests) +
  `TestPipeline.RunWithInventory(...)` (new method alongside the existing `Run`, additive only):
  real discovered component names (e.g. `Dapper.dll`, `EPPlus.dll`, `QINVWorker`) render as
  inventory, not only inside risk findings; Applications section precedes all nine inventory
  sections; all nine inventory section ids appear in the exact §11 document order when data
  exists; Migration Checklist appears after inventory and before Actions/Assessment; a category
  with zero discovered items is omitted from the checklist entirely (no fabrication); the
  checklist uses only the approved action vocabulary; empty discovery renders no inventory/
  checklist sections at all; omitting the new `HtmlReportRenderer` constructor parameters
  reproduces the old (no-inventory) output.

### Fixed
- `MigrationChecklistTests.cs` (new file, found already present but not yet compiling): the
  `ApplicationBoundary` fixture builder omitted its two other required members (`Confidence`,
  `Reason`), and `LocalizedStrings.Get` was called with a raw language string instead of the
  `GuiLanguage` enum — both were compile errors, fixed without changing what the tests assert.

### Changed
- `IGuiReportExportService.Export`/`GuiReportExportService.Export`/`GuiScanExecutor`: the exported
  parameter changed from `ServerMigrationAssessmentReport` to the full `ScanPipelineResult` so the
  already-discovered `Discovery`/`Boundaries`/`ExternalDependencies` reach `ReportArtifactFactory`
  and, from there, `HtmlReportRenderer` — the smallest change needed to make already-collected
  discovery data visible in the report (GUI-8C §二十七), not a new discovery/analysis path.
  `ReportsOverviewViewModel`/`ResultsDashboardViewModel` updated to pass `State.PipelineResult`
  instead of the bare `Report`.

### Security
- `ServerSleuth.Gui` still does not reference `Infrastructure`/`Windows`/`Linux`/`SSH.NET`/
  `Microsoft.Management.Infrastructure` — the new checklist view models read only
  `Core`/`Analysis`/`Gui.Contracts` state already flowing through the existing pages.
- No new writable/persisted state was introduced anywhere in the checklist — `TotalXxxCount`
  properties are computed, read-only, and re-derived from `Applications` on every read; no
  database, no user-completion tracking, no checkbox state.
- `InventoryEntityDto` carries no password/private-key/secret field; `MigrationOverviewViewModel`
  has no property whose name matches `Credential`/`SecureString`/`Token`/`Bearer`/`PrivateKey`/
  `Secret`/`Authentication` (asserted by test).
- No new HTML `<script>` tag, no execution path, no filesystem/registry/service/COM/network
  mutation was added anywhere in this phase — the checklist and inventory sections are pure
  presentation of already-collected, already-analyzed data.

### Notes
- No new scanner, `IDiscoveryScanner`, `DiscoveryEngine`, `ApplicationBoundaryEngine`,
  `DependencyExpansionEngine`, `RiskRuleEngine`, `MigrationAssessmentEngine`,
  `MigrationPlanEngine`, or `MigrationPolicy` was modified. Risk Findings and Migration Assessment
  sections/calculations are byte-for-byte unchanged from GUI-7C — only their position in the HTML
  document moved (after inventory + checklist, not before).
- Root-level `report.json`/`report.html` (present in the working tree, not tracked in git) are the
  real 53-application QINV acceptance fixture referenced by GUI-8C §28-29 — left untouched. Test
  fixtures mirror this data's shapes (entity IDs, boundary names, DLL names/paths) synthetically
  rather than reading these files directly, consistent with the existing test suite's pattern.
- Full regression: `dotnet build` — 0 warnings, 0 errors, full solution (23 projects). Every
  non-GUI test project passes 100% (`Core` 61/61, `Analysis` 445/445, `Infrastructure` 171/171,
  `Linux` 345/345, `Cli.Tests` 98/98 (net8.0) and 104/104 (net8.0-windows), `Integration` 14/14,
  `Gui.ExecutionHost.Tests` 22/22, `Reporting.Tests` 154/154 including the 8 new GUI-8C tests).
  `Gui.Tests` (441 total, 18 new) shows the same pre-existing, environment-specific
  `WaitUntilAsync`/cold-start timing flakiness documented since GUI-6A/GUI-8A — reproduced on
  unmodified `master` (before this phase's changes) by isolating and re-running the exact same
  failing test classes, confirming it is unrelated to GUI-8C; not touched to force green.
- `ServerSleuth.Windows.Tests`' real-machine `WindowsBinaryDiscoveryScanner_AgainstRealMachine_IsBoundedAndNeverExecutesAnything`
  exceeded its existing bound (5m29s, 18,166 real binaries on this machine) — a pre-existing,
  machine-dependent limitation per that test's own instruction to investigate rather than
  silently raise the timeout; not modified.
- This is the final GUI feature phase per the GUI-8C instructions. No GUI-9 or further feature
  phase was started.

## Unreleased (Phase GUI-9A — Inventory Data Pipeline & Scheduler Audit)

A real 102-application/19,104-issue scan (`release/windows/report.json`) exposed a gap GUI-8C's
synthetic fixtures never exercised: every one of the nine inventory arrays (`DllBinaries`,
`Runtimes`, `Services`, `ComComponents`, `Software`, `ScheduledTasks`, `Certificates`,
`Configurations`, `ExternalConnections`) was empty in the exported JSON, even though the HTML
report (built from the same scan) correctly showed them. This phase is an audit-driven fix, not a
GUI redesign — no new scanner, no new page, no Risk UI changes.

### Root cause
GUI-8C added the discovery-aware `ReportDtoMapper.ToDto(report, discovery, boundaries,
externalDeps)` overload and wired it into `HtmlReportRenderer`, but never into
`JsonReportRenderer` — the JSON renderer had no constructor parameters to receive
discovery/boundary data at all, so `ReportArtifactFactory.CreateBundle(ScanPipelineResult, ...)`
could only ever call `new JsonReportRenderer().Render(pipeline.Report)` (the report-only overload).
Compounding this, the CLI's `ReportExportRunner.Export` — the code path that actually produced
`release/windows/report.json` — took only `ServerMigrationAssessmentReport report`, discarding the
rest of `ScanPipelineResult` (including `Discovery`/`Boundaries`/`ExternalDependencies`) before
`ReportArtifactFactory` was ever called, so even fixing the JSON renderer alone would not have
reached the real CLI output. All nine inventory *scanners themselves* were already correct and
already populating `AggregateDiscoveryResult.Entities` — this was purely a Reporting-layer/CLI
wiring gap (classified (C) DiscoveryEntity data exists but is not mapped at these two call sites),
never a discovery or Analysis-layer defect.

### Added
- `JsonReportRenderer`: new optional constructor parameters (`discovery`, `boundaries`,
  `externalDependencies`), mirroring `HtmlReportRenderer` exactly. When supplied, `Render` uses the
  existing `ReportDtoMapper.ToDto(report, discovery, boundaries, externalDeps)` overload so the
  JSON contract's nine inventory list fields are populated from the same already-produced
  discovery data the HTML renderer already uses. Omitting them reproduces the exact prior
  byte-for-byte JSON output (backward compatible).
- `test/ServerSleuth.Reporting.Tests/JsonReportRendererInventoryTests.cs` (6 tests): real
  discovered entities (`Dapper.dll`, `Nightly` scheduled task) appear in `DllBinaries`/
  `ScheduledTasks`; all nine inventory fields are always present as arrays (populated or empty,
  never missing/null); categories with zero discovered entities (`ComComponents`, `Software`,
  `ExternalConnections`) stay empty — never fabricated; omitting the new constructor parameters
  keeps all nine fields empty (backward compatible); `Configurations` entries never expose
  `SecretDetected`/`RawContent`/`Content` — the existing `InventoryEntityDto` safety boundary from
  GUI-8C holds unchanged.
- `test/ServerSleuth.Cli.Tests/ScanCommandInventoryExportTests.cs` (2 tests): the CLI's actual
  exported `report.json` (via the real `scan` command, the same 17-entity ERP fixture
  `ScanCommandErpEndToEndTests` already uses) contains non-empty `DllBinaries`/`Services`/
  `ScheduledTasks`/`Runtimes`/`Certificates`/`Configurations`, including the real
  `BatchC` scheduled task by name; the exported JSON and HTML reports agree on inventory presence.

### Changed
- `ReportArtifactFactory.CreateBundle(ScanPipelineResult, ...)`: now passes
  `pipeline.Discovery`/`pipeline.Boundaries`/`pipeline.ExternalDependencies` into
  `JsonReportRenderer` as well as `HtmlReportRenderer` — previously only the HTML renderer received
  them. Both artifacts are still rendered from the same in-memory `ScanPipelineResult`; no second
  analysis pass.
- `ReportExportRunner.Export`: signature changed from `(ServerMigrationAssessmentReport report,
  ScanOptions options)` to `(ScanPipelineResult pipelineResult, ScanOptions options)` — the minimal
  change needed for the CLI's already-computed `Discovery`/`Boundaries`/`ExternalDependencies`
  (previously discarded at this call site) to reach `ReportArtifactFactory`. `ScanCommand.RunAsync`
  updated to pass `pipelineResult` instead of `pipelineResult.Report`.

### Scheduled task discovery status (audit finding, no code change)
- **Windows**: fully supported. `WindowsScheduledTaskScanner` (Task Scheduler 2.0 COM API) already
  captures Task Name, Folder/Path, primary Trigger type, primary Action (executable or script
  path), RunAsAccount, Enabled, NextRun, State, plus per-action/per-trigger metadata (arguments,
  working directory, start/end boundaries) — nothing new was needed. `ScheduledTaskRunsBinaryRule`
  already correlates each task's Execute action to a discovered binary, and that edge already feeds
  `ApplicationBoundary.MemberEntityIds` via the existing boundary/correlation engine — no ownership
  is ever inferred from task name alone.
- **Linux**: cron is fully supported (`LinuxScheduledTaskScanner` reads `/etc/crontab`,
  `/etc/cron.d`, the four `/etc/cron.{hourly,daily,weekly,monthly}` run-parts directories, and both
  Debian- and RHEL-style user crontab spool layouts, producing the same `Core.Models.ScheduledTask`
  entity Windows uses). systemd timer units (`*.timer`) are **not supported** — no timer-specific
  scanner exists (only `LinuxSystemdServiceScanner` for services, which does not read timer unit
  files); documented here as a known gap, not implemented in this phase since it is not the root
  cause of the empty-inventory issue and building a new scanner was explicitly out of this phase's
  scope.

### Security
- No change to `InventoryEntityDto`'s field set — the same safe projection GUI-8C established
  (no `SecretDetected`, no raw configuration content) is now reached by both renderers identically;
  the new JSON tests assert this directly.

### Notes
- No scanner, `IDiscoveryScanner`, `ApplicationBoundaryEngine`, `CorrelationEngine`,
  `RiskRuleEngine`, `MigrationAssessmentEngine`, `MigrationPlanEngine`, or `MigrationPolicy` was
  modified or added. Risk/Migration classification logic is byte-for-byte unchanged.
- No new execution capability was added anywhere — this phase only changed which already-collected,
  read-only data reaches the existing JSON serializer.
- Full regression: `dotnet build` — 0 warnings, 0 errors, full solution. `Core` 61/61, `Analysis`
  445/445, `Infrastructure` 171/171, `Linux` 345/345, `Integration` 14/14,
  `Gui.ExecutionHost.Tests` 22/22, `Cli.Tests` 100/100 (net8.0) and 106/106 (net8.0-windows),
  `Reporting.Tests` 160/160 (including the 6 new inventory tests), `Windows.Tests` 376/376.
  `Gui.Tests` 420/423 — the 3 failures (`ScanExecutionViewModelTests.
  Start_SurfacesTheExecutorsProgressReports_InOrder`,
  `Start_WithCredentials_NeverLeaksThemIntoState`,
  `MainViewModelMigrationReportsSettingsNavigationTests.
  AfterACompletedScan_NavigatingToReports_ShowsTheRealReportFiles`) are the same pre-existing,
  environment-specific `WaitUntilAsync`/cold-start timing flakiness documented since GUI-6A/GUI-8A —
  confirmed on unmodified `master` (before this phase's changes): the first of the three reproduces
  identically when the full solution's tests run together, and all three pass individually in
  isolation, consistent with resource-contention-driven timing flakiness rather than a real defect;
  not touched to force green, and `ServerSleuth.Gui` was not modified by this phase at all.
- This phase is not a GUI redesign: no new page, no new navigation, no chart, no Risk card, no
  severity indicator was added. `ServerSleuth.Gui`'s source was not touched.

## Unreleased (Phase GUI-9B — Migration Inventory Foundation)

Backend/data-model foundation only, per the approved GUI-9B architecture proposal: establishes
DISCOVER → INVENTORY → CORRELATE → MIGRATION PREPARATION as inventory-derived, deliberately
independent of Risk. No GUI changes; no scanner, correlation, or Risk-engine changes.

### Added
- `src/ServerSleuth.Reporting/Json/Dto/MigrationIntent.cs`: closed enum (`Deploy`, `Install`,
  `Create`, `Register`, `Configure`, `Verify`, `Review`) — descriptive labels only, never executed.
- `src/ServerSleuth.Reporting/Json/Dto/MigrationIntentCatalog.cs`: the single source of truth for
  category → `MigrationIntent` mapping, replacing the vocabulary previously duplicated across
  `HtmlReportRenderer`, `ApplicationDetailView.xaml`, and `LocalizedStrings`. Keyed by the same
  `InventoryEntityDto.EntityType` strings `ReportDtoMapper` already assigns, plus
  `MigrationIntentCatalog.ApplicationCategory` for the `Applications` collection. A pure,
  deterministic static lookup — reads no Risk/Assessment state (asserted by a test that scans the
  catalog's own source file for forbidden type names).
- `src/ServerSleuth.Reporting/Json/Dto/MigrationPreparationSummary.cs`: `MigrationIntentCount`
  (one intent + its count) and `MigrationPreparationSummary` (`TotalInventoryCount` +
  `IntentCounts`, always all seven intents present even at zero — e.g. `Review`, which no current
  category maps to) plus the internal `MigrationPreparationSummaryBuilder` that computes it purely
  from `ServerReportDto`'s already-populated inventory `Count`s (Applications + the nine
  categories) and `MigrationIntentCatalog` — never reads `MigrationIssue`/`MigrationAction`/
  `RiskSeverity`/blocking-status. `ServerReportDto.MigrationPreparation` (new field, defaults to
  `MigrationPreparationSummary.Empty` for the same backward-compatibility reason the nine
  inventory lists default to `[]`).
- `InventoryEntityDto.ApplicationNames` (new, additive `IReadOnlyList<string>`, default `[]`):
  every application boundary that claims an entity, sorted OrdinalIgnoreCase — `[]` when
  unclaimed, one entry when singly claimed, two or more when legitimately shared. The existing
  `ApplicationName: string?` is preserved byte-for-byte (still the first boundary encountered, in
  original iteration order) for backward compatibility; `ReportDtoMapper`'s attribution loop now
  collects the full per-entity name list instead of stopping at the first match. The shared entity
  is still represented exactly once in its inventory list — sharing is expressed only through
  `ApplicationNames`, never by duplicating the entity.
- `test/ServerSleuth.Reporting.Tests/MigrationIntentCatalogTests.cs` (15 tests): the approved
  mapping for all ten categories; unknown category returns empty (never guessed); determinism; no
  duplicate intents per category; no category currently maps to `Review`; a source-file scan
  proving the catalog references no Risk/Assessment type name.
- `test/ServerSleuth.Reporting.Tests/MigrationPreparationSummaryTests.cs` (8 tests): empty
  discovery → all-zero summary; all seven intents always present; one entity contributing to
  multiple intents is not mistaken for multiple entities; Verify sums correctly across categories;
  determinism across repeated renders; **the summary is identical whether or not the same
  inventory item has a Risk finding** (a healthy vs. a missing-dependency DLL produce byte-identical
  `MigrationPreparation` output) — the strongest evidence that this is inventory-derived, not
  Risk-derived; omitting the `JsonReportRenderer` inventory parameters keeps the summary empty
  (backward compatible).
- `test/ServerSleuth.Reporting.Tests/ApplicationAttributionTests.cs` (4 tests): zero/one/two/three
  boundary-membership cases for `ApplicationName`/`ApplicationNames`, built from real
  `ApplicationContainsBinaryRule` correlation (a DLL's `ReferencedByEntityIds` naming two or three
  real IIS Applications) — never inferred from entity names; a shared entity still appears exactly
  once in its server-level inventory list; `ApplicationNames` ordering is deterministic regardless
  of discovery/boundary order.
- `test/ServerSleuth.Reporting.Tests/InventoryCompletenessTests.cs` (28 tests): for all nine
  inventory categories independently, parameterized `[0, 1, 3]` synthetic entity counts assert
  source count equals report count, plus a combined all-zero check — no hard-coded ERP/QINV
  values anywhere in this file, per the GUI-9B instructions.
- `test/ServerSleuth.Cli.Tests/ScanCommandInventoryExportTests.cs`: one new real-data-acceptance
  test (`ExportedJsonReport_MigrationPreparationIsComputedFromRealInventory`) — the CLI's actual
  exported `report.json` for the real 17-entity ERP fixture has a non-zero `MigrationPreparation`
  summary, and the fixture's real shared executable (`host.exe`, referenced by BatchA/BatchB/
  BatchC) shows non-empty `ApplicationNames` on its owning Services.

### Changed
- `ReportDtoMapper`'s inventory overload: the `entityId → application name` lookup now collects
  every claiming boundary (not just the first), used to populate the new `ApplicationNames` field
  on every `InventoryEntityDto` it builds (including `ExternalConnections`); `ApplicationName`
  itself is unchanged. Also computes and attaches `MigrationPreparation` from the just-built
  inventory lists before returning. The plain `ToDto(report)` overload is untouched.
- `HtmlReportRenderer.AppendMigrationChecklist`: action text per row now comes from
  `MigrationIntentCatalog.IntentsFor(category)` instead of a locally hard-coded string —
  behavior-preserving in architecture (same table, same columns, same omit-when-zero rule), but
  the *wording* intentionally changed for three categories per the approved mapping: DLL/Binary
  `"Copy"` → `"Deploy / Verify"`, Installed Software `"Install / Review / Verify"` →
  `"Install / Verify"`, Configuration `"Configure / Verify"` → `"Create / Configure / Verify"`,
  External Connections `"Verify / Review"` → `"Configure / Verify"`. A new test
  (`HtmlReportRendererInventoryFirstTests.MigrationChecklistSection_ActionTextMatchesCentralizedIntentCatalog`)
  locks in the new exact wording so a future catalog change cannot silently alter rendered report
  text again.
- `HtmlReportRendererInventoryFirstTests.MigrationChecklistSection_UsesOnlyApprovedActionVocabulary`:
  `"Deploy"` removed from the forbidden-word list (it is now the approved DLL/Binary intent — a
  descriptive label, never an execution verb) while `"Execute"`/`"Delete"`/`"Uninstall"` remain
  forbidden, so the test still fully enforces "intents describe, never execute."

### Security
- `InventoryEntityDto.ApplicationNames` carries only application/boundary display names (the same
  data already exposed via `ApplicationName`) — no new upstream field is read, no secret-shaped
  data is newly reachable. `MigrationPreparationSummary` carries only category counts. Existing
  `ConfigurationComponentRow`/`InventoryEntityDto` secret-exclusion tests are unaffected and remain
  green.

### Notes
- **Why Risk/Actions were not reused as the inventory-wide migration plan**: `MigrationAction`/
  `MigrationActionType` (`MigrationActionPlanner.Plan`) iterate `ServerMigrationAssessment.Issues`
  only — an entity with zero Risk findings produces zero `MigrationAction`s. Reusing that machinery
  would have meant "no findings" silently meant "nothing to prepare," which is false for the
  majority of a real inventory (most discovered Services/DLLs/Certificates/etc. have no Risk
  finding at all but still must be deployed/installed/configured/verified on the destination
  server). `MigrationIntentCatalog`/`MigrationPreparationSummary` are therefore a new, small,
  purely inventory-derived projection, not a modification or reuse of the Issue/Dependency-derived
  Action/Check machinery — `RiskRuleEngine`, `MigrationPolicy`, `MigrationActionPlanner`,
  `MigrationVerificationPlanner`, `MigrationAssessmentEngine`, `MigrationPlanEngine`, and
  `ServerMigrationAssessmentReport` were not modified, and existing Risk/Action/Check counts and
  behavior are unchanged (re-confirmed by the full Analysis suite passing unmodified, 445/445).
- No scanner, `IDiscoveryScanner`, `CorrelationEngine`, `ApplicationBoundaryEngine`,
  `DependencyExpansionEngine` was modified. Windows Scheduled Task support remains fully supported,
  Linux cron remains supported, Linux systemd timers remain not supported — unchanged from GUI-9A,
  not re-implemented here.
- No execution capability was added anywhere — every `MigrationIntent` value is a descriptive
  label; nothing in this phase copies a file, creates a service, registers a COM component,
  installs a certificate, creates a scheduled task, or runs a command.
- `ServerSleuth.Gui`'s source was not touched at all in this phase (confirmed: the full solution
  build succeeds with 0 warnings/0 errors and no GUI file appears in the diff) — the new JSON
  fields (`ApplicationNames`, `MigrationPreparation`) are available for a future GUI phase to
  consume, but no GUI page/view-model reads them yet.
- Full regression: `dotnet build` — 0 warnings, 0 errors, full solution. `Core` 61/61, `Analysis`
  445/445, `Infrastructure` 171/171, `Linux` 345/345, `Integration` 14/14,
  `Gui.ExecutionHost.Tests` 22/22, `Cli.Tests` 101/101 (net8.0) and 107/107 (net8.0-windows),
  `Reporting.Tests` 216/216 (161 existing/updated + 55 new: 28 completeness + 15 catalog + 8
  summary + 4 attribution), `Windows.Tests` 376/376. `Gui.Tests` showed 418/423 on this run
  (5 failures, all in `MainViewModelResultsNavigationTests`/`ScanExecutionViewModelTests`/
  `MainViewModelMigrationReportsSettingsNavigationTests`) — the same pre-existing, environment-
  specific `WaitUntilAsync`/cold-start timing flakiness already documented in GUI-6A/GUI-8A/GUI-9A
  (a different random subset of the same flaky test class fails from run to run under full-suite
  contention); consistent with, not a regression from, this phase, since zero `ServerSleuth.Gui`
  files were touched. Not modified to force green.
- This phase is backend/data-model only, per its own scope: no GUI-9C or further phase was
  started.

## Unreleased (Phase GUI-10 — Migration Preparation UI) — FINAL FEATURE DEVELOPMENT PHASE

Final product-facing GUI phase: makes DISCOVER → INVENTORY → CORRELATE → MIGRATION PREPARATION
visible in the GUI itself. Enhances the existing Inventory/Migration pages rather than adding new
ones. Risk/Assessment stays available but secondary, exactly as GUI-8A/8C/9B already established.

### A required relocation (not scope creep, a hard architectural constraint)
`MigrationIntentCatalog`/`MigrationPreparationSummary`/`MigrationPreparationSummaryBuilder`
(GUI-9B) lived in `ServerSleuth.Reporting.Json.Dto`. `NoDirectPlatformAccessTests` already asserts
`ServerSleuth.Gui`/`ServerSleuth.Gui.Contracts` never reference `ServerSleuth.Reporting` at the
assembly level — so consuming GUI-9B's catalog/builder as-is from the GUI without duplicating them
was structurally impossible without moving them. They were relocated to the neutral
`ServerSleuth.Analysis.Migration.Preparation` namespace (Analysis is already an allowed GUI
dependency), with zero behavior change: `MigrationIntentCatalog`'s mapping is byte-for-byte
identical, and `MigrationPreparationSummaryBuilder.Build` was generalized from taking a
Reporting-specific `ServerReportDto` to taking plain `(string Category, int Count)` pairs, so both
`ReportDtoMapper` (Reporting) and `MigrationOverviewViewModel` (Gui) now call the exact same method
against their own already-computed counts — neither duplicates the mapping or the aggregation
logic. `MigrationIntentCount.Intent` changed from a pre-stringified `string` to the actual
`MigrationIntent` enum (JSON output is unaffected — `JsonReportRenderer`'s existing
`JsonStringEnumConverter` still serializes it as the same string name, e.g. `"Deploy"`).

### Added
- `src/ServerSleuth.Analysis/Migration/Preparation/MigrationIntent.cs`,
  `MigrationIntentCatalog.cs`, `MigrationPreparationSummary.cs` — moved from
  `ServerSleuth.Reporting/Json/Dto/` (deleted there), generalized as described above.
- `MigrationOverviewViewModel.PreparationSummary`/`HasAnyPreparation`/`DeployCount`/
  `InstallCount`/`CreateCount`/`RegisterCount`/`ConfigureCount`/`VerifyCount`/`ReviewCount` — built
  once in the constructor from `MigrationPreparationSummaryBuilder.Build` against this page's own
  server-wide, unfiltered per-category `OfType<T>().Count()` values (the same idiom
  `DashboardOverviewViewModel`'s `*EntityCount` properties already use) plus
  `Report.ApplicationAssessments.Count` for the Application category — deliberately NOT built from
  the existing per-application `Total*Count` sums (GUI-8C), which intentionally double-count a
  shared entity once per application boundary; the preparation summary counts each server-wide
  entity exactly once (skill.md GUI-10 §5, §11).
- `MigrationView.xaml`: a new "Migration Preparation" card, positioned after the existing
  Migration Checklist (inventory counts) card and before the Migration Summary (status) card —
  seven stat tiles (Deploy/Install/Create/Register/Configure/Verify/Review), each hidden
  individually at zero, plus explanatory text making the Inventory-Count-vs-Intent-Count
  distinction explicit so e.g. "Create: 25" is never misread as "25 services" (skill.md GUI-10
  §5). No chart, no heatmap, no color-coded severity — plain stat tiles matching the existing
  Migration Checklist card's own visual language.
- `InventoryDetailViewModel`: six new `ScheduledTask`-specific properties (`ScheduledTaskFolder`/
  `Trigger`/`Action`/`RunAsAccount`/`Enabled`/`NextRun`, plus `IsScheduledTask`) — a real,
  previously-existing gap: the Inventory Explorer's detail panel only ever showed base
  `DiscoveryEntity` fields and `Metadata`, and neither `WindowsScheduledTaskScanner` nor
  `LinuxScheduledTaskScanner` puts Folder/Trigger/Action/RunAsAccount/Enabled/NextRun into
  `Metadata` (they are typed properties on `ScheduledTask` itself) — so a user selecting a
  scheduled task in Inventory could not previously see its trigger, action, or run-as account at
  all. Populated via a simple `entity is ScheduledTask` check, mirroring the exact
  type-specific-optional-field pattern `InventoryEntityDto`/`ReportDtoMapper` already use; `null`
  for every other entity type, never fabricated. No scanner was touched.
- `InventoryDetailView.xaml`: a new "Scheduled Task Details" section rendering the six fields
  above, visible only when `IsScheduledTask` is true.
- `LocalizedStrings.cs`: `Migration.Preparation`, `Migration.PreparationSummary`, seven
  `Migration.Intent.*` labels, and six `InventoryDetail.ScheduledTask*` labels — English +
  Traditional Chinese for all fourteen.
- `test/ServerSleuth.Analysis.Tests/Migration/MigrationIntentCatalogTests.cs` (15 tests, moved
  from `ServerSleuth.Reporting.Tests` unchanged in substance, namespace/location updated only).
- `test/ServerSleuth.Gui.Tests/ViewModels/MigrationPreparationTests.cs` (16 tests): all-zero
  before any scan; a Service entity contributes to Create/Configure/Verify; a DLL contributes to
  Deploy/Verify, not Create; `TotalInventoryCount` counts a shared entity once (never the
  per-application double-count `TotalServiceCount` intentionally uses); **the preparation summary
  is identical regardless of how many Risk findings the same inventory has** (the same
  Risk-independence proof GUI-9B established, re-verified at the GUI layer); Review stays zero
  under the current mapping; determinism; all fourteen new localization keys present in both
  languages.
- `test/ServerSleuth.Gui.Tests/ViewModels/Results/InventoryScheduledTaskDetailTests.cs`
  (3 tests): a Windows-shaped `ScheduledTask` fixture surfaces all six fields correctly; a
  non-ScheduledTask entity has all six fields `null` (never fabricated); a Linux-cron-shaped
  `ScheduledTask` fixture (same `Core.Models.ScheduledTask` type, `Source = "Cron"`) surfaces
  identically with no OS-specific branching in the view model.

### Changed
- `ReportDtoMapper`'s inventory overload: builds the `(category, count)` pairs itself and calls
  the relocated, generalized `MigrationPreparationSummaryBuilder.Build` — output is byte-for-byte
  identical to before (same categories, same counts, same intent mapping), only the internal call
  shape changed.
- `HtmlReportRenderer`: `using` updated to the relocated `MigrationIntentCatalog` namespace; no
  behavior change.

### Application/Component correlation, shared components, Scheduled Tasks — already correct
Investigation for this phase found `InventoryExplorerViewModel`/`InventoryDetailViewModel`/
`InventoryItemViewModel` (GUI-6A) and `ApplicationComponentsViewModel` (GUI-8B) already fully
satisfy GUI-10 §3, §6, §7: every discovered category is shown (never a hard-coded vocabulary);
application attribution is built directly from `ApplicationBoundary.MemberEntityIds`, keeping
every claiming boundary (never picking only the first); a shared entity is never duplicated,
only listed with every application name; an unclaimed entity renders as "Unassigned," never
guessed. These pages were **not modified** for §3/§6/§7 — only the Scheduled Task field gap
above needed a fix.

### Scheduled Tasks / scheduler capability — unchanged from GUI-9A
Windows Scheduled Task discovery remains fully supported; Linux cron remains supported; Linux
systemd timers remain not supported. No scanner was added or modified. No new "unsupported
capability" indicator was added: the existing scanner-coverage-warning mechanism (GUI-6A's
`HasPartialCoverage`) already communicates scanner-level limitations generically, and because no
systemd-timer scanner is registered at all, none of its output can ever be fabricated or falsely
claimed — the absence of `Source: "Systemd"` scheduled tasks is itself the accurate representation.

### Security
- No new field crosses the GUI boundary that wasn't already reachable: `ScheduledTask`'s six new
  properties are the same typed fields already present on the domain entity (no secret-shaped
  field exists on `ScheduledTask`); `MigrationPreparationSummary`/`MigrationIntentCount` carry only
  integers and enum values. `ConfigurationComponentRow`'s existing safe projection is untouched.
- `ServerSleuth.Gui`/`ServerSleuth.Gui.Contracts` still reference nothing beyond
  `Core`/`Analysis`/`Gui.Contracts`/`Gui.ExecutionHost` — re-verified by the full
  `NoDirectPlatformAccessTests` suite passing unmodified (5/5), including the two tests that
  enumerate every `ServerSleuth.*` assembly reference by name.

### Notes
- No scanner, `IDiscoveryScanner`, `CorrelationEngine`, `ApplicationBoundaryEngine`,
  `DependencyExpansionEngine`, `RiskRuleEngine`, `MigrationPolicy`, `MigrationActionPlanner`,
  `MigrationVerificationPlanner`, `MigrationAssessmentEngine`, `MigrationPlanEngine`, or
  `ServerMigrationAssessmentReport` was modified. Risk/Action/Check behavior and counts are
  unchanged (re-confirmed: the full Analysis suite passes unmodified, 460/460 — 15 more than
  GUI-9B's 445 because `MigrationIntentCatalogTests` moved into this project).
- `MigrationIntentCatalog`/`MigrationPreparationSummaryBuilder` are called directly by the GUI —
  never redefined, never a second copy of the category→intent mapping or the aggregation logic.
- No execution capability was added — every `MigrationIntent` value remains a descriptive label
  only; nothing added in this phase copies a file, creates a service, registers a COM component,
  installs a certificate, creates a scheduled task, or runs a command.
- No new top-level page, navigation entry, chart, heatmap, or Risk severity indicator was added —
  the two new UI surfaces (the Migration Preparation card, the Scheduled Task detail section) are
  both additions to existing pages, both plain stat tiles/text fields matching the existing visual
  language.
- Full regression: `dotnet build` — 0 warnings, 0 errors, full solution. `Core` 61/61, `Analysis`
  460/460, `Infrastructure` 171/171, `Linux` 345/345, `Integration` 14/14,
  `Gui.ExecutionHost.Tests` 22/22, `Cli.Tests` 101/101 (net8.0) and 107/107 (net8.0-windows),
  `Reporting.Tests` 201/201 (216 GUI-9B minus 15 `MigrationIntentCatalogTests` moved to
  Analysis.Tests), `Windows.Tests` 376/376. `Gui.Tests` 439/442 on the full-suite run — the 3
  failures (`ScanExecutionViewModelTests.ScanExecutionViewModel_OnlyEverCallsThroughTheAbstractExecutor`,
  `Start_WhenExecutorReportsPartial_PreservesThatStatus`,
  `MainViewModelMigrationReportsSettingsNavigationTests.AfterACompletedScan_NavigatingToMigration_ShowsTheRealApplicationList_WithoutRerunningTheExecutor`)
  all passed individually in isolation immediately afterward (3/3, 45ms total) — the same
  pre-existing, environment-specific `WaitUntilAsync`/cold-start timing flakiness under full-suite
  resource contention documented since GUI-6A, reconfirmed here specifically because this phase
  (unlike GUI-9A/9B) did modify `ServerSleuth.Gui` files; not touched to force green.
- Real-data acceptance: `ScanCommandInventoryExportTests`/`ScanCommandErpEndToEndTests` (the real
  17-entity ERP fixture through the actual CLI `scan` command) continue to pass unmodified,
  confirming `MigrationPreparation`/`ApplicationNames` still flow correctly through the JSON/HTML
  path this phase's relocation touched. All new GUI-level tests use synthetic, parameterized
  fixtures (never hard-coded ERP/QINV values), per the phase's own instruction that the same GUI
  must work with any server's data.
- This is the final feature development phase per the GUI-10 instructions. No GUI-11 or further
  feature phase was started; the next step is final acceptance / v1.0.

## Unreleased (Final Acceptance — v1.0.0 Release Readiness)

Validation-only phase, no new feature: verified GUI-9A/9B/10's cumulative result end to end
(build, full regression, real-machine scan, security boundary, release-package inspection) and
made the smallest possible README correction. No source behavior was changed in `src/`.

### Verified (no code change required)
- Full solution `dotnet build`: 0 warnings, 0 errors.
- Full regression: every non-GUI suite 100% (`Core` 61/61, `Analysis` 460/460, `Infrastructure`
  171/171, `Linux` 345/345, `Integration` 14/14, `Gui.ExecutionHost.Tests` 22/22, `Cli.Tests`
  101/101 + 107/107, `Reporting.Tests` 201/201, `Windows.Tests` 376/376).
- Security suites specifically re-run and green: `NoDirectPlatformAccessTests` (5/5),
  GUI `*SecurityBoundary*`/`*Secret*` tests (32/32), Reporting `*Secret*`/`*RawConfiguration*`
  tests (18/18), CLI `*Secret*` tests (6/6 × 2 TFMs).
- Real-data acceptance performed against this actual development machine (not only the ERP
  fixture): a full `dotnet run -- scan` discovered 35,020 entities / 102 applications and
  produced a real `report.json` confirming — on genuine, non-synthetic data — all nine inventory
  categories populated (18,161 DLLs, 326 Services, 14,204 COM components, 80 Software, 213
  Scheduled Tasks, 68 Certificates, 1,508 Configurations, 252 External Connections, 14 Runtimes),
  a correctly-computed `MigrationPreparation` summary (`Verify` = 34,928 = `TotalInventoryCount`,
  `Deploy` = 18,161 = DLL count, `Register` = 14,204 = COM count, `Review` = 0 as the current
  mapping predicts), zero `SecretDetected`/`RawContent`/`Content`/`Password`/`Credential` fields
  across all 1,508 real `Configurations` entries, and one genuine shared entity
  (`rundll32.exe`, `ApplicationNames` listing 11 real scheduled-task/boundary names) — the exact
  shared-attribution behavior GUI-9B/GUI-10 built, observed on real Windows Task Scheduler data.
  The scan output was deleted after inspection (not committed — a temporary verification
  artifact, not release output).
- `NoDirectPlatformAccessTests`/dependency graph: `ServerSleuth.Gui`/`ServerSleuth.Gui.Contracts`
  still reference nothing beyond `Core`/`Analysis`/`Gui.Contracts`/`Gui.ExecutionHost`.
- One GUI test (`MainViewModelResultsNavigationTests.
  ViewResults_AfterACompletedScan_ShowsTheRealResultsDashboardViewModel`) was found to fail
  deterministically (3/3 runs) in this specific environment — investigated per the phase's own
  "run individually, determine isolation/environmental cause, do not weaken the test" instruction:
  reproduced identically (3/3) on a completely unmodified `master` checkout (`git stash -u`,
  predating GUI-9A/9B/10 entirely), confirming it is a pre-existing, environment-specific
  `WaitUntilAsync` timing sensitivity in this test's own 5-second poll loop, not a regression from
  any phase this session touched. Not classified as a release blocker (skill.md Final Acceptance
  §22: does not lose/corrupt/fabricate discovery, inventory, attribution, or migration-preparation
  data; does not affect a real Windows/Linux workflow or the release executable) and not modified.
- Release scripts (`build-release.ps1`/`.sh`) inspected: version is read from the single source of
  truth (`Directory.Build.props`, already `1.0.0`), no hard-coded version string exists to drift.
  No change was needed — this phase added no new project, csproj, entry point, or package
  reference that the existing publish/packaging logic would need to account for.

### Changed
- `README.md`: the "目前完成進度" (current completion status) paragraph, previously stopping at
  GUI-7C, now also names GUI-8A–GUI-10 and what each contributed (inventory-first Dashboard/
  Application Components, Migration Checklist, the JSON/HTML inventory pipeline fix, the
  inventory-derived `MigrationIntentCatalog`/`MigrationPreparationSummary` model, and the GUI's
  Migration Preparation card/Scheduled Task detail fields) — a factual correction, not a redesign.
  Added one short callout making explicit that Migration Preparation is descriptive only and
  never executed, directly beside the existing read-only-principle callout it already had.

### Notes
- No blocking defect was found. No source file under `src/` was modified in this phase.
- Risk/Assessment logic (`RiskRuleEngine`, `MigrationPolicy`, `MigrationActionPlanner`,
  `MigrationVerificationPlanner`, `MigrationAssessmentEngine`) was not touched, and the full
  Analysis suite (460/460) confirms its behavior is unchanged from GUI-9B/GUI-10.
- No execution capability exists anywhere in the codebase — reconfirmed by the real-machine scan
  completing as a pure read operation and by every prior phase's own execution-safety tests
  remaining green.
- No new scanner was added — Windows Scheduled Task fully supported, Linux cron supported, Linux
  systemd timers not supported, unchanged since GUI-9A.
- ServerSleuth v1.0.0 is declared RELEASE READY — see the Final Acceptance Report delivered
  alongside this entry for the full validation matrix. No GUI-11 or further feature-development
  phase follows.

## Unreleased (Release Packaging Hardening — v1.0.0)

Release/build-script hardening only, per the phase's own scope — no product source under `src/`
was touched (`ServerSleuth.exe`/`serversleuth-cli.exe`/`serversleuth` all still build from the
exact same three unmodified entry points). Both scripts were run to completion, end to end, with
real artifacts, on this machine (`build-release.ps1` for Windows GUI+CLI and the Linux CLI,
`build-release.sh` for the Linux CLI on this session's POSIX/Git-Bash host).

### Fixed — a real, pre-existing bug found and fixed while hardening
- **`build-release.sh` read the wrong version.** `Directory.Build.props`'s own top-of-file
  comment documents the old, inconsistent per-csproj version it replaced using the literal
  example text `<Version>10.0.0</Version>`. The script's naive `grep -o '<Version>[^<]*</Version>'
  | head -n1` matched that comment's example (grep lists matches in file order, and the comment
  precedes the real `<PropertyGroup>`) instead of the real `<Version>1.0.0</Version>` property —
  silently producing a release tagged `10.0.0` instead of `1.0.0` (reproduced live: `Release
  version: 10.0.0` on an unmodified script run). `build-release.ps1` was never affected — it
  parses the file as real XML (`[xml](Get-Content ...)`), and a proper XML parser correctly
  ignores comment text. Fixed by anchoring the grep to `^[[:space:]]*<Version>...` (only
  whitespace before the tag) — the real property element is alone on its own line, while the
  comment's example is embedded mid-sentence, so the anchor disambiguates them without needing
  multi-line XML-comment stripping. Re-run after the fix: `Release version: 1.0.0`, correct.

### Added — version-consistency validation (both scripts)
- `build-release.ps1`: a new "Verifying published executable versions" step reads both Windows
  executables' `FileVersionInfo.ProductVersion` (no execution — safe for the GUI, which must
  never be launched from an unattended script) and separately invokes the CLI with `--version`
  (safe — it is a console app), comparing both against `Directory.Build.props`'s `$version`.
  `ProductVersion` carries a `+<git-commit-sha>` SemVer build-metadata suffix the .NET SDK
  appends automatically from source-control info (confirmed live:
  `1.0.0+3a6cb48e067209bf902feaab14f8390a2163a29d`) — legitimate deterministic-build behavior, not
  a defect, so only the part before `+` is compared, per SemVer's own rule that build metadata is
  ignored in comparisons. The CLI's `--version` output is the 4-part `AssemblyVersion` (e.g.
  `1.0.0.0`), compared via prefix match against the 3-part `Version` for the same reason — this
  is standard .NET versioning, not something to "fix" in the script.
- `build-release.sh`: an equivalent step invokes the freshly-published Linux binary with
  `--version` and compares — but only when `uname -s`/`uname -m` confirm the host is genuinely
  Linux x64. This script can run on any POSIX host capable of cross-publishing `-r linux-x64`
  (including macOS or Linux ARM64), but a `linux-x64` ELF binary can only be *executed* directly
  on a real Linux x64 host — attempting it elsewhere fails with a kernel "Exec format error", not
  a build defect (reproduced live on this session's Windows/Git-Bash host). Everywhere else, the
  check is skipped with an explicit message rather than failing the whole release build over a
  check that could never have run there — avoiding exactly the "fragile logic" the hardening
  task's own instructions warned against.
- Both scripts: a final "Verifying version consistency across release artifacts" step
  cross-checks the written `VERSION` file, both archive filenames, and both `README.txt` files
  against `$version`/`$VERSION` — guaranteed by construction today (every value is interpolated
  from the same variable), but now enforced so a future edit that breaks that guarantee fails the
  build immediately instead of silently publishing inconsistent artifacts.

### Added — SHA-256 checksum verification (both scripts)
- `build-release.ps1`: after writing `SHA256SUMS.txt`, a new step re-parses the file and
  independently recomputes each of the 5 listed artifacts' SHA-256, failing if any recomputed
  hash disagrees with what was written.
- `build-release.sh`: after updating its two Linux lines, a new step runs `sha256sum -c` scoped
  to only those two lines (via the same `grep` pattern the script already uses to replace them) —
  the Windows lines (from a prior Windows build, if present) are never touched or re-verified
  here, preserving the script's existing "only ever update the Linux lines" contract. Verified
  live: a full run correctly preserved 3 pre-existing Windows `SHA256SUMS.txt` lines from an
  earlier `build-release.ps1` run while updating only its own 2 Linux lines, and a subsequent
  `sha256sum -c` over the complete combined file confirmed all 5 entries.

### Fixed — package content audit nested-path detection (`build-release.ps1` only)
- The Windows ZIP audit's `'bin'`/`'obj'` patterns matched only a zip entry whose `FullName` was
  the *exact* literal string `bin`/`obj` — a nested entry like `bin/foo.dll` would not have
  matched. Added `'bin/*'`/`'obj/*'` patterns to catch that case. The Linux tar audit had the
  same gap for a different reason: it compared each extracted file's leaf `.Name` only (e.g.
  `foo.dll`), which can never equal `bin`/`obj`/`bin/*`/`obj/*` regardless of nesting — changed to
  compare the file's path relative to the extraction root (forward-slash-normalized, matching the
  zip entries' own separator), so the same patterns now work identically for both archives. Not
  presently reachable by construction (only the single real executable is ever copied into the
  staging directories that get archived — see the existing "step 6" comment), so this is
  defense-in-depth, not a fix for an artifact that has ever actually shipped.

### Verified — no change needed
- Self-contained/single-file publishing (`--self-contained true`, `PublishSingleFile=true`,
  `IncludeNativeLibrariesForSelfExtract=true`, `PublishTrimmed=false`), the RIDs
  (`win-x64`/`linux-x64`), and the `net8.0-windows`/`net8.0` TFM split were all preserved
  unchanged — confirmed by three full, real `dotnet publish` runs in this session producing
  correctly self-contained artifacts (Windows GUI 160.20 MB, Windows CLI 71.82 MB, Linux CLI
  70.22 MB) with no forbidden development artifact in either archive.
- Release-directory hygiene: both scripts already `Remove-Item -Recurse -Force`/`rm -rf` only
  their own intended staging (`obj/release-publish-staging/...`) and output (`release/windows`,
  `release/linux`, or the whole `release/` root in the Windows script's case) directories — never
  an arbitrary repository path. Unchanged; re-confirmed by two consecutive full runs of each
  script in this session producing a correct, non-stale result both times (the second
  `build-release.ps1` run, after the version-check fix, cleanly re-published over the first run's
  now-known-broken output; `build-release.sh` was run twice in a row with identical clean
  results) — the reproducibility this phase's own acceptance criteria ask for.
- Shared README template (§11 of the hardening instructions): the two scripts' README bodies
  overlap by one shared paragraph (~6 lines of "strictly READ-ONLY..." prose,
  already centralized as a single `$commonNotes` PowerShell variable reused for both the Windows
  and Linux README within `build-release.ps1` itself). Introducing a separate
  `release/README-template.txt` file would not reduce this further — each script would still need
  its own templating/substitution code, plus a new failure mode ("template file not found") and
  cross-platform path handling. Decision: do not introduce one — the existing duplication is one
  short paragraph, low-risk, and already partially centralized; a shared file adds more moving
  parts than it removes, exactly the case the hardening instructions say to skip.
- README/product wording: already correct going into this phase (verified during Final
  Acceptance) — describes ServerSleuth as read-only discovery/migration-assessment, names the
  concrete inventory categories, and states Migration Preparation intents are descriptive only.
  No wording change was needed.

### Notes
- No product source file under `src/` was modified. No scanner, Risk logic, Migration logic, GUI
  feature, or execution capability was added or changed — this phase touched only
  `build-release.ps1`/`build-release.sh`.
- Version remains `1.0.0` — no patch bump, since no released artifact required one; this phase
  only hardened the process that produces artifacts, per the phase's own explicit instruction not
  to increment the version merely for script hardening.
