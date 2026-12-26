# Ransomware Defense & Incident Response Readiness

![Ransomware Defense & Incident Response Readiness](../images/06-ransomware-defense-incident-response-readiness-1.jpg)

## 1. Overview

In this project, I built a ransomware defense and incident response readiness assessment as a portfolio and laboratory-based demonstration. I designed it to show how I help an organisation prepare before an attack happens, rather than waiting until files are encrypted and systems are unavailable. I focused on prevention, early detection, containment, protected backups, and a clear recovery sequence.

## 2. Objective

My objective was to create a repeatable assessment that answers five questions: how could ransomware enter, how quickly would it be detected, how far could it spread, could essential data be restored, and who would make decisions during the first hours of an incident?

## 3. Scope of Work

I scoped the demonstration around user workstations, servers, email and web entry points, remote access, privileged accounts, endpoint protection, network segmentation, backup systems, and incident communication. All work in this project was performed in a controlled lab environment and through document and configuration review.

## 4. Tools & Technologies I Used

I used NIST guidance as my main reference, together with a structured control checklist, a network and asset inventory template, and a backup verification worksheet. I reviewed endpoint detection and response (EDR) concepts such as behavioural blocking, device isolation, and rollback where supported.

## 5. How I Did This Project — My System Process

I have done this project by following a step-by-step system process:

1. I started by mapping the lab environment, listing critical systems, data stores, user groups, administrators, and external connections so that I understood what had to be protected first.
2. I identified likely entry routes, including phishing attachments, stolen credentials, exposed remote access, unpatched internet-facing services, and malicious downloads.
3. I reviewed preventive controls: email filtering, attachment handling, multi-factor authentication, least-privilege accounts, application control, patching, and restrictions on macros and scripting tools.
4. I checked detection readiness by defining the alerts that should reach a responsible person, such as mass file renaming, shadow-copy deletion attempts, unusual encryption-like behaviour, and disabled security tools.
5. I examined containment options, including isolating a workstation, disabling a compromised account, blocking malicious traffic, and separating critical servers through network segmentation.
6. I assessed backups against the 3-2-1 principle, checked whether at least one copy was offline or immutable, and wrote a restoration test that proved recovery instead of merely confirming that a backup job reported success.
7. I built an incident response playbook covering declaration, triage, containment, eradication, recovery, communication, and lessons learned, with named decision points rather than vague instructions.
8. I ran a tabletop walkthrough of a ransomware scenario and recorded where decisions, contact details, permissions, or technical information were missing.
9. I converted every gap into an action with an owner, priority, and suggested completion order, separating immediate fixes from longer improvement projects.

## 6. Standards & Frameworks I Followed

I followed NIST SP 800-61 for incident response structure, particularly preparation, detection and analysis, containment, eradication, recovery, and post-incident activity. I also used concepts from the NIST Cybersecurity Framework 2.0, especially the Govern, Protect, Detect, Respond, and Recover functions. For backup resilience, I applied the 3-2-1 principle and the principle that restoration must be tested.

## 7. What the Assessment Checks / Key Finding Types

This assessment checks for categories of weakness rather than reporting invented incidents. Typical finding types include backups that have never been restoration-tested, backup credentials that are the same as production administrator credentials, flat networks that allow one workstation to reach critical servers, remote access without multi-factor authentication, excessive administrator rights, delayed patching, and alerts that nobody owns. It also checks for missing offline copies, unclear ransom-decision authority, incomplete contact lists, and recovery priorities that have never been agreed with the business.

## 8. Deliverables I Prepared

I prepared a ransomware readiness report, a prioritised action plan, an incident response playbook, a backup and restoration test checklist, a tabletop exercise scenario, an escalation and contact matrix, and an incident timeline template.

## 9. Challenges & How I Solved Them

My main challenge was balancing technical detail with decisions that non-technical leaders must make under pressure. I solved this by separating the playbook into technical actions and management decision points.

## 10. Output & Report Format

I formatted the output as an executive summary followed by a detailed technical report. Findings are grouped by prevention, detection, containment, backup, recovery, and governance, each with a risk explanation and a recommended action. The playbook is written as short numbered actions that can be followed during a stressful incident.

## 11. Where This Work Is Used

This work is used by small and medium-sized businesses, healthcare and education organisations, professional firms, and any company that depends on shared files, databases, or cloud services. It is especially relevant where downtime stops revenue or essential services.

## 12. Skills Demonstrated

I demonstrated incident response planning, ransomware risk assessment, backup and recovery design, EDR concepts, network segmentation review, tabletop exercise facilitation, risk prioritisation, and clear security communication for technical and non-technical audiences.

## 13. Prepared and Presented by Faridur Rahman

I prepared and presented this project to demonstrate how I approach ransomware readiness in a structured, honest, and practical way. It is a portfolio demonstration of method and capability, and any real engagement would be performed only with written authorisation and agreed scope.

## Visuals

![Ransomware Defense & Incident Response Readiness, visual 2](../images/06-ransomware-defense-incident-response-readiness-2.jpg)

![Ransomware Defense & Incident Response Readiness, visual 3](../images/06-ransomware-defense-incident-response-readiness-3.jpg)

![Ransomware Defense & Incident Response Readiness, visual 4](../images/06-ransomware-defense-incident-response-readiness-4.jpg)

![Ransomware Defense & Incident Response Readiness, visual 5](../images/06-ransomware-defense-incident-response-readiness-5.jpg)

---

Project page: [Ransomware Defense & Incident Response Readiness](https://sites.google.com/view/faridur-rahman-cyber/cybersecurity-projects/project-06-ransomware-defense-incident-response-readiness)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
