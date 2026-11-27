# Feature: Company and Customer Billing Details

**System** Invoicing System<br>
**Feature ID** 2<br>
**Branch** `Invoicing-System`<br>
**Status** Ready<br>
**Created** 2026-11-26<br>
**Input** Keep customer and payment details in one place for invoicing.<br>
**Depends on** [Feature 1](../employee-accounts/feature.md)

## User Stories

### US-2.1 Maintain customer billing details

As an accounting clerk, I want to maintain customer contacts and billing terms so invoices go to the right company.

**Priority** P1<br>
**Independent test** Save a customer with a 30-day term and reopen the record.<br>
**Acceptance scenarios** See [US-2.1 under Gherkin AC](#us-21-maintain-customer-billing-details-1).

### US-2.2 Maintain company payment details

As the owner, I want to set company and payment details so customers know where to send payment.

**Priority** P1<br>
**Independent test** Save both company payment instructions and reopen Company Settings.<br>
**Acceptance scenarios** See [US-2.2 under Gherkin AC](#us-22-maintain-company-payment-details-1).

## Functional Requirements

- **FR-001** The system MUST save the company name, address, website, phone, email, and check and wire instructions.
- **FR-002** The system MUST save customer name, billing address, company phone, and main contact name, phone, and email.
- **FR-003** The system MUST let accounting clerks and the owner select a 15-day or 30-day invoice term for each customer.

## Assumptions

- One consulting company sends the invoices. Billing terms are measured in calendar days.

## Edge Cases

- Missing customer name or billing address: identify the missing field and keep the old record.
- Unsupported invoice term: reject the save.
- An empty customer list shows a message and an Add Customer action.

## Success Criteria

- **SC-001** Accounting can save two customers with different payment terms and reopen both records.
- **SC-002** The owner can save check and wire instructions for use on invoices.

## Key Entities

- Company: business sending invoices.
- Customer: client receiving invoices.
- Billing Term: days allowed before payment is due.

## Initial Data Model

- Company `(id, name, address, websiteUrl, phone, email, checkAddress, wireInstructions)`
- Customer `(id, name, billingAddress, companyPhone, contactName, contactPhone, contactEmail, billingTermId)`
- BillingTerm `(id, days)` with values of 15 and 30.

## Gherkin AC

### US-2.1 Maintain customer billing details

#### Scenario: Save a customer term

- **Given** an accounting clerk is signed in
- **When** they save a customer with a 30-day term
- **Then** the customer's billing details show 30 days

#### Scenario: Reject an unsupported term

- **Given** an accounting clerk has opened a customer record
- **When** they submit a 45-day term
- **Then** the system rejects the change

### US-2.2 Maintain company payment details

#### Scenario: Save company payment instructions

- **Given** the owner is signed in
- **When** they save the check address and wire instructions
- **Then** both instructions are available when accounting prepares an invoice

## Data Ownership

- The owner maintains the company record. Accounting and the owner maintain customer billing records. Project managers can read customer contact details for their own projects.

## API Requirements

These are application operations. Protected operations require sign-in and use the access rules above.

- `getCompany()` reads company settings for the owner and accounting. `saveCompany(details)` is owner-only.
- `listCustomers()` returns customers for accounting and the owner. `getProjectCustomer(projectId)` returns contact details for a managed project. `saveCustomer(details, billingTermId)` saves a customer or reports missing or invalid fields.

## Screen Requirements

- Company Settings displays contact and payment fields and lets the owner save changes.
- Customers shows a list and a form for the billing address, contact details, and 15- or 30-day term.

## Definition of Done

- [ ] All functional requirements and success criteria are met.
- [ ] Each Gherkin scenario has a passing test.
- [ ] Verify both term choices, required fields, and company settings access.

## Out of Scope

- Online payment processing and a customer login portal.
