# Cloud Security Assessment (AWS / Azure / Google Cloud)

![Cloud Security Assessment (AWS / Azure / Google Cloud)](../images/04-cloud-security-assessment-aws-azure-google-cloud-1.jpg)

## 1. Overview

In this project, I assessed cloud environments I built myself across AWS, Microsoft Azure, and Google Cloud, using lab accounts created solely for this demonstration. I have done this project by building a realistic small-company setup — users, storage, virtual machines, databases, network rules — then auditing it as an assessor would: identity first, then data exposure, network paths, and logging.

## 2. Objective

My objective was to show where cloud breaches actually come from. Studying public incidents, the provider is rarely hacked; the customer's configuration is. A public storage bucket, an over-privileged access key, or a management port open to the internet does the damage.

## 3. Scope of Work

I scoped the assessment to identity and access management, storage, compute, managed databases, virtual networking, encryption, and audit logging across the three lab accounts, working read-only wherever possible because assessment should observe, not alter. I documented scope and rules of engagement first, including a strict boundary: I test only my own lab resources, never the providers' infrastructure — the same line a real engagement draws.

## 4. Tools & Technologies I Used

I used AWS CLI, Azure CLI, and Google Cloud CLI with native security services: IAM Access Analyzer, Security Hub, and GuardDuty concepts on AWS; Microsoft Defender for Cloud and Entra ID reporting on Azure; Security Command Center concepts on Google Cloud. I cross-checked with open-source scanners Prowler and ScoutSuite.

## 5. How I Did This Project — My System Process

I followed this system process in each cloud environment:

1. Authorisation and inventory. I documented scope, then inventoried every resource so nothing escaped review because I forgot creating it.
2. Identity review. I listed users, roles, groups, and service accounts, checking unused credentials, long-lived keys, missing MFA, and overly broad administrator policies.
3. Privilege analysis. I traced effective permissions, including role-assumption paths, because what an identity can actually do matters more than policy names.
4. Storage exposure. I examined buckets and containers for public access, anonymous listing, unencrypted objects, and missing versioning or logging.
5. Network exposure. I audited security groups and firewall rules for management ports and databases reachable from the whole internet.
6. Compute and database hardening. I checked patching, disk encryption, public IPs, backup settings, and database reachability outside the private network.
7. Encryption review. I verified encryption at rest and in transit and key-management settings for sensitive lab data.
8. Logging audit. I confirmed CloudTrail, Azure Activity Log, and Cloud Audit Logs were enabled, retained, and tamper-protected.
9. Automated scanning. I ran Prowler and ScoutSuite to cross-check manual findings and catch configuration drift.
10. Risk ranking. I mapped findings to CIS controls and scored by exploitability and data sensitivity, not scanner severity alone.
11. Reporting. I wrote remediation with exact console and CLI actions, sequenced so the most dangerous exposures closed first.

## 6. Standards & Frameworks I Followed

I assessed against the CIS Benchmarks for AWS, Azure, and Google Cloud — consensus-based, auditable settings per platform. I used the shared responsibility model to explain which duties belong to the provider and which remain with the customer, and aligned recommendations with the NIST Cybersecurity Framework: identify, protect, detect, respond, recover.

## 7. What the Assessment Checks / Key Finding Types

A cloud assessment checks for over-privileged identities, missing MFA, stale access keys, public storage, internet-facing management ports and databases, unencrypted data, disabled audit logging, missing backups, and untagged, ownerless resources. In my lab, finding categories included an administrator policy on a day-to-day user, a publicly readable storage bucket, a database rule open to all addresses, never-rotated access keys, and audit logging unprotected from deletion.

## 8. Deliverables I Prepared

I prepared a management risk summary, a findings register mapped to CIS controls, an identity clean-up plan, a network exposure diagram showing what the internet could reach, a step-by-step hardening roadmap with console and CLI instructions.

## 9. Challenges & How I Solved Them

The three providers name identical concepts differently, so I built a mapping table to keep findings comparable. Scanner volume was long; I separated genuine risk from harmless lab artefacts by checking each finding in context. Identity complexity hid inside nested groups and role assumptions, which I solved by tracing access paths methodically instead of reading policies in isolation.

## 10. Output & Report Format

I structured the output as executive summary, scope and methodology, findings grouped by identity, data, network, and logging — each with evidence, CIS reference, risk explanation, and remediation — followed by the hardening roadmap and appendices.

## 11. Where This Work Is Used

Cloud security assessment is used by startups preparing for enterprise customer reviews, companies migrating to AWS, Azure, or Google Cloud, SaaS providers evidencing their controls, organisations answering cyber-insurance questions on MFA and backups, and businesses whose developers create internet-facing resources faster than security can review them.

## 12. Skills Demonstrated

This project demonstrates multi-cloud configuration assessment, identity and privilege analysis, storage and network exposure review, CIS Benchmark auditing, Prowler and ScoutSuite scanning, and converting configuration detail into a prioritised, business-readable hardening plan.

## 13. Prepared and Presented by Faridur Rahman

This portfolio project was prepared and presented by Faridur Rahman, Cybersecurity Consultant, demonstrating my cloud security assessment method across AWS, Azure, and Google Cloud on my own lab accounts.

## Visuals

![Cloud Security Assessment (AWS / Azure / Google Cloud), visual 2](../images/04-cloud-security-assessment-aws-azure-google-cloud-2.jpg)

![Cloud Security Assessment (AWS / Azure / Google Cloud), visual 3](../images/04-cloud-security-assessment-aws-azure-google-cloud-3.jpg)

![Cloud Security Assessment (AWS / Azure / Google Cloud), visual 4](../images/04-cloud-security-assessment-aws-azure-google-cloud-4.jpg)

![Cloud Security Assessment (AWS / Azure / Google Cloud), visual 5](../images/04-cloud-security-assessment-aws-azure-google-cloud-5.jpg)

---

Project page: [Cloud Security Assessment (AWS / Azure / Google Cloud)](https://sites.google.com/view/faridur-rahman-cyber/cybersecurity-projects/project-04-cloud-security-assessment-aws-azure-google-cloud)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
