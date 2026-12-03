---
name: vanillabp-concepts
description: Glossary and architecture of VanillaBP Version 2 — use when working on any VanillaBP feature, when terms like workflow module, workflow aggregate, migration adapter, adapter SPI, extension, BPMS election or two-phase start appear in a task, or when deciding in which module code belongs.
---

# VanillaBP Concepts (Version 2)

*Last checked against decision 70 of `adapter-platform-integration` and decision 8 of `spi-for-java`. A story which changes behaviour re-reads this skill and moves the anchor.*

VanillaBP applies hexagonal architecture to business processing: business code is
written only against the SPI (`spi-for-java`), never against BPMS APIs. All workflow
state lives in a *workflow aggregate* — process variables are not used directly.

## Architecture (dependency flow)

```
Business code
    │ uses
spi-for-java                      (annotations + interfaces; Java 17; user-facing)
    │ brought to life by
Platform integration              (spring-boot-integration / quarkus-integration)
    │ delegates to
migration-adapter                 (platform-neutral core, plain Java)
    │ orchestrates
BPMS adapters                     (implement the migration-adapter SPI; separate repos)
```

**Rule of thumb: implement features in `migration-adapter` (plain Java, no platform
dependencies).** Platform integrations only do platform-specific work: loading
configuration, scanning/analyzing business code, creating beans. This way features
reach Spring Boot, Quarkus and future platforms (Jakarta EE) from one code base.

## Glossary

- **Process vs. workflow:** *Process* = the BPMN model. *Workflow* = one running
  instance of it. Use the terms strictly this way.
- **BC:** short for *Business Cockpit*. "All BC repositories" means `business-cockpit`, its
  adapter repositories `business-cockpit-*-adapter` and their wikis. Do not confuse it with the
  npm packages `bc-shared`, `bc-ui` and `bc-types`, which carry the same letters.
- **Completion vs. cancelation:** two ends of a user task or an asynchronous task, kept apart
  everywhere (code, decisions, wiki). *Completion* = the task ends successfully from the
  TECHNICAL point of view; the business result may still be negative and throw a BPMN error.
  *Cancelation* = the engine ends the task without completing it, for example through a
  boundary event, because the task became obsolete. A common word like "termination" hides
  the difference, and the difference has consequences: on the Process-Engine-API (measured with
  the reference implementation on embedded Camunda 7) a completion calls the termination
  handler inside `completeTask`, on the caller's thread and transaction, while a cancelation
  calls back one pull cycle later on a worker, without a transaction. A completion is repeated
  through the phase-two entry, a cancelation is not. Older texts need care: the reference
  reports `delete` also for a task somebody completed in a task list, so the Business Cockpit
  reports that one as CANCELED.
- **Workflow module:** BPMN model(s) + their implementation for one use case, packaged
  as its own Maven module (JAR). Declared by a marker file `META-INF/workflow-module`
  whose *content* is the workflow module ID. Purpose: encapsulation, avoiding BPMN name
  clashes, visibility scopes in the BPMS (e.g. tenant ID). Every application consists
  of at least one workflow module; without a marker file the whole app is the *global*
  module.
- **Workflow module configuration:** per-module config files named after the module ID
  (`loan-approval.yaml`, `loan-approval-<profile>.properties`, ...). They are DEFAULTS:
  everything the application configures outranks them, `application.yaml` and its
  profile variants included (`UPGRADE.md`, a regression against version 1).
  Spring Boot: appended at the END of the environment by an `EnvironmentPostProcessor`;
  Quarkus: generated config sources with ordinals 230 (properties) / 235 (YAML), below
  the application's own files. Inside a module the profile variant still beats the plain
  file.
- **Workflow aggregate:** a DDD aggregate with a 1:1 relation to one workflow instance,
  holding all data the workflow needs. BPMN expressions (JUEL/FEEL) reference aggregate
  attributes. Best practice: intention-revealing boolean getters instead of raw
  attributes, to decouple BPMN from the data model. JPA is not mandatory.
- **`@SyncWithBPMS` / `@NoSyncWithBPMS`:** fine-grained control over which parts of the
  aggregate are synchronized with the BPMS, on the class, on an attribute or on a nested
  type, most specific winning, including
  the inheritance along that chain and the startup validation of a class which annotates
  attributes both ways. The default is `FULL` on all three adapters, for portability and
  because a version-1 application must not have to touch code; the recommendation is the
  opposite, as little as possible and as much as needed. An aggregate which really
  shares everything does not start, though. `FullSyncCheck` asks the sync model, once
  per registered workflow, what would travel if nothing at all were held back, and
  where that is the whole aggregate the startup ends with a message naming the two ways
  on: annotate what the models really need, or allow the full sync for that one
  workflow
  (`vanillabp.workflow-modules.<module>.workflows.<bpmn-process-id>.allow-full-sync-with-bpms`).
  In version 1 both annotations existed in the code only as groundwork for version 2. They
  were never implemented, documented or announced to users: version 1 sent the aggregate
  serialized, and limiting it was the application's job. So never describe them as a gap or
  a broken promise of version 1; version 2 turns the limit into a startup check.
  So a version-1 application still needs no code change, but it does have to say once
  what it shares, and that is the point of the check (decision 66). The permission is
  read at the workflow and nowhere else, a deliberate exception from the resolution
  over four levels: written higher up it would cover the workflow somebody adds next
  week, and the same line at the application, at a workflow module or in an adapter
  section is answered with a message saying where it belongs. The aggregate's ID
  attribute is left out of the check, because that value reaches the BPMS whatever the
  sync model says, and a secondary BPMN process is covered by the permission of the
  primary one.
- **Portable values (`PortableValuesCheck`):** the startup check of what travels between the
  aggregate and the BPMS. It applies two different rules, one per direction. TO the BPMS
  (values of the aggregate), only `boolean` and `CharSequence` travel without being asked
  (`travelsInEveryExpressionLanguage`); everything else needs an entry in
  `vanillabp.workflow-modules.<module>.workflows.<process>.declared-aggregate-values`. That
  entry is judged by its path alone (`DeclaredAggregateValues#covers`), so a declaration
  admits EVERY type, `java.util.List` and `Map` included. FROM the BPMS, for a `@TaskParam`,
  a type which names nothing (`Object`, `Map`, a collection) is reported because every BPMS
  answers it with whatever its own serialization produced (`namesNoType`, used in
  `judgeOneTaskParam` only). A collection as a value of the aggregate is not affected by that. Read `judgeAggregateValues` against `judgeTaskParams` before
  following advice about this check: a claim that a declared `List` is refused once nearly
  turned a small repair into a rewrite of a test application's types. Whether a value belongs
  to the BPMS at all (`@NoSyncWithBPMS`) is a separate question.
- **Adapter:** a BPMS-specific implementation of the migration-adapter SPI. One adapter
  instance per configured adapter id, and several ids of one BPMS type are allowed.
  Adapters live in separate repositories, three of them in this workspace: Camunda 7,
  Camunda 8 and the bpm-crafters Process-Engine-API.
- **Migration adapter:** the platform-neutral meta-adapter ("an adapter aware of other
  adapters"). Selects the BPMS per workflow via prioritized adapter lists and enables
  migrations (on-prem→SaaS, version upgrades, BPMS switch). Must itself handle eventual
  consistency of remote BPMS — otherwise fallback election ("try Camunda 7 if the
  instance is not in Camunda 8") is impossible.
- **BPMS election:** configuration `vanillabp.prioritized-adapters`, overridable per
  workflow module and per workflow; most specific non-empty value wins. New workflows
  always start in the first adapter; existing instances are located by asking adapters
  in priority order, through the four awareness probes of `MigratableProcessService`
  (`awarenessOfTask`, `awarenessOfUserTask`, `awarenessOfWorkflow`,
  `awarenessOfWorkflowForRedispatch`), each answering a `WorkflowAwareness` for the
  `WorkflowScope` it is handed. `isTaskActive` with its three-valued answer is gone.
  The election is implemented, in `WorkflowLocator`.
- **Election cache** (`WorkflowAdapterCache`, integration SPI): remembers which adapter
  holds a workflow, so the next operation skips the probing walk. Entries are HINTS —
  losing one costs an extra walk (and, on an eventually consistent BPMS, the
  visibility window), never correctness. The in-memory default is bounded and
  expiring, sized by `vanillabp.workflow-adapter-cache.max-entries` / `.time-to-live`
  (10.000 / 1 h); a cluster shares elections by providing its own bean. Two sets of
  meters, because they answer different questions. What the ELECTION asked of the
  cache is counted in `WorkflowAdapterCacheStatistics` and published as
  `vanillabp.workflow.adapter.cache.hits`, `.misses` and `.ended.marks`. Those are the
  same numbers for every implementation, so they survive an application plugging in its
  own cache. What only the in-memory default knows about itself carries a prefix of its
  own, `vanillabp.inmemory.election.cache.size`, `.size.ended`, `.evictions`,
  `.evictions.unused` and `.lost.hints`
  (`InMemoryWorkflowAdapterCacheStatistics`): a size and an eviction are properties of
  one implementation, and the cache VanillaBP ships for Hazelcast has no size bound at
  all. Meters are Micrometer where Micrometer is present, optional on both platforms.
  Hints lost to eviction pressure produce a guiding WARN at most once per hour.
- **Two-phase start / transaction outbox:** workflow start is split into
  `startWorkflowPhaseOne` (inside the local DB transaction) and
  `startWorkflowPhaseTwo` (after commit, scheduled via the `PhaseTwoOutbox` SPI
  within the same transaction). Prevents ghost workflows with remote BPMS; embedded
  BPMS do everything in phase one. Dispatch chain (as short as possible):
  outbox store → core-owned `PhaseTwoRouter` → `MigrationProcessService` → adapter.
  For START the adapter elected in phase one IS persisted with the outbox entry
  and used in phase two (stale entries after config changes yield a guiding
  error); future probing operations carry no adapter ID.
- **Extension:** an integration that plugs into deployment/wiring in addition to the
  BPMS adapter (e.g. the VanillaBP Business Cockpit). Entry point:
  `ExtensionWiringService` (own `wireBpmn` + `startWorkflowProcessing`, ordered by
  `getOrder()`, filtered by matching model/context types). An extension may define its
  own SPI (e.g. `@UserTaskDetailsProvider` of the Business Cockpit); such SPI lives in
  the extension's `wireBpmn` implementation, never in the VanillaBP core.
- **Platform integration:** the thin platform-specific layer (Spring Boot / Quarkus)
  that brings the SPI to life and delegates to the migration adapter.
- **Processing context (`PC`):** adapter-specific object accumulated across all BPMN
  files of a workflow module during the deployment pipeline
  (`readBpmn` → `prepareBpmn` → `wireBpmn` → `deployResources` →
  `startWorkflowProcessing`).
- **`TransactionRunner` / `TransactionRunnerAware<A>`:** the transaction
  VanillaBP wraps around everything it does with one aggregate (delivery lookup,
  `loadById`, handler, `save`, delivery record, outbox entry). Lives in the integration SPI,
  so an application whose aggregates are stored in a system the platform does not manage
  (event store, ledger, message producer, an API) contributes its own unit of work -
  either as a plain bean serving every aggregate, or attributed per aggregate through the
  aware bean, whose named class may be an interface all aggregates of a workflow module
  implement (most specific wins, a tie ends the boot). Resolution order: aware bean,
  application bean, platform runner (Spring: a unique `PlatformTransactionManager`;
  Quarkus: JTA, always there), nothing - which ends the boot where the first-priority
  adapter needs a two-phase commit. The platform also reports what the transaction COVERS
  (`TransactionCoverage`), which is how a MongoDB aggregate without a
  `MongoTransactionManager` and a MongoDB deployment without a replica set are named at
  startup; `vanillabp.transactions.unguarded-aggregate-writes` accepts the weaker
  behaviour deliberately.
- **`AggregatePersistenceAware<A>`:** persistence abstraction
  (`getAggregateClass`, `save`, `getAggregateId`). Lives exactly once in the
  integration SPI `io.vanillabp:vanillabp-integration-spi` (package
  `io.vanillabp.integration.spi`), provided transitively by both support modules.
  The implementation with the most specific generic aggregate type wins
  (inheritance-distance metric in `AggregatePersistenceResolver`). An application
  implementation always beats the platform defaults: Spring Data on Spring Boot,
  and on Quarkus a Panache repository, a Panache active record (JPA or MongoDB) or
  a Spring Data repository, picked at build time per aggregate
  (`DefaultAggregatePersistenceResolver`).
- **`PhaseTwoOutbox` / `PhaseTwoCall` / `PhaseTwoRouter`:** adapter-SPI contract
  for crash-safe phase-two dispatch of two-phase BPMS calls. Stores implement
  exactly one method `boolean schedule(PhaseTwoCall)` (enlist in local
  transaction); the core builds the immutable `PhaseTwoCall` record via
  `PhaseTwoCall.of(operation, ...)` (a store rebuilding a call from a persisted
  entry uses `forDispatch(name, ...)`; the aggregate ID travels as String only).
- **`PhaseOperation`:** one operation, defined once — persisted NAME +
  idempotency-key derivation + `Election` (which BPMS serves it) + whether every
  adapter has to serve it + whether the activation travels + the words it names
  itself with. What it DOES is the adapter's `PhaseOperationHandler`
  (`phaseOne`/`phaseTwo`), contributed per operation in
  `MigratableProcessService#phaseOperations()` — so adding an operation is one
  constant in the core and one entry per adapter (decision 29 of the platform;
  `AddingAnOperationTest`). The core runs everything through
  `MigrationProcessService#execute` / `#executePhaseTwo`. The registry
  (`PhaseOperationRegistry` + `PhaseOperationDispatch`) resolves a persisted name at
  dispatch time. The core registers its nine operations in the router; an EXTENSION
  registers namespaced ones
  (`my-extension:NOTIFY`, enforced) and gets their calls in its own handler, without
  adapter election. An unregistered operation at dispatch = guiding error, entry
  stays in the store. Contract: unique idempotency key enforced by the store (duplicate
  schedule = no-op, returns false; START key = module|process|aggregateId), DONE
  instead of delete (async cleanup after `vanillabp.outbox.retention`, default
  7 days), documented at-least-once residual window. Dispatch goes through the
  core-owned `PhaseTwoRouter` (registry (module, process) →
  `MigrationProcessService` + platform-registered `Function<String,Object>` ID
  converter, registered at bean creation); START uses the persisted adapter ID,
  future operations probe adapters. Default implementations per
  platform/persistence; config `vanillabp.outbox.*`.
- **`TaskDeliveryLog` / `TaskDelivery` / `TaskDeliveryLogAware`:** the
  INBOUND counterpart of the outbox - durable memory of the task deliveries the core
  processed, so a redelivery of work an at-least-once BPMS never learned the result of
  reports the recorded outcome instead of running the `@WorkflowTask` method again. The
  identity comes from the adapter
  (`TaskInvocationContext.getDeliveryId()`: C8 job key, PEA task id, C7 none - it
  delivers in its own transaction, so a redelivery proves nothing was committed) and is
  qualified by `TaskDeliveryKey` (adapter|module|process|event|deliveryId, hashed above
  512 chars). The record is written in the HANDLER's transaction (a rolled-back delivery
  leaves none and runs again), carries the `WorkflowTaskOutcome` incl. BPMN error code,
  and is resolved per aggregate (`TaskDeliveryLogResolver`, mirroring the outbox
  resolver). Switch: adapter-scoped `deduplicate-deliveries` (default true, resolvable
  per module/workflow/task); `MigratableProcessService.deliversTasksAtLeastOnce()`
  decides only whether a missing log is worth a startup WARN. Stores: own table
  `VANILLABP_TASK_DELIVERY` (shared SQL in the core's `JdbcTaskDeliveryStore`) resp.
  collection `vanillabp-task-deliveries`, settings shared with `vanillabp.outbox.*`
  (create-schema, retention). Deliberately NOT gruelbox on Spring/JPA: gruelbox
  dispatches calls, a delivery record is read back.
- **Two writers on one workflow aggregate:** a BPMN process holding more
  than one token has two branches writing the same aggregate - one in the transaction
  VanillaBP owns for its task, one in the transaction the application opens around its
  API call - and a persistence layer writing the whole record loses what the branch
  committing first wrote. VanillaBP does not resolve it, it makes it visible: adapters
  report the elements producing a second token during `wireBpmn`
  (`WorkflowTaskInvoker#reportConcurrentTokenElements`), the core warns once per BPMN
  process where the aggregate has no version attribute (`ConcurrentTokenCheck`, matching
  the annotation by its SIMPLE name so JPA and Spring Data are covered without a
  dependency), and a version conflict in a commit the core owns is named by one guiding
  ERROR and rethrown UNCHANGED (`AggregateWrite#inTransaction`, classification through
  the platform's `TransactionRunner#isConcurrentModification`). Deliberately NO retry
  inside the framework: the BPMS retries and ends in an incident, and a handler may have
  called a remote API before the commit failed. Where the BPMS owns the transaction (C7
  embedded) VanillaBP never sees the conflict. The delivery record rolls back
  with the aggregate, so the retried delivery runs the handler again - which is the
  boundary between the two stories, documented on the wiki page `Workflow-aggregates`.
- **Workflow-ended notification:** optional `@WorkflowEnded` method (spi-for-java,
  value record `WorkflowEnd`); adapter SPI `…adapter.spi.workflowend`
  (`WorkflowEndedInvoker`, implemented by `WorkflowTaskRegistry`). Adapters ask
  `workflowEndedHandlerExists` while wiring and attach a listener ONLY where a method
  exists. C7: END execution listener at the process scope, in the engine TX,
  COMPLETED vs. CANCELED via delete reason; C8: `end` execution listener on the
  process element plus worker, plus a `cancel` listener from release line 8.10 on;
  PEA: not possible, WARN (gap 17).
  At-least-once; a deleted aggregate is skipped, not an error.
- **Signals:** `ProcessService.sendSignal(name)` is a BROADCAST (no aggregate, no
  election). It fans out over the deployment union of the workflow module; embedded
  BPMS broadcast in phase one, remote ones via the `SEND_SIGNAL` outbox operation
  (adapter id persisted per entry, NO idempotency key). Adapter SPI:
  `sendSignalPhaseOne`/`sendSignalPhaseTwo` (defaults throw guiding). Deliberately no
  instance-targeted variant - Camunda 8 cannot do it. SCOPE = the workflow module of
  the calling process service (own client + tenant per adapter, module prefix applied
  in `use-prefix`); crossing module boundaries is the application's job.
- **`aggregateChanged`:** `ProcessService.aggregateChanged(aggregate)` pushes
  the values shared per the sync model at the workflow's GLOBAL scope,
  `aggregateChanged(aggregate, taskId)` in the scope the task RUNS in (process,
  embedded subprocess, or ONE iteration of a multi-instance embedded subprocess - never
  the task's own scope) and deliberately NOT additionally globally. Shape mirrors
  `correlateMessage` (save, probe `awarenessOfWorkflow`, phase one embedded / outbox
  remote); core operation `AGGREGATE_CHANGED` WITHOUT idempotency key, because the
  values are read at dispatch time. Adapter SPI
  `aggregateChangedPhaseOne`/`aggregateChangedPhaseTwo` (defaults throw guiding). C7
  writes `setVariables`/`setVariablesLocal` and thereby makes conditional events work
  (technical marker variable `vanillabpAggregateChanged` when nothing is shared); C8
  sends `SetVariables` and NEEDS secondary storage (query API translates aggregate id
  into instance/element keys); PEA cannot do it at all (gap 18).
- **BPMS-initiated start:** a workflow started by the BPMS itself (timer, signal or
  conditional start event) has no aggregate yet, so the core builds one: adapter SPI
  `io.vanillabp.integration.adapter.spi.workflowstart` (`BpmsInitiatedStartInvoker`,
  implemented by `WorkflowTaskRegistry`, plus spec/context/result types); adapters
  report their start events during `wireBpmn` and notify at runtime. ID rules: the
  BPMS' own identity of the start (remote: instance key) > a timer's trigger time >
  generated > left to the persistence layer. Optional application hook
  `@WorkflowStartedByBpms` (spi-for-java) building or enriching the aggregate. C7:
  execution listener on the start event, business key set from the aggregate; C8:
  injected `zeebe:executionListener` (eventType `end`, `start` is rejected there);
  PEA: deployment fails guiding (gap 16).
- **Process version (`version` attribute):** `@WorkflowTask`,
  `@WorkflowStartedByBpms` and `@WorkflowEnded` carry `version`, matched against the
  version of the deployed process DEFINITION as the BPMS counts it (C7/C8: integers
  upwards per process id) - never a business version. Core: `VersionRange` (parse once,
  `matches`, `overlaps`) plus `ProcessVersions` (catalogs per module/process) in package
  `workflowtask`, used by all three registries. Formats: `*`, `3`, `1-3`, `>3`/`>=3`,
  `<3`/`<=3`, and a version TAG (`camunda:versionTag` / `zeebe:versionTag`) anywhere a
  number may stand; ranges over tags use `..` (a tag may contain `-`). Numbers cost
  nothing (compared to the reported version); a TAG is placed through the adapter SPI
  `spi.version.ProcessVersionCatalog` (base class `CachingProcessVersionCatalog`),
  registered per process in `wireBpmn` and warmed by
  `WorkflowTaskInvoker.resolveProcessVersions(module)` at the END of `deployResources`,
  with an on-demand BPMS query for a version this node never deployed (rolling
  deployment). Duplicate detection = real OVERLAP of the ranges (disjoint ranges are
  legitimate), checked at registration and again after the tags were resolved. C7 reports
  the version everywhere (cached per definition id) and can be asked for tags; C8 ships it
  with every job, tags need the query API; PEA only reports the tag of the current task
  where the engine supplies it (gap 19).
- **`WorkflowAwareness`:** enum (`ACTIVE`, `COMPLETED`,
  `UNKNOWN_TO_BPMS`, `BPMS_UNAVAILABLE`) returned by the four awareness probes of
  `MigratableProcessService` (each takes a `WorkflowScope`; the workflow probes take the
  aggregate persistence as well, because the aggregate-ID variable is named after the
  aggregate's ID attribute) — the basis of the election `WorkflowLocator` implements.
  `BPMS_UNAVAILABLE` means retry later, never fall back.
- **Deployment-failure policy:** `vanillabp.adapters.<id>.deployment-failure` =
  `fail` (default) | `warn` (non-first-priority adapter may fail deployment
  without preventing boot). Retry/backoff configuration (`vanillabp.resilience.*`)
  was removed ("optimize late") - it returns per adapter with the first consumer
  through the phase-two outbox.
- **Dummy adapter:** log-only adapter in each platform's integration-tests; template
  for adapter authors and test double for infrastructure tests without a real BPMS.

## Design premises

- **VanillaBP processes are always new processes.** The same business process often exists
  more than once, then with another BPMN process id. Supporting a process which VanillaBP does
  not serve (a listener served by a foreign worker, an instance another tool started) is nice
  when it comes for free, but it must not restrict or complicate a design. Design for what
  VanillaBP serves itself, and name the foreign case in one sentence of the documentation
  instead of building a second way next to it. Several designs once spent effort and tests on
  such cases, and they do not happen in practice.
- **Two ways of wiring a task, until VanillaBP's own BPMN arrives.** VanillaBP 2.1 is planned
  to bring a BPMN and a modeller of its own, which know only the element id; the adapter adds
  the BPMS attributes while deploying, and `taskDefinition` of `@WorkflowTask` is meant to go
  away. Until then everything supports both ways, the task definition (as the model writes it
  for the BPMS) AND the element id (`id`), and where both are written the element id wins
  (decision 51 of `adapter-platform-integration`). A new key which names a task accepts both already in 2.0
  (`implemented-externally` was the first). Treat a limit which exists only for the `id` way as
  temporary and do not build around it. Keep two conditions in mind for the change: a job type
  derived from module, process and element id must stay stable across application versions,
  because old workflows run with old names, and the kind of a task (Camunda 7
  `camunda:expression` against `camunda:delegateExpression`, Camunda 8 worker against user
  task listener) is in the model today and would then come from the method.

## Version 1, for comparison

The questions "what did version 1 do?" are answered from Maven Central, not from this
workspace:

- The version-1 adapters are published under the groupId `org.camunda.community.vanillabp`:
  `camunda8-spring-boot-adapter` and `camunda7-spring-boot-adapter`. Take the list of versions
  from `maven-metadata.xml`, not from the search of search.maven.org, whose `latestVersion`
  was once three minor versions behind and led to a wrong finding.

  ```
  curl -s https://repo1.maven.org/maven2/org/camunda/community/vanillabp/camunda8-spring-boot-adapter/maven-metadata.xml
  curl -sfLO https://repo1.maven.org/maven2/org/camunda/community/vanillabp/camunda8-spring-boot-adapter/<version>/camunda8-spring-boot-adapter-<version>-sources.jar
  ```
- Version 1 is not one thing. For the Camunda 8 adapter, **1.7.0** is the boundary which
  counts: from there on version 1 already injects the `creating`/`canceling` task listeners
  (same job type prefix `io.vanillabp.userTask:` as version 2), and its own deployment tables
  `CAMUNDA8_DEPLOYMENTS`/`CAMUNDA8_RESOURCES` are gone. 1.6.3 is the last release before.
- The code both version-1 adapters share is `io.vanillabp:spring-boot-support` (1.x):
  `TaskHandlerBase`, `AbstractTaskWiring` and everything about the general behaviour, for
  example how a `@TaskParam` was bound.
- The version-1 SPI is `io.vanillabp:spi-for-java` 1.x. The viewer API (`getProcessDefinitions`,
  `getBpmnXml`, `getWorkflowHistory`) exists from 1.1.0 on and is missing in 1.0.2, so "version
  1 could not do that" depends on the SPI version.
- There was never a Process-Engine-API adapter in version 1, so it has no upgrade path.
- The repository `vanillabp/spring-boot-support` belongs to the 1.x line and is not part of
  2.0; `adapter-platform-integration` (module `vanillabp-spring-boot-support`) replaces it. 1.x
  users may still need bug fixes, so it is not switched off: keep its release workflow working
  (Maven 3.9, current actions) when a change touches the workflows of all repositories anyway.
  It gets no Spotless, unlike every other repository, and it stays on
  `io.vanillabp:release-parent:1.1.1`: leave it out when the parent is raised across all
  repositories.

## Where things live

- `spi-for-java/` — user-facing API: `@WorkflowService`, `@WorkflowTask`, `@TaskId`,
  `@TaskEvent`, `@TaskParam`, multi-instance annotations, `ProcessService<A>`
  (start, correlate messages, complete/cancel tasks, viewer/history API).
- `adapter-platform-integration/migration-adapter/integration-spi/` — integration SPI
  (`io.vanillabp:vanillabp-integration-spi`), implemented by business code:
  `AggregatePersistenceAware`, `PhaseTwoOutbox`, `PhaseTwoCall`, `PhaseOperation`,
  `Election`, `PhaseOperationRegistry`, `PhaseOperationDispatch`, `TransactionRunner`,
  `TaskDeliveryLog`, `WorkflowAdapterCache`.
- `adapter-platform-integration/migration-adapter/extension-spi/` — extension SPI
  (`io.vanillabp:vanillabp-extension-spi`), no dependencies: `ExtensionWiringService`.
- `adapter-platform-integration/migration-adapter/adapter-spi/` — adapter SPI
  (`io.vanillabp:vanillabp-adapter-spi`):
  `AdapterDeploymentService<BPMN, PC> extends ExtensionWiringService`,
  `MigratableProcessService` (awareness probes, `phaseOperations()`),
  `PhaseOperationHandler`, `PhaseOneRequest`, `PhaseTwoRequest`,
  `PhaseOperationNotSupported`, `BpmnParseException`, `WorkflowAwareness`.
- `adapter-platform-integration/migration-adapter/runtime/` — core runtime:
  `DeploymentService`, `MigrationProcessService`, `PhaseTwoRouter`,
  `MigrationAdapterProperties`.
- `adapter-platform-integration/spring-boot-integration/` — auto-configurations,
  `ProcessServiceSpringBean`, `SpringDataUtil` (JPA/MongoDB), `spring-boot-support`.
- `adapter-platform-integration/quarkus-integration/` — extension
  (deployment = build steps + Gizmo bean generation, runtime =
  `ProcessServiceBaseCdiBean`), `quarkus-support`.
- `adapter-platform-integration.wiki/` — user-facing documentation (concepts,
  configuration, platform guides). Module `README.md` files = contributor/development
  documentation.

Each repository's `README.md` carries the contributor documentation for its modules, and its
`DECISIONS.md` records the numbered decisions the code cites - the one citation target the code is
allowed, in the form `see decision 7 in the repository's DECISIONS.md`. Read the log of a
repository before changing behaviour in it, and where a change would make an entry untrue, ask
before writing the change: an entry is superseded rather than edited, and only with the
maintainer's agreement. Each repository's `AGENTS.md` states the same rule.
