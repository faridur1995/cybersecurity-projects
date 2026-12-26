# SOC & SIEM Threat Detection

![SOC & SIEM Threat Detection](../images/05-soc-siem-threat-detection-1.jpg)

## 1. Overview

In this project, I built a small Security Operations Center in my lab: a Wazuh SIEM collecting logs from a Linux server, a Windows workstation, and a web server, all virtual machines on an isolated network. I have done this project by generating realistic attack activity against my own systems — brute-force logins, suspicious process execution, file changes, web attacks — then building the detection rules, dashboards, and triage process a SOC analyst uses to catch them.

## 2. Objective

My objective was to demonstrate the defensive half of cybersecurity: not breaking in, but noticing when someone else does. Many organisations collect logs nobody reads, so intruders operate unnoticed for weeks.

## 3. Scope of Work

I scoped the project to log collection from my three lab systems, detection rule development, dashboard building, and triage documentation. I simulated attacks only against my own lab machines from inside the isolated network. I defined the attack scenarios in advance, so detection coverage could be measured honestly against a known list rather than claimed in general terms.

## 4. Tools & Technologies I Used

I used Wazuh as my SIEM and endpoint platform, with log analysis, file integrity monitoring, and vulnerability detection modules. I studied how the same concepts apply in Splunk and Microsoft Sentinel — ingestion, search queries, correlation rules, incident queues — so the skills transfer to commercial SOCs. I simulated attacks with Atomic Red Team style test cases and manual techniques, mapping every detection to MITRE ATT&CK.

## 5. How I Did This Project — My System Process

I followed this system process from empty lab to working detections:

1. Lab design. I planned the network, assigned each virtual machine a role, and decided which logs each system would send.
2. SIEM deployment. I installed the Wazuh manager, indexer, and dashboard, then deployed agents to all three systems.
3. Log onboarding. I configured authentication, system, web, and Windows event log collection, verifying events arrived complete and correctly timestamped.
4. Baseline observation. I ran normal activity first, learning ordinary behaviour before trying to detect abnormal behaviour.
5. Attack simulation. I ran controlled scenarios: SSH and web brute force, new privileged account creation, suspicious command execution, monitored-file modification, and injection-pattern web requests.
6. Detection rules. I wrote and tuned Wazuh rules with thresholds and correlation, so one failed login stayed quiet while a brute-force pattern alerted.
7. ATT&CK mapping. I tagged each rule with its tactic and technique — credential access, brute force — making coverage gaps visible.
8. Dashboards. I built views for authentication activity, severity trends, top source addresses, and file integrity events, designed for quick morning review.
9. Triage practice. I worked each alert as an analyst would: confirm source, check surrounding events, decide true or false positive, document reasoning.
10. Tuning. I adjusted thresholds and documented exclusions for known lab behaviour, cutting false positives without blinding detections.
11. Reporting. I documented coverage against my scenario list, rules created, sample alerts with analysis, and next-step recommendations.

## 6. Standards & Frameworks I Followed

I used MITRE ATT&CK as my detection taxonomy, giving defenders and management a shared language for attacker behaviour. I aligned triage and escalation with the NIST incident response lifecycle — preparation, detection and analysis, containment, eradication, recovery, lessons learned — and followed standard SIEM practice for retention, time synchronisation, and severity classification.

## 7. What the Assessment Checks / Key Finding Types

This project checks whether security events are collected at all, whether detections exist for common techniques, how quickly alerts fire, and how much noise analysts filter to find real incidents. Detection categories I demonstrated included brute-force and password-spraying, successful login after repeated failures, new administrator creation, file integrity changes in sensitive directories, web attack patterns, and unusual outbound connections.

## 8. Deliverables I Prepared

I prepared a SOC architecture diagram, log source inventory, detection rule catalogue mapped to MITRE ATT&CK, dashboard screenshots with explanations, worked triage examples showing my analysis, and a coverage report listing detected and missed techniques with what I would add next.

## 9. Challenges & How I Solved Them

Log formats were inconsistent — Windows events, Linux authentication logs, and web logs speak different dialects — so parsing and normalisation took real effort before rules behaved predictably. My own administration triggered false positives; I tuned thresholds and documented exclusions rather than disabling rules. Some techniques initially produced no alert; instead of hiding that, I recorded the gap and built the missing detection, exactly how a real SOC improves.

## 10. Output & Report Format

I delivered a structured report: executive summary, lab architecture, log sources, detection catalogue with ATT&CK mapping, dashboard walkthrough, triage examples, coverage results, and recommendations.

## 11. Where This Work Is Used

SOC and SIEM capability is used by banks monitoring fraud and intrusion attempts, hospitals protecting patient systems around the clock, managed providers watching many clients, government and utilities defending critical services, and growing companies needing monitoring evidence for compliance and cyber-insurance.

## 12. Skills Demonstrated

This project demonstrates SIEM deployment and log onboarding, detection engineering, MITRE ATT&CK mapping, alert triage, dashboard design, false-positive tuning, and honest coverage documentation.

## 13. Prepared and Presented by Faridur Rahman

This portfolio project was prepared and presented by Faridur Rahman, Cybersecurity Consultant, demonstrating my SOC operations and SIEM threat detection method, built and tested entirely in my own lab.

## Visuals

![SOC & SIEM Threat Detection, visual 2](../images/05-soc-siem-threat-detection-2.jpg)

![SOC & SIEM Threat Detection, visual 3](../images/05-soc-siem-threat-detection-3.jpg)

![SOC & SIEM Threat Detection, visual 4](../images/05-soc-siem-threat-detection-4.jpg)

![SOC & SIEM Threat Detection, visual 5](../images/05-soc-siem-threat-detection-5.jpg)

---

Project page: [SOC & SIEM Threat Detection](https://sites.google.com/view/faridur-rahman-cyber/cybersecurity-projects/project-05-soc-siem-threat-detection)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
