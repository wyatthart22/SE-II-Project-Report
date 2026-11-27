# Feature: Biweekly Invoices

**System** Invoicing System<br>
**Feature ID** 6<br>
**Branch** `Invoicing-System`<br>
**Status** Ready<br>
**Created** 2026-11-26<br>
**Input** Generate a project invoice from approved services and billable expenses every two weeks.<br>
**Depends on** [Feature 2](../billing-setup/feature.md), [Feature 3](../projects-and-rates/feature.md), [Feature 5](../time-review/feature.md)

## User Stories

### US-6.1 Generate a project invoice

As an accounting clerk, I want to generate a project invoice from approved time and expenses so I do not have to rebuild it from a spreadsheet.

**Priority** P1<br>
**Independent test** Generate an invoice for 60 hours at $100 per hour and add a $50 expense.<br>
**Acceptance scenarios** See [US-6.1 under Gherkin AC](#us-61-generate-a-project-invoice-1).

### US-6.2 Approve and issue an invoice

As an accounting clerk, I want to review and issue the invoice so the customer can see the charges and payment instructions.

**Priority** P1<br>
**Independent test** Issue an Approved invoice and verify its status and due date.<br>
**Acceptance scenarios** See [US-6.2 under Gherkin AC](#us-62-approve-and-issue-an-invoice-1).

## Functional Requirements

- **FR-001** The system MUST let accounting select a project, a two-week billing period, and an invoice date. The invoice MUST have a unique number and a due date calculated from the customer's 15- or 30-day term.
- **FR-002** The invoice MUST show the customer name and address, project name and sponsor, billing period, invoice number and date, term, due date, and company instructions for check and wire payments.
- **FR-003** Service rows MUST show work date, role, description, hours, saved hourly rate, and total. Only approved, previously unbilled time for the selected project and period is eligible.
- **FR-004** The clerk MUST be able to add expense rows with date within the billing period, description, and amount to a Pending invoice. Display service subtotal, expense subtotal, and total due. Round each service line to cents before summing.
- **FR-005** Invoices MUST start as Pending, move to Approved on review, and move to Invoiced when issued. The system MUST prevent a time entry from being used on two invoices and keep approved and issued invoice details read-only.
- **FR-006** Accounting MUST be able to refresh eligible service lines while the invoice is Pending. The refresh keeps saved expense lines.

## Assumptions

- For the first version, one invoice covers one project and one 14-day period. Accounting enters expenses directly and handles invoice delivery outside the system. The owner has the same billing actions.
- Approved but unbilled time from an already issued period is flagged for accounting follow-up. Handling that adjustment is out of scope.

## Edge Cases

- If no charges exist, allow a Pending invoice for expense entry, but block approval until it has at least one charge.
- A duplicate project and period opens the existing invoice instead of creating a second one.
- Expense dates outside the period or nonpositive amounts are rejected. Missing billing terms or payment instructions block generation with a clear message.

## Success Criteria

- **SC-001** Approved service lines totaling 60 hours at $100 per hour plus a $50 expense produce a $6,050 invoice.
- **SC-002** An invoice dated December 1 with a 15-day term is due December 16. With a 30-day term it is due December 31. Reopening an issued invoice shows the same amounts and billing details.

## Key Entities

- Invoice: bill for a customer project and period.
- Invoice Line Item: a service charge or expense.

## Initial Data Model

- Invoice `(id, number, customerId, projectId, periodStart, periodEnd, invoiceDate, termDays, dueDate, status, billingDetails, total)`
- InvoiceLineItem `(id, invoiceId, type, date, roleName, description, quantity, rate, total, projectTimeId)`
- Service quantity is hours. Expense quantity is one and its rate is the expense amount. Only service lines link to Project Time. Billing details are copied onto the invoice at creation.

## Gherkin AC

### US-6.1 Generate a project invoice

#### Scenario: Generate and total an invoice

- **Given** an accounting clerk has 60 approved hours at $100 per hour in one project period
- **When** they generate the invoice and add a $50 expense
- **Then** the invoice shows $6,000 in services, $50 in expenses, and $6,050 due

#### Scenario: Prevent double billing

- **Given** an approved time entry is already attached to an invoice
- **When** accounting generates an overlapping invoice
- **Then** the time entry is excluded from the new invoice

### US-6.2 Approve and issue an invoice

#### Scenario: Issue an approved invoice

- **Given** an invoice with charges is Approved and uses a 15-day term from December 1
- **When** accounting issues it
- **Then** its status becomes Invoiced and the due date is December 16

## Data Ownership

- Accounting and the owner generate, review, and issue invoices. Time records remain owned by the time features. Invoice records preserve their own billing details and charges.

## API Requirements

These are application operations. Protected operations require sign-in and use the access rules above.

- `generateInvoice(projectId, periodStart, invoiceDate)` returns a Pending invoice or the existing record. `refreshInvoice(invoiceId)` adds newly approved eligible time to a Pending invoice.
- `saveExpense(invoiceId, date, description, amount)` returns the revised Pending invoice. `approveInvoice(invoiceId)` and `issueInvoice(invoiceId)` return the new status or a clear error.
- `listInvoices(projectId)` returns invoice summaries and flags earlier unbilled approved time. `getInvoice(invoiceId)` returns the full bill for authorized users.

## Screen Requirements

- Invoice List shows project, number, period, status, and total. Generate Invoice selects project, period, and invoice date.
- Invoice Detail shows the billing header, payment instructions, services, expenses, total due, and the actions available for its current status. A Pending invoice also has a Refresh Services action.

## Definition of Done

- [ ] All functional requirements and success criteria are met.
- [ ] Each Gherkin scenario has a passing test.
- [ ] Verify the two-week selection, totals, both due date terms, one-time billing, and the Pending to Approved to Invoiced workflow.

## Out of Scope

- Automatic email delivery, taking payments, taxes, credits, and adjustments to issued invoices.
