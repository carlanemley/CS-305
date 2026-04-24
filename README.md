# CS305 Software Security  
## Artemis Financial Vulnerability Assessment

## Overview
This repo contains my CS305 work: a full vulnerability assessment and mitigation plan for Artemis Financial. The project shows how I identified security risks, improved secure communication, and applied secure coding practices to a financial web application.

---

## Client Summary: Artemis Financial
Artemis Financial is a financial services company that provides personalized planning, investment strategies, and insurance products. Because the application handles highly sensitive client data, secure communication and data protection are critical.

The company requested a security review of its web application to identify vulnerabilities that could expose customer data or weaken system integrity. The goal was to evaluate the existing codebase, identify risks, and recommend practical steps to improve overall security.

---

## Key Findings
During the manual review, I identified several critical vulnerabilities:

- Hardcoded database credentials  
- Missing input validation on REST endpoints  
- Insecure error handling (stack trace exposure)  
- Incomplete and unsafe database queries  
- Lack of authentication and authorization  
- Outdated and vulnerable dependencies  

Each finding includes its impact, where it appears in the code, and recommended mitigation steps.

Coding securely is important because it protects sensitive data, reduces the risk of breaches, and maintains user trust. For a financial company, strong security also supports compliance requirements and protects the organization’s reputation and long-term stability.

---

## Challenges and Insights
The most challenging part of the assessment was understanding how vulnerabilities connect. For example, weak input validation combined with unsafe database access significantly increases the risk of injection attacks.

This was also the most valuable part of the project. It reinforced the idea that attackers do not rely on a single flaw—they chain multiple weaknesses together. That perspective made the assessment more realistic and improved how I evaluate risk.

---

## Security Improvements
I strengthened the application by adding multiple layers of defense:

- Implemented input validation to reduce injection risk  
- Identified and rewrote insecure database access patterns  
- Highlighted missing authentication and authorization controls  
- Recommended dependency upgrades based on scan results  
- Improved error handling and logging practices  
- Emphasized secure communication using HTTPS and proper TLS configuration  

In future assessments, I would continue using tools like OWASP Dependency-Check, static analysis tools, and threat modeling techniques to identify vulnerabilities and determine the most effective mitigation strategies.

---

## Verification and Testing
After refactoring, I verified both functionality and security by:

- Running the application and testing endpoints (including `/hash`)  
- Reviewing code changes to ensure no regressions were introduced  
- Performing manual code analysis  
- Running dependency vulnerability scans  

This process ensured that the application remained functional while also improving its security. Rechecking the code after changes helped confirm that new vulnerabilities were not introduced during refactoring.

---

## Tools and Practices
Key tools and practices used in this project:

- OWASP Dependency-Check for identifying vulnerable libraries  
- Manual code review techniques to detect logic and design flaws  
- Secure error handling and logging strategies  
- Input validation and sanitization  
- Encapsulation and secure class design  

These tools and practices are directly applicable to real-world software development and security work.

---

## What I Can Show Employers
From this project, I can present:

- A complete vulnerability assessment report  
- A structured mitigation plan  
- Refactored and improved code  
- Dependency scan results and suppression file  

These artifacts demonstrate my ability to analyze a real codebase, identify and document security issues, apply secure coding practices, and verify that fixes are effective. They also show that I can approach problems from both a developer and a security perspective.
