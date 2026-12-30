# PulseReel | AI-Led Content Risk Detection & Intervention

**Detect broadly. Intervene narrowly.**

An AI Product Management case study exploring how a short-video platform can identify potentially unsafe physical-world mobilization early without unnecessarily restricting legitimate content.

**Portfolio focus:** AI product management · Trust & Safety · Human-in-the-loop AI · PRD development · AI evaluation

## Project Overview

| | |
|---|---|
| Domain | AI Product Management, Trust & Safety |
| Platform | Conceptual short-video platform; scenario assumes 60M Indian users aged 18–25 |
| Primary User | Content Safety Reviewer |
| Project Type | Conceptual product case study |
| Deliverables | V1 PRD and Product Overview Deck |

## The Problem

Virality is not the same as risk.

Rapidly growing content can encourage legitimate collective action or contribute to unsafe physical-world situations.

PulseReel faces two competing risks:

- **Act too late:** Potentially unsafe content receives large-scale algorithmic amplification.
- **Act too aggressively:** Legitimate content and collective action are unnecessarily restricted.

The challenge is to identify emerging safety concerns early while protecting legitimate expression.

## My Product Approach

I prioritized two automated detection gates for V1 while retaining human judgment for consequential safety decisions.

### Gate 1: Physical-World Mobilization Detection

An LLM-based classifier evaluates available content signals to identify potential collective physical-world action.

### Gate 2: Unusual Growth Detection

Share velocity is evaluated against comparable content baselines to identify unusual amplification.

### Human-Led Risk Assessment

Reviewers assess available context, information uncertainty and potential physical harm separately before selecting an intervention.

Automated detection determines review eligibility, not intervention.

## Key Product Decisions

| Decision | Rationale |
|---|---|
| Two-gate detection | Reduce initial implementation complexity and inference overhead. |
| Human-led risk assessment | Avoid treating AI predictions as definitive safety judgments. |
| Reel-specific intervention | Prevent blanket restrictions on legitimate content. |
| Time-bound recommendation limits | Ensure restrictions are temporary, reassessed and reversible. |
| Creator notification and appeal | Protect transparency and creator trust. |
| Defer automated event clustering | Keep V1 focused and operationally manageable. |

## Intervention Framework

Reviewers can select one of four actions:

- **Clear:** Continue normal distribution.
- **Monitor:** Reassess when additional evidence becomes available.
- **Temporary recommendation limit:** Exclude the reel from algorithmic recommendations without removing the content.
- **Escalate:** Route serious safety concerns to existing Trust & Safety procedures.

Temporary limits include a proposed 60-minute expiry, reassessment, controlled renewal and independent creator appeal.

## Product Requirements & Trade-offs

The V1 PRD documents functional and non-functional requirements, reviewer workflows, system dependencies, fallback mechanisms and access controls. The proposed scope balances detection accuracy, processing latency, inference costs and scalability while retaining human oversight.

## Measuring Success

| Metric | Proposed V1 Target |
|---|---:|
| Pre-action recommendation exposure | 20% reduction |
| Warranted escalation rate | ≥70% |
| Gate 1 precision | ≥85% |
| Gate 1 recall | ≥90% |
| End-to-end safety detection recall | ≥90% |
| State 3 review initiation | ≥95% within 15 minutes |
| Incorrect intervention rate | ≤5% |
| Unauthorized restriction extensions | Zero |

All targets are proposed hypotheses, not achieved or validated product outcomes.

## Validation & Rollout

1. Offline evaluation
2. Shadow-mode deployment
3. Controlled rollout
4. Gradual expansion

Expansion depends on detection quality, reviewer capacity, product effectiveness and intervention safeguards.

## Project Deliverables

- [View Product Requirements Document (PRD)](./PulseReel_%20Fast-Mobilizing%20Content%20Detection%20%26%20Response.docx.pdf)
- [View Product Overview Deck](./PulseReel_Overview_Deck.pptx.pdf)

## Skills Demonstrated

`AI Product Strategy` `Product Prioritization` `Human-in-the-Loop AI` `Responsible AI` `Trust & Safety` `LLM Evaluation` `Product Metrics` `Risk Management` `PRD Development`

---

*This is a conceptual product case study developed as part of my AI Product Management learning journey. The proposed solution, assumptions and numerical targets require validation before production deployment.*

---

[Sonika Dalakoti — GitHub profile](https://github.com/sonikadalakoti) · [Product portfolio](https://whr.bio/sonikadalakoti)
