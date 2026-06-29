# HarnessIQ

**AI Quality Engineering Platform** — extending Quality Engineering into Harness Engineering. We move QA from a manual testing function to an intelligent quality platform that keeps pace with AI-driven delivery.

## Team

- **Diraviya (Dia) Balachandran**
- **Sri Vidhya Selvaraju**
- **Bhumika Gohiya**
- **Vaishnavi Nakkonda**

## The Pitch

As code velocity rises with AI, QA is becoming the bottleneck. Manual test design and regression cannot keep up with rapid release cycles, and quality context is scattered across tools, teams, and tribal memory.

**HarnessIQ** gives QA a way to lead in the agentic era—not react to it. We define a seven-stage quality pipeline where human judgment sets the rules and agents do the heavy lifting:

1. **QA Spec** — A JIRA ticket triggers our Acceptance Criteria skill, which parses requirements, maps service impact, and produces Given/When/Then scenarios with risk tags. Nothing moves forward until a QA Lead approves.
2. **Build + Test-Gen (parallel)** — Coding and test-generation agents run against the approved spec. Unit tests gate every commit; a gap report flags missing coverage before the PR opens.
3. **PR Pipeline** — E2E tests run in deployed environments with real selectors. Merge is blocked until all checks pass and coverage floors are met.
4. **Pre-Release** — Integration, regression, and data-event validation for high-risk and A/B changes, with explicit QA sign-off.
5. **Production** — Monitoring and anomaly detection; quality gates already ran upstream.

The result: one source of quality truth, shift-left defect detection, and test cycle time compressed from days to hours—making agentic engineering trustworthy at scale.

## Problem Statement

QA teams face slow, manual test design, fragmented quality knowledge, and delivery drag as AI accelerates development. Without structured quality gates, agents test code—not requirements—while coverage gaps and false confidence slip into production.

## Solution Summary

HarnessIQ embeds QA ownership into the delivery pipeline through agent-legible specs, automated test generation, enforced coverage floors, and human approval gates at every critical stage. Our hackathon deliverable includes the **Acceptance Criteria skill** (`SKILL.md`), which turns user stories and JIRA tickets into crisp, testable Given/When/Then scenarios.

## Repository Contents

- `SKILL.md` — Acceptance Criteria skill for generating testable scenarios from user stories and JIRA tickets
- `HarnessIQ_Presentation.pptx` — Full pitch deck with pipeline architecture and security guardrails

## Presentation

- Slides: `HarnessIQ_Presentation.pptx`
