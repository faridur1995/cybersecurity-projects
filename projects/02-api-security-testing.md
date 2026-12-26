# API Security Testing

![API Security Testing](../images/02-api-security-testing-1.jpg)

## 1. Overview

In this project, I assessed a REST API in my own lab — the kind of API that quietly powers mobile apps, single-page web applications, and partner integrations. I have done this project by discovering and documenting every endpoint, then attacking the API as a real adversary would: tampering with object identifiers, replaying tokens, abusing rate limits, and probing for data the API should never return.

## 2. Objective

My objective was to show that an API can look healthy to its legitimate app while handing an attacker other people's records.

## 3. Scope of Work

I scoped the work to the lab API's documented and undocumented endpoints: authentication, profiles, orders, search, file references, and administrative routes. I tested as three identities — unauthenticated caller, standard user, administrator — because authorisation flaws only appear when you compare what different callers can reach. I wrote the scope and rules of engagement first; in a real engagement, API testing without written permission is unauthorised access, whatever the intention.

## 4. Tools & Technologies I Used

I used Postman to organise request collections, Burp Suite to intercept and modify client traffic, and OWASP ZAP for automated API coverage. I used ffuf for endpoint discovery, jwt_tool to analyse JSON Web Tokens, and Python scripts to automate repetitive checks such as identifier enumeration.

## 5. How I Did This Project — My System Process

I followed this system process step by step:

1. Authorisation and test accounts. I defined scope in writing and created lab accounts at each privilege level, recording what each should and should not reach.
2. API discovery. I collected endpoints from client traffic, guessed common paths, checked for exposed Swagger/OpenAPI documentation, and probed forgotten older API versions.
3. Inventory. I built a complete endpoint inventory: methods, parameters, authentication requirements, and data returned.
4. Authentication testing. I examined token issuance, expiry, whether logout invalidated tokens, and whether weak credentials were accepted.
5. Token analysis. I decoded JWTs, checked signing algorithms, tested algorithm confusion and weak secrets, and confirmed tampered payloads were rejected.
6. Object-level authorisation. I requested other users' records by changing identifiers — testing broken object level authorisation, the most common serious API flaw.
7. Function-level authorisation. I called administrative endpoints with a standard token to see whether the server checked roles or merely hid buttons in the client.
8. Mass assignment and exposure. I added unexpected fields such as role flags to update requests and inspected responses for data the client never displayed.
9. Input validation. I sent malformed JSON, oversized payloads, and injection strings through parameters, headers, and nested objects.
10. Rate limiting. I tested login throttling, pagination limits, and whether expensive operations could repeat without restriction.
11. Verification and reporting. I reproduced each issue with clean tokens, captured minimal proof, and wrote endpoint-specific remediation guidance.

## 6. Standards & Frameworks I Followed

I organised the assessment around the OWASP API Security Top 10: broken object level authorisation, broken authentication, broken object property level authorisation, unrestricted resource consumption, broken function level authorisation, unrestricted access to sensitive business flows, server-side request forgery, security misconfiguration, improper inventory management, and unsafe consumption of third-party APIs. I scored findings with CVSS and used the OWASP Web Security Testing Guide for authentication checks.

## 7. What the Assessment Checks / Key Finding Types

An API assessment checks whether every endpoint verifies identity, every object access verifies ownership, responses return only needed data, tokens are properly signed and expired, rate limits protect login and expensive operations, old versions remain exposed, and errors leak internal structure. In my lab, finding categories included broken object level authorisation, excessive data exposure in profile responses, missing authentication rate limiting, verbose errors, and an undocumented legacy endpoint bypassing newer controls.

## 8. Deliverables I Prepared

I prepared an endpoint inventory with risk notes, a findings report organised by OWASP API category, proof-of-concept requests developers can replay safely, a remediation guide covering authorisation checks, token handling, and rate limiting.

## 9. Challenges & How I Solved Them

Discovery was my first challenge: the most interesting endpoints were undocumented, so I combined traffic analysis, wordlist probing, and version guessing. Token expiry interrupted long test sequences; I scripted token refresh in Python so checks ran consistently. Distinguishing genuine authorisation flaws from intended public data required writing expected access per role before testing, then measuring reality against it.

## 10. Output & Report Format

I structured the output as executive summary, methodology, endpoint inventory, findings with request-and-response evidence, and remediation guidance, plus appendices with my collection structure and checklist.

## 11. Where This Work Is Used

API security testing is used by fintech and banking platforms exposing payment APIs, healthcare systems exchanging patient data, e-commerce and logistics companies connecting partners, mobile developers whose apps are only as safe as their APIs, and organisations facing audits that now explicitly include API security.

## 12. Skills Demonstrated

This project demonstrates API discovery and inventory management, JWT analysis, object- and function-level authorisation testing, rate-limit and abuse-case testing, Python-assisted automation, and translating raw HTTP evidence into clear remediation steps for backend developers.

## 13. Prepared and Presented by Faridur Rahman

This portfolio project was prepared and presented by Faridur Rahman, Cybersecurity Consultant, demonstrating my API security testing method on a lab API under written scope and rules of engagement.

## Visuals

![API Security Testing, visual 2](../images/02-api-security-testing-2.jpg)

![API Security Testing, visual 3](../images/02-api-security-testing-3.jpg)

![API Security Testing, visual 4](../images/02-api-security-testing-4.jpg)

![API Security Testing, visual 5](../images/02-api-security-testing-5.jpg)

---

Project page: [API Security Testing](https://sites.google.com/view/faridur-rahman-cyber/cybersecurity-projects/project-02-api-security-testing)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
