> [!note] Purpose:
>
> "A team working agreement provides an agreed upon set of guidelines for a Scrum Team to follow, so everyone understands what is expected as they work together in pursuit of delivering value. A team can use a working agreement to help them work toward self-management." \[[link](https://www.scrum.org/resources/creating-team-working-agreement)\] This is sometimes also referred to as a 'Scrum Team Charter'

# Project Communication and Quality Assurance Plan

## 1. Communication & Information Distribution (PMI Communication Plan)

| **Type** | **Details** |
|----------|-------------|
| General Communication | Most immediate written communication will be done through the group Webex channel. |
| Team Meetings | Team members will participate in weekly meetings every Thursday at 4:30 PM. |
| File Sharing (GitLab) | All members will work within their own branches within GitLab. |
| File Sharing (Webex) | Webex will be the main platform to share files that are not part of the project between team members. |
| File Sharing (Google Drive) | If simultaneous work between members is needed, team members will create shared files on Google Drive. |
| Instructor Meetings | Biweekly meetings with the instructor to gauge progress and goals will happen every other Monday at 2 PM. |
| Client Meetings | Biweekly meetings with the client to inform them of the current state of the project will happen every other Friday at 3:30 PM. |
| Reports | Reports will be published in PDF format every other week via Canvas and email. |

---

## 2. Technical Workflow & The "Definition of Done" (Quality Assurance Plan)

### Standards

- IEEE 29148 – Requirements Engineering
  - Used to formalize slicing specification and success criteria.
  - Application Phase: Design & Development
- IEEE 1012 – Verification and Validation
  - Used to structure evaluation plans and define validation procedures.
  - Application Phase: Testing

### QA Gates – Meaning Passes Definition of Done

- Unit Tests
- Clearly documented in the GitLab wiki.
- Clearly documented comments in code.
- Does not violate scope guardrails.
- Integrates with dependence graph pipeline.

### Peer Review

- Work is reviewed by at least 2 people.
- QA Lead checks QA Gates.

---

## 3. Accountability & Decision-Making (Stakeholder & Governance)

### Decision Authority

- Attempt to come to a consensus, then move to a majority vote.
- If a decision still cannot be made, escalate to the professor or advisor.

### The “What If” Protocol

- If a deadline is missed, attempt to contact the silent team member and redefine the deadline.
- If a team member is unreachable: Reach out to the professor.

### Engagement Strategy

- Discuss the issue with the client and determine how to proceed from there.

### Escalation

- If any particular team member has a problem, hold a group meeting, discuss the issue, and vote.
- If it still isn’t resolved, escalate to the client.

---

## 4. Role-Based Accountability & Governance

### Team Lead - Max Lovell

- Involves:
  - Preparing a brief for sprint reviews
  - Approving pull requests
- Accountable for the structural integrity of the 'Main' branch

### QA Lead / Scrum Master - Ethan Tackett

- Involves:
  - Maintaining the issues board
  - Reviewing requests for quality and compliance
  - Vetoing any deliverable that fails the definition of done
  - Enforcing expected response times and triggering the Escalation workflow if needed

### R&D Dev - Caleb Turner / Dylan Kendall / Ethan Tackett / Max Lovell

- Involves:
  - Researching coding standards.
  - Responsible for core implementation.

---

## Project Milestone / Task Responsibility Matrix

| Project Milestone / Task | Team Lead | Scrum Master | QA Lead | Dev/Research |
|--------------------------|-----------|--------------|---------|--------------|
| Weekly Status Reports | A / R | I | I | I |
| Standard Compliance (QA) | C | I | A / R | R |
| Technical Deadlock Resolution | A / R | C | I | C |
| Sprint Planning / Board Upkeep | I | A / R | I | R |
| Feature / Model Delivery | A | I | C | A / R |

---

**Legend:**

- A = Accountable
- R = Responsible
- C = Consulted
- I = Informed