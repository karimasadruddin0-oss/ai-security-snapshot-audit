# Enterprise AI Security Snapshot Audit
## AI Customer Support Assistant Security Assessment

**Student:** Karima Sadruddin  
**Course:** Intro to Machine Learning SS - 14599  
**Assessment date:** December 3, 2026  
**Overall risk rating:** Moderate

---

## 1. Executive Summary

This snapshot audit reviews a hypothetical AI Customer Support Assistant that uses a large language model (LLM) to answer customer questions using the company's FAQ database and product catalog. The system is intended to provide fast, accurate support while protecting sensitive information and maintaining reliable service.

The assessment identifies **prompt injection** as the highest-priority threat because malicious or manipulated input could cause the assistant to ignore its intended instructions, expose information, or produce unsafe responses. Data disclosure and data poisoning are also relevant risks. The overall inherent risk is rated **Moderate** for this classroom scenario.

This is a preliminary, scenario-based assessment—not a penetration test, compliance certification, or verification of deployed controls. Controls listed below are recommended safeguards; they should not be interpreted as already implemented unless independently verified.

## 2. System Overview

### Purpose
Provide customers with quick answers about company products, policies, and support topics.

### High-level data flow
1. A customer submits a question.
2. The application validates and classifies the input.
3. The assistant retrieves relevant information from the company FAQ database and product catalog.
4. The LLM generates a response grounded in the retrieved content.
5. Output checks run before the answer is returned to the customer.
6. Security-relevant events are logged with appropriate privacy protections.

### In-scope components

| Component | Description | Security considerations |
|---|---|---|
| LLM | Model generates natural-language support answers. Provider/model/version are not specified in this scenario. | Prompt injection, unsafe output, model/provider dependency |
| Company FAQ Database | Approved support policies and frequently asked questions. | Integrity, access control, sensitive content |
| Product Catalog | Product descriptions, availability, and related details. | Integrity, stale or manipulated records |
| Customer Questions | User-provided requests and context. | Untrusted input, personal data, prompt injection |

**Assumption:** The system uses retrieval-augmented generation (RAG) or an equivalent mechanism to provide FAQ and catalog context to the LLM. The exact architecture and deployed safeguards have not been supplied.

## 3. Threat Matrix

Risk ratings are qualitative scenario estimates. Likelihood and impact should be reassessed using architecture details, testing, and operational evidence.

| Threat | Example scenario | Likelihood | Impact | Risk |
|---|---|---:|---:|---|
| Prompt Injection | A customer embeds instructions that attempt to override system rules or retrieve restricted content. | High | High | **High** |
| Data Disclosure | The assistant reveals personal, internal, or confidential information in a response. | Medium | High | **Medium** |
| Data Poisoning | Incorrect or malicious content is added to the FAQ or product catalog and influences answers. | Medium | Medium | **Medium** |
| Hallucination / Inaccurate Answer | The model invents a policy, price, or product detail. | Medium | Medium | Medium |
| Service Disruption | Excessive or abusive requests consume capacity or make support unavailable. | Low | Medium | Low–Medium |

### Priority finding
Prompt injection is the highest identified risk. Customer questions and retrieved documents must be treated as untrusted content; neither should be allowed to override the assistant's trusted instructions or authorization rules.

## 4. Recommended Security Controls

The following are recommended controls for this scenario. Their implementation status must be confirmed by the system owner.

| Control area | Recommended safeguard | Evidence to verify |
|---|---|---|
| Input validation | Normalize inputs, enforce size/rate limits, detect suspicious instruction patterns, and treat customer text as untrusted. | Validation rules, abuse tests, rate-limit configuration |
| Prompt and retrieval security | Separate trusted system instructions from retrieved content; delimit retrieved text; prevent retrieved content from issuing tool instructions. | Prompt templates, retrieval tests, adversarial test results |
| Access control | Apply least privilege to FAQ/catalog access; enforce authorization outside the LLM; do not rely on the model to make access decisions. | IAM roles, service-account permissions, access reviews |
| Data protection | Minimize personal data sent to the model; redact sensitive fields; encrypt data in transit and at rest; define retention limits. | Data-flow diagram, encryption settings, retention policy |
| Output monitoring | Validate answers against approved sources; block or escalate sensitive disclosures and unsafe responses; provide a safe fallback. | Output policies, test cases, escalation records |
| Audit logging | Record request IDs, model/version, retrieval references, control outcomes, and errors without unnecessarily logging sensitive content. | Sample logs, retention/access settings |
| Data integrity | Restrict who can edit FAQ/catalog content; review changes; version and approve source data. | Change history, approval workflow, source owners |
| Availability | Apply rate limits, quotas, timeouts, retry limits, and a human-support fallback. | Load tests, alert rules, incident runbook |

## 5. Governance and Validation Plan

Before production use, the system owner should:
- Assign an accountable business owner and technical owner.
- Document the model provider, model name/version, hosting location, and update process.
- Inventory data fields and classify customer and company information.
- Run prompt-injection, data-disclosure, hallucination, and abuse tests before release and after significant changes.
- Review logs and access permissions periodically.
- Define an incident process for unsafe answers, suspected disclosure, and service disruption.

## 6. Audit Conclusion

The AI Customer Support Assistant can provide business value through faster responses and consistent access to support information. Based on the limited scenario details, the overall snapshot rating is **Moderate**, with prompt injection the top priority. This rating is preliminary and reflects identified risks before confirmation of control effectiveness.

The most important next steps are to strengthen prompt and retrieval boundaries, enforce access control outside the model, minimize sensitive data exposure, and expand security testing and monitoring. A follow-up assessment should verify the actual architecture and collect evidence that the recommended controls operate effectively.

## 7. AI Use Disclosure

> AI-assisted tools were used to support the development of this project. All outputs were reviewed, validated, and edited by the student prior to submission. The student accepts responsibility for the accuracy and completeness of the final deliverables.

---

*Educational use: This document is a classroom security snapshot based on a hypothetical system. It is not a formal audit opinion, penetration-test report, or guarantee of security.*
