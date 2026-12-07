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

## UX/Product Designers

### Role Summary
UX/Product Designers make product experiences understandable, accessible, and usable. They turn user and stakeholder needs into workflows, prototypes, and interface decisions.

### Responsibilities
- Research user needs and translate findings into flows, wireframes, or prototypes
- Define interaction and usability acceptance criteria
- Validate designs through testing and stakeholder feedback
- Collaborate with Developers on feasibility and implementation fidelity

### Goals
- Create clear and accessible customer experiences
- Reduce usability defects and rework
- Base design decisions on evidence and measurable outcomes

### Typical Communication
- Design reviews and usability test sessions
- Prototypes, interaction specifications, and feedback summaries
- Planning discussions with Product Managers and Developers

### Interactions with Existing Roles
- **Product Managers:** Define experience requirements alongside product outcomes and success metrics.
- **Developers:** Clarify interaction intent and review implemented flows.
- **Project Managers:** Estimate design activities and surface research or feedback dependencies.

---

## QA/Quality Engineers

### Role Summary
QA/Quality Engineers own the test strategy and provide confidence that solutions meet agreed functional and non-functional expectations.

### Responsibilities
- Define test approaches and acceptance coverage
- Build or maintain automated and exploratory tests
- Validate acceptance criteria and report defects
- Identify quality risks early and track release readiness

### Goals
- Prevent defects from reaching customers
- Improve test coverage and feedback speed
- Make release quality and residual risks visible

### Typical Communication
- Planning and refinement sessions
- Test plans, defect reports, and quality dashboards
- Release readiness reviews

### Interactions with Existing Roles
- **Developers:** Collaborate on testability, reproduce defects, and verify fixes.
- **Product Managers:** Clarify expected behavior and validate that acceptance criteria reflect customer needs.
- **Project Managers:** Report quality status, dependencies, and schedule risks.

---

## DevOps/Platform Engineers

### Role Summary
DevOps/Platform Engineers provide the delivery infrastructure and engineering platforms that enable reliable, repeatable releases.

### Responsibilities
- Maintain CI/CD pipelines and deployment environments
- Automate infrastructure and operational tasks
- Establish observability, capacity, and reliability foundations
- Help diagnose build, deployment, and runtime issues

### Goals
- Reduce lead time and deployment risk
- Improve reliability and operational visibility
- Make development and release workflows repeatable

### Typical Communication
- Infrastructure and release planning
- Runbooks, service dashboards, and incident reviews
- Platform support and dependency tracking

### Interactions with Existing Roles
- **Developers:** Provide tooling and environments, then troubleshoot build or runtime failures together.
- **Project Managers:** Surface infrastructure dependencies and include release activities in delivery plans.
- **Product Managers:** Explain operational trade-offs that affect scope, timing, or reliability goals.

---

## Security/Compliance Leads

### Role Summary
Security/Compliance Leads guide the team on security controls, privacy, regulatory obligations, and risk acceptance.

### Responsibilities
- Conduct or facilitate threat modeling and security reviews
- Track vulnerabilities, required controls, and compliance evidence
- Recommend mitigations and risk treatment
- Escalate unresolved or time-sensitive risks

### Goals
- Prevent avoidable security and compliance exposure
- Embed required controls without blocking legitimate delivery
- Maintain clear records of reviews and risk decisions

### Typical Communication
- Security and privacy reviews
- Threat models, control assessments, and exception records
- Risk escalation and remediation planning

### Interactions with Existing Roles
- **Developers:** Advise on secure implementation and verify remediation.
- **Product Managers:** Balance compliance constraints with product value and scope.
- **Project Managers:** Coordinate review deadlines, dependencies, and documented risk decisions.

---

## Data/Analytics Leads

### Role Summary
Data/Analytics Leads ensure that product outcomes are measurable and that decisions are supported by trustworthy evidence.

### Responsibilities
- Define metrics, instrumentation needs, and analysis plans
- Validate data quality and analytical assumptions
- Produce analyses and outcome reports
- Translate findings into clear recommendations

### Goals
- Measure whether delivered solutions create intended outcomes
- Improve confidence in prioritization and release decisions
- Establish consistent, trustworthy reporting

### Typical Communication
- Metrics and instrumentation planning
- Dashboards, experiment reports, and outcome reviews
- Retrospectives and roadmap decision sessions

### Interactions with Existing Roles
- **Product Managers:** Define success metrics and evaluate hypotheses or roadmap outcomes.
- **Developers:** Specify event and telemetry requirements and validate instrumentation.
- **Project Managers:** Include measurement work in plans and report milestones for evidence-based decisions.

---

## Customer Support/Success Representatives

### Role Summary
Customer Support/Success Representatives represent customer experience and ensure that feedback and adoption needs inform delivery.

### Responsibilities
- Collect and categorize customer pain points and recurring issues
- Prepare support and success teams for releases
- Contribute adoption, communication, and readiness activities
- Escalate high-impact issues and track customer outcomes

### Goals
- Improve customer adoption and satisfaction
- Reduce response time for recurring problems
- Feed real customer evidence into product and delivery decisions

### Typical Communication
- Customer feedback and issue triage
- Release readiness and enablement sessions
- Adoption reports and escalations

### Interactions with Existing Roles
- **Product Managers:** Provide customer evidence that informs prioritization and validates impact.
- **Developers and QA:** Clarify reproduction details and verify user-visible fixes.
- **Project Managers:** Coordinate rollout communications, readiness work, and follow-up actions.

---

## Role Interaction Summary

The personas share outcomes rather than replacing one another:

- Product Managers set customer and business outcomes.
- UX/Product Designers turn needs into usable experiences.
- Developers implement and maintain the solution.
- QA/Quality Engineers establish confidence that requirements and quality criteria are met.
- DevOps/Platform Engineers enable reliable delivery and operations.
- Security/Compliance Leads establish required controls and document risk decisions.
- Data/Analytics Leads define and report evidence of outcomes.
- Customer Support/Success Representatives connect delivery teams with customer feedback and adoption.
- Project Managers coordinate the plan, dependencies, risks, decisions, and communications across these roles.

Clear handoffs should identify who owns the decision, who contributes evidence or implementation, and who receives the resulting artifact or status.

---

## How these personas are used in the exercise
- Use these persona definitions to frame scenarios and sample interactions in the Skills Exercise.
- Use the role interactions to identify ownership, dependencies, and handoffs in planning, execution, release, and retrospectives.
- Each persona can be used as a persona prompt for Copilot Spaces to shape role-specific guidance.

