# Code Review: Bug and Enhancement Report

**Repository:** [gundalow/meetup](https://github.com/gundalow/meetup)  
**Review target:** `main` (working tree not modified)  
**Review type:** Static review of repository source, tests, workflow configuration, and tooling specification  
**Date:** 2026-12-06

## Executive summary

The project has a clear operational model: reconcile Pretix and Discourse, create events across both systems, and generate membership/audit reports. The strongest risks found are concentrated in cross-system event provisioning and Meetup GraphQL API resilience.

The most important findings are:

1. **[P1] Event creation is not a complete transaction across Pretix and Discourse.** A Forum topic and a Pretix event can be left partially provisioned when later steps fail; cleanup only covers a narrow Pretix-create failure path.
2. **[P1] Meetup GraphQL 429 handling retries recursively without a bound.** Sustained rate limiting can keep a process alive indefinitely and grow the call stack.
3. **[P2] Event publication precedes the final organiser-team permission update.** A failure at that point leaves a live event whose intended organiser access configuration may not have been applied.
4. **[P2] Meetup Pro exports have inconsistent private-file handling.** One export uses the hardened shared writer, while organiser/schema exports implement their own write path with different atomicity and failure properties.
5. **[P2] Meetup Pro pagination loops do not detect a repeated cursor.** A faulty or anomalous API response can cause an endless page-fetch loop.

These are static-review findings, not claims that a production incident has occurred. No source files or application behavior were changed as part of this review. This report itself is the only intended repository change.

## Severity and confidence

- **P1 – High:** Can cause a materially incorrect operational result, incomplete provisioning, or an unbounded production job.
- **P2 – Medium:** Can cause partial failure, operational inconsistency, incorrect reporting, or avoidable security/maintenance risk.
- **P3 – Low:** Limited impact, edge-case robustness, or maintainability improvement.
- **Confidence:** High means the behavior follows directly from the inspected code path; Medium means impact depends on external API semantics or deployment configuration.

## Findings by functional area

### 1. Event creation and cross-system consistency

#### EVT-01 — [P1] Event creation can leave orphaned or partially configured resources

**Location:** `tools/events/create_event.py`, approximately lines 270–490 (Forum creation, Pretix creation, Forum update, quota setup, publication, team assignment).

**Evidence and context**

When `--forum` is enabled, the script creates a Discourse topic first. It then creates a Pretix event. The exception handler around the Pretix POST deletes the Forum topic only when that specific Pretix request raises `ApiError`. After the Pretix event has been created, the workflow continues through several independent remote operations:

- Update the Forum topic with the final Forum/Pretix URLs.
- Read or create/update the Pretix quota and possibly its admission item.
- Update Pretix item metadata with the Forum URL.
- Publish the Pretix event.
- Add the new event to the local organiser team.

Failures in those later operations are not covered by a compensating transaction. For example, a failed Forum PUT can leave a Forum topic and an unpublished Pretix event; a quota or item update can leave a partially configured event; and a final team update can fail after publication.

**Impact**

Operators may need to manually identify and repair resources across two services. Re-running the command may be blocked by the duplicate-event check, while blindly retrying may create duplicate Forum topics or other inconsistent state. A live event may not have all of the intended configuration.

**Recommendation**

Model the workflow as explicit stages with a durable record of created resource IDs and completion state. Define compensating actions for each stage, distinguish retryable from terminal failures, and provide a safe resume/reconcile mode keyed by the target event slug. Do not assume a single API request failure means the remote operation did not succeed (timeouts can occur after the server commits).

**Suggested tests**

- Inject a failure at each remote operation after Forum topic creation and assert the resulting state is either safely compensated or clearly resumable.
- Simulate a timeout after Pretix has accepted event creation and verify that retry logic discovers the existing event rather than duplicating it.
- Verify the CLI reports the exact resources created and the next safe recovery action.

**Confidence:** High.

#### EVT-02 — [P2] Event is published before organiser-team access is reconciled

**Location:** `tools/events/create_event.py`, approximately lines 460–485.

**Evidence and context**

The code publishes the event with `PATCH events/{final_slug} {live: true}` and only afterwards fetches the organiser team and adds the event to `limit_events`, while applying the organiser permission list. This means publication occurs before the final intended team association is applied.

**Impact**

If the team lookup, GET, or PATCH fails, the command may report failure after the event is already live. The event can remain published without the intended local organiser team access. The exact exposure depends on the inherited Pretix team and event permissions, but the ordering makes the desired access state non-atomic.

**Recommendation**

Reconcile and verify the organiser-team association before setting `live=true`. Treat publication as the final commit step, and fail closed if the team cannot be found or updated. Read back and verify the team configuration after PATCH.

**Suggested tests**

- Force the team PATCH to fail and assert that the event remains unpublished.
- Verify the event is published only after the expected team has the event in its restricted event list and the intended permission set.

**Confidence:** High for ordering; Medium for the exact access consequence.

#### EVT-03 — [P2] Organiser-team absence or failed lookup is logged as success

**Location:** `tools/events/create_event.py`, approximately lines 463–487.

**Evidence and context**

The team is searched by name. If no matching team is found, the loop simply completes and execution continues to log `EVENT SUCCESSFULLY PROVISIONED`. If fetching the team details fails, the code logs a warning, breaks, and still reaches the success message. Neither branch raises an error or records a degraded result.

**Impact**

The CLI can report success even though the final organiser-team assignment was not performed. This masks an operationally important postcondition and makes automation/monitoring results unreliable.

**Recommendation**

Require exactly one matching team, validate its ID and response shape, and raise a non-zero failure if the team cannot be fetched or updated. Verify the resulting `limit_events` and permission fields before reporting success.

**Suggested tests**

- Team missing, duplicate team names, team GET failure, and team PATCH failure must all result in a clear non-zero exit.
- Successful execution must verify the event is present in the team’s `limit_events`.

**Confidence:** High.

#### EVT-04 — [P3] Event date parsing accepts a trailing Z but silently strips its timezone meaning

**Location:** `tools/events/create_event.py`, near the `datetime.fromisoformat(args.date.rstrip("Z"))` validation.

**Evidence and context**

The CLI help describes the input as local time without a timezone offset, and the subsequent validation rejects timezone-aware values. However, `rstrip("Z")` removes any run of trailing Z characters before parsing. A user-supplied UTC designator is therefore silently discarded and the remaining wall-clock value is treated as local city time.

**Impact**

A caller who supplies an ISO timestamp ending in `Z` may believe they supplied UTC, while the script interprets the same clock time in the city timezone. This can shift the actual event instant, particularly around daylight-saving transitions.

**Recommendation**

Reject a trailing `Z` explicitly if the contract is local wall time, rather than stripping it. Alternatively, accept timezone-aware input and convert it deliberately to the configured city timezone. Document one unambiguous contract.

**Suggested tests**

- Reject `2026-10-31T18:00:00Z` under the local-time-only contract.
- Test ambiguous and nonexistent local times around DST transitions, with an explicit policy for each.

**Confidence:** High.

### 2. Meetup Pro API client and exports

#### MUP-01 — [P1] GraphQL rate-limit retry is unbounded and recursive

**Location:** `tools/meetup_pro/meetup_pro_lib.py`, `MeetupGraphQLClient.graphql()`.

**Evidence and context**

On HTTP 429, the method sleeps for 60 seconds and calls itself recursively with the same query and variables. There is no retry counter, maximum elapsed time, exponential backoff, or handling of a server-provided retry delay.

**Impact**

A prolonged rate-limit condition can make a scheduled export hang indefinitely. Each retry also adds another Python stack frame, eventually risking a recursion failure. The fixed one-minute delay can also be unnecessarily long or too short for the service’s actual rate-limit window.

**Recommendation**

Use an iterative bounded retry policy. Respect a valid `Retry-After` header when available, otherwise use capped exponential backoff with jitter. Set a total retry/time budget, log attempt counts, and raise a typed error when exhausted.

**Suggested tests**

- A sequence of 429 responses followed by 200 should succeed within the configured budget.
- Persistent 429 responses should fail after the maximum attempts/time.
- Verify `Retry-After` handling and malformed header fallback.
- Ensure retries do not recurse.

**Confidence:** High.

#### MUP-02 — [P2] Pagination loops can run forever if the API repeats a cursor

**Location:** `tools/meetup_pro/meetup_list_groups.py` (`fetch_all_groups`); `tools/meetup_pro/meetup_list_organisers.py` (`fetch_group_urlnames`, `fetch_group_organisers`).

**Evidence and context**

Each loop continues while `pageInfo.hasNextPage` and assigns `endCursor` to the next request. The code rejects a missing cursor, but does not reject a cursor already seen on an earlier page. A repeated cursor can therefore repeatedly fetch the same page.

**Impact**

A malformed response, API regression, or cursor anomaly can cause an export to loop indefinitely, repeatedly request the same data, and potentially trigger further rate limiting. In the worst case, duplicated page contents can also contaminate an export if the API varies the response for the same cursor.

**Recommendation**

Track seen cursors per pagination operation and fail with a diagnostic if a cursor repeats. Also consider checking that page progress is made and that the accumulated record count is consistent with `totalCount` where the API contract makes that count reliable.

**Suggested tests**

- Repeated end cursor with `hasNextPage=true` fails immediately.
- Missing cursor remains a clear error.
- Normal multi-page traversal returns each record once.

**Confidence:** High.

#### MUP-03 — [P2] Organiser export writes sensitive CSV/schema files through a separate, weaker path

**Location:** `tools/meetup_pro/meetup_list_organisers.py`, `write_schema_report()` and `main()`.

**Evidence and context**

The group export in `meetup_list_groups.py` uses the shared `write_private_text()` helper, which creates files with restrictive permissions and supports atomic replacement. The organiser export writes CSV directly using `Path.open("w")`, then calls `chmod(0o600)` after opening. The schema report similarly uses `write_text()` followed by `chmod(0o600)`. These paths do not use the shared helper’s atomic replacement or exclusive-create behavior. The organiser CSV includes names and email addresses.

**Impact**

A write interrupted partway through can leave a truncated output. There is also a window between file creation/open and chmod during which the file’s permissions depend on the process umask and directory protections. Existing files and symlink/path edge cases are handled differently from the shared writer.

**Recommendation**

Route all private CSV and JSON outputs through a common private-file writer (or provide equivalent safe CSV support). Create with restrictive permissions from the outset, write to a temporary file in the destination directory, and atomically replace only after a successful write. Keep the directory private as well.

**Suggested tests**

- Verify file mode is `0600` and parent directory mode is appropriately restricted.
- Inject a write failure and assert an existing valid report is not replaced by a partial file.
- Test behavior when the output path already exists and when the destination is invalid.

**Confidence:** High for inconsistent implementation; Medium for exploitability, which depends on host umask and directory permissions.

#### MUP-04 — [P3] GraphQL response shape is not consistently validated before nested access

**Location:** `tools/meetup_pro/meetup_pro_lib.py`, `MeetupGraphQLClient.graphql()`; consumers in `meetup_list_groups.py` and `meetup_list_organisers.py`.

**Evidence and context**

The client validates HTTP status and GraphQL `errors`, then returns the decoded JSON object. Several callers immediately chain `.get()` through `data`, `proNetwork`, `groupsSearch`, and `pageInfo`. The group-list path validates some records, but other paths assume edge/node structures and string fields are present.

**Impact**

Unexpected but valid JSON response shapes can surface as unhandled `AttributeError` or `TypeError` rather than a useful API-contract error. In the organiser export, malformed node values may be silently defaulted to empty strings and emitted as records.

**Recommendation**

Introduce small response validators for the GraphQL envelope, connection/pageInfo, edge/node, and required scalar fields. Raise a consistent API exception that includes the operation and field path without logging credentials or personal data.

**Suggested tests**

- Missing `data`, null connection, malformed edge/node, invalid `pageInfo`, and absent required identifiers.
- Ensure malformed records fail rather than being exported with empty identity fields.

**Confidence:** High.

### 3. Environment provisioning and access reconciliation

#### ENV-01 — [P2] Newly created Pretix teams are fetched but the creation response is not fully validated before verification

**Location:** `tools/environment/provision_environment.py`, `reconcile_pretix_teams()`.

**Evidence and context**

For a missing team, the code POSTs the desired configuration, validates that the response contains an integer ID, GETs the team by that ID, and then checks every desired field. This is a sensible read-after-write pattern, but the POST response’s name and other identity fields are not checked against the requested team before trusting the returned ID.

**Impact**

If the API or a proxy returns an unexpected object/ID, the subsequent GET could validate a different resource than the one intended. This is primarily a defensive-integrity gap rather than an observed defect; the actual risk depends on Pretix’s guarantees for create responses.

**Recommendation**

Validate the create response’s stable identity fields where returned (at minimum the team ID and name), then verify the fetched resource’s name as well as its settings. Keep the existing read-after-write verification.

**Suggested tests**

- Create response with missing/invalid ID, mismatched name, and GET response with a different name.
- Verify no success is reported for an identity mismatch.

**Confidence:** Medium.

#### ENV-02 — [P2] Category reconciliation verifies only fields included in the outgoing change set

**Location:** `tools/environment/provision_environment.py`, category reconciliation loop around the `changes` PUT and read-back verification.

**Evidence and context**

When a category needs changes, the code reads it back and verifies the permission and moderator fields only when those fields are present in `changes`. Other settings are also checked only for fields included in `changes`. This is correct for detecting whether the requested mutation stuck, but does not establish that the entire desired category configuration remains correct if unrelated fields drift concurrently or if the API normalizes an unchanged field unexpectedly.

**Impact**

This is a narrower assurance level than a full desired-state reconciliation check. A run can complete after verifying the changed subset while other managed fields are not revalidated in that pass.

**Recommendation**

After any category mutation, compare the full managed desired state against the read-back representation, not only the fields in the request payload. Keep unmanaged fields explicitly outside that comparison.

**Suggested tests**

- Simulate a successful PUT response followed by read-back where a previously unchanged managed field has drifted.
- Verify the reconciliation fails and identifies the drifted field.

**Confidence:** Medium.

#### ENV-03 — [P3] Reconciliation can partially apply a multi-resource plan before a later resource fails

**Location:** `tools/environment/provision_environment.py`, Pretix team/template and Discourse group/category reconciliation workflows.

**Evidence and context**

Provisioning applies changes resource by resource through multiple API calls. A failure midway through the sequence leaves earlier resources changed. The code does perform read-after-write verification for several resources, but the overall run is not transactional across all resources or across Pretix and Discourse.

**Impact**

A failed run may leave a mixed configuration. The next run is expected to reconcile toward the desired state, but operators need clear progress and retry semantics, especially when the failure is caused by permissions or API availability.

**Recommendation**

Document and expose per-resource progress, make each step idempotent, and provide a dry-run/plan output where practical. Ensure reruns can safely converge from every intermediate state. Consider a final verification pass after all mutations.

**Suggested tests**

- Fail at each resource boundary and rerun from the resulting partially applied state.
- Assert the rerun converges without duplicate resources or unintended permission expansion.

**Confidence:** High for non-transactionality; Medium for operational severity because the workflow is designed to reconcile on rerun.

### 4. Reporting and audit correctness

#### REP-01 — [P2] Invite redemption totals can be presented as unique redemptions despite counting unmatched rows

**Location:** `tools/reports/audit_attendees.py`, `invite_link_redemptions()`, unmatched redemption handling.

**Evidence and context**

Matched redemption rows are deduplicated per invite using a set of case-folded usernames. Unmatched rows, however, increment the integer `unmatched_invites` once per row. The report then emits a synthetic row whose `Unique redemptions` value is that unmatched row count. If the Data Explorer result contains repeated rows for the same invitee/invite key (or other duplicate records), this count is not necessarily unique people or unique redemptions.

**Impact**

The report may overstate the unmatched “unique redemptions” metric. This can mislead migration reconciliation and attendee accounting, particularly when invite metadata is no longer available for expired/exhausted links.

**Recommendation**

Track unmatched identities using a deduplication key (for example invite key plus case-folded invitee, if that is the intended unit) and label the metric according to what can actually be proven. If the invite key is unavailable in metadata but present in the query row, preserve it in the aggregation.

**Suggested tests**

- Duplicate unmatched rows for the same invitee/key should not inflate a unique-person metric.
- Distinct invitees on the same unmatched key should remain distinct.
- If the intended metric is rows rather than people, label it explicitly as unmatched rows.

**Confidence:** High for the row-count vs unique-count mismatch; Medium for duplicate-row frequency in the live query.

#### REP-02 — [P2] Report timestamp filenames can collide for concurrent runs

**Location:** `tools/common/reporting.py`, report path/timestamp generation near `write_private_text()` callers.

**Evidence and context**

The reporting helper derives timestamped names using a formatted timestamp with one-second resolution. If two runs generate the same report type in the same second, they can target the same output name. The non-overwrite writer uses exclusive creation, so one run will fail rather than silently overwrite, but concurrent scheduled/manual runs can still produce avoidable failures.

**Impact**

Overlapping report jobs can fail at output creation even though both queries succeeded. This is primarily an operational reliability issue.

**Recommendation**

Use a collision-resistant suffix (for example a short random token or higher-resolution timestamp) while retaining exclusive creation and private permissions. Alternatively, serialize report generation per output target.

**Suggested tests**

- Generate the same report path concurrently and verify both complete with distinct names or a clear serialization policy.

**Confidence:** Medium; exact collision behavior depends on caller path construction and job overlap.

#### REP-03 — [P3] Report query limit validation is not uniform across all report data sources

**Location:** `tools/common/reporting.py` and `tools/reports/audit_attendees.py`.

**Evidence and context**

The shared Data Explorer helper validates `result_count` and raises when fewer rows are returned than the reported total. The invite-redemption query performs a similar check only when `result_count` is a valid integer greater than the returned row count; malformed or absent `result_count` is accepted. This makes completeness guarantees differ between report inputs.

**Impact**

A malformed or incomplete invite-redemption response may be treated as complete when its count metadata is absent or invalid. The report’s completeness semantics become less predictable across sections.

**Recommendation**

Apply a shared strict result validator to all Data Explorer queries: require a valid non-negative integer count when the API contract supplies it, reject booleans, and consistently detect truncation. Make any intentionally optional count explicit.

**Suggested tests**

- Missing, boolean, negative, string, and truncated result counts.
- Ensure all report query paths behave consistently.

**Confidence:** High for the validation inconsistency.

### 5. Test coverage and engineering workflow

#### QA-01 — [P2] Critical orchestration paths need stronger failure-injection coverage

**Location:** `tests/` (especially event creation, Meetup Pro client/export tests, and provisioning tests).

**Evidence and context**

The inspected source includes multiple multi-step external workflows and explicit retry, pagination, cleanup, and permission-reconciliation behavior. The review did not find corresponding comprehensive failure-injection coverage for the critical Meetup GraphQL retry path or the full event-creation sequence. Existing unit tests cover parts of the shared API/reporting behavior, but the highest-risk orchestration guarantees need tests at the workflow boundary.

**Impact**

Regressions in compensation, publication ordering, retry termination, and pagination progress may pass the current test suite if only happy paths and isolated helpers are exercised.

**Recommendation**

Build deterministic fake API clients and test full orchestration sequences, including failures after each side effect. Prioritize the findings above rather than adding broad low-value line coverage.

**Suggested tests**

- Event creation state-machine tests with a failure injected after every remote side effect.
- GraphQL 429 exhaustion and cursor-loop tests.
- Export atomicity and restrictive-mode tests.
- Provisioning rerun/convergence tests after partial application.

**Confidence:** Medium. This is a coverage recommendation based on inspected source and test inventory, not proof that no external integration tests exist.

## Enhancement backlog (not necessarily defects)

Ranked by expected operational value:

1. **[P2] Add a resumable event-provisioning state machine.** Persist stage completion and resource identifiers so an interrupted cross-service workflow can resume safely.
2. **[P2] Add a dry-run/plan mode to environment provisioning.** Show creates, updates, permission changes, and removals before mutation; make security-sensitive changes especially visible.
3. **[P2] Standardize API clients and typed errors.** Align Meetup GraphQL behavior with the bounded retry, timeout, structured error, and pagination guarantees used by the Pretix/Discourse client.
4. **[P2] Standardize secure output writing.** Route every CSV/JSON/HTML/text export through shared private, atomic file-writing primitives.
5. **[P3] Add machine-readable run summaries.** Emit a concise JSON summary with resource IDs, changed fields, warnings, skipped records, and recovery hints for CI/scheduled jobs.
6. **[P3] Add report provenance and completeness metadata.** Include source query IDs, row counts, result totals, generation timestamp, and explicit completeness status in report output.
7. **[P3] Improve observability without leaking personal data.** Add request correlation IDs, bounded retry attempt numbers, stage timings, and resource-level outcomes; avoid logging tokens, email addresses, or attendee-level records.
8. **[P3] Consolidate pagination into a reusable iterator.** A shared iterator can enforce cursor progress, page limits, response-shape validation, and record-count checks consistently.

## Review scope, limitations, and validation

- Reviewed repository source and documentation through the GitHub connector, including event creation, environment provisioning, common API/reporting helpers, Meetup Pro exports, attendee/organiser audits, and selected tests/workflow/specification files.
- Findings are based on static inspection. No production credentials or live Pretix, Discourse, or Meetup mutations were used.
- The review did not execute the project test suite or make live API calls. Runtime behavior, service-specific API semantics, and deployment permissions should be confirmed in a controlled test environment.
- Line references are approximate because the report is intended to remain useful as the source evolves; function names and code landmarks are included to make findings easy to locate.
- No application issue has been fixed as part of this review.

## Suggested review order

1. Address EVT-01 and MUP-01 first: cross-system partial provisioning and unbounded retry are the highest operational risks.
2. Address EVT-02 and EVT-03 together: make publication contingent on verified organiser access.
3. Address MUP-02 and MUP-03: prevent stuck exports and standardize private output handling.
4. Address REP-01 and the remaining reconciliation/validation gaps.
5. Add the targeted failure-injection tests before changing the orchestration behavior.


---

# Migration adoption review — Meetup Pro to the new Forum

**Review date:** 2026-12-06  
**Scope:** Migration reporting, the HTML audit/report pipeline, evidence for adoption, and the ability to explain non-migration.  
**Important evidence limitation:** The repository contains the report generator and migration documentation, but no generated `.html` report files were present in the repository tree at review time. The observations below about actual adoption use the figure supplied for this review (50 migrated from a stated population of 26,000); they are not independently verified against a report snapshot.

## Executive assessment

The reported result is **50 / 26,000 = 0.192% migrated** (approximately 1 in 520), leaving 25,950 people, or 99.808%, not yet accounted for as migrated if the numerator and denominator describe the same unique population and reporting period.

That is a serious adoption warning, not proof that the new platform itself is failing. The current reporting model is much better at auditing successful invite redemptions and current Forum group membership than explaining why the rest of the Meetup Pro audience has not moved. It does not currently provide a complete, observable migration funnel from message delivery through to sustained participation.

The most important conclusion is therefore:

> **The available reporting can count some successful migration outcomes, but cannot reliably diagnose the causes of non-migration.** Do not interpret the 25,950-person gap as 25,950 people who saw the message and rejected the new platform. It may include people who were never contacted, whose message bounced, who did not see the message, who opened but abandoned the invite, who could not complete account activation, or whose successful migration is not represented by the chosen definition.

## 1. What the repository's HTML reports actually measure

### Report generation and location

- `tools/reports/generate_all.py` generates the combined **Community Meetup audit** HTML report.
- By default, it writes a timestamped report under `tools/output/` and also updates `tools/output/community-audit.html`.
- `tools/common/reporting.py` writes these reports using the private-file writer: the output directory is created with restrictive permissions and the HTML file is written with mode `0600`.
- The generated HTML is intentionally a local/private operational artefact; it is not checked into the repository. No generated HTML report was available to inspect during this review.
- The report includes a **Migrated members** section, a progress overview, a daily migration redemption graph, **Meetup Pro source groups**, **Invite-link redemptions**, and **Attendee groups and badges**.

The report contains usernames and membership/security information. Do not commit unredacted HTML reports, CSV exports, invite URLs/keys, or member-level data to a public repository. For an offline review, provide redacted copies or aggregate extracts through an appropriately private channel.

### Existing data sources and meaning

| Report data | Source in the codebase | What it can establish | What it cannot establish |
|---|---|---|---|
| Meetup Pro source-group counts | Local `tools/data/meetup-groups.json` snapshot | Reported source group sizes at the snapshot date | That the count is unique people across groups, active people, deliverable contacts, or people who received a migration message |
| Current Forum attendee/migrated group membership | Data Explorer query 37 and the Forum group directory | Current membership in the configured destination groups | Whether the member came from Meetup Pro unless there is a separate matching signal |
| Invite redemptions | Data Explorer query 34 plus current invite metadata from the Forum API | Successful redemption rows attributed to known invite links and their configured groups | Message delivery, link opens, signup attempts, abandonment, or the reason a person did not redeem |
| Account creation at redemption | Query 34's `account_created_at` | Whether a matched redeemer's Forum account was created within 24 hours of redemption, earlier, or is unknown | Whether an existing account holder was already an active community participant, or why a new account was not completed |
| Current migrated-member table | The `meetup-migrated-attendees` membership set, enriched with query 39 | Current members of the migration tracking group and selected account/badge information | A complete history of every migration attempt or a direct source-to-destination match for every Meetup Pro member |
| Daily migration graph | Matched migration invite redemptions, deduplicated by invitee | The timing of first matched redemption, split by account-age classification | The number of messages delivered, people reached, click-through, conversion by message cohort, or long-term retention |

### Important interpretation details

1. **The source denominator needs validation.** The source snapshot is grouped by Meetup Pro group. If the 26,000 figure is a sum of group counts, a person in multiple Meetup Pro groups may be counted more than once. The report's source-group table is not, by itself, a deduplicated network-wide person count.
2. **The source snapshot can be stale.** The report displays the snapshot timestamp and age. A stale snapshot makes the denominator less reliable, especially if the Meetup Pro population is changing.
3. **A redemption is not the same as a completed migration.** The migration guide explicitly says that opening a link, starting signup, or sending an email is not completion. Completion requires a usable Forum account and the expected group memberships.
4. **A migrated-group member is not necessarily proof of a successful campaign conversion.** The tracking group is current state; the report also needs redemption evidence and the correct destination group to attribute a campaign. Manual additions, earlier tests, or other routes need to be accounted for separately.
5. **The daily chart's “new account” definition is narrow.** In `classify_account_date()`, a Forum account created within 24 hours of redemption is classified as new. Older accounts are existing; missing or implausibly future account dates are unknown. This is an account-age proxy, not a measure of whether someone is new to the community.
6. **Redemptions with unavailable invite metadata are excluded from the timeline.** The code reports unmatched redemption rows separately and warns that they are excluded from graph/period counts. Expired, exhausted, deleted, or otherwise unavailable invite metadata can therefore make the timeline incomplete.
7. **The report's “current members who redeemed city link” metric is an intersection.** It counts current members of a Forum city attendee group who also appear among redeemers of the relevant city invite. It is useful evidence, but it is not a complete cross-platform identity reconciliation.

## 2. What the 50 / 26,000 result says — and does not say

Assuming a comparable unique-person denominator:

| Measure | Result |
|---|---:|
| Stated Meetup Pro population | 26,000 |
| Reported migrated people | 50 |
| Apparent migration rate | 0.192% |
| Remaining gap | 25,950 |
| Apparent not-yet-migrated share | 99.808% |

This is a snapshot conversion ratio, not yet a defensible campaign conversion rate. Before using it as a performance KPI, confirm:

- Is 26,000 a count of distinct people, or a sum of memberships across groups?
- Does it include inactive, dormant, duplicate, bounced, suspended, or long-unreachable accounts?
- Is 50 the current number of unique people in `meetup-migrated-attendees`, the number of unique invite redeemers, or the number independently verified as having a usable account and correct city group?
- Are staff, organisers, test accounts, existing Forum users, and people who had already joined through another route included or excluded consistently?
- Are both numbers measured at the same cut-off date, and does the Meetup Pro source snapshot have a known timestamp?
- Have all cities/groups actually been sent a migration message, or is distribution only underway for a subset?

Until these are answered, label the result **“50 reported migrated against a stated source population of 26,000; denominator and completion definition require validation.”**

## 3. Why people may not be migrating: evidence versus hypotheses

### What the current repository can support

The migration guide at `docs/community-team/meetup-pro/member-migration.md` describes the intended communication: tell members that future event information and discussion will be on the Ansible Forum and event registration will use Pretix. It also documents a pilot in which both a new Forum account and an existing Forum account successfully redeemed the test invitations and received the expected groups.

That pilot demonstrates that the two tested technical paths can work. It does **not** establish that the wider audience understands the change, wants to move, receives the message, or can complete the process at scale.

The guide also explicitly notes that the current report has no invite-link click count. It can see successful redemptions, but cannot distinguish an unopened message from a link opened and abandoned. This is a material observability gap.

### Plausible causes to investigate — not findings of fact

| Hypothesis | Why it is plausible | Evidence needed to confirm or reject it |
|---|---|---|
| Members never received the message | A 26,000-person source list is not the same as a delivered campaign. Old or invalid email addresses and channel limitations can reduce reach. | Recipients attempted, delivered, bounced, suppressed, and excluded counts by group/city and campaign. |
| Members did not notice or understand the change | A move to a different platform asks people to change a familiar habit. The value and urgency may not be obvious. | Message copy, subject/open metrics where available, a small sample of member feedback, and city-level conversion after each send. |
| The call to action is weak or unclear | Members may not understand why they need another account or what they gain by joining the Forum. | Review the actual message and landing page; usability testing with existing Meetup Pro members. |
| Invite/signup friction | A member may need to create an account, verify email, set a password, or resolve an existing-account/login issue. | Funnel events for invite page view, signup started, account created, email verified/activated, redemption, and group assignment; support requests and observed failure messages. |
| Existing Forum users are confused | The guide has separate new-account and existing-account paths. An existing user may expect to sign in, may be using a different email, or may not understand that accepting an invite adds groups to an existing account. | Existing-account conversion rate and support feedback; test the flow with representative existing users. |
| The destination proposition is not compelling | People may be satisfied with Meetup for event discovery and may not see a reason to join a separate discussion platform. | Short interviews/survey of non-migrants; compare conversion by engagement history and city. |
| Message timing or frequency is poor | One announcement may be missed; repeated messages may be ignored or perceived as spam. | Campaign send dates, delivery and response curves, reminder cohorts, and unsubscribe/complaint rates. |
| City-specific invite/configuration issues | The migration uses city-specific links and group membership. A broken, expired, exhausted, or confusing link could block one city while others work. | Per-link status, expiry, remaining uses, group/role checks, city-specific redemptions, and controlled end-to-end tests. |
| Measurement is undercounting migration | A member may already have a Forum account, joined without the campaign link, or been manually added to the right group. | Reconcile source identities against destination users in a controlled private process and separately count organic/manual joins. |

Do not select one of these explanations as “the reason” without the corresponding evidence. In particular, the low ratio alone does not distinguish lack of interest from lack of reach or signup friction.

## 4. High-priority reporting gaps and findings

### MIG-01 — [P1] The report cannot explain the dominant non-migration gap

**Evidence:** The current migration instrumentation records successful invite redemption and current destination group membership. The migration guide says click counts are unavailable and instructs operators to track message recipients/delivery separately.

**Impact:** With only 50 reported migrations against 26,000 stated people, the most important operational question is where the other 25,950 people are being lost. The existing report cannot locate that loss in the funnel. Operators could change the message, platform configuration, or signup process without knowing which intervention addresses the actual problem.

**Recommendation:** Add a campaign-level funnel with at least: eligible unique source members, recipients attempted, delivered, bounced/suppressed, invite page opened, signup started, account created, account activated, invite redeemed, correct city group assigned, and subsequently active. If link-open tracking is introduced, use a privacy-conscious first-party redirect or campaign analytics mechanism and document its limitations. Do not infer opens from redemptions.

**Suggested tests:** Reconcile every stage's distinct-person count; ensure later stages cannot exceed earlier stages without an explicitly documented alternate route; validate city/campaign attribution and repeat redemptions.

**Confidence:** High.

### MIG-02 — [P1] The 26,000 denominator is not demonstrated to be 26,000 unique reachable people

**Evidence:** The report displays source Meetup Pro groups and their member counts from a local snapshot. It does not establish that summing those group counts produces a network-wide unique-person denominator or that each account is reachable.

**Impact:** The apparent conversion percentage may be materially understated if the denominator includes cross-group duplicates, inactive accounts, or contacts that cannot receive the campaign. Conversely, stale or incomplete source snapshots may also distort the comparison in the other direction.

**Recommendation:** Publish separate denominators: total group memberships; deduplicated source accounts; active/reachable eligible accounts; recipients attempted; and successfully delivered recipients. Record the source snapshot timestamp and deduplication method. Where possible, use stable source member IDs in a restricted matching process rather than names or email strings in shared reports.

**Suggested tests:** Demonstrate deduplication across multiple city groups; quantify null/duplicate identifiers and excluded/inactive records; reconcile group totals to the unique network total.

**Confidence:** High for the reporting gap; Medium for the impact on the stated 26,000 figure until the source export is inspected.

### MIG-03 — [P1] There is no source-to-destination identity reconciliation for non-migrants

**Evidence:** The current HTML report combines source group counts with destination group membership and invite-redemption attribution. The reviewed report pipeline does not build a per-person crosswalk between the Meetup Pro source roster and Forum accounts.

**Impact:** It can show aggregate progress but cannot reliably answer which source members are missing, distinguish organic destination joins from campaign conversions, or calculate a source-member cohort's conversion rate without additional controlled data.

**Recommendation:** Build a restricted reconciliation dataset using a stable source identifier and a carefully governed destination identity match. Keep raw email/name data out of the HTML report. Export only aggregate counts and, where operationally necessary, a tightly access-controlled exception list for follow-up. Record match confidence and ambiguous/unmatched cases rather than silently guessing.

**Suggested tests:** One source account matching one destination account; duplicate email; changed email; multiple Meetup Pro group memberships; pre-existing Forum account; no match; manual group addition; and deleted/deactivated destination account.

**Confidence:** High for the current code/report scope.

### MIG-04 — [P2] Migration completion is not represented as a complete, auditable funnel

**Evidence:** The migration guide defines completion as a usable Forum account plus expected group memberships. The current report separately shows redemptions and current membership, but has no message delivery, signup-start, verification, or abandonment events.

**Impact:** The project cannot distinguish campaign reach, intent, technical conversion, and successful activation. A redeemed invite may not mean the member is fully activated; a person who joined another way may be missed by a redemption-only conversion measure.

**Recommendation:** Agree one operational definition of “migrated” and implement funnel states. Suggested primary completion definition: unique eligible Meetup Pro member matched to a usable Forum account, with the expected city attendee group and migration tracking group, and no unintended organiser/staff grants. Track later engagement separately as retention/adoption rather than folding it into signup completion.

**Confidence:** High.

### MIG-05 — [P2] The existing account-age graph can be mistaken for a new-versus-existing member conversion analysis

**Evidence:** The daily graph classifies a redeemer as “New account” when the Forum account creation time is within 24 hours of invite redemption; otherwise it is “Existing account” or “Account date unavailable”.

**Impact:** It does not say whether the person was a long-time Meetup Pro member, whether they had already used the Forum, or whether the migration message converted them. It can be misread as a segmentation of source-community tenure or motivation.

**Recommendation:** Label this explicitly as **Forum account age at invite redemption**. If source member tenure or prior engagement is available, report it as a separate, clearly defined cohort dimension.

**Confidence:** High.

### MIG-06 — [P2] The current report has insufficient campaign/cohort dimensions to compare what works

**Evidence:** The report has invite descriptions, city/group attribution, redemption dates, and a daily graph. It does not join delivery campaign IDs, message variants, send cohorts, or reminder exposure to outcomes.

**Impact:** Even after multiple waves, operators will struggle to tell whether a particular message, city, send time, or reminder improved conversion.

**Recommendation:** Assign each migration communication a campaign/cohort identifier and retain send date, channel, city/source group, message version, and reminder number. Aggregate conversion by cohort and time since send. Keep invite keys and individual identities out of broadly shared reports.

**Confidence:** High.

## 5. Recommended investigation plan

### First: validate the measurement (before changing the platform)

1. Obtain the latest generated community audit HTML and its generation timestamp.
2. Obtain the Meetup Pro source roster/snapshot used for the 26,000 figure, including its generation date and whether it is a count of memberships or distinct accounts.
3. Confirm exactly what the 50 counts: current migration-group members, unique invite redeemers, or independently verified completed migrations.
4. Recalculate unique eligible source people after deduplication across groups and exclusions for inactive/unreachable records.
5. Reconcile the invite redemption count with the current `meetup-migrated-attendees` group and the city attendee groups. Separate pre-existing members, manual/organic joins, test accounts, and unmatched redemptions.

### Second: locate the funnel drop-off

For each city and campaign wave, assemble the following counts:

| Funnel stage | Required measure |
|---|---|
| Eligible audience | Unique, deduplicated source members eligible for migration |
| Message attempted | Unique recipients sent a message |
| Delivered | Unique recipients successfully delivered |
| Bounced / suppressed | Unique recipients not reached, with reason categories |
| Invite opened | Unique people who opened the destination invite page, if measurable |
| Signup started | Unique people who began account creation |
| Account created | Unique new Forum accounts attributable to the campaign |
| Account activated | Accounts able to sign in after required verification/approval |
| Invite redeemed | Unique people who successfully redeemed the campaign invite |
| Correct destination access | Unique people in the expected city attendee group and migration tracking group |
| Retained / engaged | Migrated people who later sign in, RSVP, or participate, measured over a defined period |

The biggest adjacent-stage percentage drop is the first place to investigate. Report both counts and rates, with clear cohort dates and denominator definitions.

### Third: learn from non-migrants directly

Once delivery and funnel data are available, contact a small, representative sample of non-migrants through an approved channel. Ask a neutral question about what prevented completion, with choices such as: did not see the message; not interested; unsure why a new account is needed; already has a Forum account; invite/signup problem; email verification problem; prefers Meetup; or other. Include a free-text option. Do not assume non-response means rejection.

Also interview a small sample of successful migrants. Ask what motivated them, what was confusing, and what nearly stopped them. This helps distinguish product friction from communication and motivation problems.

### Fourth: run a measurable improvement wave

- Fix any broken/expired/incorrect city invite configuration before sending.
- Make the message explicit about what changes, what stays the same, why the Forum is useful, and the exact steps for existing versus new Forum users.
- Use one small city/cohort as a monitored test, then compare with a similar cohort or a later wave.
- Measure delivery and stage conversion before and after any message or onboarding change.
- Send a reminder only to eligible non-completers where the channel and privacy rules permit it.
- Track support issues and pause a city wave if users encounter wrong-group, duplicate-account, activation, or access problems.

## 6. HTML reports needed to complete the evidence review

The repository did not contain generated HTML reports, so the actual tables, counts, invite statuses, city distribution, and trend lines could not be independently inspected. To complete the analysis, provide the latest:

- `community-audit.html` (or the newest timestamped `community-audit-*.html`);
- the relevant Meetup Pro source-group/member export or the aggregate source snapshot used to derive 26,000;
- campaign delivery/bounce totals and the message copy used for each migration wave, if available.

Because these reports can contain personal information, usernames, invite links, and security data, provide a redacted copy or an aggregate export through a private channel. Remove invite keys/URLs, email addresses, and unrelated organiser/security details. Preserve the report generation timestamp, city labels, group counts, redemption counts, and relevant aggregate columns so the migration analysis remains possible.

## 7. Prioritised actions

1. **P1 — Validate the 26,000 denominator and the definition of 50.** Do not publish a definitive conversion rate until both are unique-person, same-period, comparable counts.
2. **P1 — Inspect the actual latest HTML report and source snapshot.** Confirm city-level progress, invite health, current migrated group membership, snapshot freshness, and whether the 50 are redeemers or verified completed migrations.
3. **P1 — Add delivery and signup funnel instrumentation.** Without this, the main question (“why are people not migrating?”) is not answerable from current reports.
4. **P1 — Create a privacy-safe source-to-destination reconciliation.** This enables a reliable eligible cohort and identification of non-migrants without exposing member data in the report.
5. **P2 — Interview a sample of non-migrants and successful migrants.** Validate motivation and friction hypotheses rather than guessing.
6. **P2 — Run a monitored, measurable campaign experiment.** Change one major variable at a time and compare conversion by city/cohort.
7. **P2 — Add retention measures.** Separate “joined successfully” from “continues to use the new platform”.

**Overall conclusion:** On the supplied numbers, adoption is extremely low. The repository's current HTML report is a useful operational audit of destination membership and invite redemption, but it is not yet a migration analytics system capable of explaining the non-migration gap. The next step is not to assume the new platform is the reason people are not moving; it is to establish a trustworthy denominator, inspect the actual HTML snapshots, and instrument the missing stages so the cause can be evidenced.
