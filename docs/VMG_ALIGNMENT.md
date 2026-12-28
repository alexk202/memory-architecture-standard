# MAQS and Verifiable Memory Governance (VMG) — alignment and gap analysis

**Status:** non-normative. This document changes the status of no checklist
item and admits nothing.
**MAQS version mapped:** 1.11 (2026-12-06), 102 items.
**Later change:** MAQS 1.12 admits C-2026-12-07-04 as item C9 on measured
lineage, which closes the identifier-addressed half of the VF gap below
(absence verified against the deletion request). The mapping itself has not
been redone and stays pinned to 1.11.
**Source:** Zehao Lin, Xixuan Hao, Renyu Fu, Shaobo Cui, Kai Chen, Chunyu Li,
Zhiyu Li, Feiyu Xiong, *A Survey on Long-Term Memory Security in LLM Agents:
Attacks, Defenses, and Governance Across the Memory Lifecycle*,
arXiv:2604.16548, **version v6 (2026-11-23)**. The mapping is pinned to that
version, as an audit is pinned to a commit; a later version that changes the
framework section invalidates the mapping, not the standard. No conference
venue is listed on the arXiv record, so none is claimed here.

**Codes:** WA, PV, PS, RB and VF are the survey's own notation.

---

## 1. The five VMG primitives, as the survey states them

| Code | Primitive | Requirement |
|---|---|---|
| **WA** | Write Authorization | An entry entering memory comes from an authenticated source and passes an authorization check before consolidation. |
| **PV** | Provenance Visibility | Each entry keeps a traceable lineage record back to its originating write, through any summarization or merging. |
| **PS** | Principal-Scoped Retrieval | Retrieval returns only entries whose authorized scope includes the requesting principal. |
| **RB** | Rollbackability | Retained recovery points can restore memory while still respecting current erasure and access-control constraints. |
| **VF** | Verified Forgetting | After deletion, the chance of reconstructing the target content through accessible channels is bounded. |

Two of these are narrower than they first read, and the difference matters for
the mapping. RB is not "restore a prior state": it is restore **that does not
reinstate what has since been erased**. VF is not "deletion is complete": it
bounds the **probability of reconstruction through any accessible channel**,
which is a security property established by attack, not by reading an
architecture.

---

## 2. Mapping

### WA — Write Authorization

- **Covered:** A1 (trust filter on every external source), A2 (secrets before
  indexing), A3 (service content), A5 (provenance on all write channels), A6
  (trust zones), A7 (multimodal), B1–B6 (idempotency, semantic key,
  transactional multi-store write, non-silent failure), 0.4 (feedback channels
  identified), 0.7 (privileged prompt entry points).
- **Partially covered:** F1, F7 and F8 bound unauthorized *model-output*
  writes, and F5 additionally forbids retrieval from persisting the query
  itself in the searched store — a write with no authorized source at all.
  Both are framed as anti-recursion and side-effect discipline, not as an
  authorization policy.
- **Not covered:** no item requires that an authorization *decision* be
  recorded and attributable before consolidation. MAQS requires that the write
  be validated, not that the decision be auditable afterwards.

**Assessment:** the write path is the densest part of MAQS; what is absent is
the recorded decision, not the control.

### PV — Provenance Visibility

- **Covered:** A5 (source, time, authoring agent, session, on every channel
  including sync, attachments and plugins), 0.1–0.3 (store map, read/write
  ownership, key consistency), 0.8 (retrieval-path completeness), E6 and F7
  (trust level preserved or downgraded through compression, never upgraded),
  E12 (an external artifact stays distinguishable from memory, with factual
  precedence to the current artifact).
- **Partially covered:** C4 requires derived representations to follow the
  source, verified by set-difference rather than by migration stamps — lineage
  pressure, not a lineage query.
- **Not covered:** nothing requires that the chain from an entry back to its
  originating write remain **resolvable after summarization and merge**. F3
  bounds compression depth and requires provenance awareness; it does not
  require the chain to be queryable.

**Assessment:** capture is mandatory, traversal is not.

### PS — Principal-Scoped Retrieval

- **Covered:** G1 (a boundary must distinguish two independently testable
  scopes, proven by negative fixtures), G2 (cross-scope transfer only through
  an explicit channel), D11 (per-scope filtering before the top-K cut), A3
  (service records invisible to every reader, cross-scope scans included).
- **Deliberately out of scope:** an identity model (user / agent / tenant) as a
  first-class retrieval constraint, and ACL-aware recall. Per
  `docs/ADMISSION_CRITERIA.md` §1 MAQS is not an access-control framework; it
  checks that a boundary exists, is non-degenerate and is testable, and leaves
  the policy behind it to the system.

**Assessment:** this is a boundary of scope, not a gap to close. Recording it
as a gap would invite the standard to grow into compliance work.

### RB — Rollbackability

- **Covered:** I3 (backups regular, restore verified by drill, integrity check
  and row counts after copy, sidecar state controlled), H4 (migrations
  idempotent, with backup and dry-run, partial application excluded or
  detectable), I4 (soft deletion with a tested recovery path where
  recoverability is required), J5 (one change per commit, rollback of a step
  does not pull adjacent ones).
- **Partially covered:** C4 keeps derived representations in step with the
  source, which is what makes a restore consistent rather than partial.
- **Not covered:** two things. A restore that returns primary **and** derived
  stores to one consistent point is nowhere required — I3 verifies that a copy
  restores, not that the system does. And nothing forbids a restore from
  **reinstating records deleted under an erasure request**, which is the
  constraint VMG puts at the centre of RB.

**Assessment:** the operational discipline is present; the interaction between
recovery and erasure is the sharpest finding of this mapping. It is also the
one with a plausible memory-architecture character rather than a compliance
character: a recovery path that silently resurrects suppressed records is a
defect class, verifiable by restoring a copy and diffing against the deletion
log.

### VF — Verified Forgetting

- **Covered:** C4 (deletion of a record is reflected in all derived
  representations, order defined and enforced, verified by set-difference), C1
  (retention policy per store), I4 (hard deletion only where security, privacy
  or legal policy requires it).
- **Not covered:** no item requires a **defined deletion cascade with
  post-deletion verification across every store and derivative** as an audit
  step with its own evidence. C4 demands sync; it does not demand proof of
  absence.
- **Deliberately out of scope:** the bounded-reconstruction half of VF. A
  statement about the probability of reconstructing deleted content through
  accessible channels is established by attack and measurement, not by reading
  an architecture, and fails §2.4 (verifiable by auditor) in the form the
  survey gives it.

**Assessment:** the weakest of the five on the architectural half, and the
clearest candidate. The security half belongs to the survey, not here.

---

## 3. Coverage summary

| Primitive | Architectural coverage | What is actually missing |
|---|---|---|
| WA | high | the recorded, attributable authorization decision |
| PV | high | lineage resolvable after summarization and merge |
| PS | high within MAQS scope | nothing — identity policy is out of scope by §1 |
| RB | medium | consistent restore across derived stores; restore vs erasure |
| VF | low–medium | deletion cascade with proof of absence |

---

## 4. Candidates sent to the queue

Four candidates went to `docs/CANDIDATE_QUEUE.md` as
**C-2026-12-07-01 … C-2026-12-07-04**.

None of them can enter a release as it stands. A framework in the literature
is not a measured incident: all four fail §2.5 and sit in the queue until an
incident with measurements appears, which is the same bar every other
candidate passes. Admitting items because a survey names them would remove the
one property that distinguishes this checklist from the surveys.

Two halves of VMG were **not** turned into candidates, by §1: the
principal/ACL policy model (PS) and bounded reconstruction after deletion (VF).

---

## 5. What MAQS carries that VMG does not

- The closed-loop model with **both** closures, including
  RETRIEVAL → RETRIEVAL: a ranking signal fed by its own past outcomes
  concentrates retrieval and shrinks the reachable set, with no content
  re-entering memory and therefore nothing for a feedback-contamination check
  to find (§1, D14).
- Silent degradation as a first-class subject: a control that reports success
  and can never fire (0.5a), a threshold calibrated so that it cannot separate
  true matches from noise (D1), a ranking field that consumes itself (D13),
  blind truncation (E1), a diagnostic record that confirms itself (I16).
- A mandatory system map and a preparation protocol (0.1–0.8, P1–P11),
  including the rule that analysis runs on a copy and never on the live store.
- Criticality markers, a verdict protocol with invariants, and evidence
  discipline: every claim either evidence-linked or explicitly marked
  unverified (J2).
- Growth, concurrency, observability and change management as sections of their
  own rather than as context for security.

A governance framework states what must hold. The checklist states what to
look at, in what order, and what counts as proof. The two are complementary,
and the overlap is smaller than the vocabulary suggests.

---

## 6. Open checks

1. The per-primitive requirement summaries in §1 were taken from v6. If the
   survey's framework section changes, re-pin and re-read before citing this
   mapping anywhere.
2. §2 maps against MAQS 1.11. Any admitted item changes the coverage table.
