# Feature: Employee Accounts and Access

**System** Invoicing System<br>
**Feature ID** 1<br>
**Branch** `Invoicing-System`<br>
**Status** Ready<br>
**Created** 2026-11-26<br>
**Input** Give each employee their own login and profile.

## User Stories

### US-1.1 Sign in and maintain a profile

As an employee, I want to sign in and update my profile so my information stays current.

**Priority** P1<br>
**Independent test** Sign in with an active account and save an updated email.<br>
**Acceptance scenarios** See [US-1.1 under Gherkin AC](#us-11-sign-in-and-maintain-a-profile-1).

### US-1.2 Manage account access

As the owner, I want to manage employee access so each person can do their job.

**Priority** P1<br>
**Independent test** Try changing access levels while signed in as a regular employee.<br>
**Acceptance scenarios** See [US-1.2 under Gherkin AC](#us-12-manage-account-access-1).

## Functional Requirements

- **FR-001** The system MUST give each employee a unique username and password and let them sign in and out.
- **FR-002** Employees MUST be able to view and edit their own name, job title, and email.
- **FR-003** The owner MUST be able to create accounts, set their access levels, and mark accounts active or inactive.
- **FR-004** The system MUST grant the owner full access, project managers access to the projects they manage, and accounting clerks access to billing. Employees can use their own profiles and assigned project time.
- **FR-005** The system MUST store passwords as hashes and keep those hashes out of account results.

## Assumptions

- The owner starts with an active account. Project roles such as Programmer are separate from access levels.

## Edge Cases

- Duplicate username: show an error and keep the existing account.
- Wrong password or inactive account: show a sign-in error.
- Employee attempts to change their access level: reject the change.

## Success Criteria

- **SC-001** An active employee can sign in, update their email, and see the saved email after signing in again.
- **SC-002** An inactive account cannot sign in, and an employee cannot edit another employee's profile.

## Key Entities

- Employee: staff profile.
- Account: sign-in details and access level.

## Initial Data Model

- Employee `(id, name, jobTitle, email, status)`
- Account `(id, employeeId, username, passwordHash, accessLevel)`
- Each employee has one account.

## Gherkin AC

### US-1.1 Sign in and maintain a profile

#### Scenario: Sign in and save a profile

- **Given** an active employee has an account
- **When** they sign in and save a new email address
- **Then** their profile shows the new email address

### US-1.2 Manage account access

#### Scenario: Reject an inactive account

- **Given** an employee account is inactive
- **When** the employee tries to sign in
- **Then** access is denied

#### Scenario: Protect access settings

- **Given** a regular employee is signed in
- **When** they try to change their own access level
- **Then** the system rejects the change

## Data Ownership

- Employees maintain their own profile. The owner manages employee records and account access.

## API Requirements

These are application operations. Protected operations require sign-in and use the access rules above.

- `signIn(username, password)` returns the signed-in employee and access level or a sign-in error. `signOut()` ends access.
- `saveMyProfile(name, jobTitle, email)` returns the saved profile. `saveEmployeeAccount(employee, account)` is owner-only and returns the public account details or a validation error.

## Screen Requirements

- Sign-in screen with username, password, and error feedback.
- My Profile with editable name, job title, and email. Employee Accounts for the owner with role and status controls.

## Definition of Done

- [ ] All functional requirements and success criteria are met.
- [ ] Each Gherkin scenario has a passing test.
- [ ] Verify sign-in, profile changes, inactive access, and role restrictions with sample accounts.

## Out of Scope

- Public registration and payroll.
