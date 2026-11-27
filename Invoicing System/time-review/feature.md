# Feature: Time Review and Approval

**System** Invoicing System<br>
**Feature ID** 5<br>
**Branch** `Invoicing-System`<br>
**Status** Ready<br>
**Created** 2026-11-26<br>
**Input** Check billable hours before they reach an invoice.<br>
**Depends on** [Feature 3](../projects-and-rates/feature.md), [Feature 4](../daily-time/feature.md)

## User Stories

### US-5.1 Review project time

As a project manager, I want to approve or deny hours for my projects so invoices use checked entries.

**Priority** P1<br>
**Independent test** Approve an Entered row at $100 per hour and check the saved rate.<br>
**Acceptance scenarios** See [US-5.1 under Gherkin AC](#us-51-review-project-time-1).

### US-5.2 See the review result

As an employee, I want to see the review result so I know whether my time can be billed.

**Priority** P1<br>
**Independent test** Deny a row and check that the employee can see the reason.<br>
**Acceptance scenarios** See [US-5.2 under Gherkin AC](#us-52-see-the-review-result-1).

## Functional Requirements

- **FR-001** The system MUST list Entered time for the project and date range selected by its manager or the owner.
- **FR-002** The reviewer MUST be able to mark an Entered row Approved or Denied. A denial requires a reason.
- **FR-003** The system MUST make reviewed rows read-only and save the current project role rate when approving an entry.
- **FR-004** Only Approved time can be included in billing and the approved labor budget total.

## Assumptions

- Managers review time before billing. If a denied entry needs correction, the employee enters a new row. Denied hours do not count toward the daily limit for replacement entries.

## Edge Cases

- No Entered rows: show an empty result.
- A row that was already reviewed cannot be reviewed again.
- A manager outside the project is denied access.

## Success Criteria

- **SC-001** Approved hours become available for invoices at the saved rate. Denied hours stay out of invoices.
- **SC-002** An employee can see the Denied status and reason next to their row.

## Key Entities

- Project Time: record reviewed by the manager.
- Review Decision: approval or denial saved with the time record.

## Initial Data Model

- ProjectTime adds `(reviewedByEmployeeId, reviewedAt, denialReason)` to the daily time fields. Status values are Entered, Approved, and Denied.

## Gherkin AC

### US-5.1 Review project time

#### Scenario: Approve a time entry

- **Given** an Entered row belongs to a project the manager manages
- **When** the manager approves the row at a $100 hourly rate
- **Then** the row is Approved, read-only, and eligible for billing at $100 per hour

### US-5.2 See the review result

#### Scenario: Deny a time entry

- **Given** an eligible row is ready to review
- **When** the manager denies it with the reason "Wrong project"
- **Then** the employee sees the reason and the denied time is excluded from billing

## Data Ownership

- The project manager or owner records decisions. Employees read decisions on their own entries. Accounting reads approved time when preparing invoices.

## API Requirements

These are application operations. Protected operations require sign-in and use the access rules above.

- `listTimeForReview(projectId, startDate, endDate)` returns Entered rows for a managed project.
- `reviewTime(entryId, decision, reason)` returns the updated row or explains why the action is invalid or unauthorized.

## Screen Requirements

- Time Review has project and date filters and shows employee, role, date, hours, and description. It provides Approve and Deny actions and a reason field for denial.

## Definition of Done

- [ ] All functional requirements and success criteria are met.
- [ ] Each Gherkin scenario has a passing test.
- [ ] Verify approval, denial, rate capture, locked rows, and access to a second manager's project.

## Out of Scope

- Multi-step approval and reopening reviewed entries.
