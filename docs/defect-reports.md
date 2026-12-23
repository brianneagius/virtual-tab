# Virtual Tab — Defect Reports and Resolutions

## Overview

This document records defects identified, investigated,
and addressed during the development and testing of
Virtual Tab.

Testing included functional testing, integration testing,
negative testing, data validation, and automated
regression testing.

Defect identifiers and severity classifications were
assigned retrospectively for portfolio documentation.

## Defect Summary

| ID | Defect | Severity | Status |
|---|---|---|---|
| DEF-001 | Gmail reply routing | High | Resolved |
| DEF-002 | Instagram webhook event filtering | High | Resolved |
| DEF-003 | Architecture diagram rendering | Low | Resolved |
| DEF-004 | Gmail integration precondition error | High | Retest pending |
| DEF-005 | Invalid deposit confirmation | High | Resolved in QA |
| DEF-006 | Payment and access validation | High | Resolved in QA |
| DEF-007 | Missing deadline handling | Medium | Resolved in QA |
| DEF-008 | Financial display precision | Medium | Resolved |

---

## DEF-001: Gmail Reply Routing

- Date: December 11, 2026
- Component: Gmail, Make, Airtable
- Severity: High
- Status: Resolved through controlled testing

**Expected Result:**

Email replies initiated through Airtable should reach
the intended recipient and original email thread.

**Actual Result:**

The reply routing configuration was restricted to
a previous test email address.

**Corrective Action:**

Updated the recipient routing configuration and
validated email thread information.

**Verification:**

Confirmed successful delivery to the intended test
inbox, updated the last email reply timestamp,
and verified that the send-reply checkbox cleared.

---

## DEF-002: Instagram Webhook Event Filtering

- Date: December 1, 2026
- Component: Instagram, ManyChat, Make
- Severity: High
- Status: Resolved through controlled testing

**Expected Result:**

Incoming customer messages should reach the CRM
without incorrectly processing outbound events.

**Actual Result:**

Webhook event filtering required correction to
distinguish incoming and outgoing messages.

**Corrective Action:**

Updated webhook filtering conditions using
recipient and receiving-account identifiers.

**Verification:**

Confirmed that outbound events were rejected
and a controlled incoming event created
one CRM record.

---

## DEF-003: Architecture Diagram Rendering

- Date: December 23, 2026
- Component: GitHub, Graphviz
- Severity: Low
- Status: Resolved

**Expected Result:**

The architecture diagram should render correctly
within the GitHub documentation.

**Actual Result:**

GitHub returned an invalid image source error.

**Corrective Action:**

Replaced the invalid file with a valid SVG export
and synchronized the Graphviz source documentation.

**Verification:**

Confirmed successful rendering within
architecture.md.

---

## DEF-004: Gmail Integration Precondition Error

- Date identified: December 17, 2026
- Component: Gmail, Make
- Severity: High
- Status: Original workflow requires final retest

**Expected Result:**

The Gmail monitoring workflow should retrieve
qualifying incoming messages without errors.

**Actual Result:**

The Gmail module returned:

400 - Precondition check failed

**Investigation:**

Reviewed connection status, mailbox configuration,
trigger conditions, and workflow execution history.

**Verification:**

Subsequent Gmail checks completed successfully.

A separate controlled received-email test on
December 19 confirmed successful Gmail ingestion,
Airtable record creation, sender and subject mapping,
and test-label removal.

The original cause of the December 17 error was
not conclusively established. Final end-to-end
retesting of the original workflow remains pending.

---

## DEF-005: Invalid Deposit Confirmation

- Date: December 19, 2026
- Component: Catering dashboard
- Severity: High
- Status: Resolved in offline QA environment

**Expected Result:**

Only valid deposit confirmation values should
permit progression through the booking workflow.

**Actual Result:**

Invalid text values could bypass confirmation
logic in the original dashboard.

**Corrective Action:**

Implemented stricter validation of confirmation
values in the corrected QA copy.

**Verification:**

Automated negative testing confirmed that
invalid text values were rejected.

Regression test result: PASS

---

## DEF-006: Payment and Access Validation

- Date: December 19, 2026
- Component: Client onboarding and handoff
- Severity: High
- Status: Resolved in offline QA environment

**Expected Result:**

Client handoff should require verified payment,
agreement, access approval, and completed tasks.

**Actual Result:**

Invalid text-based status values could bypass
some validation conditions.

**Corrective Action:**

Strengthened validation requirements for
payment, agreement, access, and task completion
in the corrected QA copy.

**Verification:**

Automated tests confirmed rejection of invalid
payment, agreement, and access values,
as well as incomplete handoff requirements.

Regression test result: PASS

---

## DEF-007: Missing Deadline Handling

- Date: December 19, 2026
- Component: Catering workflow and action queue
- Severity: Medium
- Status: Resolved in offline QA environment

**Expected Result:**

Records with missing deposit or follow-up
deadlines should be flagged for staff review.

**Actual Result:**

Some missing deadlines were not identified
in the original dashboard.

**Corrective Action:**

Updated business logic to flag incomplete
deadline information.

**Verification:**

Automated regression tests confirmed that
missing deposit and follow-up deadlines
were identified for immediate review.

Regression test result: PASS

---

## DEF-008: Financial Display Precision

- Date: December 19, 2026
- Component: Airtable reporting
- Severity: Medium
- Status: Resolved

**Expected Result:**

Booking values and outstanding balances should
display currency with two decimal places.

**Actual Result:**

Calculated financial fields displayed rounded
whole-dollar values.

**Corrective Action:**

Updated currency field formatting to display
two decimal places.

**Verification:**

Validated 18 fictional test records in an
isolated Airtable copy.

All 18 records matched expected statuses
and financial amounts.

Regression test result: PASS

---

## Additional Technical Findings

### Webhook Response Sequencing

A webhook workflow was observed returning
a response before completing Airtable record
creation.

Further testing is required to confirm that
a successful response cannot conceal a
failed database write.

Status: Investigation and verification pending.

### Follow-Up Notifications

Follow-up notifications were implemented and
tested, then intentionally paused to conserve
automation credits.

This is an operational decision, not an
unresolved software defect.

---

## Regression Testing Results

| Test Activity | Result |
|---|---|
| Original offline baseline tests | 24 passed |
| Corrected offline regression suite | 44 passed |
| Airtable data and financial validation | 18 of 18 matched |
| Controlled received-email integration | Passed |
| Duplicate event replay | Passed |
| Invalid input validation | Passed in QA |
| Booking and cancellation logic | Passed in QA |

The baseline and corrected regression suites
contain overlapping test coverage.

Testing was performed using controlled test
accounts, fictional records, and isolated
QA environments where applicable.

Offline testing does not establish production
deployment or production reliability.

## Technical Skills Demonstrated

- Defect identification and documentation
- Functional testing
- Systems integration testing
- Negative testing
- Regression testing
- JavaScript automated testing
- API and webhook troubleshooting
- Business logic validation
- CRM data validation
- Financial data accuracy testing
- Software configuration management
- Technical documentation

## Related Documentation

- [System Architecture](architecture.md)
- [QA Test Cases and Execution Results](test-cases.md)
