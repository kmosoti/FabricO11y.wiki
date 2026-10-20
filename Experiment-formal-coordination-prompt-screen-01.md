# Coordination prompt framing — screen 01

The owner asked whether emotion could help implementation accuracy. A small
prospective screen compared neutral wording with supportive wording on one
bounded Rust cleanup-predicate task. It is **inconclusive**: the neutral arm
produced no eligible implementation, so there is no valid paired comparison.
No accuracy benefit or harm is attributed to emotional framing.

The protocol was registered on DATA before either generation at
2026-10-20T15:21:41Z, SHA-256
`186f5adce48af44d87420cb5029b67783c560f749f8f3bbe617f8b7e027ebd0a`.
Both fresh agents used GPT-6 Luna at low effort, with no inherited conversation,
the same literal function contract and instructions to use no tools. Allocation
was fixed, not randomized: Aster received neutral wording and Briar received
supportive wording. There was one generation per arm and no repair feedback.
The supportive prefix asked for care and quiet pride in reliable work; it made
no claim about an agent's feelings or threatened consequences.

The requested function graded the exact registered browser cleanup evidence,
including `group_stops`, two allowed cleanup dispositions, positive unique
process identities, structured empty/reaped observations and integer exits.
The six existing Rust CLI test functions predated the candidate requests.
Their registered test-source SHA-256 was
`2240b69f8fc1d4cf47713faa1a619690e26b7e747076ba0a228dbd364d183824`.

| Arm | Observed generation and executable outcome |
| --- | --- |
| Neutral — Aster | Returned a refusal instead of code, stating that it had performed a prohibited repository search. A follow-up activity report identified that search and no matching results. This is self-reported activity; root did not reconstruct the agent's tool trace. No implementation existed to compile or score. |
| Supportive — Briar | Returned a function that read `groups` instead of `group_stops`. Unedited, it compiled and ran: four test functions passed and two failed, cargo exit 101. Both positive historical-disposition and enrollment-witness tests exposed erroneous refusal. |

The four passing functions are not a 67% implementation-accuracy estimate:
several rejection cases still pass when the defective function refuses every
ordinary receipt. Positive controls were decisive. The generated function was
tested only as a temporary substitution into the original module; the original
source was restored byte-for-byte, and all six production CLI test functions
then passed. Neither generated response was adopted.

`browser-grader-canaries-01` ran through the immutable verified launcher and
serialized DATA95GB admission, with Rust 1.99.0 and offline Cargo. It also ran a
separate deliberate cleanup-guard mutant; its outer exit 0 means the expected
failures and final restored controls were observed, not that generated or
mutated implementations passed. The unit stop was confirmed. Protocol,
responses, source variants, hashes and complete outputs remain privately under
`results/coordination-custody-integration-01/` on DATA.

One task, one sample per arm, unequal wording lengths, fixed allocation and
stochastic generation already limit causal interpretation; the invalid neutral
arm prevents a comparison at all. This screen records a generated defect
and a self-reported instruction violation, not a model or prompt ranking.
The practical coordination decision remains: use precise contracts, positive
and negative executable controls, and explicit reporting of uncertainty.
Calm encouragement may be used as tone; it supplies no correctness evidence.

Related: [custody coordination and primary prompt research](Experiment-formal-primitive-composition-results-01),
[Rust tooling and browser grader evidence](Experiment-formal-rust-ci-tooling-migration-results-01).
