# Step 9.9g: reliability stabilization and activation readiness (plan)

Status: **planned** (added by owner decision; thresholds accepted by the owner on 2026-11-22, with the refinements below). Part of [STEP9_9_SCHEDULING.md](STEP9_9_SCHEDULING.md) and
[STEP9_BACKEND_PLAN.md](STEP9_BACKEND_PLAN.md). Documentation only: this step adds no code and changes no default.

## 1. Why this step

Most Step 9.9 features are implemented and merged, and most are **off by default**: the chat, voice, transcription
and image queues, chat timeouts, memory admission, the thread budget, cross-engine load coordination (`engineSlot`) and
the stale-file report. Before any of them is proposed for activation, the CI signal, the engine lifecycle and the
cancellation paths they depend on need to be dependable. Recent work showed why:

* a port race in the image engine with `engineSlot` on, found from one Windows failure (#170, fixed in #171);
* intermittent timing failures, mostly on macOS Intel runners, that a passing rerun does not explain (#151, #160 and
  the CI issues in section 3);
* activation gates that already exist but are spread across documents (the transcription queue's stale-file gates,
  `engineSlot`'s block on #120).

9.9g collects these into one checklist with measurable criteria.

**Readiness is not activation.** Meeting the criteria here makes a feature *eligible* for an activation proposal. Each
activation (any default change) is still a separate owner decision with its own PR, evidence and rollback. Nothing in
this step turns a feature on.

**Step 9.10 (benchmarks and regression thresholds) is unchanged** and stays a separate step. 9.9g measures
correctness and reliability, not speed; 9.10 may reuse the four-platform evidence from g6 but sets its own baselines.

## 2. Workstreams

The thresholds below were accepted by the owner on 2026-11-22. The evidence rules in this section apply to every
workstream.

**Evidence rules**

* **Known critical defects are fixed, not outvoted.** A pass rate or a run count never makes a known critical defect
  (lost user data, a wrong answer, a security bypass, an orphaned engine, a limit exceeded) acceptable.
* **A relevant recurrence resets monitoring.** A failure of the monitored kind on the monitored path restarts its count
  from zero; the issue stays open or is reopened.
* **Only completed, first-attempt results count.** Missing results, skipped checks or steps, cancelled runs and reruns
  are not successful evidence. A rerun can add information but never turns a failure into a pass.
* **Limitations need explicit acceptance.** A known gap counts as a limitation only once the owner has accepted it in
  writing, with its scope and what covers it instead.
* **Normal CI only.** Evidence comes from ordinary pushes and pull requests; no extra runs are triggered to reach a
  count.
* **Qualifying native run:** a native-runtime run on a real engine in which every step of the relevant validator ran to
  completion on all four platforms (Windows x64, Linux x64, macOS Apple Silicon, macOS Intel), with no FAIL row. A run
  where a platform skipped or did not finish a relevant step does not qualify and breaks a consecutive series.

### g1. CI reliability

Goal: a red check means a real problem, and a rerun is never needed to merge.

| Criterion | Measure |
|---|---|
| First-attempt pass rate | Each applicable check passes on the first attempt in at least 98% of its last 50 runs on `main` and pull requests, counted separately per check and per runner (see "g1 measurement" below) |
| Known flakes | Every open CI issue is either fixed with negative controls, or reaches its closure-review threshold (as #160 did: at least 16 runs on 16 commits with 3 pushes to `main` and zero failures), or has a documented, owner-accepted limitation |
| No unexplained reruns | 10 consecutive pushes to `main` green on the first attempt |
| Diagnostics before changes | No judge, timing limit or assertion is relaxed to make a flake pass; a test change needs evidence that the failure is not a product defect |
| Runner health tracked | First-attempt failure rate per runner and day is recorded, so a degraded runner pool is seen as such (a hypothesis until shown) |

#### g1 measurement

These rules define how the g1 criteria above are measured. They change no threshold (98%, 50 samples, 10 pushes) and no
historical first-attempt result.

* **Checks.** Applicable checks are the eight branch-protection required contexts: build-test and render on linux-x64,
  windows-x64, macos-arm64 and macos-x86_64. Each is measured as its own series. Other workflows are reported separately
  and are not part of the rate.
* **Cohort and missing evidence.** The cohort is every push to `main` and every pull request whose base is `main`,
  including fork pull requests. Eligible events are discovered independently of workflow-run search: base-`main` pull
  requests and their pushed head SHAs come from the pulls API and the pull-request timeline, and `main` pushes come from
  the repository's activity record, cross-checked against the first-parent history of `main`. Each event is then matched
  to its check runs and attempt-1 jobs. A required context with no observable first-attempt result is recorded as
  UNKNOWN/UNOBSERVED with its reason. It is never fabricated, never counted as a pass and never silently dropped. A job
  that exists with any conclusion other than success (including skipped, neutral, timed_out, action_required,
  startup_failure and stale) is an observed unsuccessful sample, not UNOBSERVED. Missing evidence is resolved only by
  obtaining the original attempt-1 result, never by exclusion, a rerun or a later run. A fork pull request awaiting
  approval can keep a window INCOMPLETE until its sample leaves the window. If unresolved missing evidence affects a
  context's 50-sample window, that context's acceptance measurement is INCOMPLETE and no rate is claimed as acceptance;
  INCOMPLETE takes precedence over treating the missing result as an unsuccessful sample. An eligible event whose
  original attempt-1 evidence has disappeared through deletion or retention keeps its position in the window; it is
  UNKNOWN/UNOBSERVED unless its attribution to the event and its original conclusion can still be established from
  surviving original records, and it is never recorded as a success, as a failure or as not concluded at the cutoff.
* **Diagnostic pull requests.** Diagnostic pull requests count in the primary rate. The label `ci-diagnostic` is
  reporting metadata, not an exemption. It places a pull request in the diagnostic reporting cohort only if it was on the
  pull request before that pull request's first eligible CI execution, which is the creation time of its earliest ci or
  render-e2e run, compared with the timeline `labeled` timestamp. Labels are never applied retroactively. A label added
  later does not classify the pull request, removing it later changes nothing, and unlabelled pull requests are reported
  as unclassified.
* **Samples and cutoff.** One sample per (context, eligible event). An event is identified by its kind and ID, plus the
  pull request number for a pull-request head event, so events of different pull requests, or from different entries,
  are separate samples even when their SHAs match. A `main` push event is an activity-record entry on `main` of type
  push, force push, pull-request merge or merge-queue merge (creation or deletion of `main` is not an event); a `push`
  run to `main`, or a commit of the first-parent history of `main`, that no activity-record entry on `main` accounts for
  (as its resulting commit or a commit between its previous and resulting commits) is disclosed and makes every window
  that could contain it INCOMPLETE; a `main` push event's SHA, time and ID are the entry's resulting commit, time and
  activity ID. A pull-request head event is an activity-record entry (push, force push or branch creation) on that pull
  request's head branch whose resulting commit is the head SHA and which was that branch's head at some time while the
  pull request was open with base `main`, as shown by the pull request's base history, never by its current base; its
  time is the later of the entry's time and the earliest such time, and its ID is the entry's activity ID. Pull requests
  are found in every state and with any current base. If a pull request's base history cannot be reconstructed within
  the report's scope, the limitation is disclosed and every window that could contain one of its events is INCOMPLETE.
  Records with the same activity ID, repeated deliveries or API records of the same entry, and repeated records of the
  same run ID are one record, counted once; a later entry with its own activity ID is a new event, even when it repeats
  an earlier SHA. A head with no activity-record entry (for example a fork head) takes the creation time and ID of the
  earliest check suite or run for that SHA that names that pull request; that ID is not an activity ID, and a return of
  the pull request to that SHA that no record shows is not a separate event. An event whose time or identity cannot be
  established from these records is TIME-UNRESOLVED: it is never excluded and never given an invented time; it is placed
  between the previous and next known events of the same pull request (or its open and close times) for a pull-request
  head event, or of `main` for a `main` push event, occupies one position, at its place in the order below, and makes
  every window that could contain it INCOMPLETE. Samples are ordered by event time, then kind (`main` push first), then
  activity ID (an event without one sorts after events with one), then pull request number, then head SHA, then the ID
  of the record that supplied the time, then the ID of the discovery record, never by run; a TIME-UNRESOLVED event sorts
  at its lower bound, after known events at that time. For each event and context, a run of that context's workflow is a
  candidate when (1) its trigger matches the event: `push` to `main` for a `main` push event; `pull_request` for a
  pull-request head event, with the run's pull-request list naming that pull request, or empty when, and only when,
  trigger-time records establish this association independently of that list: the run's own trigger, head repository,
  head branch, head SHA and creation time (fields recorded when the run was created) show a `pull_request` run whose
  head repository and branch were that pull request's head and whose head SHA is that event's SHA, created
  while that pull request was open with base `main` as shown by its base history, while no other pull request (in any
  state now and with any base) had that head repository and branch open, and for no other event does the run meet (2)
  together with (3) or with the early-run timing (created before that event's time and after the previous event of the
  same pull request, or of `main` for a `main` push event) (a `pull_request` run of that workflow with an empty list
  whose head SHA is
  the event's SHA, whose head repository and branch were that pull request's head, and which was created after the
  previous event of that pull request and before the next event with the same SHA of that pull request, but which
  cannot be so associated, is no event's candidate or early run and makes the sample of every such event INCOMPLETE,
  even when another candidate exists; an empty list is never itself evidence of a success, a failure or an
  association); (2) its head SHA is the event's SHA; and (3) it was created at or after
  the event's time and before the next event with the same SHA of the same pull request for a pull-request head event,
  or of `main` for a `main` push event. A run that meets (1) and (2), was created before the event's time and after the
  previous event of the same pull request for a pull-request head event, or of `main` for a `main` push event, is an
  early run of that event; it is disclosed, kept in the record as historical evidence, and never used. The sample is the
  attempt-1 job of the earliest-created candidate (then the lowest run ID). The sample is INCOMPLETE (it occupies its
  position, counts as neither a pass nor a failure, and makes every window containing it INCOMPLETE), that run is no
  event's sample, and no other candidate is used, when the event has an early run, when that run is also a candidate or
  early run of another event, when that run's pull-request list names another pull request, or its head repository and branch were also
  the head of another pull request (in any state now and with any base) open when the run was created, whatever the
  run's pull-request list shows at the query time, or when one of the
  event's candidates was created after a later event of the same pull request. With no candidate, or if that run is
  deleted, or its original attempt 1 is unavailable or has no job for the context, the sample is that missing result
  under the cohort rule; a job from a later attempt, another candidate, another event's run or a later run is never used
  instead, and other candidates are only disclosed. An eligible event is never excluded for lacking a run, a job, an
  activity ID or a timestamp, and it stays in the record when a later force push or history rewrite makes its commit
  unreachable or absent from the first-parent history of `main` (the discrepancy is disclosed). The window is the latest
  50 samples whose event time is at or before the report's cutoff; runs are considered as of the query time and
  disclosed if created after the cutoff, but a job's result is used only if the job's completion time is at or before
  the cutoff. Each sample is exactly one of: successful; observed unsuccessful (any other conclusion, including
  cancelled); UNKNOWN/UNOBSERVED (no candidate, a deleted run, or an attempt 1 or job that is unavailable, including
  through retention, with the reason recorded); not concluded at the cutoff; INCOMPLETE; or TIME-UNRESOLVED (where
  more than one applies: TIME-UNRESOLVED, then INCOMPLETE, then UNKNOWN/UNOBSERVED, then not concluded at the cutoff). An event
  whose time is after the cutoff, or which is older than the window's 50 samples, is outside the window. A sample is
  not concluded at the cutoff when its candidate's attempt-1 job has no completion time at or before the cutoff,
  including a job not yet created or started, or a candidate run created after the cutoff. Every sample,
  including UNKNOWN/UNOBSERVED, INCOMPLETE, TIME-UNRESOLVED, not-concluded and cancelled samples, occupies its position
  in the window, and the window is never extended past it. A sample not concluded at the cutoff stays in the window and
  makes it INCOMPLETE at that cutoff; a later conclusion never completes that report, and only a new report with a
  later, explicitly stated cutoff can use it. A window whose oldest sample's event time is not later than the oldest
  activity-record entry retrieved (the oldest entry retrieved by each query; the latest of these when queries are per
  ref) is INCOMPLETE. A window that is INCOMPLETE for any reason has no acceptance rate: it
  is reported as INCOMPLETE with its numbers of successful, failed (observed unsuccessful other than cancelled), cancelled and unresolved samples (an unresolved
  sample is one that is INCOMPLETE, TIME-UNRESOLVED, UNKNOWN/UNOBSERVED or not concluded at the cutoff) and, for
  information only and never as a rate, the number of passes if every unresolved sample were a failure and if every one
  were a pass. At a cutoff each `main` push event whose event time is at or before the cutoff is exactly one of: GREEN, when the attempt-1 jobs of all eight
  protected contexts are its samples and each is successful with a completion time at or before the cutoff; BROKEN, when
  any of its samples is observed unsuccessful (failed or cancelled) at or before the cutoff, or when a required result
  is confirmed missing under these rules (no candidate run was ever created for the event, or the original attempt 1 was
  created without a job for the context, established at a query time that allows for normal run-creation delay, with the
  delay disclosed, and with no record that such a run or job existed, where that absence is established while the
  event's own activity-record entry is retained and within a retention period for such runs and jobs that was verified
  for that report (an artifact and log retention setting alone does not verify it); an absence that could be explained
  by deletion or retention, including any absence when no such period was verified, is not confirmation), with the
  reason recorded; a push to
  `main` disclosed above as unaccounted for is BROKEN only when one of these conditions is established, and otherwise
  INDETERMINATE (for example when only its activity-record entry has aged out); INDETERMINATE, when it is not BROKEN and at least one sample is
  INCOMPLETE, TIME-UNRESOLVED or UNKNOWN/UNOBSERVED without being confirmed missing, including an original run, attempt
  1 or job that existed but was deleted or expired through retention so that its original result cannot be established
  (the reason is recorded); otherwise PENDING, when at least one sample is not concluded at the cutoff (a job still
  queued or in progress at the cutoff, or a candidate run created after the cutoff but at or before the query time).
  Evidence lost through deletion or retention is never treated as a success, a failure or a job still running, and a job
  that had not finished at the cutoff is never treated as failed for that reason alone. PENDING and INDETERMINATE pushes
  are never counted as green and are not reported as broken; at a cutoff the series of consecutive green pushes to
  `main` is the number of GREEN pushes after the latest push that is BROKEN, INDETERMINATE or PENDING at that cutoff,
  reported with each INDETERMINATE or PENDING push named. A later report with a later, explicitly stated cutoff
  re-evaluates the same original attempt-1
  jobs at that cutoff; it never changes the earlier report, and never substitutes a rerun or a later attempt. The
  requirement of ten consecutive green first-attempt pushes to `main` is unchanged. Each report uses one fixed UTC cutoff, never
  changed within that report (a later cutoff is a new report that states it), and discloses: the cutoff; the query time;
  the query scope and the oldest activity-record entry retrieved; the contexts; the ordering; each sample's event
  identity and time source (activity record, fallback record or TIME-UNRESOLVED); the original attempt-1 run and job IDs
  and job completion times; every early run, every run with more than one possible owner, and every other run of the
  event's SHA that was considered, with its trigger, pull-request list and head repository and branch; for each empty-list run used, the
  trigger-time records that associate it; for each kind of evidence relied on (activity record, workflow runs and
  attempts, jobs, logs and artifacts), the GitHub retention period configured or verified at the query time, how it was
  verified, and when, or "unverified" (a retention period is never assumed); the earliest event time and the earliest
  run creation time represented; the source of the retained evidence used (live API at the query time, or a named
  archived copy); every original record found missing or expired; the effect of each on the completeness of the
  acceptance measurement; the completeness
  status; and the reason for every inclusion and exclusion. Fewer than 50 samples is NOT COMPUTABLE.
* **Runner and check changes.** A change to the operating-system image or major runtime behaviour, to test-command
  semantics, to the required-context definition, or a substantial harness or infrastructure change affecting
  comparability requires a documented comparability review (date, change, evidence, whether histories remain comparable
  and why, owner decision). A cosmetic label change alone is insufficient. A series is never reset automatically. Any
  accepted segmentation is explicit, recorded and prospective, and is never a method of removing failures. A
  comparability decision takes effect only for samples whose candidate run was created after the decision is recorded.
  It never re-segments, excludes or reweights samples whose candidate run was created earlier.
* **Cancellations.** Every cancelled attempt-1 job that is a sample under the cohort and sample rules is recorded with
  its run and job IDs and counts as an unsuccessful sample, whatever the reason for cancellation. The cancellation reason
  and any supersession evidence are recorded separately and do not change the sample's result.
* **Pushes to `main`.** A push to `main` is green on the first attempt when it is GREEN under "Samples and cutoff". The
  docs, dev-tools and native-runtime workflows are reported separately and do not affect the count. A
  workflow that was not triggered is recorded as DID NOT RUN, not as green. A cancelled or failed protected context, or
  one confirmed missing under "Samples and cutoff", breaks the series. (A confirmed-missing protected context makes the
  rate INCOMPLETE but breaks this series; the asymmetry is intended.) A protected context whose attempt-1 job has not
  concluded at a report's cutoff is not missing: unless the push is BROKEN or INDETERMINATE under "Samples and cutoff", that push is
  PENDING at that cutoff. A protected context whose original result existed but can no longer be established (deleted or
  expired through retention) is not confirmed missing: unless another of its protected contexts makes it BROKEN, that
  push is INDETERMINATE. Neither reason ever makes a push green or broken, and an observed unsuccessful context always
  makes it BROKEN (see "Samples and cutoff").
* **Recurrences.** Recurrence monitoring is tracked per issue, separately from the rolling 50-sample rate. A recurrence
  restarts that issue's monitoring and closure counts but never removes, resets or reweights samples in the rate window;
  the failing sample stays in the window as one unsuccessful sample.
* **Runner health.** First-attempt results per runner and per UTC day (samples, failures, cancellations, unobserved) are
  recorded in a private table derived from the same samples, with raw run references, the cutoff, the date, the
  platform, the context, the attempt and the cancellation handling. The table is a supporting operational report and
  never substitutes for the last-50 formal rate.

Issues: #151, #127, #108, #109, #110 (see section 3). #160 closed after its closure review on 2026-11-22.

### g2. Engine lifecycle and port management

Goal: engines start, stop and replace each other without races, orphans or port conflicts.

| Criterion | Measure |
|---|---|
| Native lifecycle | The engine-lifecycle validator (R1–R5: text and image loads in both orders, three concurrent image loads, stop during a load, no orphans) passes with `engineSlot` on in test servers in 10 consecutive qualifying native runs |
| Port selection | The #170 tests (late bind, bounded release wait, verified backup ports) pass on Linux and macOS; Windows runs the unit tests and R2 |
| Unexplained exits | #120 is explained, or closed by closure review with the post-#171 evidence |
| Orphans | Zero engine or worker processes left alive in any native run |
| Controls | Each lifecycle guarantee has a negative control that removes it and is caught |

Issues: #120, #105, #107, #31, #32, #33; #170 stays open until its closure review (approved threshold: at least 16 first-attempt runs on 16 commits with 3 pushes to `main`, at least 10 qualifying native runs with Windows R2 passing, zero relevant failures).

### g3. Cancellation and concurrency safety

Goal: a stop, a cancel or a client leaving always ends the work within a stated time, and concurrent requests never
exceed the stated limits.

| Criterion | Measure |
|---|---|
| Bounded cancellation | Every cancellation path has a test with an explicit bound (for example, a stop during an image load answers `409 ENGINE_START_CANCELLED` within 2 s), and a negative control that removes the cancellation check fails it |
| Chat abort | The native chat-timeouts checks (abort stops computation, cancel confirmation) pass in 10 consecutive qualifying native runs |
| Limits hold | Queue and slot limits (one forwarded job, bounded waiting, never two heavy engines) hold in tests and native runs, each with a meaningful negative control (one that removes the guarantee, not just a timing change) |
| Not yet possible | Cancelling a running image generation (#64) or transcription (#41) is documented as a limitation until implemented |

Issues: #133, #115, #108, #64, #41, #105.

### g4. Temporary-file ownership and cleanup

Goal: files the studio creates are owned, bounded and recoverable after a hard stop, and user files are never touched.

| Criterion | Measure |
|---|---|
| Report first | The stage R1 stale-file report (off by default) gives correct counts on all four platforms in its tests |
| No silent deletion | No stage deletes anything without a separately approved design and implementation; user files and files outside the data folder are never candidates |
| Ownership | A file is removed only when its owner is provably gone; an expired lease alone is never proof |
| Active owners protected | A file held by a running job, engine or upload is never a candidate, including one whose owner started after the scan began |
| Race-safe accounting | Counts and sizes stay correct when files are created, renamed or removed during a scan, with tests for each race |
| Windows hard stop | After a forced stop on Windows (open handles, locked files), recovery and the report are validated natively; a file that can't be opened is reported, never forced |
| Space safety | Uploads keep a free-space floor on the data volume, checked before a large upload is accepted, with a refusal test |
| Transcription queue gates | The activation gates in [STEP9_9F_WHISPER_QUEUE.md §7](STEP9_9F_WHISPER_QUEUE.md) are met before the transcription queue is proposed for activation |

Issues: #131 (aggregate upload admission).

### g5. Security and request validation

Goal: features that accept new input are validated and bounded before they are activated.

| Criterion | Measure |
|---|---|
| Request validation design | The image-request validation design (#169) is reviewed; any production validation is a separate approved implementation |
| Input bounds | Every request path a candidate feature adds has appropriate size, time and count bounds, each with a refusal test and a negative control that removes the bound and is caught |
| No regressions | Existing security tests (Origin and Host checks, early 413, refusal close) pass unchanged |
| Error hygiene | Errors a candidate feature returns contain no host paths or raw engine output (#38, #39, #57) |

Issues: #131, #81, #57, #39, #38.

### g6. Four-platform regression validation

Goal: every candidate feature is shown to work, and to change nothing when off, on Windows x64, Linux x64, macOS
Apple Silicon and macOS Intel with real engines.

| Criterion | Measure |
|---|---|
| On in test servers | The feature runs on in native test servers, with its validator passing in 10 consecutive qualifying native runs |
| Off is unchanged | With the feature off, behaviour and API responses match `main` (contract tests, render tests) |
| Global rollback | `USAP_SCHEDULER=off` turns the feature off, and the feature's own setting turns it off, each verified by a test |
| Platform gaps | Any check that can't run on a platform (for example the port hand-over on Windows) is listed with what covers it there |

Issues: #99 (Windows Kokoro), #110, #115.

### g7. Activation readiness review

Goal: one review per feature that decides whether it may be *proposed* for activation.

For each candidate feature, a short readiness record lists:

1. the g1–g6 criteria that apply and the evidence for each (links to runs and tests), counted under the evidence rules in section 2;
2. the open issues that block it, and those the owner has explicitly accepted as limitations;
3. the default it would change, the rollback (setting and `USAP_SCHEDULER=off`), and what users would notice;
4. the dependencies (for example, the image queue runs only with `engineSlot` on, so it can't be activated first).

The owner then decides, per feature: not ready, ready (eligible for a proposal), or ready with conditions. An
activation itself is a separate PR and approval; this review never changes a default.

## 3. Open issues by workstream

| Issue | Summary | Workstream |
|---|---|---|
| #151 | json-413 concurrent test: a client received no answer (macOS Intel) | g1 |
| #127 | Windows test cleanup EBUSY | g1 |
| #108, #109, #110 | unexplained CI timeouts (macOS ARM64 chat timeouts, Windows render, macOS Intel chat-queue validator) | g1 |
| #170 | image engine port choice with `engineSlot` on (fixed in #171; open for closure review) | g2 |
| #120 | Windows R2: image engine exits with code 0 after concurrent loads | g2 |
| #105 | text and image model loads not serialized without `engineSlot` | g2, g3 |
| #107 | sticky text-engine load settings | g2 |
| #31, #32, #33 | orphan on guard kill; crash-recovery policy; resource-aware recovery | g2 |
| #133, #115 | native chat-timeouts cancel and abort checks (Windows, macOS Intel) | g3 |
| #64, #41 | cancelling a running image generation or transcription | g3 |
| #131 | aggregate connection admission for Whisper queue uploads | g4, g5 |
| #81, #57, #39, #38 | untrusted-text tokens, host paths, raw errors | g5 |
| #99 | Windows Kokoro load error 13 | g6 |

## 4. Dependencies and order

* g1 comes first: the other workstreams' evidence counts only from runs that g1 considers trustworthy.
* g2 and g3 come before any `engineSlot` activation proposal. The image queue depends on `engineSlot`, so its review
  follows.
* g4 comes before the transcription queue's activation proposal.
* g5 applies to any feature that accepts new input (the queues, and image request validation if implemented).
* g6 runs for every candidate; g7 closes each candidate's review.
* Step 9.10 can start independently; its benchmarks don't wait for 9.9g, and 9.9g doesn't wait for them.

## 5. Out of scope

Turning any feature on; production request validation, connection enforcement, automatic deletion and capacity
pilots without separate approval; Steps 9.10–9.12 and optional cloud modules.
