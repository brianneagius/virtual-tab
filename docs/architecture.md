# Virtual Tab — System Architecture

## System Overview

Virtual Tab connects customer communication platforms
to a centralized CRM using APIs, webhooks, and workflow
automation.

## Architecture Diagram

![Virtual Tab System Architecture](architecture.svg)

[View Graphviz DOT Source Code](architecture.dot)

## Component Responsibilities

| Component | Function |
|---|---|
| Instagram | Customer inquiry intake |
| ManyChat | Messaging automation |
| Make | Workflow automation and system integration |
| Airtable | CRM and opportunity management |
| Gmail | Email intake and reply integration |
| Webhooks | Event-driven data transmission |

## System Workflow

1. Customer inquiries originate from Instagram or Gmail.
2. ManyChat processes Instagram messages.
3. Make receives and processes inquiry data.
4. Customer information is mapped to Airtable.
5. Inquiries are categorized and assigned next actions.
6. Opportunities requiring responses are identified.
7. Follow-up automation generates notifications when enabled.

## Implementation Status

| Feature | Status |
|---|---|
| Instagram integration | Implemented and tested |
| Gmail integration | Implemented and tested |
| Webhook routing | Implemented and tested |
| CRM data mapping | Implemented and tested |
| Inquiry classification | Implemented and tested |
| Next Action automation | Implemented and tested |
| Gmail reply integration | Implemented and tested |
| Automated follow-up notifications | Implemented, tested, temporarily paused |

## Operational Considerations

Follow-up notifications were intentionally disabled
to conserve automation credits.

Integration functionality was verified using controlled
test accounts and demonstration records.

## Quality Assurance

[View QA Test Cases and Execution Results](test-cases.md)
