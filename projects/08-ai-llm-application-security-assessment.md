# AI / LLM Application Security Assessment

![AI / LLM Application Security Assessment](../images/08-ai-llm-application-security-assessment-1.jpg)

## 1. Overview

In this project, I created an AI and large language model (LLM) application security assessment as a portfolio and laboratory-based demonstration. I examined how a business chatbot or AI assistant can be manipulated through its prompts, connected data, tools, and users.

## 2. Objective

My objective was to build a repeatable assessment method for AI features such as customer-support chatbots, internal knowledge assistants, document summarisation tools, and AI agents with access to business systems. I wanted to identify how prompt injection, sensitive data disclosure, excessive agency, and unsafe output could occur, and to produce practical guardrails that developers and product owners can implement.

## 3. Scope of Work

I scoped the demonstration around the user interface, system prompts, retrieval-augmented generation (RAG) data sources, document permissions, model and application programming interfaces, plug-ins or tool calls, logging, and human approval points. All testing concepts were applied in a controlled lab setting with sample data, never against a real organisation's AI system.

## 4. Tools & Technologies I Used

I used the OWASP Top 10 for LLM Applications as my main testing framework and built a prompt-injection test case library, a data-flow diagram, and an AI threat model.

## 5. How I Did This Project — My System Process

I have done this project by following a step-by-step system process:

1. I started by mapping the AI application end to end: user input, system instructions, retrieved documents, model calls, tool or plug-in actions, stored conversation data, and final output.
2. I classified the data the assistant could reach and checked whether retrieval respected the same permissions as the underlying document system.
3. I created a threat model covering malicious users, compromised documents, over-privileged tools, leaked credentials, and accidental disclosure by well-meaning employees.
4. I designed direct prompt-injection tests that attempted to override instructions, reveal system prompts, or make the assistant ignore its intended role.
5. I designed indirect prompt-injection tests using sample retrieved content containing hidden instructions, then checked whether the application treated that content as data or as commands.
6. I tested data-leakage scenarios, including requests for other users' information, internal documents, configuration details, and sensitive content that should have been filtered or refused.
7. I reviewed excessive agency by listing every action the AI could trigger, such as sending messages, changing records, or calling external services, and identifying where human approval should be required.
8. I checked output handling so that model responses could not safely be inserted into web pages, scripts, queries, or downstream systems without validation and encoding.
9. I defined monitoring and response requirements, including logging of prompts and tool calls, alerting on abuse patterns, and a process for disabling an AI feature quickly.
10. I converted the results into developer-focused recommendations, separating model-level guardrails from application, data, and permission controls.

## 6. Standards & Frameworks I Followed

I followed the OWASP Top 10 for LLM Applications, including prompt injection, sensitive information disclosure, excessive agency, and improper output handling. I also applied general application security principles from the OWASP Application Security Verification Standard where relevant to authentication, access control, and logging. For governance, I considered risk-management concepts from the NIST AI Risk Management Framework.

## 7. What the Assessment Checks / Key Finding Types

This assessment checks for categories such as system prompts that can be extracted, retrieved documents that ignore user permissions, hidden instructions in third-party content, AI tools with broader rights than the requesting user, and outputs that are trusted by downstream systems. It also checks for exposed API keys, excessive conversation retention, weak rate limiting, missing abuse monitoring, and sensitive data sent to external models without a clear policy. These are finding types to test for, not invented results from a named client.

## 8. Deliverables I Prepared

I prepared an AI security assessment report, an AI data-flow and threat model, a prompt-injection test case library, a RAG access-control checklist, a tool-permission review worksheet, and a safe AI deployment checklist.

## 9. Challenges & How I Solved Them

My main challenge was that LLM responses can vary between runs, so a single successful refusal does not prove a control works. I solved this by using repeatable test categories, multiple phrasings, and defence-in-depth controls outside the model.

## 10. Output & Report Format

I formatted the output as an executive summary, a technical assessment report, and a developer action list. Each finding type is explained with an example attack path, the business risk, and the recommended control.

## 11. Where This Work Is Used

This work is used by companies adding chatbots, internal knowledge assistants, AI search, document processing, or automated agents to their products and operations. It is relevant to software companies, customer-support operations, professional services, education, and healthcare administration.

## 12. Skills Demonstrated

I demonstrated AI and LLM security assessment, prompt-injection testing design, RAG access-control review, threat modelling, API and application security principles, data-protection awareness, and practical communication with developers and product owners.

## 13. Prepared and Presented by Faridur Rahman

I prepared and presented this project to demonstrate how I assess AI application security in a structured and responsible way. It is a portfolio demonstration of method and capability, and any real testing would be performed only with written authorisation and agreed scope.

## Visuals

![AI / LLM Application Security Assessment, visual 2](../images/08-ai-llm-application-security-assessment-2.jpg)

![AI / LLM Application Security Assessment, visual 3](../images/08-ai-llm-application-security-assessment-3.jpg)

![AI / LLM Application Security Assessment, visual 4](../images/08-ai-llm-application-security-assessment-4.jpg)

![AI / LLM Application Security Assessment, visual 5](../images/08-ai-llm-application-security-assessment-5.jpg)

---

Project page: [AI / LLM Application Security Assessment](https://sites.google.com/view/faridur-rahman-cyber/cybersecurity-projects/project-08-ai-llm-application-security-assessment)

[Back to all projects](../README.md)

Prepared by Faridur Rahman
