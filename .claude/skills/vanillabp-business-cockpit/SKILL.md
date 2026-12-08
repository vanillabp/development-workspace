---
name: vanillabp-business-cockpit
description: Contributor rules for the VanillaBP Business Cockpit repositories (vanillabp/business-cockpit and the business-cockpit-*-adapter extensions) - delivered MongoDB changesets are append-only, a report to the cockpit is built at the event and not at dispatch, the module kit is only the minimum UI contract, which of the two public cockpit skills does what, the Spring MVC 7 order of RouterFunctionMapping, how the table of security audits is kept, who publishes the npm packages, and the version numbers of the cockpit. Use before changing cockpit server code, a cockpit extension, the module kit or one of the cockpit skills.
---

# Business Cockpit: contributor view

This skill is for people who change the cockpit itself. If you want to connect a workflow module
or build a cockpit of your own, use the public skills instead (section 4).

## 1. Delivered changesets are append-only

**Rule.** Never change a delivered changeset of the cockpit (`*/model/changesets/V*.java`). That
covers the body, the class name, the package, the method name and `order`. Also do not add
Javadoc, constructors or imports there. A correction is a NEW changeset. Formatting by Spotless is
allowed.

Only the maintainer can decide to correct an old body. That decision needs a reason in
`DECISIONS.md`. Tell every agent that touches cockpit code that changeset classes are off limits.

**Why.** The aim is safe upgrades: an upgrade must not fail at startup or quietly do something
else. `mongodb-changesets` (by Phactum) knows a changeset only by `ClassName#methodName`. It has no
hash check like Liquibase. So a changed body never runs on a database that already has the
changeset, and a renamed one runs twice.

## 2. A report is built at the event

**Rule.** A report to the Business Cockpit is built when the EVENT happens, in the listener, and
travels as the payload of the outbox entry. Do not read the BPMS again when the report is sent.

Three things matter when you extend this:

- Schedule reports with `PhaseTwoOutbox.scheduleReplacingWhatIsStillWaiting`, not with
  `schedule`. Otherwise, when entries pile up, the oldest state wins. The registration of a
  module stays on plain `schedule`.
- The `businessId` is the `@Id` attribute of the workflow aggregate, on every path and every
  release line.
- A failure in the listener SHOULD be visible. On Camunda 7 and Camunda 8 it becomes an incident.

**Why.** What a BPMS knows about a user task (due date, assignee, candidates) is only a copy; the
truth is in the application. When the report was built at dispatch time, a report that waited
while the cockpit server was down carried the state of some later moment. Auditing was not the
answer, because the normal application keeps none.

## 3. The module kit is only the minimum contract

**Rule.** The contract between a cockpit user interface and a workflow module exists once per
cockpit, as packages the skill `business-cockpit-creator` generates for that cockpit. Those
packages do not take in `@vanillabp/bc-module-kit` (repository
`vanillabp/business-cockpit-module-kit`), but they must cover it as their minimum, with the same
names and behaviour.

The minimum is exactly what the kit has:

- the four data entries `UserTaskList`, `WorkflowList`, `UserTaskForm` and `WorkflowPage`, with
  their export names,
- the area `all`,
- the manifest and its check `bc-check-entries`,
- the event protocol and `defineBcElement`.

Everything else differs from one organisation to the next: the `Header` entry, the page areas
`body`, `information` and `actions`, the `Pages` entry. Do not put constants of one organisation
into the kit. A cockpit ignores unknown entries and areas without an error; without areas it
shows `all`.

**Why.** The kit exists so that the Business Cockpit blueprints work without a generated
cockpit. The test UIs in React, Angular and Vue are not delivered.

### Publishing the npm packages

`@vanillabp/bc-module-kit` and `@vanillabp/bc-module-host` are published from
`vanillabp/business-cockpit-module-kit` (`publish.yaml`) by trusted publishing. The maintainer
approves every version. Dist-tags (`npm dist-tag add <package>@<version> latest`) are set only by
the maintainer, outside the dev container, because no npm token exists inside. Give them the
finished command; do not try it yourself first.

## 4. Two public cockpit skills, two jobs

| Skill | Where | Job |
|-------|-------|-----|
| `business-cockpit` | `vanillabp/skills` | A map: says the cockpit exists and where the answers are (wiki, cockpit blueprints, the creator skill). Not a manual. |
| `business-cockpit-creator` | `vanillabp/skills` | Says exactly how to generate a Business Cockpit. Not how a workflow module joins one. |

How a workflow module integrates with the cockpit is shown by the Business Cockpit blueprints and
the cockpit wiki. Put that content there, not into either skill.

Both skills live in `vanillabp/skills`, not in `vanillabp/business-cockpit`. They change more often
than the cockpit is released, and that repository has no releases, so `gh skill install` always
takes the newest state. The field `compatibility` in the front matter names the cockpit version a
skill is written for, Business Cockpit 1.0 for now. So a change to the GUI API, to the loading of
module parts or to the types in `vanillabp/business-cockpit` also needs a pull request in
`vanillabp/skills` for whatever the creator still describes the old way. Nothing in the cockpit
build fails when the creator goes out of date.

**Why.** Whoever installs the VanillaBP skills should learn that the cockpit exists. Whoever has to
build a cockpit needs the creator.

## 5. Spring MVC 7: `RouterFunctionMapping` has order -1

**Rule.** In a servlet (Spring MVC 7) cockpit backend, do not register a catch-all gateway route
such as `/**` as a bean of type `RouterFunction`. Put it into a `RouterFunctionMapping` of its own
with an order after the controllers.

**Why.** Spring MVC puts every `RouterFunction` bean into one shared `RouterFunctionMapping`, and
that mapping has order `-1`: it is asked before the controllers. A route `/**` there swallows every
GET of the GUI API, whatever `@Order` it has. A working configuration from the WebFlux era (cockpit
0.4.x) does not help: there the order was 1. The creator skill shows the fix in
`references/backend.md`, section "The route to the user interface".

## 6. A security audit ends with a row on the wiki page

**Rule.** The wiki page `Security-audit` of `vanillabp/business-cockpit` lists every audit run: date,
audited commit, and per severity the number of findings with the commits which fixed them. A run
ends with a new top row there and the new date in the section "Security audit" of the `README.md`.
A change which fixes a finding makes one commit per finding and enters that commit in the right
cell, with the repository name if the fix is in another repository. A finding which is not fixed
on purpose is entered as "accepted" with a link to its decision, one which nobody fixed yet as
"open". `AGENTS.md` of the repository says the same.

**Why.** Readers see at a glance that every finding was handled and where. The table, the page and
the commit messages name no details of a finding, because the repository is public and a fix may
not be released yet. Use the same pattern when another repository gets audited.

## 7. Version numbers

The released line is 0.4.x (reactive, WebFlux). The next release is 1.0.0, the first one on Spring
MVC with virtual threads and on VanillaBP 2. There is no 0.8.0: it was planned and never released.
The numbers 0.5 to 0.7 stay free on purpose, as a reserve for late fixes of the 0.4.x line. Do
not "tidy up" the gap and do not propose 0.5.0. Upgrade notes measure against the last 0.4.x
release.
