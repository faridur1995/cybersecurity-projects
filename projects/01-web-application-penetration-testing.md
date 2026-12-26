# Web Application Penetration Testing

![Web Application Penetration Testing](../images/01-web-application-penetration-testing-1.jpg)

## 1. Overview

In this project, I carried out a complete penetration test of a deliberately vulnerable web application in my own isolated lab. I have done this project the way I would approach a real engagement: I defined a written scope first, mapped the application, tested it manually against the OWASP Top 10, verified every finding by hand, and produced a report with evidence and remediation guidance.

## 2. Objective

My objective was to answer one business question: if a motivated attacker targeted this application, how far could they get, and what would they reach? Automated scanning alone cannot answer that, because the most damaging web flaws — broken access control, logic errors, chained weaknesses — need a human tester who understands how the application should behave.

## 3. Scope of Work

I limited my scope to the lab application: public pages, login and registration, the authenticated user area, administrative functions, file upload, and session handling. I excluded denial-of-service testing and anything outside the lab network. Before sending a single request, I wrote down my rules of engagement — target, permitted techniques, testing window, and stop conditions. In real work, written authorisation is what separates ethical hacking from a crime, and I treat it as non-negotiable.

## 4. Tools & Technologies I Used

I worked from Kali Linux with Burp Suite as my main intercepting proxy and OWASP ZAP for a second automated opinion. I used Nmap to confirm exposed services, ffuf for content discovery, sqlmap only to confirm injection points I had already found manually, and browser developer tools to inspect cookies and client-side validation.

## 5. How I Did This Project — My System Process

I followed this system process from start to finish:

1. Authorisation and scoping. I documented the target, permitted techniques, and stop conditions before touching the application.
2. Reconnaissance. I browsed as an ordinary visitor, recording every page, form, parameter, and technology fingerprint.
3. Mapping the attack surface. I spidered the site through Burp Suite, then manually walked registration, login, password reset, profile editing, search, and upload.
4. Authentication testing. I checked password policy, lockout, username-revealing error messages, and whether reset tokens were predictable or reusable.
5. Session testing. I examined cookie flags, session timeout, logout behaviour, and whether session identifiers changed after login.
6. Access control testing. I created two user accounts and one administrator, then tried to reach each other's data by changing object references.
7. Injection testing. I tested inputs for SQL injection, cross-site scripting, and command injection, manual payloads first.
8. Business logic testing. I hunted flaws scanners miss: negative quantities, skipped workflow steps, price manipulation, hidden-field privilege changes.
9. Configuration review. I checked security headers, TLS, directory listing, verbose errors, and exposed backup files.
10. Verification and chaining. I reproduced each finding from a clean session and tested whether small weaknesses chained into larger compromise.
11. Reporting. I wrote each issue with severity, evidence, impact, and a specific fix, then retested my own remediation advice.

## 6. Standards & Frameworks I Followed

I structured testing around the OWASP Web Security Testing Guide and classified findings using the OWASP Top 10, keeping the report readable for developers and managers alike. I scored severity with CVSS so priorities were defensible, and followed the PTES phases — pre-engagement, intelligence gathering, threat modelling, vulnerability analysis, exploitation, reporting — to keep the work disciplined.

## 7. What the Assessment Checks / Key Finding Types

This assessment checks for broken access control, cryptographic failures, injection, insecure design, security misconfiguration, vulnerable components, authentication failures, integrity failures, logging gaps, and server-side request forgery. In my lab, the finding categories I demonstrated included reflected and stored cross-site scripting, SQL injection in search and login parameters, insecure direct object references between accounts, missing security headers, weak session cookie attributes, and verbose errors leaking internal detail.

## 8. Deliverables I Prepared

I prepared an executive summary for non-technical readers, a technical findings report with reproduction steps and screenshots, a CVSS-scored risk table, a remediation roadmap ordered by priority and effort.

## 9. Challenges & How I Solved Them

My biggest challenge was false positives: tools flagged issues manual testing showed were not exploitable, so I verified every finding by hand before it entered the report. Session expiry in Burp Suite silently invalidated some results; I solved that with session handling rules and scheduled re-authentication. Finally, logic flaws reward patience over speed, so I slowed down deliberately in that phase.

## 10. Output & Report Format

I delivered a structured report: cover page, executive summary, scope and methodology, findings ordered critical to low with evidence and remediation, and appendices with my tool list and checklist.

## 11. Where This Work Is Used

Web application penetration testing is used by e-commerce companies before peak seasons, banks and fintech firms protecting customer accounts, healthcare and education platforms holding personal data, SaaS providers whose customers demand security evidence, and any organisation answering auditors or cyber-insurance questionnaires.

## 12. Skills Demonstrated

This project demonstrates manual web penetration testing, Burp Suite proficiency, OWASP methodology, access-control and business-logic analysis, CVSS scoring, evidence handling, and clear technical writing.

## 13. Prepared and Presented by Faridur Rahman

This portfolio project was prepared and presented by Faridur Rahman, Cybersecurity Consultant, demonstrating my web application penetration testing method in a controlled lab under written scope and rules of engagement.

## Visuals

![Web Application Penetration Testing, visual 2](../images/01-web-application-penetration-testing-2.jpg)

![Web Application Penetration Testing, visual 3](../images/01-web-application-penetration-testing-3.jpg)

![Web Application Penetration Testing, visual 4](../images/01-web-application-penetration-testing-4.jpg)

![Web Application Penetration Testing, visual 5](../images/01-web-application-penetration-testing-5.jpg)

---

Project page: [Web Application Penetration Testing](https://sites.google.com/view/faridur-rahman-cyber/cybersecurity-projects/project-01-web-application-penetration-testing)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
