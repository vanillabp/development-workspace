# AGENTS.md

Rules for coding agents (and people) who work in the VanillaBP development workspace. Each rule
comes with a short reason. Topic details live in the skills under `.claude/skills`, listed at the
end. `README.md` explains how to clone and build.

## Repositories

The workspace holds the active VanillaBP repositories as git submodules (see `.gitmodules`):

- API and platform: `spi-for-java`, `adapter-platform-integration`.
- BPMS adapters: `camunda7-adapter`, `camunda8-adapter`, `process-engine-api-adapter`,
  `operaton-adapter`, `cibseven-adapter`.
- Business Cockpit: `business-cockpit` and its adapters `business-cockpit-*`.
- Blueprints: `blueprints` and `blueprints-organisation-page` (organisation `vanillabp-blueprints`).
- Shared configuration: `renovate-config`.
- Most repositories have a GitHub wiki, checked out as `<repo>.wiki`.

Old versions (1.x) of the adapters lived in the Camunda Community Hub. Now the repositories of the
`vanillabp` organisation are the ones that count. "BC" in issues and messages means Business
Cockpit.

Three repositories follow other rules:

- `business-cockpit-angular-ui` is legacy. Read it as a reference for old code, but change nothing
  there, not even for a red `main`. Leave it out of changes across all repositories, such as a
  Node upgrade.
- `process-engine-api-adapter` was not released with 2.0, because of the open gaps in its
  `GAPS.md`. Its snapshots are still published: the Business Cockpit and the Hazelcast cache use
  them.
- `spring-boot-support` is the 1.x line. 1.x users may still need fixes, so keep its release
  workflow working, keep it on `io.vanillabp:release-parent:1.1.1`, and leave it out of parent
  raises across all repositories.

The routine work around the repositories (Renovate, reruns, nightly builds, fork syncs, issues of
users) is described in the repository `vanillabp/ops`. Its `OPERATIONS.md` says what starts a task,
who does it, and when a human decides. Its `STOP-LIST.md` lists the versions we do not take yet.

## Where to find work

- A red build on `main` or in a nightly run, see [Red builds first](#red-builds-first).
- The issues of each repository. Users report bugs and wishes there.
- The public GitHub projects of the `vanillabp` organisation, one per repository, for example
  [platform](https://github.com/orgs/vanillabp/projects/2),
  [Camunda 7 adapter](https://github.com/orgs/vanillabp/projects/3),
  [Camunda 8 adapter](https://github.com/orgs/vanillabp/projects/4),
  [Process Engine API adapter](https://github.com/orgs/vanillabp/projects/5).
  `gh project list --owner vanillabp` lists all of them.

Issues belong to the users. Never open an issue for our own work. A story of our own is a draft
item in the project of its repository:

- Write it in plain English, with enough context that a newcomer can pick it up. No internal
  content: no quotes from conversations, no support ticket numbers, no customer names.
- A story which touches two repositories gets a draft in each project, each linking to the other.
- The fields are Status (Backlog, Ready, In progress, In review, Done), Size and Priority (P0 is
  needed for the next release, P1 if there is time, P2 can wait).
- Set the status to In progress when the work starts, and to Done when the `main` run after the
  merge is green. Why: whoever reads the project sees what runs and what only waits.
- A pull request brings no new alert: no new code-scanning result and no new vulnerable
  dependency. CodeQL and the dependency review check every pull request. A result which is no
  real problem is listed in the pull request text with rule, file and reason, for the maintainer
  to dismiss. An agent never dismisses an alert. Why: an alert which an agent dismisses is gone
  from the maintainer's view, and the maintainer decides what is no real problem.
- While an alert is open, no public text (pull request, commit, issue, wiki) names its package,
  its advisory or the file where it is found; give the number per severity. The code itself may
  name the coordinates, because a pin or an exclusion has to. Why: until the fix is merged, such a
  text tells everybody where the weakness is.
- A finding on the way becomes a new story in the project, not extra work inside the current
  change. Why: a finding that lives only in a report or a chat is lost for planning.
- Finish a story; never leave it In progress. A "Done when" item which only an outside event can
  prove (the next real conflict, the next release) does not hold it open: close the story on the
  evidence at hand, with a dated note which names that evidence, and move the open proof into a
  follow-up story which the note links. Why: a story which waits for something nobody controls
  stays In progress for weeks, and the project no longer shows what is still being worked on.

## How a change runs

This is the default. Work this way without being asked.

1. The main session plans and checks. Sub-agents do the work, one per change, several in parallel
   when they do not touch the same files. Give a sub-agent the Opus model for routine work
   (implementation, builds, tests, experiments), and keep the strongest model for hard debugging,
   large rewrites and reviews. Why: routine work is done as well, it costs less, and its tool
   output stays out of the main session.
2. Each agent works in its own worktree and writes to its own log directory, see
   [Worktrees and agents](#worktrees-and-agents).
3. Build and test only the area of the change, with its new and its old tests. The full build runs
   in CI, see [Build locally or in CI](#build-locally-or-in-ci).
4. Finished changes for one repository collect on one shared branch, one commit per change, and go
   to `main` as one pull request. Why: seven single pull requests in one adapter once cost about
   6.5 hours of CI for less than two hours of work.
5. Before the pull request, check numbers you add against `main` and open pull requests, see
   [DECISIONS.md](#decisionsmd).
6. Whoever depends on the change follows in the same change: adapters after the platform snapshot,
   then the Business Cockpit, then blueprints and wikis, see [Scope of a change](#scope-of-a-change).
7. No agent waits for CI. It pushes and ends its turn. The main session keeps one wait job per pull
   request. Why: this frees the agent at once and saves a wake-up per change.
8. The `main` run after a merge does not block the next change. Wait for it only when the next work
   needs the published snapshot.
9. Open one pull request in every repository the change touches, in the order of the dependency
   chain. Fix what turns red until all is green. Merge only when the maintainer allowed it, or when
   the rules for Renovate below allow it, see [Merging](#merging).
10. A change is done when the `main` run after the merge is green. Read its conclusion, see
    [Waiting](#waiting-for-builds-and-ci).
11. Finish one batch completely before you start the next. You may prepare the next batch while a
    build runs, as long as you still know which work belongs to which build.
12. Pull requests are opened by the main session, also for branches an agent only pushed.
13. A pull request which changes `.github/workflows` may fail to merge with a token that lacks the
    `workflow` scope. Try it and check with `gh pr view <n> --json state,mergeCommit`. If GitHub
    refuses, give the maintainer one list of such pull requests.
14. A branch pushed only as a backup must not cost CI. The `push` triggers run on `main` only and
    the builds run on `pull_request`. If that changes, ask the maintainer to cancel the run the push
   started.
15. Before you report done: remove the worktree and the branch, check running processes and
    containers, see [Clean up](#clean-up).

## Worktrees and agents

- Never work in the submodule clone itself. Create a worktree from `origin/main`:
  `git -C <repo> worktree add -b <branch> /home/vscode/worktrees/<name> origin/main`.
  Why: a branch switch in a shared clone confuses every other agent who uses it.
- Keep worktrees under `/home/vscode/worktrees`, not in `/tmp`. In the DevContainer `/tmp` is a
  tmpfs: it uses the same memory as builds and clusters, and it dies with the container.
- Give every agent its own log directory. Why: two agents once wrote to the same build log, and one
  cut off the other's log in the middle of a run.
- An agent which starts a long build in the background ends its turn without a result. The main
  session then puts a monitor on the agent's log (the filter matches success and failure) and wakes
  the agent with the measured lines, not just "done". The agent has not seen the log.
- Sub-agents cannot write report files; the harness refuses them. Ask an agent to return the file
  content after a clear marker line, and let the main session write the file. Code and other
  repository files are written by the agents.

## Build locally or in CI

- Locally, build only the modules the change touches, with their tests. Commit, push and open the
  pull request; CI runs the full build with Testcontainers. Why: otherwise every run takes 20 to 30
  minutes twice, once locally and once in CI.
- A local full build is still worth it when the core of the change is real cluster or engine
  behaviour. A red integration test costs two CI rounds there.
- A red pull request build is the accepted price. It is no reason to go back to local full builds.
- Never run two Maven builds at the same time, and only one test cluster at a time. Memory is shared.
- When the shared `~/.m2` may be stale, build against the published snapshots with
  `-Pvanillabp-snapshots` and an own `-Dmaven.repo.local`. Do not `mvn install` while other agents
  build. Details: skill `vanillabp-maven-builds`.

## Waiting for builds and CI

1. A job you started with `run_in_background`: do not wait at all. Its completion notification is
   the signal. No loop, no status check, no reading its output file. A wait loop for a job the
   harness already watches is always a mistake.
2. A loop only for state the harness cannot see (a CI run, a cluster, a remote queue), and only
   with a guaranteed end: `timeout 900 bash -c 'until <condition>; do sleep 30; done'`. Exit code
   124 means it gave up. Report that; do not start the same loop again. Interval: 30 s for jobs over
   10 minutes, 10 s for jobs over a minute or without an estimate, 5 s below.
3. To see progress of a long run, use the Monitor tool on the job's log, not chains of `sleep` and
   `grep`. One monitor per run, then end the turn. The filter must match the failures too
   (for example `'Tests run:|ERROR|BUILD FAILURE|=== .* DONE'`). Silence is not success.
4. Wait on what the job itself writes: its log and the marker in it. Never on the output file of
   another wait job. Why: a loop once ran for hours because the marker was in a different file. If
   something already waits for a job, do not wait for it a second time.
5. Check what runs with `pgrep -af "<term>"` and `docker ps`, not with `jobs`. Every Bash call gets
   its own shell, so `jobs` always shows nothing.
6. Stop what you started (test clusters, containers, servers) in the same turn, after the task.
7. Read the result of a CI run with `gh run view <id> --json conclusion`. Why: a wait job once
   ended with exit 0 while the run had failed. An exit code is a guess, the conclusion is the answer.
   A wrapper like `cmd > log; echo "EXIT=$?" >> log` reports the exit code of `echo`.
8. Watch the jobs of a matrix one by one and look at a red job at once. The other jobs may run on.
   The same holds for several pull requests: watch each, and start the analysis when the first
   turns red. Why: the Camunda 8 lines take from one to over forty minutes.
9. Stop a local run early when it clearly goes wrong (wrong test selection, a hanging container, an
   error already in the log). Why: a 40-minute run which fails after two minutes costs the full
   time. A run on GitHub is cancelled only by the maintainer, so tell them what you saw and which run
   it is, see [What only the maintainer does](#what-only-the-maintainer-does).
10. Keep the page of the build queue running. It shows the maintainer which builds run and who
    waits for a slot, in `BUILD-QUEUE.md` at the root of the workspace. Check with
    `pgrep -af '[b]uild-queue.py'` when your session starts. If nothing runs, start it from the
    root of the workspace:
    `setsid nohup ops/bin/build-queue.py > /tmp/vanillabp-build-queue.log 2>&1 < /dev/null &`.
    It is the one process you start and leave running. Why: it does not survive a restart of the
    container.
11. Before every push and merge, wait for a free CI slot with `ops/bin/wait-idle.sh` and say
    what the build is for: `ops/bin/wait-idle.sh "Merge camunda8-adapter#12, retry lost jobs"`.
    It needs `GH_TOKEN_VANILLABP`, `GH_TOKEN_BLUEPRINTS` and `GH_TOKEN_PHACTUM`, all of which
    `$(gh auth token)` can fill. Name the pull request or branch and, in a few words, what it
    changes. Why: the maintainer reads this on the page of the build queue to see what the
    waiting builds are for.

The hook `.claude/hooks/no-unbounded-wait.sh` rejects a `while`/`until` loop with `sleep` and without
`timeout`. The hook is the safety net, not the rule. More on reading checks: skill
`vanillabp-ci-and-github`.

## Pull requests and order across repositories

- Every change goes on its own branch and through a pull request to `main`, in every repository,
  `blueprints` included. Never push to `main` directly, and never force-push.
- Open pull requests in the organisations `vanillabp` and `vanillabp-blueprints` without asking.
- GitHub wikis have no pull requests. See skill `vanillabp-docs-and-wikis`.
- Before you push to an existing pull request branch, read `gh pr view <n> --json state`. If it is
  merged, start a new branch from `origin/main`, cherry-pick the commit and open a new pull request.
  Why: a push to a merged branch still starts a green CI run and looks like success, but the commit
  never reaches `main`.
- Order across repositories: platform, adapters, Business Cockpit, blueprints. Each stage merges
  only after the snapshots of the stage before are published. Prepare and push the commits of the
  next stage, but hold back its pull request (or open it as a draft) and say what it waits for.
  Why: CI of the next stage reads the published snapshot and turns red against the old one,
  although the code is right.
- The forks `operaton-adapter` and `cibseven-adapter`, and their counterparts
  `business-cockpit-operaton-adapter` and `business-cockpit-cibseven-adapter`, take Camunda 7 code
  and dependency updates only through their sync script `bin/sync-from-camunda7.sh`, never by a
  change by hand. A sync pull request is merged with a merge commit. Its run may wait at
  `action_required` until somebody approves it. Details: skill `vanillabp-adapter-building`,
  section "How a Camunda 7 change reaches the forks".
- A rename in the SPI or in `test-utils` is merged only when the follow-up branches of all
  consumers exist and are confirmed. An announcement holds nothing up. Why: until the snapshot is
  published, everything looks green; after it, every consumer is red. Check a published snapshot
  with `unzip -l` on the jar. If you must build locally in between, adapt the consumer only in your
  worktree and keep that out of your commit.

### Merging

- Merge with a merge commit, never squash or rebase: `gh pr merge <n> --merge --delete-branch`.
  Why: each change stays visible as one unit in the history, and the fork syncs depend on the
  merge base which a merge commit keeps.
- One merge per repository at a time. The next merge waits for the green `main` run of the previous
  one, found by its merge commit (skill `vanillabp-ci-and-github`).
- Delete the head branch of a merged pull request. If one was merged without that, delete it
  afterwards: `gh api --method DELETE repos/<owner>/<repo>/git/refs/heads/<branch>`. With stacked
  pull requests, first move the base of the follow-up pull request to `main`, or deleting the
  branch closes it.
- Before you say "ready to merge", read `gh pr view <n> --json state` again. The maintainer often
  merges as soon as CI is green, without a word.

### What only the maintainer does

Ask the maintainer, and give them the finished command, for any of these:

- closing a pull request or an issue (also a Renovate pull request: Renovate closes outdated ones
  by itself),
- cancelling a run on GitHub,
- deleting a branch whose pull request is not merged,
- a release, a tag, a deployment to Maven Central or npm, and setting npm dist-tags,
- changing the stop list or an entry of a `DECISIONS.md`.

A question from the maintainer ("why does X wait for me?") is a question, not an order. Answer it,
then ask whether you should act.

In a message to the maintainer, link every pull request, issue and workflow run you name with its
GitHub URL, and write the repository in the text: `[camunda7-adapter#161](https://github.com/vanillabp/camunda7-adapter/pull/161)`,
never a bare `#161`. The maintainer opens them from the chat with one click.

## Renovate and the stop list

- `STOP-LIST.md` in `vanillabp/ops` is the one list of versions we do not take yet. Read it there,
  do not copy it. A listed version is not merged, neither directly nor indirectly: an update whose
  new version needs a blocked version (in its POM, its BOM or its release notes) or belongs to the
  release train of one is blocked too. A blocked pull request stays open with a comment that names
  the entry.
- Renovate merges by itself what the preset `vanillabp/renovate-config` marks for automerge: patch
  updates, and minors of build plugins, test libraries and GitHub Actions. Nothing else. Why:
  Renovate builds, but it reads no release notes, so only updates whose break would show as a red
  build merge without a reader.
- Patches go in unread; minors are checked by a worker or the maintainer. Any other minor or
  major update waits for that check, Spring Boot, Quarkus and the BPMS included:
  1. The build and all tests must pass.
  2. Then read the release notes and the diff, and look for what the code should change too:
     deprecations, new defaults, renamed keys, new options. Make those changes in the same pull
     request, or in a fix pull request on `main` if Renovate keeps the branch.
  3. Write the assessment into a comment on the pull request.
  4. Merge when nothing is left. A breaking change, a new required configuration or a change a
     user would notice goes to the maintainer instead.

  Build plugins, test libraries and build tools need step 2 only for deprecations.
- Versions belong to the platform BOM. What the Spring Boot or Quarkus BOM manages, or what their
  starters and extensions bring along, gets no version property and no pin of our own. Renovate
  raises only the BOM. A Spring Boot module imports only the Spring Boot BOM, a Quarkus module only
  the Quarkus BOM. A pin of our own is the exception: neither BOM manages the library, a security
  fix is needed before the BOM has it, or a BOM brings a broken version. Its comment, right at the
  pin, gives the reason and the condition for removing it. Whoever takes a Spring Boot, Quarkus or
  BPMS update removes in that update every pin whose condition is met, and also checks the pins
  without a comment: they name libraries no BOM brings, but a BOM may have taken one on since. Why: the platform has
  already tested which versions fit it. And with both BOMs in one module, the first import wins:
  the Quarkus half got the H2 of Spring Boot, older than the one Quarkus needs. Each Maven
  repository has this as a decision. Details, and what a module shared by both platforms does: skill
  `vanillabp-maven-builds`.
- A Renovate pull request for our own package which the maintainer already published (for
  example `@vanillabp/bc-module-host`) is merged as soon as it is green.
- A client update which brings new options offers them as adapter keys in the same pull request,
  and Camunda 8 client updates follow their own steps. See the skills `vanillabp-adapter-building`
  and `vanillabp-camunda8`.
- A red Renovate pull request: re-run it once only for an infrastructure error, see
  [Red builds first](#red-builds-first). For a real failure, fix the repository in a separate pull
  request on `main`. Never push to the Renovate branch. Why: Renovate stops maintaining a branch
  somebody else pushed to. Once the fix is merged, Renovate rebases its pull request by itself.
- In the forks, Renovate pull requests are not fixed. The next sync from `camunda7-adapter` brings
  the update.
- Details about Renovate and reading its runs: skill `vanillabp-ci-and-github`. The whole
  playbook: `OPERATIONS.md` in `vanillabp/ops`.

## Scope of a change

- A change of the SPI or of behaviour also updates `blueprints`, `AGENTS.md`, `README.md` and the
  wikis in the same change. Before you call it done, grep the blueprints for removed or renamed
  names; the `UPGRADE.md` entry of the platform is the list to search for. Why: a rename once left
  a blueprint behind and turned the nightly build red.
- A change to a BPMS adapter also checks its Business Cockpit counterpart
  (`business-cockpit-camunda8-adapter`, `business-cockpit-camunda7-adapter`,
  `business-cockpit-process-engine-api-adapter`) and fixes it there too, in the same change.

## DECISIONS.md

- Every framework repository keeps a `DECISIONS.md`. It is the only thing code may cite, in the form
  `see decision N in the repository's DECISIONS.md`, and only the log of its own repository. Never
  cite issue, pull request or other planning numbers in code. Why: a citation is read years later,
  and a renumbered or rewritten entry makes it wrong without any error.
- Read `DECISIONS.md` before you change behaviour. Add an entry only when several places depend on
  it; otherwise write a comment at the one place. Mark a new entry as a proposal in the pull request.
- Never rewrite, replace or renumber an entry. If a change makes an entry untrue, ask first. An
  outdated entry stays, keeps its number and names its successor.
- Agents working in parallel write a new decision to `DECISIONS.pending/<change>.md`, without a
  number, with a list of the places which cite it. The main session moves the entries into
  `DECISIONS.md` when it builds the pull request branch, numbers them in commit order, fixes the
  citations and deletes `DECISIONS.pending/`. Why: two agents who both append to the end of the file
  always collide.
- Before a pull request, `git fetch origin`, read the highest number on `origin/main` and check each
  open pull request (`gh pr diff <n> -- DECISIONS.md`). If your number is taken, change it and every
  `see decision <n>` that means your entry.

## Verify, do not trust

- An agent's report is a claim. Check the one number, class name or file that carries a finding with
  a command (`grep`, `git show`). Where an agent names a rule ("the cluster drops ...", "the last
  release is ..."), check the source.
- Check every statement about the state of a repository against `origin/main` after `git fetch`:
  `git grep <pattern> origin/main -- <path>` or `git show origin/main:<file>`. The submodule clones
  lag behind `main`, so a working tree is no proof. Where an agent names a commit, check its branch.
- For a comparison, ask what else differed besides the one variable.
- A number from cut-off output is no number. A code comment and a decision entry that cite each
  other are no proof either.
- An agent who corrects its own mistake is welcome. Write the correction and its reason down.

## Red builds first

- A red `main` or nightly run goes before new work, even if only a flaky test or a 429 from Maven
  Central caused it. Why: people who see a red badge do not tell a test problem from a code problem.
- Make a flaky test robust; do not retry it.
- After a 429 from Maven Central, never re-run at once. Wait at least 30 minutes, then re-run once.
  Why: requests during the block make it longer, up to a day.
- Re-runs happen one at a time across all repositories: start one, wait for its end, then the next.
  Why: Maven Central counts per runner address, so parallel re-runs bring the next 429.
- Periodic and automatic builds (nightly builds, freshness checks, syncs) run at night and one at a
  time across all repositories. The next one starts only when no run is queued or running in any
  repository. Builds of pull requests during the day are coordinated by whoever does the work.

## Clean up

- Remove only the containers you started, by name or id. Never `docker ps -q | xargs docker rm -f`.
  Why: it removes the test clusters of other agents, and their runs fail like test failures.
- Testcontainers cleans up by itself. Find what is left with `docker ps --filter name=<prefix>`.
- Before the final report, read `docker ps` and `pgrep -af "<term>"`, stop what is yours and name
  what still runs.
- After the merge, `git worktree remove --force` and delete the local branch. Otherwise
  `gh pr merge --delete-branch` fails on the branch still in use.

## Texts, commits and reports

- Write plain English for readers who have English as a second language: short sentences, common
  words, one thought per sentence, active voice. This holds for code comments, commit messages, pull
  requests, `README.md`, `DECISIONS.md`, wikis and questions.
- Run every text through the `humaniser` skill before you commit it. No dashes as punctuation, no
  bold labels at the start of list items, no forced lists of three, no promotional words.
- Every commit made with an AI agent carries a `Co-Authored-By:` trailer which names the model that
  was used. Never remove it, also not to satisfy a CLA check.
- Always name pull requests and issues with their repository, for example `camunda7-adapter#161`,
  never just `#161`. Why: with many repositories, a bare number is ambiguous.
- In every message to the maintainer, link each pull request, issue, CI run and board story to
  its page on GitHub, also in lists and status updates. A story is named by its title and linked
  as `https://github.com/orgs/<org>/projects/<number>?pane=issue&itemId=<fullDatabaseId>` (the
  GraphQL fields `fullDatabaseId` and `project { url }` of the `ProjectV2Item`). Never name a story
  by its node id (`PVTI_...`): GitHub shows that id nowhere. Why: the maintainer opens what is named
  with one click instead of searching for it.
- Feedback on one file applies to every file of the set. After each pass, grep all files for the
  old statement and fix every hit.
- Do not stop and wait for an answer. Write the question into the issue, pull request or agent brief
  together with the default you assume, and go on with that default.

## Skills and maintenance

- There are two collections. User skills (for people who build applications with VanillaBP) live in
  `vanillabp/skills` and follow the agentskills.io standard. Contributor skills (for work on
  VanillaBP itself) live in `.claude/skills` of this repository and change through a pull request
  here.
- A skill refers only to public sources: code, tests, `README.md`, `DECISIONS.md`, wikis and
  blueprints. No private paths, no planning numbers, no private or customer projects. Grep for them
  before you finish.
- Contributor skills: `vanillabp-concepts`, `vanillabp-conventions`, `vanillabp-adapter-building`,
  `vanillabp-bpms-characteristics`, `vanillabp-configuration-model`, `vanillabp-config-validation`,
  `vanillabp-testing`, `vanillabp-code-review`, `vanillabp-maven-builds`, `vanillabp-ci-and-github`,
  `vanillabp-dev-environment`, `vanillabp-camunda8`, `vanillabp-blueprints`,
  `vanillabp-business-cockpit`, `vanillabp-docs-and-wikis`, `markdown-tables`, `humaniser`,
  `security-audit`.
- `.claude/memory-seed/` holds lessons from past incidents as a start memory for new workspaces.
- Every change that alters a rule also updates this file, the skills and the memory seed in this
  repository, in the same pull request.

### What a session learns goes into this repository

Whenever a session learns or changes a rule, a decision or a lesson, it puts it into this
repository in the same piece of work, not only into a local memory. Why: sessions which run
unattended (for example in the GitHub workflows of `vanillabp/ops`) read only this repository:
`CLAUDE.md`, this file, the skills and the memory seed. A rule which lives only in somebody's
local memory is unknown there, and a question which was settled once comes back unsettled.

- A rule which every session needs goes into this file.
- Topic knowledge goes into the matching `vanillabp-*` skill.
- A lesson which reads best as a short story of an incident goes into `.claude/memory-seed/`, in
  the format its `README.md` describes, with a line in its `MEMORY.md`.

Open the pull request here in the same turn as the work which taught the lesson. This repository is
public, so internal or private content stays out: no customer or company internals, no support
ticket numbers, no email addresses, no names of people (write "the maintainer"), no dated
hand-over notes, and nothing which only a reader of a private folder could check.
