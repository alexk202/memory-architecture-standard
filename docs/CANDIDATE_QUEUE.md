# Candidate Queue

Candidates that passed some gates and await evidence. Fixed schema per entry, so the queue is auditable the way the checklist is.

This queue never appears in `STANDARD.md`, the protocol table, `docs/QUICK_CHECK.md` or `examples/AUDIT_REPORT_TEMPLATE.md`, and no audit report carries a verdict row for a queue entry: those four carry item counts that `scripts/check_version_sync.py` and the R8 vectors treat as a single source.

A candidate id is assigned once and never reused: if an entry is withdrawn or moves to the rejection log, its id stays with it and is not given to another entry. Retroactive renumbering is prohibited — one class, one key.

## Queue rules

1. **No number before admission.** A queue entry names its target section and,
   for an extension, its target item. It never carries `D15`, `I18`, `E14`.
   Identity is the candidate id. *Reason: B1 — one class, one key.*
2. **Every entry names the gate it fails.** An entry with all five passing is
   not a queue entry, it is a release item. *Reason: without this the queue
   becomes the place where admissible items quietly rot, and §2.5 stops being a
   gate and becomes a mood.*
3. **The missing evidence is stated concretely enough to be collected.** "Needs
   lineage" is not an entry; "record ids, before/after counts and the artifact
   hash" is. *Reason: §2.5 names the evidence forms; an entry that does not name
   its own is unfalsifiable and will be re-argued instead of closed.*
4. **Source recorded on every entry.** *Reason: §5 caps 5 numbered items per
   source, enforced across releases; on admission the source's counter
   continues, which is impossible if the source is not carried.*
5. **The queue never appears in `STANDARD.md`, the protocol table,
   `docs/QUICK_CHECK.md` or `examples/AUDIT_REPORT_TEMPLATE.md`.** One line
   stating this in the queue header. *Reason: those four carry item counts that
   `scripts/check_version_sync.py` and the R8 vectors treat as a single source;
   one queue row added "for completeness" turns the gate red.*
6. **An audit report never carries a verdict row for a queue entry.** *Reason:
   the verdict table is counted against the item total; a row for an unadmitted
   class is R8 rule-gap and protocol drift — the condition two test vectors
   already exist to catch.*

## Entries

### C-2026-12-05-01 — agent traits separated from memory evidence

- **Class** (tech-free, pre-checks §2.1): the interpretation of a diagnostic
  answer does not separate the agent's stable behavioral traits from evidence
  about memory, so a habitual trait reads as a memory defect.
- **Source:** Ljosha, 2026-12-05 (§5 budget: this source has 3 of 5 numbered
  items in v1.11)
- **Target:** extension of I15 — no number is reserved
- **Closest existing item** (pre-checks §2.3): I15, "identify the layer before
  interpreting"; this adds a second axis to the same principle
- **Gates:** 2.1 pass · 2.2 pass · 2.3 extension · 2.4 pass · **2.5 fail**
- **Missing evidence:** the probe transcript as an artifact, with record ids and
  timestamps of the records recalled, and the baseline trait list recorded
  before the probe
- **Status:** open

### C-2026-12-05-02 — per-record passport in assembled context

- **Class** (tech-free, pre-checks §2.1): two of three memory layers injected
  records without author, date or type, so the model could not tell whose
  statement it was reading or how old.
- **Source:** Ljosha, 2026-12-05
- **Target:** section E (context assembly) — not stated in the source candidate;
  inferred and approved by the owner, 2026-12-06
- **Closest existing item** (pre-checks §2.3): — (not stated in the source
  candidate)
- **Gates:** 2.1 pass · 2.2 pass · 2.3 — · 2.4 pass · **2.5 fail**
- **Missing evidence:** a before/after measurement of assembled context with
  record ids
- **Status:** open

### C-2026-12-05-03 — internal scores leaking into the model's view

- **Class** (tech-free, pre-checks §2.1): a relevance figure appeared inside the
  text presented to the assistant as its own perception.
- **Source:** Ljosha, 2026-12-05
- **Target:** Section E candidate (provenance/rendering)
- **Closest existing item** (pre-checks §2.3): adjacent to the
  docs/CONTEXT_PROVENANCE.md entry
- **Gates:** 2.1 pass · 2.2 pass · 2.3 — · 2.4 pass · **2.5 fail**
- **Missing evidence:** a measured assembled prompt
- **Status:** open

### C-2026-12-05-04 — no cross-layer deduplication

- **Class** (tech-free, pre-checks §2.1): the same record could enter the
  context twice through two layers, and near-duplicates both entered.
- **Source:** Ljosha, 2026-12-05
- **Target:** section E (context assembly) — not stated in the source candidate;
  inferred and approved by the owner, 2026-12-06
- **Closest existing item** (pre-checks §2.3): — (not stated in the source
  candidate)
- **Gates:** 2.1 pass · 2.2 pass · 2.3 — · 2.4 pass · **2.5 fail**
- **Missing evidence:** counts of duplicate injections per assembled context
- **Status:** open

### C-2026-12-05-05 — label-wise summary gluing

- **Class** (tech-free, pre-checks §2.1): summaries assembled by concatenating
  per-label fragments rather than summarizing the whole record, producing
  malformed composite names.
- **Source:** Ljosha, 2026-12-05
- **Target:** section E (context assembly) — not stated in the source candidate;
  inferred and approved by the owner, 2026-12-06
- **Closest existing item** (pre-checks §2.3): — (not stated in the source
  candidate)
- **Gates:** 2.1 pass · 2.2 pass · 2.3 — · 2.4 pass · **2.5 fail**
- **Missing evidence:** a measured example set
- **Status:** open

### C-2026-12-05-06 — logical optimistic concurrency (`expected_etag` CAS)

- **Class** (tech-free, pre-checks §2.1): two agents reading the same record at
  t0 write back at t1/t2 and the second silently clobbers the first; both
  transactions are individually correct, so H1/H2 at their stated scope (locks
  within async/multithreaded processing) do not catch it.
- **Source:** community comment (Dev.to, Memory-os-ai), 2026-12-05
- **Target:** extension of H2 — no new number (optimistic concurrency as such
  is a general database concern; what is memory-specific is that a clobbered
  memory record has no second source and no reader watching the field, so the
  lost write is silent and permanent)
- **Closest existing item** (pre-checks §2.3): H1/H2 at their stated scope
- **Gates:** 2.1 pass · 2.2 pass · 2.3 extension · 2.4 pass · **2.5 fail**
- **Missing evidence:** the two writers, the field, before/after values, the
  detection method, and the number of records affected
- **Status:** open

### C-2026-12-05-07 — similarity-based silent supersession

- **Class** (tech-free, pre-checks §2.1): a write supersedes or archives an
  existing record because a similarity score crosses a threshold, destroying
  records that are near in wording and opposite in meaning (two decisions
  differing by one condition).
- **Source:** community comment (Dev.to, Memory-os-ai), 2026-12-05
- **Target:** Section B candidate, new number
- **Closest existing item** (pre-checks §2.3): not covered — B3 requires
  deduplication by semantic key and pushes toward merging duplicates, B2 covers
  only dedup direction, G5 covers the first-write description latch under hash
  dedup, D13 covers a ranking field that is its own input — none asks what
  predicate decides that two records are the same thing
- **Gates:** 2.1 pass · 2.2 pass · 2.3 pass · 2.4 pass · **2.5 fail** (closest
  to admission; new number in section B when lineage arrives)
- **Missing evidence:** the threshold in use, the count of superseded records,
  one pair proven semantically distinct, and reachable-vs-active counts before
  and after
- **Status:** open

### C-2026-12-05-08 — code-to-memory staleness

- **Class** (tech-free, pre-checks §2.1): a record asserts something about an
  external mutable artifact (a file, a config, a document, a URL) and carries
  no means of telling whether that artifact still says it; the drift check must
  mutate neither the memory store nor the external artifact.
- **Source:** community comment (Dev.to, Memory-os-ai), 2026-12-05
- **Target:** Section G candidate
- **Closest existing item** (pre-checks §2.3): G4 (external contract:
  schema/semantics changes detected) and A5 (provenance captured) — neither
  requires revalidation at read time, since provenance records where a record
  came from, not whether it still holds
- **Gates:** 2.1 pass · 2.2 pass · 2.3 pass · 2.4 pass · **2.5 fail**
- **Missing evidence:** a record id, the artifact's version or hash at write
  time and at read time, and the consequence observed
- **Status:** open

## Migrated from the CHANGELOG backlog (2026-12-06)

Candidate entries previously held in the CHANGELOG `### Backlog (pending)`
list. They keep no checklist numbers (release package §5 migration: "the
candidate entries previously held in the backlog list move to the queue and
lose their reserved numbers"). No candidate ids are assigned to them.

### Edit-state verification

- **Class** (tech-free, pre-checks §2.1): edit-state verification (MAQS_BASE) —
  renumbered from E13 (v1.7).
- **Source:** MAQS_BASE
- **Target:** section E — no number is reserved (the entry held the checklist
  number E14 through two releases without having passed the gate)
- **Closest existing item** (pre-checks §2.3): — (not stated in the source
  entry)
- **Gates:** **2.5 fail** (awaiting measured lineage)
- **Missing evidence:** measured lineage
- **Status:** open

### Punctuation normalization in lexical gate tokenization

- **Class** (tech-free, pre-checks §2.1): punctuation normalization in lexical
  gate tokenization.
- **Source:** — (not stated in the source entry)
- **Target:** extension of D1 — no new number
- **Closest existing item** (pre-checks §2.3): D1
- **Gates:** **2.5 fail** (awaits product lineage per §2.5; no
  development-lineage exception)
- **Missing evidence:** product lineage per §2.5
- **Status:** open

### Embedding-model marker written from the declared configuration

- **Class** (tech-free, pre-checks §2.1): the embedding-model marker written
  from the declared configuration rather than from what actually served the
  request — vectors from two models in one index under one marker.
- **Source:** — (not stated in the source entry; it references the P8 lineage
  above, audited-system side)
- **Target:** extension of D8 — no new number
- **Closest existing item** (pre-checks §2.3): D8
- **Gates:** **2.5 fail**
- **Missing evidence:** measured lineage (§2.5)
- **Status:** open

### Shortening at a clean sentence boundary (E1 extension)

- **Class** (tech-free, pre-checks §2.1): shortening at a clean sentence
  boundary is not semantic summarization — the result reads as complete while
  content is lost, and nothing in the output signals the loss. An
  implementation may cut only at sentence boundaries, label the function as
  E1-compliant, and still violate the item's first clause.
- **Source:** — (not stated in the source entry)
- **Target:** extension of E1 — no new number
- **Closest existing item** (pre-checks §2.3): E1
- **Gates:** **2.5 fail**
- **Missing evidence:** an assembled prompt containing a memory fragment
  carrying the truncation marker, with its record id
- **Status:** open

### Runtime observability of ranking-signal distribution drift

- **Class** (tech-free, pre-checks §2.1): no section I item covers it — I1
  monitors memory contamination, I2 requires a metric per graceful fallback,
  neither watches the distribution of a ranking signal (importance, confidence,
  similarity) for collapse or loss of discrimination.
- **Source:** — (not stated in the source entry)
- **Target:** section I — no number is reserved
- **Closest existing item** (pre-checks §2.3): I1, I2
- **Gates:** **2.5 fail** (awaiting measured lineage from production
  observation, not a one-off simulation on a copy — ADMISSION_CRITERIA §2.5,
  §4)
- **Missing evidence:** measured lineage from production observation
- **Status:** open

### C-2026-12-07-01 — authorization decision recorded before consolidation

- **Class** (tech-free, pre-checks §2.1): an entry is validated before it
  enters long-term memory, but the authorization decision itself — who or what
  allowed the write, under which policy — is not recorded, so after the fact
  no one can tell whether a stored record was ever authorized.
- **Source:** VMG alignment (WA), `docs/VMG_ALIGNMENT.md`, 2026-12-07 — a
  framework in the literature, not a measured incident
- **Target:** section A or B — no number is reserved
- **Closest existing item** (pre-checks §2.3): A1, A5, B5 — the write is
  validated and its provenance captured; none requires the decision to be
  auditable afterwards
- **Gates:** 2.1 pass · 2.2 pass · 2.3 pass · 2.4 pass · **2.5 fail**
- **Missing evidence:** an incident where a stored record could not be shown
  to have been authorized, with the record ids and the write path involved
- **Status:** open

### C-2026-12-07-02 — lineage resolvable after summarization and merge

- **Class** (tech-free, pre-checks §2.1): provenance is captured at write
  time, but after a record is summarized or merged the chain back to the
  originating write is no longer resolvable, so the origin of a surviving
  statement cannot be established.
- **Source:** VMG alignment (PV), `docs/VMG_ALIGNMENT.md`, 2026-12-07
- **Target:** section F or E — no number is reserved
- **Closest existing item** (pre-checks §2.3): A5 (capture on every channel),
  F3 (bounded, provenance-aware compression depth), C4 (derived
  representations follow the source); none requires the chain to be queryable
- **Gates:** 2.1 pass · 2.2 pass · 2.3 pass · 2.4 pass · **2.5 fail**
- **Missing evidence:** a summarized or merged record whose origin could not
  be traced, with the record id, the compression step and what the trace
  returned. Overlaps the `docs/CONTEXT_PROVENANCE.md` roadmap entry; close
  them together if the same measurement serves both
- **Status:** open

### C-2026-12-07-03 — restore consistent across derived stores, and not reinstating erased records

- **Class** (tech-free, pre-checks §2.1): a recovery path returns the primary
  store to an earlier point without returning derived representations to the
  same point, or reinstates records that were deleted after that point under
  an erasure request. The first leaves the system internally inconsistent; the
  second silently resurrects suppressed content.
- **Source:** VMG alignment (RB), `docs/VMG_ALIGNMENT.md`, 2026-12-07
- **Target:** section I or H — no number is reserved
- **Closest existing item** (pre-checks §2.3): I3 (restore verified by drill,
  integrity check and row counts), H4 (migration backup and dry-run), I4 (soft
  deletion with a recovery path), C4 (derived sync); I3 verifies that a copy
  restores, not that the system restores to one consistent point, and nothing
  constrains a restore against the deletion log
- **Gates:** 2.1 pass · 2.2 pass · 2.3 pass · 2.4 pass · **2.5 fail**
- **Missing evidence:** a restore on a copy where the derived stores ended at
  a different point than the primary, or where records deleted after the
  recovery point came back, with counts and the deletion log diff
- **Status:** open

### C-2026-12-07-04 — deletion cascade with verified absence across all stores

- **Class** (tech-free, pre-checks §2.1): deleting a record does not follow a
  defined cascade across every store and derived representation, and absence
  after deletion is assumed rather than verified, so fragments survive in an
  index, a cache or a summary.
- **Source:** VMG alignment (VF), `docs/VMG_ALIGNMENT.md`, 2026-12-07. This
  entry absorbs the roadmap entry "G8: Forgetting cascade (GDPR right to be
  forgotten — coordinated deletion across all stores)", which carried a
  reserved checklist number against queue rule 1; the number is dropped and
  the entry keeps this id
- **Target:** section C or I — no number is reserved
- **Closest existing item** (pre-checks §2.3): C4 (deletion reflected in all
  derived representations, verified by set-difference), C1 (retention policy),
  I4 (hard deletion only where required); C4 demands sync, not proof of
  absence as an audit step with its own evidence
- **Gates:** 2.1 pass · 2.2 pass · 2.3 pass · 2.4 pass · **2.5 pass as of
  2026-12-10**
- **Lineage (community candidate, §2.5):** reported and measured by the author
  of memxray (`github.com/mac146/memxray`), 2026-12-10.
  `langgraph-checkpoint-redis` 0.6.0 (latest release) with langgraph 1.3.1,
  langgraph-checkpoint 4.3.2, redisvl 0.34.0, Redis 8.12.0. One thread of
  10,050 checkpoints = 30,151 keys including writes, write-index sets and the
  latest pointer. After `delete_thread()`: 150 keys remain — 50 checkpoints,
  50 writes, 50 write-index sets — and the library's own `list()` still
  returns 50 checkpoints for the deleted thread. Cause: the method finds the
  thread's keys with a search capped at 10,000 results and deletes only what
  the search returned; no error is raised. Public issue
  `redis-developer/langgraph-redis#280`, opened 2026-12-06, open as of
  2026-12-10; cap unchanged on the library's main branch as of 2026-12-08.
  Reproduction: `bench/real/repro_delete_thread_10k.py` in the memxray repo,
  about one minute. Detected by memxray MX-H007 and by `verify-deleted`,
  which exits 1
- **§2.3 re-checked on this lineage (2026-12-10):** C4 does **not** catch it.
  The surviving checkpoints and writes are source records, not derived
  representations, and the surviving write-index sets are consistent with
  them, so C4's set-difference between source and derived ids comes back
  empty while the thread is deleted and still served. The distinct property
  is the reference point: absence is verified against the **deletion
  request** — the ids that were asked to be removed — not against the
  internal agreement of the layers. Second mechanism, verified with it: a
  deletion that discovers its targets through a bounded query deletes only
  what the bound returned and reports success
- **Still open (not blocking):** the content-addressed half. `verify-deleted`
  searches by id, so a summary or index that copied the text without the id
  is not found; that is a different search problem and is not expected of one
  tool. The bounded-reconstruction half of VF stays out of scope (§1, §2.4):
  it is established by attack, not by reading an architecture
- **Open questions before the item text is final:** is the 10,000 cap
  configurable, and does either method page rather than take one capped
  pass? The answer decides whether the verification clause reads "the
  deletion path enumerates to completion" (a requirement) or "the cap is
  raised above the largest set" (a setting). Asked 2026-12-10
- **Status:** admitted, pending release — recorded in `CHANGELOG.md`
  `[Unreleased]` per the practice that a numbered item is written to the
  changelog first and lands in `STANDARD.md` only in the release commit.
  It no longer fails a gate, so it does not stay here as a candidate
  (queue rule 2)

### C-2026-12-14-01 — empty retrieval result indistinguishable from an unreachable store

- **Class** (tech-free, pre-checks §2.1): a retrieval surface returns success
  with an empty result set when the store could not be reached at all, so the
  assembly layer proceeds with no context as though memory legitimately held
  nothing. The caller cannot distinguish "no matches" from "not asked".
- **Source:** static audit of a third-party assistant framework, 2026-12-13
  (§5 budget: first candidate from this source, limit 5)
- **Target:** extension of I2, or section G — not decided; no number reserved
- **Closest existing item** (pre-checks §2.3): I2 requires a graceful fallback
  to carry a metric and an alert rather than a log line; this concerns the
  shape of the signal returned to the caller, not its logging. G3 requires
  honesty on empty results, but addresses filling an empty result with
  irrelevant rows, not reporting an unreachable store as empty.
- **Distinguished from R-2026-12-06-04** (rejected 2026-12-06, "nothing to
  recall" signal): that proposal asserted emptiness of memory, which a store
  cannot establish — "never stored" is indistinguishable from "not found", and
  in the observed incident the data was present behind a closed gate. This
  entry claims the opposite direction: not that the store is empty, but that a
  failed access must not be reported as a successful empty one. If the owner
  reads the two as one class, this entry moves to the rejection log under that
  id rather than keeping its own.
- **Gates:** 2.1 pass · 2.2 pass · 2.3 contested — see above · 2.4 pass ·
  **2.5 fail**
- **Missing evidence:** a measured incident rather than a code reading — the
  request that returned an empty success, the store's record count at that
  moment, and the assembled context produced from it, with timestamps. The
  static instance that raised the class carries no counts: two read endpoints
  import a module absent from the package, and the handler answers HTTP 200
  with an empty collection and the import error inside the body.
- **Status:** open
