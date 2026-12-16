---
name: vanillabp-testing
description: Testing strategy and concrete test patterns for VanillaBP — feature/acceptance tests (E2E) first for everything user-facing, integration tests for the rest, unit tests for edge cases; >90% coverage measured SEPARATELY per platform, gate at 85; adapters are tested primarily at the migration-adapter SPI boundary; always use test-utils (output suppression, coverage forwarding, free ports). Use whenever writing or reviewing tests in adapter-platform-integration or any adapter repository.
---

# VanillaBP testing strategy & patterns

*Last checked against decision 70 of `adapter-platform-integration`, decision 23 of `camunda7-adapter`, decision 30 of `camunda8-adapter` and decision 12 of `process-engine-api-adapter`. A story which changes behaviour re-reads this skill and moves the anchor.*

## Test pyramid, inverted priority: features first

1. **Feature/acceptance tests (E2E) are the preferred kind** — one per feature and per
   user-visible variation of it (SPI usage AND configuration variants). A story is
   proven by its acceptance test, not by unit coverage: 100% unit coverage is worthless
   if the components don't work together.
2. **Integration tests** cover the rest — they usually produce good coverage on their
   own, leaving only edge cases.
3. **Unit tests** for edge cases and code paths practically never executed at runtime.

"User-facing" means everything the developer using VanillaBP touches: the
`spi-for-java` API, annotations, configuration keys and startup messages.

## Who is "the user"? Different per repo

- **adapter-platform-integration:** the user is the application developer → E2E means
  a booted application (Spring context / Quarkus app) exercising `ProcessService`,
  annotations and configuration, with the **dummy adapter** as the BPMS double.
- **Adapter repos:** the user is the **migration-adapter** — the adapter's job is to
  implement its SPI. Test primarily at that boundary (deployment pipeline calls,
  phase one/two, awareness) against the real BPMS (C7: embedded H2; C8: Testcontainers;
  PEA: the in-memory mock). A developer-level E2E test (via `ProcessService`) is
  needed only **exemplarily** (e.g. one start-to-finish flow) or where genuinely
  meaningful — most user-facing behavior is already covered by the platform
  integration's tests. Don't duplicate it per adapter.
- **But DO duplicate it per platform, inside an adapter.** The exemplary end-to-end flow
  has to run on Spring Boot AND on Quarkus, against the real engine, because the adapter's
  neutral core being correct says nothing about a platform's glue ever calling it. This is
  deliberate duplication and it is the one place the rule above does not apply.

## Coverage: >90% of INSTRUCTIONS, strictly per platform

Target is **>90% instruction coverage, per platform, viewed separately**. The build breaks
at 85, the number `coverage.threshold.spring-boot` and `coverage.threshold.quarkus` hold in
every VanillaBP repository. That is the floor, not the target, and a report between 85 and
90 passes while still naming a gap somebody owes a test for. Neither number is edited to
make a build pass. Instructions,
not lines: it is the number JaCoCo's index page and therefore the README badge show, and
it does not move when code is only reformatted, while line coverage depends on the
compiler's line table.

- `adapter-platform-integration/test-coverage-report/spring-boot` aggregates
  migration-adapter + both SPI modules + Spring modules + Spring ITs; `.../quarkus`
  aggregates the same core plus the Quarkus modules and ITs. **A Spring E2E test must
  never be the reason Quarkus code counts as covered** — that's the whole point of the
  split.
- Adapter repos follow the same scheme: per-platform coverage reports (add them when a
  repo gains its second platform).
- **The number is a completeness signal for end-to-end tests, not a code-quality score**
  (the maintainer's rule). Every documented VanillaBP feature is exercised through EVERY
  platform, so that the parts working is never mistaken for the whole working; measuring
  the platform-neutral core separately per platform is what makes a missing run visible.
  The core lines a platform's tests never reach ARE the features that platform never runs.
  Write about coverage in that frame, in blueprints too: the number is secondary and shows
  that tests which use the software as it is used in production (a simulator as the
  environment, a process driver as the user) still reach most of it. Add a test per
  acceptance criterion, never a test per missed line.
- Which is why **the execution data of one platform must never be fed into the other's
  aggregate**, however tempting it looks when a number is low. It lifts the number and
  destroys the only thing it is good for. It has been proposed and
  rejected; the low Quarkus numbers of the three adapters are that signal working, not a
  bookkeeping defect.
- Reading the gap: compare `jacoco.csv` of both reports class by class. Where a class of
  the neutral core is high on one platform and low on the other, the difference names the
  features the second platform never runs, and that list is the work order.
- JaCoCo setup (copy from adapter-platform-integration's parent pom): agent via
  `@{jacoco.agent}` in the surefire/failsafe `argLine`; test/IT packages excluded
  (`io/vanillabp/integration/test/**`, `.../it/**`); report modules list the covered
  artifacts as dependencies.
- **A module producing a `jacoco.exec` has to be listed in the aggregate of its
  platform.** Forgetting one is invisible: everything covered ONLY by its tests counts
  as missed, and the number then asks for tests which already exist. Seven modules of
  `adapter-platform-integration` had slipped through that way once.
- **The gate:** every repository builds `test-coverage-report/coverage-gate` last. It
  reads the two published reports, breaks the build below `coverage.threshold` (root POM,
  in percent) and compares every module producing a `jacoco.exec` against the two
  aggregates. JaCoCo's own `check` goal cannot do this: it judges one module's classes
  against one execution-data file, while both numbers come from aggregated reports.
  Reading the published report is what keeps report and gate from disagreeing.
- A module whose data belongs to no report is a decision, not an oversight: name it in
  the gate's list of exceptions together with the reason. The same holds for a
  production module left out of the aggregates (the Quarkus `ProcessServiceIdeProducer`
  is one: an unselected CDI alternative which exists for IDE analysis and can never run).
- Every artifact which is delivered is measured, even one which does not run where its
  repository's main product runs (the clients of the Business Cockpit's official GUI API have
  reports of their own).
- **One module is exempt from the rule of 90: the Business Cockpit's `container`.** It is a
  reference and a template, not a product. Its report gates on
  `coverage.threshold.application-spring-boot`, which holds what its suite reached (55) instead
  of 85. The gate still prints its distance from the rule, but that distance is not a finding.
  Like every threshold it is raised as tests arrive and never lowered.

## Always use `test-utils` (`io.vanillabp:test-utils`)

- **`SuppressOutputExtension`** on EVERY test class
  (`@ExtendWith(SuppressOutputExtension.class)`) except the one documented below, and as the **FIRST** class-level
  extension, above `@Testcontainers`: JUnit registers declarative extensions in the order
  they are written, so a Testcontainers extension listed first starts its container, and
  logs it, before anything captures output (2208 debug lines of the Docker
  client in a green build). Both rules are enforced by the `coverage-gate` module of every
  repository via `TestClassConventions`. What starts even earlier than the first callback
  — Docker detection from an `ExecutionCondition`, an image pull, the Ryuk reaper — no
  extension reaches. That is the price, not a reason for a lower level: **output is silenced
  by capturing it, never by lowering a log level.** A record a level drops reaches no
  handler, so it is lost on failure too, and a red build then has nothing useful to show
  (WARN is too little to work with). So `quarkus.log.level` stays at `INFO` and
  `logback-test.xml` holds only `root` at `INFO`, without `WARN` overrides for Testcontainers
  or docker-java. Before deciding anything, measure what is left in a green run.
- **The one exemption: `@PrintsWhenPassing`.** A class whose printed line IS its result
  carries that annotation with the reason instead of the suppression, and
  `TestClassConventions` leaves it alone. VanillaBP has exactly one such class, the
  `CoverageGateTest` of each repository: it measures both platforms against the gate and
  against the rule, and that measurement belongs in the log of a green build, where
  somebody who has just written tests can read whether the gap got smaller. Anything else,
  a mock that warns or a container that boots, is noise and gets suppressed. A second
  exemption needs a reason of the same shape, which is why the annotation demands one in
  writing. In the Quarkus test modules the level stays at
  `INFO` — a record a level drops reaches no handler and therefore no capture, so a red
  build would replay nothing. What those modules cannot capture is the boot of an
  application: Quarkus logs it into a log context of its own, in the Quarkus extension's
  `beforeAll`. For a FORKED application (prod-mode tests of the adapters) that is a dozen
  lines per class and stays visible; for an application booted IN the test JVM (platform,
  pea) it was 311 lines per module, which is why those modules keep
  `redirectTestOutputToFile` and their workflow uploads the reports when a build fails. It buffers stdout/stderr and prints it
  **only when the test fails** — build logs stay clean. Add
  `@SuppressBackgroundOutput` when background threads (Testcontainers, DB drivers)
  would print after the class finished. The extension is also a `ParameterResolver`:
  inject `CapturedOutput` to **assert log content**. A finding of the start is NOT asserted
  this way, see `StartupFindingsReader` below.
- **`StartupFindingsReader.findingsOf(...)`** for the findings of a start. It returns one
  `StartupFinding` per finding, with `severity()`, `topic()`, `scope()` and `message()`.
  See the next section for the rule.
- **`TestCoverageUtils.testCoverageJavaAgent(...)`**: forwards the JaCoCo agent into
  forked JVMs — mandatory for `QuarkusProdModeTest` (`setJVMArgs(...)`), otherwise the
  forked run produces no coverage.
- **`OneFreePortPerJvm`** for ports (one port per test JVM, not per call); **`TestJvmArgs`** (e.g. `quarkusProdModeTestDefaults()`)
  for standard forked-JVM args; **`SpringBootTestApplication`** to build Spring test
  apps with custom classpath resources (add/hide resources) WITHOUT extra Maven
  modules; `FullyQualifiedRepositoryBeanNameGenerator` for JPA test apps with
  repository name clashes.

## Established patterns (study real examples before writing new tests)

- **Spring, focused context:** `ApplicationContextRunner` with explicit
  `AutoConfigurations.of(...)` + `withUserConfiguration(...)` — boots exactly the
  configuration under test (example:
  `spring-boot-integration/integration-tests/main-integration-test/.../AdapterConfigurationTest`).
  Use for discovery/wiring/validation tests where a full boot would drag in unwanted
  lifecycles.
- **Spring, E2E:** `@SpringBootTest` with a real test application (JPA/H2, dummy
  adapter or real BPMS) — see the outbox ITs
  (`outbox-jpa-integration-test`, `outbox-mongo-integration-test`) for
  transaction/rollback/recovery test shapes (incl. context-restart recovery tests).
- **Quarkus, CDI-level:** `QuarkusExtensionTest` (`@RegisterExtension`) with
  `.withApplicationRoot(jar -> jar.addAsResource("application.yaml").addClass(...))` —
  workflow-module marker files added via
  `addAsResource("workflow-module-descriptor/workflow-module", "META-INF/workflow-module")`.
  The application's class loader loads the test class itself, so a helper called from a
  static field of the test class must be added with `addClass` too, or `<clinit>` fails with
  `NoClassDefFoundError`.
- **Quarkus, E2E:** `QuarkusProdModeTest` with
  `.setJVMArgs(testCoverageJavaAgent(quarkusProdModeTestDefaults()))`, `.setRun(true)`,
  `quarkus.http.port` from `OneFreePortPerJvm`; the test application exposes small
  **`introspect/...` REST endpoints** that report internal state, asserted with
  RestAssured (example:
  `quarkus-integration/integration-tests/workflowmodule-integration-tests/.../MultipleWorkflowServicesTest`).
- **Test doubles:** the dummy adapters (both platforms) are THE test vehicle for
  platform features; listener hooks (`DummyAdapterPhaseTwoListener` /
  `DummyPhaseTwoListener`, `Recording*` test beans) observe and can fail dispatches to
  test retry paths. PEA's `InMemoryProcessEngine` records invocations incl.
  `ExecutionMode`.
- Real-BPMS tests: C7 embedded on H2 (cheap — use freely); C8 via Testcontainers with
  `@Testcontainers(disabledWithoutDocker = true)`; MongoDB via Testcontainers.
- **A real engine or cluster needs `@DirtiesContext` on the class, plus its own database
  respectively container.** Spring caches every test context until the JVM exits, and all
  IT classes of a module share one Surefire fork: a context which outlives its test keeps
  working — C7's job executor polls the database the next classes use, C8's job workers
  poll a gateway Testcontainers already stopped. That accumulation is what made the
  seventh Zeebe container of `camunda8-adapter` run into test timeouts, and what let two
  C7 engines fish each other's jobs. Classes deliberately SHARING one context (identical
  `@SpringBootTest`, no `@DynamicPropertySource`) stay without the annotation — it would
  rebuild their context between classes.
- **A test scenario gets its own workflow module id.** VanillaBP registers the
  `@WorkflowService` classes of a workflow module from the CLASSPATH, and all tests of one
  Maven module share one classpath. Two scenarios using the same module id therefore
  register each other's workflow services, and every context is asked for the persistence
  of aggregates it never heard of - that ENDS the startup instead of
  failing at the first task, which is how the Camunda 8 adapter's 19 IT classes went red at
  once. So a new scenario brings its own module id, its own `resources-location` and its own
  BPMN resources, and its configuration file configures only that module. Do
  not answer the symptom with a persistence double for the other scenario's aggregate
  class: that couples the two, and the next aggregate breaks a test nobody touched.
- **A test application which never persists says so**, with an
  `AggregatePersistenceAware<Object>` bean whose methods throw (the platform's
  `NoPersistenceForTheSampleAggregate` is the pattern; the Camunda 8 adapter's smoke
  application and the Process-Engine-API adapter's `TestPersistenceConfiguration` follow
  it). It sits at the greatest inheritance distance, so a double or a repository for a
  specific aggregate still wins. A `SpringDataUtil` stub whose `getRepository` throws is
  NOT enough any more: that throw is exactly what the startup check reports.
- **A dispatch observed is not an entry finished.** The listener hooks of the dummy
  adapter run INSIDE the dispatch. The dispatcher frees the entry's idempotency key one
  update later, when it marks the entry DONE. So a test which schedules the same
  operation right after a listener reported the dispatch can meet an entry which is still
  pending: the schedule is discarded as a duplicate, correctly, and the invocation the
  test waits for never comes. Red on a loaded machine, green on the next run. That reads
  like flakiness. It is not. An assertion about deduplication therefore waits for the
  STORE, until nothing of that key is left undone, never for the listener. The timeout is
  not the knob: sixty poll cycles were never the problem. And where a test plans against
  a pending entry on purpose, it says so in a comment, because both shapes look the same
  from the outside. This was fixed twice already, once in the gruelbox deduplication
  window test, once in the repetition tests of all four outbox stores.
- **A negative assertion on a message names a sentence a positive assertion names too**,
  in the same test class. A test which asserts that some wording is NOT in the output stops
  checking anything the moment that wording is reworded, and it stays green while it does:
  the sentence it excludes no longer exists, so of course it is absent. A positive
  assertion in the same spot goes red instead, which is what sends whoever reworded the
  message to the negative one next to it. So pair them: the case which SHOULD report the
  finding asserts the sentence, the case which should not asserts its absence, and both
  quote it in the same words. `Camunda7OldProcessVersionsIT` is the example; before it was
  paired, `!reported.contains("served by NO @WorkflowTask method")` was the only
  place in the class that knew the sentence at all, and a rewording of the message would
  have left it green whatever the check reported. Two things are NOT this rule: asserting
  that a SECRET or a raw value does not leak into a message (there is no positive twin, and
  the point is the absence itself), and a phrase taken from a constant rather than typed
  out, which a rename carries along.
- **A startup finding is asserted as ONE entry, never as a string.** At the end of a start
  VanillaBP writes its findings as one block. Each finding has a subject line (the scope:
  workflow module, BPMN process, adapter id) and a sentence below it (the message). A test
  which searches the whole output for the scope and for the sentence on their own passes when
  the two halves come from two DIFFERENT findings. Many findings name the same adapter id, so
  `contains("adapter 'c7own'")` is true for nearly every start. Read the findings instead and
  match scope and message of the same one:

  ```java
  final var findings = StartupFindingsReader.findingsOf(
      application.getBean(MigrationAdapterProperties.class));
  assertTrue(findings
      .stream()
      .anyMatch(finding -> (finding.scope() != null)
          && finding.scope().contains("adapter 'c7own'")
          && finding.message().contains(MISSING_DELIVERY_LOG)),
      findings::toString);
  ```

  The reader takes the `MigrationAdapterProperties` of the application (or its
  `StartupFindings`) and reads them from the running application, not from the output, so
  a new layout of the block breaks no test. So read them BEFORE the application is closed.
  Severity and topic come back as the platform's enum constants; compare them with `==` to
  `StartupFindings.Severity` and `StartupTopic`. `entry()` gives one finding as
  `scope: message`, for a phrase which spans both halves. A finding which arrives after the
  block was written goes to the log on its own line and is not returned; assert that one
  line, scope and message together, on the output. Section 3.9 of
  `migration-adapter/ADAPTER-AUTHORS.md` in `adapter-platform-integration` describes the
  findings.
- **A test class which reads the delivery log gets a database of its own.** The table
  `VANILLABP_TASK_DELIVERY` survives the change from one test class to the next, while the
  workflow aggregates start fresh with every context. A class reading the delivery log then
  sees the records of the class before it: green alone, red in the full run, and it looks like
  a defect in the read path although it is none. Give such a class its own H2 database (its
  own name), not the shared one of the module.
- **A change to the interplay of phase one and phase two is tested against a real engine
  before the merge.** The BPMS double and the platform tests are not enough: user tasks of
  the Camunda 7 family are `asyncAfter`, which the double does not know. A core change once
  passed some 1,600 green platform tests, was merged, and only a blueprint run showed that a
  scheduled correlation ran before the engine continued and was lost with a WARN; it was
  reverted. So build the blueprint part of such a change locally against your own platform
  build (a separate `-Dmaven.repo.local`, installed there) with an embedded engine (Camunda 7,
  Operaton or CIB seven), ideally the blueprint `module-bpms-migration`, and switch off pauses in the
  tests (`sleep`, the default `pollDelay` of Awaitility).
- **A rebuild is measured by its visible result, not by its technique.** For a simulator, a
  test double or the Business Cockpit's dev shell, what counts is that the result is exactly
  the same (data, CSS, element hierarchy). How it is produced is secondary, so test the
  observable result instead of copying the mechanics of the original.
- **HTTP status codes are asserted by their meaning, never as a bare number.** Not
  `isEqualTo(409)`, but `BcTaskClaimedByAnotherUserException.HTTP_STATUS_CODE` for answers of
  the Business Cockpit support, otherwise `HttpStatus.BAD_REQUEST` (Spring) or
  `Response.Status.BAD_REQUEST`. Then the test says what the number means in its context.
  This holds in blueprints, in the cockpit and in adapters.
- **Shared test beans are reset by the test which changed them** (`@AfterEach`), not only
  in the next class's `@BeforeEach`. Surefire and Failsafe run `alphabetical` (parent POM)
  so a runner's order matches the local one, but a left-behind window or stub answer still
  poisons whoever comes next — the platform's `TaskOperationsDispatchTest` waited 300 s per
  test for exactly that reason.

## Checklist for a story's test plan

1. One acceptance test per feature + per user-visible variation (SPI overload,
   config option, failure policy) — on BOTH platforms where the feature exists.
2. Adapter stories: assertions at the migration-adapter SPI boundary against the real
   BPMS/double; exemplary developer-E2E only once.
3. Rollback/idempotency/recovery shapes where transactions or at-least-once semantics
   are involved (copy the outbox IT shapes), with every precondition read from the store
   rather than from a listener.
4. Startup-finding tests assert message CONTENT (property keys!) and the scope of the SAME
   finding through `StartupFindingsReader`, never two parts of the output on their own, and
   every sentence one of them excludes is asserted positively somewhere in the same class.
5. Check the per-platform coverage reports afterwards; fill gaps with integration
   tests first, unit tests for the remaining edges. Target >90% per platform, build breaks at 85.
6. Every class: `SuppressOutputExtension` (only `CoverageGateTest` is exempt, via
   `@PrintsWhenPassing`); forked JVMs: coverage forwarding.
7. A new test scenario: its own workflow module id, and an owner for every aggregate its
   context registers (see the two rules above).
