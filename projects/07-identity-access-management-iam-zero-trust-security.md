# Identity & Access Management (IAM) & Zero Trust Security

![Identity & Access Management (IAM) & Zero Trust Security](../images/07-identity-access-management-iam-zero-trust-security-1.jpg)

## 1. Overview

In this project, I designed an identity and access management (IAM) and Zero Trust security assessment as a portfolio and laboratory-based demonstration. I focused on a simple but critical question: can the right people access only the systems and data they need, under the right conditions, and can access be removed quickly when it is no longer required?

## 2. Objective

My objective was to create a practical method for reviewing accounts, authentication, authorisation, privileged access, and access lifecycle processes. I wanted to show how I move an organisation away from broad, permanent permissions toward least privilege, multi-factor authentication (MFA), role-based access control (RBAC), and continuous verification.

## 3. Scope of Work

I scoped the demonstration around employee, administrator, service, and third-party accounts; joiner, mover, and leaver processes; MFA coverage; privileged roles; access reviews; and conditional access policies. I did not access any real organisation's directory. The work was performed with lab accounts, sample access matrices, and configuration-review checklists.

## 4. Tools & Technologies I Used

I used identity governance concepts associated with platforms such as Microsoft Entra ID and Okta, including conditional access, MFA, RBAC, group-based permissions, and privileged identity management concepts. I built an access matrix, an account inventory template, and a privilege review worksheet.

## 5. How I Did This Project — My System Process

I have done this project by following a step-by-step system process:

1. I began by inventorying identity types in the lab model: standard users, administrators, service accounts, shared accounts, external guests, and dormant accounts.
2. I mapped each role to the applications and data it genuinely needed, building an access matrix that exposed permissions granted for convenience rather than business need.
3. I reviewed authentication strength, checking where MFA was enforced, which methods were allowed, and whether administrators and remote users received stronger protection than standard accounts.
4. I examined the joiner, mover, and leaver process to see how access was requested, approved, changed after a role move, and removed when someone left.
5. I assessed privileged access separately, looking for permanent administrator rights, shared admin credentials, and opportunities to use just-in-time elevation with approval and time limits.
6. I designed conditional access rules based on user risk, device state, location, application sensitivity, and sign-in behaviour, so that access decisions were not based on network location alone.
7. I created an access review cycle in which managers and system owners periodically confirm that each person's access is still necessary.
8. I defined logging and alerting for high-risk events, including privilege escalation, impossible-travel sign-ins, MFA changes, and dormant account activity.
9. I organised the recommendations into immediate fixes, short-term improvements, and a longer Zero Trust roadmap, with effort and risk reduction explained for each stage.

## 6. Standards & Frameworks I Followed

I followed NIST SP 800-207, Zero Trust Architecture, particularly the principles of verifying explicitly, using least-privilege access, and assuming breach. I also used identity and access concepts from the NIST Cybersecurity Framework 2.0 and general RBAC and separation-of-duties practice. Where authentication assurance was relevant, I considered the direction of NIST SP 800-63 digital identity guidance.

## 7. What the Assessment Checks / Key Finding Types

This assessment checks for finding categories such as accounts without MFA, former-user or dormant accounts that remain enabled, shared administrator credentials, excessive permanent privileges, service accounts with broad interactive rights, and access that accumulates when employees change roles. It also checks for guest access that never expires, weak recovery methods that bypass strong authentication, missing access reviews, and conditional access policies with broad exclusions. I describe these as categories to investigate, without inventing client results or account numbers.

## 8. Deliverables I Prepared

I prepared an IAM assessment report, an access matrix template, a privileged-access review worksheet, an MFA and conditional access recommendation set, a joiner-mover-leaver process design, and a phased Zero Trust roadmap.

## 9. Challenges & How I Solved Them

The main challenge was that removing access can break real work if permissions are changed without understanding business processes. I solved this by mapping roles with system owners, recommending review before removal, and suggesting staged changes with monitoring.

## 10. Output & Report Format

I formatted the output as an executive summary, a detailed findings report, and a phased implementation roadmap. Each recommendation explains the risk, the affected identity type, the proposed control, and the expected benefit.

## 11. Where This Work Is Used

This work is used by companies adopting cloud services, hybrid working, or software-as-a-service platforms, and by organisations that must satisfy customer, insurer, or regulatory access-control expectations. It is relevant to finance, healthcare, education, professional services, and technology companies.

## 12. Skills Demonstrated

I demonstrated IAM assessment, Zero Trust architecture, MFA and conditional access design, RBAC, least-privilege analysis, privileged-access management concepts, identity lifecycle design, access governance, and risk-based security communication.

## 13. Prepared and Presented by Faridur Rahman

I prepared and presented this project to demonstrate how I assess and improve identity security in a structured and practical way. It is a portfolio demonstration of method and capability, and any real engagement would be performed only with written authorisation and agreed scope.

## Visuals

![Identity & Access Management (IAM) & Zero Trust Security, visual 2](../images/07-identity-access-management-iam-zero-trust-security-2.jpg)

![Identity & Access Management (IAM) & Zero Trust Security, visual 3](../images/07-identity-access-management-iam-zero-trust-security-3.jpg)

![Identity & Access Management (IAM) & Zero Trust Security, visual 4](../images/07-identity-access-management-iam-zero-trust-security-4.jpg)

![Identity & Access Management (IAM) & Zero Trust Security, visual 5](../images/07-identity-access-management-iam-zero-trust-security-5.jpg)

---

Project page: [Identity & Access Management (IAM) & Zero Trust Security](https://sites.google.com/view/faridur-rahman-cyber/cybersecurity-projects/project-07-identity-access-management-iam-zero-trust-security)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
