---

## CS 330 - Computational Graphics and Visualization Reflection

### 1. How do I approach designing software?
I start by breaking a system into modular pieces—separating rendering, shaders, geometry, and input—before wiring up interactions. Working on the 3D scene sharpened my planning around coordinate spaces, lighting/material structure, and relative file paths so a build doesn't break when moved. In future work, I'll keep folder layouts self-contained and document architecture choices upfront so code is easier to hand off or revisit.

### 2. How do I approach developing programs?
I build incrementally and verify one layer at a time—getting geometry on screen first, then textures, camera controls, and collision/state logic. Iteration mattered most when tracking down broken includes, archive extraction issues, and mismatched configurations across milestones. Over the course of the project, I shifted from patching symptoms to isolating root causes in the build output and keeping changes scoped to small, testable steps.

### 3. How can computer science help me in reaching my goals?
Computational graphics builds practical mental models for spatial math, performance trade-offs, and debugging complex state—skills that carry straight into upper-level CS courses and systems work. Professionally, combining low-level troubleshooting and hardware/network experience with structured software practices helps bridge field diagnostics, industrial controls/instrumentation, and infrastructure roles.










## CS 305 - Software Security Reflection

### Client & Software Requirements
Artemis Financial needed a review of its software security posture to identify vulnerabilities, harden application handling, and align development practices with secure coding standards.

### Secure Coding Strengths & Business Value
During the assessment, I focused on mapping security findings back to concrete code and configuration risks rather than treating them as abstract checklists. Coding securely protects customer trust, reduces breach and remediation costs, and keeps financial software compliant and resilient.

### Challenging & Helpful Parts of the Assessment
Triaging findings and verifying which issues were real exploitable paths versus noise was the hardest part, while structured review steps made it much easier to prioritize fixes systematically.

### Security Layers & Future Mitigation
I strengthened security across layers—transport, integrity checks, and configuration hardening—such as enforcing HTTPS, certificate handling, and SHA-256 checksum verification. Going forward, I would pair automated scanners with threat modeling and dependency checks to pick mitigations proportional to risk.

### Verification & Post-Refactor Testing
I confirmed functionality and security by re-running builds, testing expected workflows after changes, and re-scanning dependencies and configurations to make sure refactoring didn't introduce regressions or new exposures.

### Reusable Tools & Practices
OWASP Maven Dependency-Check, keytool/certificate workflows, checksum validation, and repeatable security checklists are all practices I can carry straight into future coursework and engineering work.

### What I Would Show Employers
I would walk employers through the Practices for Secure Software Report alongside concrete refactoring examples (like HTTPS enforcement and integrity verification) to show both vulnerability analysis and hands-on remediation.
