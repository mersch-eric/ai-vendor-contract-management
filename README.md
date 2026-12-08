# AI-Powered Vendor Contract Management

### Automated Contract Analysis, Renewal Tracking, and Expiry Alerts

**An n8n workflow integrating Anthropic Claude, Google Drive, Google Sheets, and Slack.**

## Executive Summary

Vendor contract management presents a recurring financial and operational challenge. Organizations must track contract expiration dates, automatic renewal clauses, cancellation notice periods, and financial commitments across hundreds of agreements.

Missed termination deadlines can result in unwanted renewals, unnecessary expenditures, and reduced negotiating leverage.

This project demonstrates how artificial intelligence and workflow automation can help finance teams improve contract visibility, reduce administrative effort, and identify financial obligations requiring attention.

## Business Objectives

The workflow is designed to:

- Automatically identify new and modified vendor contracts.
- Extract relevant contractual and financial terms using AI.
- Maintain a centralized, structured contract register.
- Calculate renewal dates and termination-notice deadlines.
- Identify contracts requiring action within a configurable alert window.
- Flag uncertain contract interpretations for human review.

## Technology Stack

| Component | Function |
|---|---|
| n8n | Workflow orchestration and scheduling |
| Anthropic Claude | AI-powered contract analysis |
| Google Drive | Vendor contract repository |
| Google Sheets | Centralized contract tracking |
| Slack / Gmail | Notification integrations |

## Workflow Architecture

### 1. Contract Discovery

A scheduled n8n workflow checks a designated Google Drive folder for new or modified contracts.

Previously processed documents are compared against their stored versions to reduce unnecessary reprocessing.

Supported document formats include PDF and Google Docs.

### 2. AI Contract Analysis

Anthropic Claude analyzes contract documents and extracts structured information, including:

- Vendor name and contract type
- Effective date and contractual term
- Contract expiration date
- Automatic renewal provisions
- Renewal term length
- Required termination notice period
- Contract value and payment terms
- Termination-for-convenience provisions
- Internal contract owner

The extraction process also records supporting contract language and an estimated confidence score.

### 3. Contract Register

Extracted data is written to a Google Sheets contract register.

Each contract is associated with its source document, enabling finance personnel to locate the underlying agreement.

Contracts requiring additional review are flagged.

### 4. Renewal and Expiry Monitoring

A separate daily workflow evaluates contract deadlines.

It calculates current term-end dates, considers automatic renewals, and identifies upcoming notice deadlines.

The configured alert window is **45 days**, allowing finance teams to identify potential renewal decisions before contractual deadlines.

### 5. Exception Management

AI extraction is not treated as authoritative.

Contracts with extraction confidence below **80%**, missing critical dates, or invalid date formats are flagged for review.

Human verification remains necessary for consequential contractual decisions.

## Financial and Operational Applications

This project illustrates several opportunities for finance organizations:

**Expense management:** Identify approaching renewals and evaluate whether vendor subscriptions remain necessary.

**Working capital and forecasting:** Improve visibility into contractual financial commitments.

**Operational risk management:** Reduce reliance on manual calendar tracking for termination deadlines.

**Process automation:** Reduce repetitive contract administration and improve access to structured information.

**Financial controls:** Establish a more systematic process for reviewing contractual obligations.

## Configuration and Deployment

The published workflow is intended as a configurable demonstration rather than a ready-to-run production application.

To deploy it:

1. Import the sanitized workflow JSON into n8n.
2. Configure Google Drive and Google Sheets credentials.
3. Supply the relevant contract folder ID and tracking spreadsheet ID.
4. Configure Anthropic API authentication and select an available supported model.
5. Configure notification credentials and destinations.
6. Validate contract extraction, renewal calculations, and notification behavior using test agreements.
7. Activate the workflow only after successful testing.

## Current Status and Limitations

The source workflow was exported in an inactive state.

The Slack notification node is disabled, and the connected Gmail notification node contains a placeholder message.

Additional configuration and testing are required before the notification process can be considered operational.

The original configuration also requires verification that Google Drive receives a folder ID rather than a full folder URL.

No independent production accuracy, cost savings, or reliability measurements are claimed.

AI interpretation can be incorrect, particularly when contract language is ambiguous, amended, scanned, or incomplete. Contract owners should verify material terms against the underlying documents.

## Security and Data Governance

Vendor contracts may contain confidential commercial terms and personal information.

A production implementation should include appropriate access controls, credential management, retention policies, and review of third-party AI data handling.

The public GitHub version should contain only sanitized workflow configuration and synthetic examples.

## About This Project

Developed as an example of applying AI and automation to financial operations.

The project reflects a broader focus on using AI to improve financial controls, operating efficiency, decision-making, and enterprise resource management.

**Eric Mersch**

Technology CFO | SaaS Economics | AI Finance & Automation

[GitHub Profile](https://github.com/mersch-eric)

---

*This project is provided for demonstration and educational purposes. It is not a substitute for legal review or contractual compliance procedures.*
