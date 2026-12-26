# DevSecOps & Container Security

![DevSecOps & Container Security](../images/09-devsecops-container-security-1.jpg)

## 1. Overview

In this project, I built a DevSecOps and container security assessment as a portfolio and laboratory-based demonstration. I focused on finding security problems early in the software delivery process, before vulnerable code, dependencies, secrets, or container images reach production.

## 2. Objective

My objective was to create a secure software pipeline model covering source code, dependencies, build systems, container images, deployment configuration, and runtime protection. I wanted to demonstrate how static analysis, dependency scanning, secrets detection, image scanning, and policy checks work together.

## 3. Scope of Work

I scoped the demonstration around a sample application repository, continuous integration and delivery pipeline, Docker image build, container registry, Kubernetes deployment configuration, and cloud or server runtime settings. The work was performed in a lab pipeline with sample code and images, not on any real organisation's production system.

## 4. Tools & Technologies I Used

I used GitHub Actions pipeline concepts, static application security testing (SAST), software composition analysis (SCA) for dependencies, dynamic application security testing (DAST) concepts, and secrets scanning. For containers, I used Docker hardening principles, Trivy-style image and filesystem scanning concepts, and Kubernetes security configuration review. I also considered software bills of materials (SBOMs), image signing, least-privilege pipeline credentials, and vulnerability severity scoring using CVSS and exploitability context.

## 5. How I Did This Project — My System Process

I have done this project by following a step-by-step system process:

1. I started by mapping the delivery path from a developer's commit through code review, build, testing, image creation, registry storage, deployment, and runtime monitoring.
2. I reviewed repository protections, including branch rules, required reviews, ownership of sensitive files, and restrictions on who could change pipeline definitions.
3. I added secrets-scanning concepts to detect passwords, tokens, and private keys before they were committed or published in build artefacts.
4. I configured SAST checks for common code weaknesses and tuned the approach so that high-confidence, high-impact findings were presented first.
5. I added SCA checks to identify vulnerable open-source dependencies, outdated components, and licence or maintenance risks, supported by an SBOM.
6. I reviewed the Dockerfile and base image, checking for unnecessary packages, root-user execution, exposed ports, and unpinned image versions.
7. I scanned the container image for operating-system and language-package vulnerabilities and defined which severities should block promotion to production.
8. I reviewed Kubernetes configuration for privileged containers, resource limits, network policies, service-account permissions, and secret handling.
9. I checked pipeline credentials and permissions so that build jobs received only the access they needed and could not modify unrelated environments.
10. I created a vulnerability triage process that combined severity, exploitability, exposure, and fix availability, then assigned remediation through normal development workflow.

## 6. Standards & Frameworks I Followed

I followed secure development and DevSecOps principles aligned with the NIST Secure Software Development Framework (SSDF) and OWASP guidance for application and container security. I used CIS Docker and Kubernetes Benchmark concepts for configuration hardening. For vulnerability prioritisation, I considered CVSS together with real-world exploitability and exposure, rather than treating every scanner finding as equal.

## 7. What the Assessment Checks / Key Finding Types

This assessment checks for finding categories such as secrets committed to repositories, vulnerable dependencies, unsafe code patterns, outdated base images, containers running as root, privileged Kubernetes workloads, and pipeline tokens with excessive permissions. It also checks for missing branch protection, unsigned or untraceable artefacts, publicly exposed registries, absent network policies, and vulnerabilities that are detected but never assigned for fixing. These are categories I test for in the lab model, not invented results from a named client.

## 8. Deliverables I Prepared

I prepared a DevSecOps assessment report, a secure pipeline design, a container hardening checklist, a Kubernetes configuration review worksheet, and a vulnerability triage process.

## 9. Challenges & How I Solved Them

My main challenge was scanner noise: too many low-value findings cause developers to ignore security tools. I solved this by prioritising exploitable and exposed issues, suppressing only documented false positives, and setting clear blocking rules for critical risks. Another challenge was securing the pipeline itself, because a compromised build system can insert malicious code into trusted software. I addressed this through least-privilege credentials, protected pipeline definitions, and artefact traceability.

## 10. Output & Report Format

I formatted the output as an executive summary, a technical pipeline assessment, and a prioritised remediation backlog. Findings are grouped by code, dependencies, secrets, images, deployment, and runtime. Each recommendation explains the risk, the pipeline stage where the control belongs, and whether it should warn, block, or require an approved exception.

## 11. Where This Work Is Used

This work is used by software companies, SaaS providers, fintech and health-technology teams, and any organisation deploying applications through automated pipelines or Kubernetes. It supports customer security reviews, secure software supply-chain expectations, and faster remediation of newly disclosed vulnerabilities.

## 12. Skills Demonstrated

I demonstrated DevSecOps design, SAST, DAST, and SCA concepts, secrets scanning, Docker and Kubernetes hardening, software supply-chain security, vulnerability triage, pipeline permission review, and developer-focused security communication.

## 13. Prepared and Presented by Faridur Rahman

I prepared and presented this project to demonstrate how I build security into software delivery in a practical and structured way. It is a portfolio demonstration of method and capability, and any real engagement would be performed only with written authorisation and agreed scope.

## Visuals

![DevSecOps & Container Security, visual 2](../images/09-devsecops-container-security-2.jpg)

![DevSecOps & Container Security, visual 3](../images/09-devsecops-container-security-3.jpg)

![DevSecOps & Container Security, visual 4](../images/09-devsecops-container-security-4.jpg)

![DevSecOps & Container Security, visual 5](../images/09-devsecops-container-security-5.jpg)

---

Project page: [DevSecOps & Container Security](https://sites.google.com/view/faridur-rahman-cyber/cybersecurity-projects/project-09-devsecops-container-security)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
