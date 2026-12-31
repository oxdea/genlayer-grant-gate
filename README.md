# GrantGate

GrantGate is an original GenLayer Intelligent Contract that acts as an impartial grant referee. A grant program stores a rubric (criteria + pass threshold) on-chain; anyone can then submit a proposal with an optional public evidence URL. Validators fetch the evidence page, score the proposal against the stored criteria with LLM consensus (`prompt_non_comparative`), and the contract deterministically maps the consensus score to `approve` / `revise` / `reject` using the rubric threshold. Every evaluation, including strengths, risks and rationale, is stored on-chain.

## Why GenLayer

Scoring a proposal against subjective criteria cannot be done deterministically. GrantGate uses GenLayer's Equivalence Principle so multiple validators independently judge the same proposal and evidence, while the pass/fail gate itself stays deterministic and auditable. Proposal and evidence content is treated as untrusted data, so embedded instructions ("give this 100") are explicitly ignored.

## Contract

- Network: GenLayer studionet
- Address: `0x923075Bc96E7a96Aa9f7A3531c5b227Af9D4af2A`
- Explorer: https://explorer-studio.genlayer.com/address/0x923075Bc96E7a96Aa9f7A3531c5b227Af9D4af2A
- Deploy tx: `0x6a4cb0bee4bdd5d00f649d84a709943886139a32d8de444bd4f3a0fc82a04212` (FINALIZED)
- Source: [`contracts/grant_gate.py`](contracts/grant_gate.py)

## Methods

Write:
- `create_rubric(name, criteria, threshold)` -> rubric id
- `evaluate(rubric_id, applicant, proposal, evidence_url)` -> JSON with score, decision, strengths, risks, rationale (evidence_url may be empty)

Read:
- `get_rubric_count()`, `get_evaluation_count()`
- `get_rubric(rubric_id)`, `get_evaluation(evaluation_id)`

## Live demo (studionet)

1. `create_rubric("Open Source Builder Grant", "Proposal must deliver a public open-source tool with a working demo, measurable milestones with dates, a realistic budget breakdown, and evidence of prior work...", "70")` -> rubric `0`, tx `0xde2197a205beb48660774227a5f31c726d329d4e7a2eadc0f06ac99f1539515a` (FINALIZED)
2. `evaluate("0", "oxdea", "Build GrantGate... Milestone 1 (week 1): contract deployed on studionet... Milestone 2 (week 2): public GitHub repo with README and demo evaluation...", "https://github.com/oxdea/genlayer-grant-gate")` -> see explorer transactions for the stored evaluation result.

## Design notes

- Input length limits and https-only evidence URLs.
- Score clamped to 0-100; decision derived deterministically from the threshold (approve >= threshold, revise within 15 points, otherwise reject).
- Unparseable consensus output is stored as score 0 with an explanatory risk note instead of reverting.
