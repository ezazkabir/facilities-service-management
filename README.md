# Facilities Service Management

**ServiceNow Scoped Application | Release 1.0.0**


**Portfolio case study:** [View the full FSM case study, screenshots and test evidence](https://ezazkabir.com/projects/facilities-service-management/index.html)
A custom ServiceNow application for managing facilities repair requests, automated prioritisation, technician assignment, service-level tracking and recurring-fault investigation.

Built in a ServiceNow Personal Developer Instance (PDI) to demonstrate practical application development, ITSM principles, platform administration, security, testing and release management.

## 1. Overview

Facilities Service Management provides a structured process for reporting, assessing, assigning and resolving facilities maintenance issues.

**Core workflow:**

Requester submits fault → Automated assessment → Priority calculation → Assignment routing → SLA tracking → Technician investigation → Resolution and closure

Potential duplicate requests are flagged for triage, while recurring faults can be investigated and linked to Problem records.

## 2. Key Features

| Capability | Implementation |
|---|---|
| Self-service requests | Record Producer with mandatory fields and dependent fault categories |
| Automated prioritisation | Impact and urgency calculations using server-side business logic |
| Emergency handling | Safety risks trigger emergency status and P1 priority |
| Assignment routing | Category-based Assignment Rules route repairs to specialist groups |
| SLA management | Priority-specific response and resolution SLAs |
| Duplicate detection | Identifies potentially duplicate repairs and routes them for triage |
| Recurring-fault detection | Identifies repeated faults within a 90-day window |
| Problem Management | Authorised agents can create or link related Problem records |
| Notifications | Request acknowledgement and closure notifications |
| Security | Role-based ACLs and assignment-group restrictions |
| Reporting | Facilities management dashboards and operational visualisations |
| Data administration | Import Sets and Transform Maps for reference data |

## 3. Technical Architecture

**Platform:** ServiceNow

**Application scope:** `x_1951923_facili_0`

**Primary table:** `x_1951923_facili_0_facilities_repair`

The Facilities Repair table extends the ServiceNow Task table.

### Main Components

- **Record Producer:** Captures facilities fault requests through self-service.
- **Business Rules:** Calculate assessment values, validate records and detect potential duplicates.
- **Script Includes:** Encapsulate reusable assessment and fault-correlation logic.
- **Assignment Rules:** Route repairs to Electrical, Plumbing, HVAC, General Facilities and Triage groups.
- **SLA Definitions:** Track response and resolution performance by priority.
- **Access Controls:** Restrict record and field access according to user roles and assignment-group membership.
- **UI Actions and Policies:** Support controlled Problem creation, duplicate handling and mandatory closure information.
- **Email Notifications:** Communicate request creation and closure.
- **Dashboards:** Provide visibility into operational workload and SLA performance.

### Design Decisions

**Automated priority:** Priority is calculated from assessment inputs rather than freely editable by users.

**Duplicate handling:** Potential duplicates require human review instead of automatic deletion or merging.

**Problem Management:** Recurring faults generate advisory information; Problem creation remains an agent decision.

**Security:** Server-side ACLs enforce access restrictions independently of form presentation.

## 4. Security Model

The application supports differentiated access for:

- **Requesters:** Submit and view their own requests without editing protected operational fields.
- **Technicians:** Access repairs assigned to groups of which they are members.
- **Managers:** Manage operational records and repair lifecycles.
- **Administrators:** Maintain application configuration and administrative controls.

Security testing included requester permissions, technician group restrictions, unauthorised record access and controlled access to Problem Management actions.

## 5. Testing and Quality Assurance

### Functional and Regression Testing

| Test area | Verified outcome |
|---|---|
| Priority calculation | 9/9 assessment scenarios passed |
| Emergency override | Safety risk correctly forces P1 priority |
| Priority recalculation | Assessment changes correctly recalculate priority |
| SLA reassignment | Previous priority SLAs cancel and matching SLAs attach |
| Direct closure | Response and resolution SLAs complete correctly |
| Closure validation | Missing resolution information prevents submission |
| Assignment routing | Electrical and Plumbing routing verified during functional testing |
| Requester notifications | Creation and closure emails generated |
| Duplicate detection | Positive and negative scenarios tested |
| Recurring-fault logic | Threshold and confirmed-duplicate exclusions tested |
| Security | Requester, technician and manager permissions tested |

### Automated Test Framework (ATF)

**Test:** `FSM - Repair Creation and Priority Validation`

Two automated steps:

1. **Record Insert:** Creates a Facilities Repair with predefined assessment inputs.
2. **Record Validation:** Verifies calculated Impact, Urgency, Priority and Emergency values.

**Execution result: PASSED — 2/2 steps successful.**

The test uses dynamic record references and automatic rollback, allowing it to be rerun after application changes or platform upgrades.

### Defect Resolution

Regression testing identified a Response SLA lifecycle issue when repairs were closed directly without entering Work in Progress.

The stop conditions were updated for P1–P5 Response SLAs to recognise closed states.

A subsequent direct-closure test confirmed that both response and resolution SLAs completed successfully.

## 6. Source Control and Release Management

**Application version:** 1.0.0

**Repository:** `ezazkabir/facilities-service-management`

**ServiceNow source-control branch:** `sn_instances/dev402502`

The application is integrated with GitHub for version control and change tracking.

A versioned application configuration package has also been produced using **Publish to Update Set**, supporting manual migration to a compatible ServiceNow instance.

Deployment requires appropriate target-instance dependencies, Update Set preview and commit.

**Important:** Update Sets are configuration deployment packages, not complete instance backups. Users, test records, reference data and certain dependencies may require separate handling.

## 7. Known Limitations

- Developed and tested in a Personal Developer Instance, not a production environment.
- No deployment to a separate production instance has been claimed.
- Email generation was verified; external email delivery was not part of the test scope.
- ATF covers a representative automated workflow, not every application function.
- Some configuration dependencies and supporting test data may require additional migration steps.

## 8. Skills Demonstrated

ServiceNow Application Development · ITSM · Business Rules · Script Includes · GlideRecord · ACLs · Assignment Rules · SLA Management · Record Producers · Problem Management · Import Sets · Transform Maps · Functional Testing · Regression Testing · ATF · Defect Resolution · GitHub Source Control · Update Sets · Release Governance

---

**Project status:** Release 1 functionality developed and regression-tested. Portfolio publication and final release evidence are being completed.
