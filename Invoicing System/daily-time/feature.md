# Feature: Daily Time Entry and Reminders

**System** Invoicing System<br>
**Feature ID** 4<br>
**Branch** `Invoicing-System`<br>
**Status** Ready<br>
**Created** 2026-11-26<br>
**Input** Replace the shared spreadsheet with a simple weekly time screen.<br>
**Depends on** [Feature 1](../employee-accounts/feature.md), [Feature 3](../projects-and-rates/feature.md)

## User Stories

### US-4.1 Record billable time

As an employee, I want to record my billable time each day so it can be used for invoicing.

**Priority** P1<br>
**Independent test** Save 2.5 hours for an assigned project and reopen the weekly time screen.<br>
**Acceptance scenarios** See [US-4.1 under Gherkin AC](#us-41-record-billable-time-1).

### US-4.2 Respond to missing-time prompts

As an employee, I want a prompt for missing days so I can fill them in before review.

**Priority** P1<br>
**Independent test** Mark an unlogged weekday as having no billable work.<br>
**Acceptance scenarios** See [US-4.2 under Gherkin AC](#us-42-respond-to-missing-time-prompts-1).

## Functional Requirements

- **FR-001** The system MUST let employees log billable time against their assigned active projects and work roles.
- **FR-002** An entry MUST include the work date, hours, and a short description of the work done.
- **FR-003** The system MUST let employees edit Entered rows and show a reminder for past weekdays in the selected week that have neither time nor a recorded no-billable-work day.
- **FR-004** The time screen MUST show 10 rows initially and allow more rows as needed.

## Assumptions

- The regular workweek is Monday through Friday. Reminders appear in the app. Employees can mark a day with no billable work to clear its reminder.

## Edge Cases

- Blank description, future date, or hours at or below zero: show a field error.
- A day with multiple projects can have more than one time entry. Total hours for a person cannot exceed 24 on one date.
- Approved and Denied rows are read-only. Adding valid time clears any no-billable-work marker for that date.

## Success Criteria

- **SC-001** An employee can save time for two projects on the same day and see both rows on reopening the week.
- **SC-002** An unlogged past weekday is flagged and the flag clears after saving time or recording no billable work.

## Key Entities

- Project Time: hours and work description for a day.
- No Billable Work Day: employee's acknowledgement that a date had no billable work.

## Initial Data Model

- ProjectTime `(id, projectId, employeeId, projectRoleAssignmentId, workDate, hours, description, status, approvedRate)`
- NoBillableWorkDay `(employeeId, workDate)` with one marker per employee and date.

## Gherkin AC

### US-4.1 Record billable time

#### Scenario: Record daily hours

- **Given** an employee has an active project assignment
- **When** they save 2.5 hours and a work description for today
- **Then** the row appears as Entered on their weekly screen

### US-4.2 Respond to missing-time prompts

#### Scenario: Clear a missing-time prompt

- **Given** Monday has passed and an employee has no entry for it
- **When** they mark Monday as having no billable work
- **Then** the reminder for Monday clears

## Data Ownership

- Employees enter and edit their own Entered rows. Project managers review rows for their own projects. The owner has full access subject to the review rules.

## API Requirements

These are application operations. Protected operations require sign-in and use the access rules above.

- `getMyWeek(weekStart)` returns the signed-in employee's rows and missing weekdays.
- `saveTime(entry)` saves an authorized Entered row or reports invalid inputs or a locked row. `markNoBillableWork(workDate)` saves a no-work marker for an eligible date.

## Screen Requirements

- My Time shows the selected week, missing-day prompts, project and role selectors, date, hours, description, status, and Save. Approved and Denied entries display as read-only.

## Definition of Done

- [ ] All functional requirements and success criteria are met.
- [ ] Each Gherkin scenario has a passing test.
- [ ] Verify multi-project entries, weekday prompts, invalid hours, and read-only reviewed rows.

## Out of Scope

- Live timers, payroll timesheets, and email reminders.
