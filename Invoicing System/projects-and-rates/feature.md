# Feature: Projects, Roles, and Rates

**System** Invoicing System<br>
**Feature ID** 3<br>
**Branch** `Invoicing-System`<br>
**Status** Ready<br>
**Created** 2026-11-26<br>
**Input** Connect employees, budgets, and customer billing rates to projects.<br>
**Depends on** [Feature 1](../employee-accounts/feature.md), [Feature 2](../billing-setup/feature.md)

## User Stories

### US-3.1 Set up project roles and assignments

As a project manager, I want to set up project roles and assign workers so their time goes to the right project.

**Priority** P1<br>
**Independent test** Assign one employee to two projects that use different rates for the same role.<br>
**Acceptance scenarios** See [US-3.1 under Gherkin AC](#us-31-set-up-project-roles-and-assignments-1).

### US-3.2 Check the project budget

As a project manager, I want to compare approved charges with the project budget so I can spot overruns.

**Priority** P1<br>
**Independent test** Open a project budget that is $100 over its limit.<br>
**Acceptance scenarios** See [US-3.2 under Gherkin AC](#us-32-check-the-project-budget-1).

## Functional Requirements

- **FR-001** The system MUST track project name, customer, sponsor contact, manager, start date, estimated end date, budget, and Pending, Active, or Closed status.
- **FR-002** The system MUST let project managers create named work roles with standard hourly rates and use those roles on their own projects.
- **FR-003** The system MUST allow a project-specific rate for a work role. The standard rate is the starting value.
- **FR-004** The system MUST allow an employee to be assigned to roles on multiple projects.
- **FR-005** The system MUST show the budget, approved labor charges, and the difference. Approved labor charges use the hourly rate saved at time approval.

## Assumptions

- The owner assigns each project to one project manager. The first budget view covers approved labor only.

## Edge Cases

- An estimated end date before the start date or a negative budget or rate is rejected.
- A repeated assignment to the same project role is rejected.
- If approved labor exceeds the budget, show the amount over budget.

## Success Criteria

- **SC-001** The same employee can be assigned to two projects with different rates for the same work role.
- **SC-002** A $1,000 budget and $1,100 in approved labor show $100 over budget.

## Key Entities

- Project: customer work with a schedule and budget.
- Role: type of work, such as Programmer.
- Project Role: work role and rate for a project.
- Project Role Assignment: links an employee to a project role.

## Initial Data Model

- Project `(id, customerId, managerId, name, sponsorName, sponsorContact, startDate, estimatedEndDate, budget, status)`
- Role `(id, name, standardRate)`
- ProjectRole `(id, projectId, roleId, rate)`
- ProjectRoleAssignment `(id, projectRoleId, employeeId)`

## Gherkin AC

### US-3.1 Set up project roles and assignments

#### Scenario: Assign across projects

- **Given** two projects use Programmer with hourly rates of $100 and $125
- **When** a manager assigns the same employee to both projects they manage
- **Then** the employee has two assignments and each project keeps its own rate

### US-3.2 Check the project budget

#### Scenario: Spot a budget overrun

- **Given** a managed project has a $1,000 budget and $1,100 in approved labor
- **When** the manager opens its budget view
- **Then** the screen shows $100 over budget

## Data Ownership

- The owner manages all projects and assigns project managers. Managers maintain the details of their own projects and can create work roles. Employees can see their own assignments. Accounting reads project details for billing.

## API Requirements

These are application operations. Protected operations require sign-in and use the access rules above.

- `saveProject(details)` creates a project for the owner or updates an authorized project. `saveRole(name, standardRate)` returns the role.
- `saveProjectRole(projectId, roleId, rate)` and `assignEmployee(projectRoleId, employeeId)` return the saved record or a validation or access error.
- `getProjectBudget(projectId)` returns budget, approved labor charges, and remaining amount.

## Screen Requirements

- Project form with customer, sponsor, manager, dates, budget, and status.
- Project Roles and Assignments shows standard rates, project rates, and assigned workers. Project Summary shows the budget comparison.

## Definition of Done

- [ ] All functional requirements and success criteria are met.
- [ ] Each Gherkin scenario has a passing test.
- [ ] Verify a worker can be assigned to two projects and that the budget view uses approved hours at their saved rates.

## Out of Scope

- Project scheduling tools, expense budgets, and salary tracking.
