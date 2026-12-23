# Virtual Tab — Defect Reports and Resolutions

## Overview

This document records defects identified, investigated, and addressed during the development and testing of Virtual Tab, a CRM and workflow automation solution.

Testing included functional testing, systems integration testing, API troubleshooting, data validation, and regression verification.

Historical defect dates and execution results are preserved from Make notifications, execution history, and controlled testing.

Defect identifiers and severity classifications were assigned retrospectively for portfolio documentation.

## Defect Summary

| ID | Defect | Severity | Status |
|---|---|---|---|
| DEF-001 | Gmail reply routing | High | Resolved through controlled testing |
| DEF-002 | Instagram webhook event filtering | High | Resolved through controlled testing |
| DEF-003 | Architecture diagram rendering | Low | Resolved |
| DEF-004 | Gmail integration precondition error | High | Recovery verified |
| DEF-009 | Webhook response scheduling | Medium | Successful subsequent executions |
| DEF-010 | Webhook 404 error | High | Recovery verified |
| DEF-011 | Missing Gmail Thread ID | High | Resolved through functional testing |
| DEF-012 | Airtable OAuth connection failure | High | Recovery verified |

---

## DEF-001: Gmail Reply Routing

- Verification date: December 11, 2026
- Components: Gmail, Make, Airtable
- Severity: High
- Status: Resolved through controlled testing

**Expected Result:**

Email replies initiated through Airtable should reach the intended recipient and original email conversation.

**Actual Result:**

The recipient routing configuration was restricted to a previous test email address.

**Corrective Action:**

Updated recipient routing configuration and validated email conversation information.

**Verification:**

Confirmed delivery to the intended test inbox, updated the last email reply timestamp, and verified that the send-reply checkbox cleared.

---

## DEF-002: Instagram Webhook Event Filtering

- Date: December 1, 2026
- Components: Instagram, ManyChat, Make
- Severity: High
- Status: Resolved through controlled testing

**Expected Result:**

Incoming customer messages should reach the CRM without incorrectly processing outbound events.

**Actual Result:**

Webhook filtering required correction to distinguish incoming and outgoing messages.

**Corrective Action:**

Updated webhook filtering conditions using recipient and receiving-account identifiers.

**Verification:**

Controlled testing confirmed that outbound events were rejected and an incoming event created one CRM record.

---

## DEF-003: Architecture Diagram Rendering

- Date: December 23, 2026
- Components: GitHub, Graphviz
- Severity: Low
- Status: Resolved

**Expected Result:**

The architecture diagram should render correctly within the project documentation.

**Actual Result:**

GitHub returned an invalid image source error.

**Corrective Action:**

Replaced the invalid file with a valid SVG export and synchronized the Graphviz source documentation.

**Verification:**

Confirmed successful rendering within architecture.md.

---

## DEF-004: Gmail Integration Precondition Error

- Date identified: December 17, 2026
- Components: Gmail, Make
- Severity: High
- Status: Functional recovery verified

**Expected Result:**

The Gmail monitoring workflow should retrieve qualifying incoming messages without errors.

**Actual Result:**

Make reported the following error:

`[400] Precondition check failed.`

**Investigation:**

Reviewed connection status, mailbox configuration, trigger conditions, and workflow execution history.

**Verification:**

Successful functional testing confirmed that the Gmail reply workflow completed the Airtable record search, Gmail reply, and Airtable record update.

Subsequent controlled testing on December 11, 2026, confirmed successful email reply functionality. Intentional workflow safeguards were implemented to prevent incomplete or unauthorized email responses.

**Root Cause:**

The original precondition failure was not conclusively isolated.

---

## DEF-009: Webhook Response Scheduling

- Date identified: November 25, 2026
- Components: Make, Webhooks
- Severity: Medium
- Status: Successful subsequent executions

**Expected Result:**

Incoming webhook requests should be processed immediately and receive an appropriate response.

**Actual Result:**

Make reported:

`Response can't be processed when scenario is not executed immediately on data arrival.`

**Investigation:**

Identified an incompatibility between scenario scheduling and webhook response processing.

**Verification:**

December 1 execution history confirmed instant execution, successful webhook processing, webhook response completion, and Airtable record creation.

The exact configuration change was not independently established from the available evidence.

---

## DEF-010: Webhook 404 Error

- Date identified: November 25, 2026
- Components: Make, Webhooks
- Severity: High
- Status: Functional recovery verified

**Expected Result:**

Webhook integration should successfully process incoming requests.

**Actual Result:**

Three separate error notifications reported:

`[404] NOT_FOUND`

**Investigation:**

Reviewed historical error notifications and subsequent workflow execution history.

**Verification:**

The same Integration Webhooks scenario recorded successful executions on December 1, December 2, and December 11.

December 1 execution details confirmed successful webhook processing, response completion, and Airtable record creation.

The original cause of the 404 failures was not conclusively established.

---

## DEF-011: Missing Gmail Thread ID

- Date identified: December 1, 2026
- Components: Gmail, Make, Airtable
- Severity: High
- Status: Resolved through functional testing

**Expected Result:**

The Gmail reply module should receive a valid Thread ID and reply to the intended email conversation.

**Actual Result:**

Make reported:

`Validation failed for 1 parameter(s).`

`Missing value of required parameter 'threadId'.`

**Investigation:**

Identified a missing mandatory parameter in the Gmail reply operation.

**Historical Execution Results:**

| December 1 Execution | Result |
|---|---|
| 1:35 AM | Failed |
| 1:37 AM | Passed |
| 1:38 AM | Failed |
| 1:39 AM | Failed |

**Verification:**

The successful execution completed Airtable record search, Gmail reply, and Airtable record update.

Additional failures occurred afterward. Subsequent controlled reply verification on December 11 demonstrated reply functionality, but permanent resolution of the original demo scenario was not independently confirmed.


**Additional Investigation — December 23, 2026:**

Configuration inspection confirmed that the Airtable search requires:

- Email as the inquiry source
- Explicit reply approval
- Non-empty reply content
- A populated Gmail Thread ID
- A designated demo email address

A downstream filter also requires an existing Airtable record ID before allowing Gmail reply execution.

Historical executions at 1:39:59 AM and 1:40:05 AM completed the Airtable search but did not pass the filter.

These filtered executions are consistent with protective workflow behavior and should not be classified as additional Gmail failures solely because no reply was sent.

**Revised Assessment:**

During functional and integration testing, the Gmail Thread ID was identified as a required data element for responding to existing customer email conversations.

The workflow was configured to require a populated Thread ID, approved reply content, and an eligible Airtable record before initiating an email response.

Successful execution records demonstrate Gmail reply functionality and subsequent Airtable record updates.

Additional configuration inspection confirmed intentional workflow safeguards designed to prevent incomplete or unintended email responses.


See [Security Controls and Workflow Safeguards](security-controls.md) for additional details.


---

## DEF-012: Airtable OAuth Connection Failure

- Date identified: December 19, 2026
- Components: Make, Airtable
- Severity: High
- Status: Functional recovery verified

**Expected Result:**

Make should verify the Airtable connection and initialize the integration workflow.

**Actual Result:**

The workflow failed to initialize because Airtable OAuth connection verification reported that the service was temporarily unavailable.

**Corrective Activity:**

Consolidated Make and Airtable account access under a dedicated business email account.

**Verification:**

On December 23, the original Gmail intake scenario successfully completed message retrieval and Airtable record creation.

The specific cause of the temporary service failure was not conclusively established.

---

## Additional Technical Findings

### Webhook Response Sequencing

Further testing is required to determine whether a successful webhook response could conceal a failed database write.

### Follow-Up Notifications

Follow-up notifications were implemented and tested, then intentionally paused to conserve automation credits.

This is an operational decision, not an unresolved software defect.

## Testing Scope

Testing was conducted using controlled test accounts and demonstration records.

Successful controlled testing does not establish production reliability.

Catering Dashboard-specific defects and automated business logic testing are documented separately from Virtual Tab.

## Technical Skills Demonstrated

- Defect identification and documentation
- Functional testing
- Systems integration testing
- API and webhook troubleshooting
- Required parameter validation
- OAuth connection troubleshooting
- Regression verification
- CRM data validation
- Historical execution analysis
- Technical documentation

## Related Documentation

## Related Documentation

- [System Architecture](architecture.md)
- [QA Test Cases and Execution Results](test-cases.md)
