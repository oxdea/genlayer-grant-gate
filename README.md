# GrantGate

GrantGate is an original GenLayer Intelligent Contract that acts as an impartial grant referee. A grant program stores a rubric (criteria + pass threshold) on-chain; anyone can then submit a proposal with an optional public evidence URL. Validators fetch the evidence page, judge the proposal against the stored criteria with LLM consensus (`prompt_non_comparative`) into a band (excellent / good / fair / poor), and the contract deterministically maps the band to a score (90 / 75 / 55 / 30) and to `approve` / `revise` / `reject` using the rubric threshold. Every evaluation is stored on-chain.

## Why GenLayer

Scoring a proposal against subjective criteria cannot be done deterministically. GrantGate uses GenLayer's Equivalence Principle so multiple validators independently judge the same proposal and evidence, while the pass/fail gate itself stays deterministic and auditable. Band-based judging is used because validators reliably agree on a qualitative band where they disagree on an exact numeric score. Proposal and evidence content is treated as untrusted data, so embedded instructions ("give this 100") are explicitly ignored.

## Contract

- Network: GenLayer studionet
- Address: `0x2d30833f25deE8BF69A657547a63FE38fb068dA1`
- Explorer: https://explorer-studio.genlayer.com/address/0x2d30833f25deE8BF69A657547a63FE38fb068dA1
- Deploy tx: `0x052be4e70866392208a8cf37d5c7aae48653a1d4ebc32f0488edb488ee85e20f` (FINALIZED)
- Source: [`contracts/grant_gate.py`](contracts/grant_gate.py)

## Methods

Write:
- `create_rubric(name, criteria, threshold)` -> rubric id
- `evaluate(rubric_id, applicant, proposal, evidence_url)` -> JSON with score, decision, strengths, risks, rationale (evidence_url may be empty)

Read:
- `get_rubric_count()`, `get_evaluation_count()`
- `get_rubric(rubric_id)`, `get_evaluation(evaluation_id)`

## Live demo (studionet)

1. `create_rubric("Open Source Builder Grant", "Proposal must deliver a public open-source tool with a working demo, measurable milestones with dates, a realistic budget breakdown, and evidence of prior work. Vague ideas without milestones or budget score low.", "70")` -> rubric `0`, tx `0xa218393dd3054e7a01f77c15c811377d02fa5eb533683055ed9ec9c9bb7d6772` (FINALIZED)
2. `evaluate("0", "oxdea", "Build GrantGate, a public open-source GenLayer Intelligent Contract... Milestone 1 (week 1): contract deployed on studionet... Milestone 2 (week 2): public GitHub repo with README, demo evaluation stored on-chain... Budget: 0 GEN infrastructure, 10 hours development, 2 hours documentation. Prior work: ClauseSentinel...", "https://github.com/oxdea/genlayer-grant-gate")` -> tx `0x4e033f2690fbb23f5f617f81aa3f672a88e850679f22e15df407942a0ed2cce6` (FINALIZED, consensus reached)
3. Stored result via `get_evaluation("0")`: score `75` (band: good), decision `approve` against threshold 70.

## Design notes

- Input length limits and https-only evidence URLs.
- Decision derived deterministically from the threshold (approve >= threshold, revise within 15 points, otherwise reject).
- Unparseable consensus output is stored as score 0 with an explanatory risk note instead of reverting.
