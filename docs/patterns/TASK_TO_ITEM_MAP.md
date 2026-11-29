# Task-to-item map

**Status: informative. Non-normative.** This document is not a checklist item, is not counted in the checklist, and is not part of an audit. It adds no requirement, no criticality and no verdict. It only routes a stated concern to the items that already exist in `STANDARD.md`.

Purpose: an entry point for a reader or an agent that arrives with a requirement rather than with a section number. Each row states a concern in a practitioner's words and names the items that address it.

An item named here is a question to verify, not a finding. Item text, criticality markers, the evidence requirement and the verdict rules are in `STANDARD.md` at the stated version, and nothing in this document overrides them. If this document and `STANDARD.md` disagree, `STANDARD.md` is correct.

Coverage at the time of writing: every item of sections 0 and A–K appears in at least one row. Coverage is a property of this document, not a claim about the audited system.

| Concern as a practitioner states it | Items |
|---|---|
| The assistant states things nobody told it, or reports memories that were never stored | A4, F1, F4, F6, I1 |
| Logs, diagnostic text, prompts or code fragments end up stored and reused as memories | A3, A4, C8 |
| Keys, tokens, passwords or personal data have entered memory, logs or diagnostic output | A2, A7, I13 |
| External or user content can steer the assistant through memory (memory poisoning, injection via stored content) | A1, A6, E6, E7, E8, 0.7 |
| We cannot prove where a stored statement came from, or who authored it | A5, 0.2, F7, F8 |
| The same information accumulates as duplicates | B1, B2, B3, C7, H6 |
| Storage grows without bound; disk or index size is not controlled | C1, C2, C3, C5, C6, I9 |
| Data is present in the store but retrieval returns nothing | 0.3, 0.8, D5, E13, C4 |
| The assistant loses its memory, or its calibrated behaviour, after a restart | D5, I8, H3 |
| Fresh and irrelevant content displaces older relevant content | D1, D4, D7, D12, G7 |
| Short or conversational queries receive no memory at all | D2 |
| Users can raise the rank of their own records by flooding or keyword stuffing | D3, D1 |
| Retrieval returns content from an unrelated topic, or fills the result to avoid returning nothing | D9, G3 |
| Content from another user, tenant, chat or project appears in the answer | G1, G2, D11, G6 |
| The embedding model or the scoring path changed and retrieval degraded silently | D8, D10, C4 |
| Tuning thresholds or weights requires a code change | D6 |
| Context arrives cut mid-sentence, or code and tables arrive broken | E1, E4, E2 |
| Compression replaced the original, or a failed compression produced an empty record | B6, B4, E3 |
| The context window overflows, or token cost is not attributable to a block | E5, E11, 0.6, 0.6a |
| Records that must survive summarization and decay are being removed | E10 |
| An external artifact under discussion is confused with memory of its content | E12, I1 |
| The model's own output returns as if it were an external fact | F1, F2, F3, F5, F8, 0.4 |
| The assistant executes file, search or memory operations taken from response text | E9 |
| A deletion request must be honoured, and deletion must be real and reversible where required | I4, C4, I3 |
| After a failure we cannot restore, or restarts repeat without a known cause | I3, I5, I11 |
| Failures are silent: we learn about degradation from users, not from monitoring | B5, I2, I10, I12, I14 |
| Nobody knows how many stores exist, or which code actually runs against them | 0.1, 0.2, 0.5, 0.5a |
| The database locks up under load, or a migration applied only partly | H1, H2, H4 |
| Tests are green and the defect persists, or tests touch live data | 0.5a, H5, J3, J4 |
| Every change breaks something else, and cause cannot be attributed | J1, J2, J5, J6 |
| We want to question the assistant about its own memory state and interpret the answer correctly | I7, I15, I16 |
| An admin panel or console exposes memory without authentication | I6 |
| An external store changed its schema or semantics and we absorbed it silently | G4 |
| A first-written description is frozen and cannot be corrected on re-perception | G5 |

## Where a row leads

A row is a pointer. Read the named items in `STANDARD.md` at the current version; the item text, not the row, states what is required. Conduct and record the audit as `STANDARD.md` prescribes, and cite item identifiers, never rows of this document.

A concern that matches no row is not evidence that the standard does not cover it. This document is a shortcut written for convenience; the checklist is the standard.
