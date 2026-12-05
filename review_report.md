---

PR #531 Code Review — Calendar Event Activity Logs & Attendee Notifications

Branch: feat/events-available-one-logs-and-notification → dev-test-v3
Tests: 44/44 pass, 5 suites (all calenderevent)

---

1. Security Assessment

Auth — create-event: PASS. Correctly upgraded from verifyPodUserToken to verifyBoardAccessToken(event, { boardId: input.boardId }). Board membership is verified before any DynamoDB write.

Auth — update-event: PASS with one caveat. The two-pass design (pod token first → fetch event's real boardId → verifyBoardAccessToken) is the right approach and correctly prevents clients from supplying a fake boardId. However the ConditionExpression: "attribute_exists(id)" on the subsequent UpdateItem only asserts existence, not boardId immutability. If a concurrent operation somehow moved the event to a different board between the GetItem and UpdateItem, the write would succeed on a board the caller was never verified against. In practice this is blocked by the fact that boardId is not writable (see below), but a belt-and-suspenders ConditionExpression of "attribute_exists(id) AND boardId = :expectedBoardId" would make this a hard guarantee.

boardId removed from UpdateEventSchema: PASS. Critical fix — prevents clients from reassigning events across boards. Test "strips boardId from update input so an event cannot be reassigned across boards" confirms this.

Attendee filtering: PASS. resolveInviteeProfileIds → filterEligibleBoardMembers correctly verifies each resolved profile ID is an active board member before writing any notification. Actor is excluded before the board-membership check (profile.profileId === actorProfileId guard). Non-emails and invalid inputs are rejected up-front in normalizeAttendeeEmails.

PII in logs: PASS. errorName() is used throughout. The test expect(JSON.stringify(inviteEntry.metadata)).not.toContain("@example.com") explicitly asserts emails are not persisted into activity log metadata.

delete-event — FAIL (omission):
File: services/appsync/modules/data-plane/calenderevent/resolvers/delete-event/index.ts:19
delete-event still uses verifyPodUserToken only — no board membership check. Any pod member can delete any event in the pod, regardless of which board it belongs to, by knowing the event ID. This is the same pre-PR auth gap that create-event and update-event had, and it was not fixed here.

---

2. Issues Found

High — Missing board auth on delete-event

- Severity: High
- File: services/appsync/modules/data-plane/calenderevent/resolvers/delete-event/index.ts:19
- Issue: Auth is verifyPodUserToken only. Any pod member can delete any event in the pod with no board membership check. Requires the same two-pass treatment as update-event: fetch the event first to get its boardId, then verifyBoardAccessToken.
- Fix: Mirror the update-event pattern:
await IdentityService.verifyPodUserToken(event);
const existing = await DeleteEventServices.getExistingEvent(tableName, id);
await IdentityService.verifyBoardAccessToken(event, { boardId: existing.boardId });
  Also needs cancel-event-style activity logging for the feed.

Medium — Notification calls block resolver response time

- Severity: Medium
- File: services/appsync/modules/data-plane/calenderevent/resolvers/create-event/index.ts:30 and update-event/index.ts:46
- Issue: await CalendarNotifications.notifyEventCreated(...) blocks before returning the response. The function is documented as "best-effort" (errors are caught and logged) but it's still awaited, so attendee lookups (up to 100 emails, 10x concurrency) add their latency directly to the resolver's response time. For a single attendee this is negligible; for a large event it could add several seconds.
- Fix: Use void CalendarNotifications.notifyEventCreated(...) to fire-and-forget since it already swallows all errors. The event is already persisted before this call.

Medium — TOCTOU: ConditionExpression on update does not assert boardId

- Severity: Medium (theoretical, low exploitability)
- File: services/appsync/modules/data-plane/calenderevent/resolvers/update-event/_utils/services/update-event/index.ts:85
- Issue: Between the GetItem (step 2, to read boardId for auth) and the UpdateItem (step 4), boardId is not re-asserted in the condition. The current condition only checks attribute_exists(id).
- Fix:
ConditionExpression: "attribute_exists(id) AND boardId = :boardId",
// add to expressionAttributeValues:
":boardId": existing.boardId,

Medium — verifyPodUserToken as "Pass 1" may be redundant

- Severity: Low/Medium
- File: services/appsync/modules/data-plane/calenderevent/resolvers/update-event/index.ts:19
- Issue: The comment explains the intent ("avoid unauthenticated GetItem"), but verifyBoardAccessToken itself calls verifyPodUserToken internally. This is two token verifications per request. If the intent is a fast-fail before the DB read, that's reasonable, but it should be documented clearly. If verifyBoardAccessToken already does the pod token check, this is wasted work.
- Fix: Confirm whether verifyBoardAccessToken already performs the pod token verification internally. If it does, remove the first call. If not, the comment is sufficient.

Low — BOARD_MEMBERS_TABLE env var lacks _NAME suffix

- Severity: Low
- File: services/appsync/modules/data-plane/calenderevent/_shared/notifications.ts:86, infra/cdk/lib/appsync/modules/calenderevent.ts:78
- Issue: Every other module in this codebase uses BOARD_MEMBERS_TABLE_NAME. This module uses BOARD_MEMBERS_TABLE (without _NAME). The fallback || process.env.BOARD_MEMBERS_TABLE_NAME papers over it, but it creates an inconsistency and a subtle silent-fail risk: if the CDK ever switches to the standard name, the primary env var check silently passes through to the fallback rather than failing loudly.
- Fix: Rename to BOARD_MEMBERS_TABLE_NAME in both the CDK wiring and the notifications module. Remove the fallback.

Low — No notification to removed attendees

- Severity: Low (design decision, worth documenting)
- File: services/appsync/modules/data-plane/calenderevent/_shared/notifications.ts
- Issue: When an attendee is removed from an event (not cancelled), they receive no notification. The test "sends nothing on removal" explicitly asserts this. This may be intentional product behavior, but it's worth documenting as a known gap in the notification contract.

---

3. Code Quality

notifications.ts structure: Well-designed. Sequential await on logActivity calls (not Promise.all) correctly respects the DynamoDB sort key ordering requirement. The normalizeAttendeeEmails/diffAddedEmails logic is correct and handles edge cases (duplicates, case-insensitivity, invalid emails, multi-email same-profile deduplication).

update-event service refactor: Clean. ReturnValues: "ALL_OLD" + merge in appliedFields is the right way to reconstruct the updated state without a second read, and it's correctly used for the invite diff. The ConditionExpression preventing phantom-write on unknown IDs is a good addition.

boardId removed from UpdateEventSchema: Right call. The test for it is explicit and correct.

Notification payload wording: The three new reason branches (invited, event-cancelled, rescheduled) in payloads.ts follow the existing pattern cleanly.

---

4. Testing

Coverage: Good. Both new test files (create-event/test.unit.ts, update-event/test.unit.ts) cover the happy path, auth failure, validation, DynamoDB not-found, ConditionalCheckFailedException, cancellation, reschedule, invite diff, deduplication, and email normalization. The PII assertion (not.toContain("@example.com")) is a particularly good addition.

Push notification tests (_shared/test.unit.ts, push-dispatcher/test.unit.ts): New tests cover all three calendar notification paths through the classifier and payload composer.

Gap: No tests for delete-event board auth (the high-severity issue above).

---

5. Approval Decision

REQUEST CHANGES — the delete-event missing board auth (High) must be fixed before merging. The blocking-await on notification calls (Medium) is worth addressing too. The TOCTOU and env var inconsistency can be fixed in the same pass.

---

Punch list:

┌──────────┬──────────────────────────────────────────────┬───────────────────────────────────────────────────────┐
│ Priority │                     File                     │                        Change                         │
├──────────┼──────────────────────────────────────────────┼───────────────────────────────────────────────────────┤
│ Must     │ delete-event/index.ts                        │ Add two-pass board auth + cancel-style activity log   │
├──────────┼──────────────────────────────────────────────┼───────────────────────────────────────────────────────┤
│ Should   │ create-event/index.ts, update-event/index.ts │ void the notification call (fire-and-forget)          │
├──────────┼──────────────────────────────────────────────┼───────────────────────────────────────────────────────┤
│ Should   │ update-event/index.ts service                │ Add boardId = :boardId to ConditionExpression         │
├──────────┼──────────────────────────────────────────────┼───────────────────────────────────────────────────────┤
│ Nice     │ notifications.ts + CDK                       │ Rename BOARD_MEMBERS_TABLE → BOARD_MEMBERS_TABLE_NAME │
└──────────┴──────────────────────────────────────────────┴───────────────────────────────────────────────────────┘
