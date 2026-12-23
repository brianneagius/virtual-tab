# Virtual Tab — QA Testing Evidence

## Overview

This directory is intended to contain supporting evidence from the development, testing, troubleshooting, and verification of Virtual Tab.

## Evidence Index

| Evidence ID | Description | Related Defect | Supporting Evidence |
|---|---|---|---|
| EV-001 | Gmail reply routing verification | DEF-001 | [Successful reply execution](EV-007-reply-passed-2026-12-01-013722.png) |
| EV-002 | Instagram webhook event filtering | DEF-002 | [Defect documentation](../docs/defect-reports.md) |
| EV-003 | Architecture diagram rendering | DEF-003 | [Architecture diagram](../docs/architecture.svg) |
| EV-004 | Gmail precondition error and recovery | DEF-004 | [Original error](EV-004-gmail-precondition-error-2026-12-17.png) · [Successful recovery](EV-004-gmail-recovery-2026-12-23.png) |
| EV-005 | Webhook response scheduling warning | DEF-009 | [Warning notification](EV-005-webhook-response-scheduling-2026-11-25.png) |
| EV-006 | Webhook 404 error | DEF-010 | [Original error](EV-006-webhook-404-error-2026-11-25.png) |
| EV-007 | Gmail Thread ID validation and workflow filtering | DEF-011 | [Original error](EV-007-gmail-missing-thread-id-2026-12-01.png) · [Passed execution](EV-007-reply-passed-2026-12-01-013722.png) · [Failed execution 1](EV-007-reply-failed-2026-12-01-013823.png) · [Failed execution 2](EV-007-reply-failed-2026-12-01-013922.png) · [Filtered execution](EV-007-reply-filtered-2026-12-01-013959.png) · [Execution history](EV-007-reply-history-2026-12-01.png) |
| EV-008 | Airtable OAuth connection failure and recovery | DEF-012 | [Error part 1](EV-008-airtable-oauth-error-2026-12-19-part1.png) · [Error part 2](EV-008-airtable-oauth-error-2026-12-19-part2.png) · [Successful recovery](EV-004-gmail-recovery-2026-12-23.png) |

## Evidence Sources

- Make scenario execution history
- Historical error notifications
- Gmail integration testing
- Instagram and ManyChat integration testing
- Airtable CRM record validation

## Evidence Handling

Historical execution dates are preserved where available.

Customer information, credentials, private webhook URLs, and internal account identifiers are excluded from published evidence.

Supporting artifacts will be added following review and sanitization.

## Related Documentation

- [System Architecture](../docs/architecture.md)
- [QA Test Cases](../docs/test-cases.md)
- [Defect Reports and Resolutions](../docs/defect-reports.md)
