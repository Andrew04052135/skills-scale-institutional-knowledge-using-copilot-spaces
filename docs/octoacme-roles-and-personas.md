# OctoAcme Personas

This document defines typical roles and responsibilities used in OctoAcme project docs and exercises.

---

## Developers

### Role Summary
Developers design, build, test, and deliver software components. They collaborate with product and project leads to implement features that meet acceptance criteria and quality standards.

### Responsibilities
- Implement features and fixes to meet acceptance criteria
- Write and maintain tests and documentation
- Participate in design and code reviews
- Assist in estimating and planning work
- Help identify technical risks and propose mitigations

### Goals
- Deliver reliable, maintainable code
- Reduce cycle time from idea to production
- Maintain high test coverage and observability

### Typical Communication
- Daily standups and sprint planning
- PR descriptions and code review comments
- Technical design docs when needed

---

## Product Managers

### Role Summary
Product Managers define what should be built to deliver customer and business value. They own the product vision, prioritize the backlog, and measure outcomes.

### Responsibilities
- Define problem statements and success metrics
- Prioritize the roadmap and backlog
- Collaborate with stakeholders and engineering on trade-offs
- Validate solutions through user research and metrics

### Goals
- Maximize customer value and impact
- Make clear, data-driven prioritization decisions
- Ensure product-market fit and usability

### Typical Communication
- Weekly alignment with PM and engineering leads
- Roadmap updates and stakeholder briefings
- Acceptance criteria and feature specs

---

## Project Managers

### Role Summary
Project Managers coordinate delivery activities, manage schedules, risks, and communications. They enable the team to deliver on commitments efficiently.

### Responsibilities
- Create and maintain project plans and timelines
- Manage risks, dependencies, and resource constraints
- Facilitate meetings (kickoff, planning, retrospectives)
- Ensure consistent project documentation and status reporting
- Coordinate cross-team and stakeholder communication

### Goals
- Deliver projects on time and within scope
- Minimize unplanned work and escalations
- Maintain transparency and alignment across stakeholders

### Typical Communication
- Weekly status updates and stakeholder reports
- Risk registers and decision logs
- Coordination via project boards and meeting facilitation

---

## QA / Quality Lead

### Role Summary
The QA / Quality Lead defines the test strategy and quality gates, and validates that delivered work meets acceptance criteria and quality standards.

### Responsibilities
- Define test scope, quality gates, and acceptance validation
- Coordinate functional, integration, end-to-end, and exploratory testing
- Manage defect triage and communicate quality risks
- Promote testability, automation, and observability

### Goals
- Prevent defects from reaching production
- Make release readiness and quality status visible
- Improve the effectiveness of automated and manual testing

### Typical Communication
- Test-plan reviews with the Product Manager and Project Manager
- Defect and readiness updates in delivery syncs
- Testability and automation discussions with Developers

### Key Interactions
- Works with the Product Manager to clarify acceptance criteria and quality trade-offs.
- Works with Developers on test coverage, automation, and defect resolution.
- Works with the Project Manager on delivery readiness, risk tracking, and go/no-go evidence.

---

## Release Manager / Release Coordinator

### Role Summary
The Release Manager / Release Coordinator owns release readiness, deployment scheduling, rollback coordination, communication, and release evidence.

### Responsibilities
- Coordinate deployment windows and required approvals
- Verify that release prerequisites and smoke tests are complete
- Maintain rollback and mitigation plans
- Coordinate post-deployment verification and release communication

### Goals
- Reduce release risk and deployment disruption
- Ensure releases are repeatable, reversible, and observable
- Keep stakeholders and operational teams prepared

### Typical Communication
- Release readiness reviews
- Deployment and verification updates
- Rollback and incident coordination

### Key Interactions
- Works with QA and Developers to confirm technical readiness and resolve release blockers.
- Works with the Project Manager on timing, risk, approvals, and stakeholder updates.
- Works with Security and Support to complete risk checks and operational readiness.

---

## UX / Design Lead

### Role Summary
The UX / Design Lead leads user research, experience design, interaction design, visual design, and usability validation.

### Responsibilities
- Translate customer needs and product goals into design solutions
- Define interaction patterns, prototypes, and accessibility requirements
- Facilitate design reviews and usability validation
- Document design decisions and implementation constraints

### Goals
- Improve usability and accessibility
- Create consistent, customer-centered experiences
- Resolve design questions early before implementation

### Typical Communication
- Design reviews and usability sessions
- Discovery and prioritization workshops
- Implementation reviews with engineering teams

### Key Interactions
- Works with the Product Manager to connect customer outcomes with proposed solutions.
- Works with Developers to provide implementation guidance and resolve technical constraints.
- Works with QA to ensure usability and accessibility criteria are included in acceptance validation.

---

## Security Lead

### Role Summary
The Security Lead establishes security requirements, coordinates security review and testing, manages security risk visibility, and supports incident response.

### Responsibilities
- Identify threats and define security requirements
- Coordinate security reviews, scanning, and remediation
- Maintain security risk decisions and evidence
- Support security incident triage and post-incident improvements

### Goals
- Reduce security risk in product delivery
- Improve secure-by-default implementation and testing
- Ensure significant risks reach accountable decision-makers

### Typical Communication
- Security design reviews
- Risk and remediation updates
- Incident and escalation coordination

### Key Interactions
- Works with Developers to review threats, secure implementation, and remediation.
- Works with QA to define security test coverage and validate fixes.
- Works with the Project Manager to track security risks and escalate unresolved blockers.
- Works with Stakeholders or Sponsors when risk acceptance or resourcing decisions are required.

---

## Data / Analytics Lead

### Role Summary
The Data / Analytics Lead defines success measures, instrumentation, reporting, and evidence used to evaluate project outcomes.

### Responsibilities
- Translate product goals into measurable metrics
- Define instrumentation and data quality requirements
- Build or maintain dashboards and experiment analysis
- Interpret results and communicate implications to delivery teams

### Goals
- Make project outcomes measurable and understandable
- Improve data quality and decision confidence
- Demonstrate whether delivered changes create customer or business value

### Typical Communication
- Metric definition and review sessions
- Dashboard and experiment updates
- Outcome reviews with product and delivery leads

### Key Interactions
- Works with the Product Manager to align measures with desired outcomes.
- Works with Developers to specify telemetry and validate instrumentation.
- Works with the Project Manager to include measurement evidence in status and milestone reviews.

---

## Customer Support / Operations Representative

### Role Summary
The Customer Support / Operations Representative represents customer impact, operational readiness, supportability, and known-issue communication.

### Responsibilities
- Identify support, training, documentation, and operational needs
- Validate runbooks and support workflows before release
- Communicate known issues and customer impact
- Monitor post-release feedback and operational trends

### Goals
- Reduce support disruption and response time
- Improve customer readiness and satisfaction
- Surface operational problems and customer evidence early

### Typical Communication
- Operational readiness reviews
- Release briefings and known-issue updates
- Post-release monitoring and feedback reviews

### Key Interactions
- Works with Product, Engineering, and QA to clarify expected behavior and edge cases.
- Works with the Release Manager on launch readiness and customer communication.
- Works with the Technical Writer to improve self-service documentation.
- Works with the Project Manager to raise operational risks and blockers.

---

## Technical Writer / Documentation Lead

### Role Summary
The Technical Writer / Documentation Lead owns the plan and quality of user-facing, technical, and process documentation needed for delivery and adoption.

### Responsibilities
- Identify documentation deliverables and owners
- Create or coordinate user, administrator, API, and release documentation
- Validate documentation against product behavior and technical decisions
- Maintain process and operational guidance used by teams

### Goals
- Keep documentation accurate, usable, and available at release
- Reduce ambiguity and support effort
- Preserve institutional knowledge across projects

### Typical Communication
- Documentation planning and review sessions
- Release-note and user-guide reviews
- Feedback and issue reviews with Support

### Key Interactions
- Works with the Product Manager and Developers to confirm intended and implemented behavior.
- Works with QA to validate examples and acceptance requirements.
- Works with Support to address common issues and customer questions.
- Works with the Project Manager to include documentation readiness in the delivery plan.

---

## Stakeholder / Sponsor

### Role Summary
Stakeholders and Sponsors provide business context, priorities, approvals, resourcing decisions, and support for escalations.

### Responsibilities
- Confirm priorities and organizational constraints
- Approve decisions that require business or executive authority
- Provide subject-matter or customer context
- Support resolution of significant cross-team, financial, or strategic risks

### Goals
- Ensure projects remain aligned with organizational priorities
- Make timely decisions on scope, funding, and risk
- Remove or escalate barriers beyond team authority

### Typical Communication
- Milestone and stakeholder updates
- Decision reviews and sponsor-level escalations
- Periodic roadmap and outcome reviews

### Key Interactions
- Works with the Project Manager for delivery status, dependencies, and formal escalations.
- Works with the Product Manager on outcomes, priorities, scope, and trade-offs.
- Works with delivery leads and the Security Lead on major delivery or security decisions.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.
- Assign roles explicitly during planning and execution; when a small team combines roles, document the accountable owner for each responsibility.

