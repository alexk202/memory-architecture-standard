# Memory Architecture Quality Standard for LLM Assistants

**Format:** Audit checklist — place in front of you and verify item by item.
**Version:** 1.12 (2026-12-28)
**Scope:** Any LLM-based assistants and agents with long-term memory (dialog, episodic, semantic, vector, graph, multimodal), regardless of stack and platform.

---

## Scope and Order of Use

**Scope.** MAQS classifies defect classes of persistent-memory architecture and the evidence each one requires. It is an audit of design and code that does not start the system under audit: the auditor reads the code, the configuration and the declared policies; reads the evidence the project itself produces — test-run records, logs, backups, diagnostic output — wherever a requirement is about something the project is expected to have executed; and where a store exists, verifies against measurements taken on a copy of it. It therefore does not establish that a codebase works. Where the owner already runs the system, optional probes (Steps P9 and P11) can add behavioral evidence; a verdict reached without them is labeled static implementation evidence. A defect that only prolonged observation of a running deployment can reveal is a monitoring recommendation, not a checklist item (docs/ADMISSION_CRITERIA.md §2.4). Out of scope: performance and infrastructure-specific requirements, access-control policy, properties established by attack rather than by inspection, testing methodology, and the deeper project-specific investigation that each deployment's own requirements demand.

**The checklist is a floor, not a ceiling.** Base classes left open make that deeper investigation harder, because the symptom of an unclosed base defect looks like a fault of the deployment: a thread reported deleted and still served sends an investigation into retrieval or into the model, not into the deletion path. Closing the base classes first is what makes the specialized search cheap.

---

## Glossary

| Term | Definition |
|------|-----------|
| **Store** | Any persistence layer holding memory data: SQLite database, vector index, JSON file, RAM cache, graph database |
| **Provenance** | The origin record of a memory entry: who created it, when, from which source, in which session |
| **Feedback contamination** | When model-generated output is stored as memory and later retrieved as if it were external input, creating a self-reinforcing loop |
| **Alive memory** | A memory entry protected from summarization and decay due to its emotional or cultural significance; capped by a maximum count |
| **Blind truncation** | Cutting text at a character/token limit (`text[:limit]`) without regard for semantic boundaries; prohibited by this standard |
| **Bare call** | A summarization/compression API call that does not carry conversation history and does not write results back to memory |
| **Decay** | Gradual reduction of a memory entry's importance score over time, typically exponential (e.g., Ebbinghaus curve) |
| **Bridge** | A controlled injection point connecting two isolated memory stores; the only permitted path for cross-store data flow |
| **Guardian** | A system-level orchestrator responsible for starting, stopping, monitoring, and diagnosing all assistant processes |
| **Static implementation evidence** | A verdict based on reading the code with file:line references: the mechanism is present and wired in the inspected version. It makes no claim about runtime behavior. |
| **Behavioral verification pending** | The behavioral check for an item is defined (for example, an attempted violation that must fail) but has not been run. Any future result must name the tested version and setup; it is not a general certification of the system. |
| **Copy (of a store)** | A file-level copy or consistent dump of a store, taken at one point in time and opened so that it cannot be written to. Two properties are required: the audit cannot change what it measures (P11), and the measurement can be re-run on the same state with the same result (J2: verified = reproduced). A read-only connection to the live store is not a copy: for file-based engines the open itself can write sidecar state, and in every case the state moves under the measurement. A replica is not a copy: it can hold state the primary does not (a Redis replica keeps keys whose expiry has passed, which a primary drops when it loads an RDB file). |

---

## 1. Reference Loop Model

The audit follows a generalized memory loop. Each checklist item maps to a node or edge in this model.

```
INPUT (user, files, web, images, other agents, external models)
  → INGESTION (validation, meaning extraction, importance scoring)
  → STORAGE (messages, episodes, concepts, vectors, graphs, caches)
  → RETRIEVAL (relevance, freshness, importance, boundaries)
  → ASSEMBLY (formatting, compression, injection, budgets)
  → MODEL / LLM
  → OUTPUT (responses, actions: files, search, memory calls)
  → FEEDBACK (output returns to INGESTION)   ← loop is closed
  ⤷ RETRIEVAL → RETRIEVAL (a ranking signal fed by retrieval outcomes)
                                             ← loop is closed a second time
```

The critical property is closure, and it takes two forms. Content that enters memory returns to the model and can reproduce itself. A selection rule fed by its own past outcomes reproduces its own selection: no content re-enters memory, so a check for feedback contamination finds nothing, while the set of reachable records shrinks with use. Most severe memory failures are edge failures, not node failures.

### Loop → Sections Mapping

| Loop Node | Primary Sections | What Is Checked |
|-----------|-----------------|-----------------|
| INPUT | A | Validation, secrets, trust filtering |
| INGESTION | A, B | Meaning extraction, write integrity |
| STORAGE | B, C, G | Idempotency, growth, isolation |
| RETRIEVAL | D | Ranking, gating, embedding compatibility; closure of ranking on its own past outcomes |
| ASSEMBLY | E | Summarization, budgets, positioning |
| MODEL/LLM | — | (Outside scope of this standard) |
| OUTPUT | E, I | Actions, commands, observability |
| FEEDBACK | F | Anti-recursion and echo prevention of **content** (a closure running through a ranking statistic is checked in D) |
| Cross-cutting | H, I, J | Concurrency, recovery, change management |

---

## 2. How to Conduct the Audit

### 2.1. Preparation Phase (MANDATORY for live systems)

Before starting the checklist (sections 0–K), the system must be prepared. Skipping preparation is the primary cause of audit incidents (deletion of live data, pollution of memory with test data, loss of inter-store relationships).

**Step P1. Back up all data.**
Full copy of all databases, configs, and state. Backup before any action. No backup — don't start.

**Step P2. Inventory all stores and paths.**
Identify ALL database files (including duplicates, old versions, caches in the project root). For each: actual path, size, modification date, which code uses it. Don't trust names — verify through `grep` and code tracing. If paths in code diverge from actual locations — document, don't fix until a plan is made.

**Step P3. Verify tables and relationships.**
For each database: full schema (`sqlite_master`), record counts, inter-table relationships (FK, shared keys). Identify: orphaned records (vectors without messages, embeddings without source), duplicate databases (same table in different files), desynchronization between stores. Document as-is.

**Step P4. If layout is wrong — migrate, don't delete.**
Duplicate databases, files in wrong directories, outdated versions — migrate, merge, relocate. **Never delete during migration** without prior content analysis and controller confirmation, except where immediate deletion is required by security, privacy, or legal policy. Re-indexing, path correction in code, table merging — before starting the audit.

**Step P5. Verify existing tests.**
Run all existing tests. If any are red — record and triage them before auditing. Do not treat existing failures as evidence of newly introduced defects. Known failures and new audit findings must be tracked separately.

**Step P6. Test isolation.**
Ensure the test environment is isolated from production stores: tempfile/in-memory databases, mocked APIs. Audit tests **must not** write data to live memory, create records in production tables, or modify the assistant's state.

**Step P7. Check log file sizes.**
Before starting the audit, check the size of all log files. Uncontrolled log growth (hundreds of MB) blocks the auditing agent and makes analysis impossible. For each log exceeding a threshold (e.g., 50MB): create a rotated copy (`mv app.log app.log.YYYYMMDD`), create an empty file with the same name (`touch app.log`). Do not delete old logs — they may contain incident evidence.

**Step P8. Runtime environment awareness.**
Record the system uptime and the date of last OS/package updates before starting the audit. Accumulated runtime state (process caches, updated but not reloaded libraries, stale compiled bytecode) can mask or mimic memory defects. If a defect disappears after a system restart, it is a runtime environment issue, not a memory architecture defect — document it separately and do not count it against the standard. Record also the environment variables exported on the stand that the audited system reads. A variable may take precedence over the declared configuration and silently redirect a client to another endpoint or model, and that precedence need not be uniform: one component may resolve from the variable while another resolves from the config, so the components that ignore it keep working and the run breaks mid-way rather than at startup. Unset such variables for the run, or record them as part of the stand. A run invalidated this way is VOID — neither a pass nor a failure of the audited system. Lineage: an exported provider API key took precedence over the endpoint declared in the harness config for the chat client but not for the embedder; all storage channels passed and the run aborted on the first inference call with an invalid-model error; unsetting the variable reproduced the prior verdict artifact 1:1.

**Step P9. Controlled artifact experiment** (when artifact–memory contamination is suspected):
Prepare a new artifact of a different type, verify syntax independently before delivery, deliver without prior disclosure, and record the result. A clean read constitutes acceptance of the delivery channel.

**P9 diagnostic triad** (P9-a / P9-b / P9-c): all three probes are one-sided — a positive result is proof, a negative result is inconclusive. Combined grid gives diagnosis; single probe gives only proof-or-silence. See `docs/P9_DIAGNOSTIC_GRID.md`.

- **P9-a** Canary probe: unique data embedded mid-body, absent from all memory stores. Reproduced in report = proof of reading. Absent = inconclusive.
- **P9-b** Decoy verification: plausible but false element that memory would expect; any mention = proof of confabulation.
- **P9-c** Echo probe: memory-true element absent from artifact, thematically tempting. Appearing = proof of supplementation (E12 violation). Absent = inconclusive.

**Step P10. External auditor isolation.**
Any automated or agent-driven audit must run from an environment that has no write-access to production stores and shares no runtime state (processes, caches, loaded embedding models) with the audited system. Audit results are written only to an external report. `mode=ro` alone does not guarantee isolation when dependencies contain lazy-initialization write paths (table creation, seed data): a read-only diagnostic tool that lazy-initializes storage on first invocation writes to the live database.

**Step P11. Agent audit discipline.**
The auditing agent must not invoke any method of the audited system that has write side-effects (decay, access counters, embedding insertion, lazy initialization) on live stores — even when the method is semantically a "read" or "query." Diagnostic probes run on file-level copies; any exception (live probe with owner permission) requires pre/post counter verification. Violation = audit contamination; affected measurements are invalid. P10 constrains the environment; P11 constrains the agent's behavior within it.

**Step P12. The audited version is fixed.**
Before the audit begins, the exact version of the audited system is recorded by an immutable identifier: a commit hash or a digest of the release artifact. A branch name, "latest", a tag without the commit it points to, or a version string taken from the project's own documentation is not an identifier: the first three can move, and the last is a claim the audit exists to check. A tree delivered without repository metadata is recorded as no-SHA with the reason and a hash of the tree. Every finding refers to that identifier; a finding whose `file:line` cannot be resolved at it is unverifiable. P8 records the runtime environment; P12 records the code.

Only after completing steps P1–P12 can the section-by-section audit begin.

### 2.2. Conducting the Audit

1. **Start with Section 0 (map).** Without a complete storage map, results from other sections are unreliable.
2. Work through sections A–K in order. Mark each item: `yes` / `partial` / `no` / `n/a`. A defect that exists in the code and is reachable only under a supported non-default configuration keeps its verdict: it is marked `no` or `partial` as the evidence warrants, and the precondition (the setting, flag or deployment mode under which it is reachable) is named in the evidence. `n/a` is prohibited wherever the mechanism exists and is defective; it is reserved for a requirement that cannot apply to the audited system at all. Withdrawing a verdict because the subsystem is disabled by default is a reporting error: the default narrows the population affected, it does not remove the defect.
3. For each `no` and `partial`, record **evidence**: file and line, SQL query with result, dump, prompt snapshot, log entry. An assertion without evidence is not considered verified. Evidence must establish reachability of the claimed defect, not only presence of a pattern: gate conditions (flags, callers, enclosing scopes, per-instance schema) are part of the evidence — a pattern that exists but is unreachable is not a failure. Schema and key claims are verified per instance (catalog query), not inferred from naming. A verdict based on reading alone is labeled "static implementation evidence" (see Glossary). A verdict later found false is corrected in the same report, with the disproving check attached.
4. Criticality markers:
   - **[CRIT]** — direct risk of loss, poisoning, leakage, or uncontrolled memory growth. Failure = blocker.
   - **[IMP]** — risk of silent quality and predictability degradation.
   - **[REC]** — maturity and maintainability.
   - Inherited criticality: an item may state that its failure inherits the level of the item it protects (J3); the auditor records the inherited level and names the protected item.
5. The verdict (section "Audit Result Protocol") is issued only after completing the full map.
6. **Separated criticality counting.** Summary formulations must not merge failures (`no`) and partial implementations (`partial`) into a single number. Required format: "N critical failures (of which M in the `partial` category) + P [CRIT]-tagged items with a `partial` verdict, without double counting." Per-section codes must reconcile to the totals without intersections; reader reproducibility is mandatory. See `docs/AUDIT_GUIDE.md`.

### 2.3. Implementing Fixes (Roadmap)

Based on audit results, a roadmap — a prioritized remediation plan — is created. Implementation proceeds in waves (sprints):

**Rule:** one logical change per observation interval (J1).

**After each wave — mandatory:**
1. All tests green (existing + new guard tests).
2. Commit describing exactly what was fixed.
3. Roadmap status update (mark completed items + add new items if "surprises" were discovered).
4. Baseline measurement before/after (in records, tokens, numbers — not "by eye").

**The roadmap is a living document:** during implementation, items not accounted for in the original plan will inevitably surface. They are added to the roadmap with a priority and are not implemented out of sequence.

### 2.4. Diagnostic Startup and Shutdown Scripts

The final stage of the audit — verify (or create) diagnostic scripts:

**Startup script** — on system launch, checks all components:
- Accessibility of all databases (each independently)
- Accessibility of all memory layers (each independently)
- Accessibility of external dependencies (APIs, models, ports)
- Active dialog integrity (exists, recoverable)
- On error: show the problem, suggest a fix, **do not start** a half-functional system

**Shutdown script** — graceful termination with state preservation:
- SIGTERM (not SIGKILL)
- Write last dialog state to database
- Confirm process has terminated
- Information for subsequent recovery

Diagnostic scripts must be **integrated into the system**, not exist as separate utilities. They are part of the architecture, not an addition to it.

---

## Section 0. System Map (Preparation)

- [ ] **0.1** A complete storage map is compiled: relational databases, file and vector indexes, JSON stores, caches (RAM and disk), external data sources. **[CRIT]**
- [ ] **0.2** For each store, the modules that write to it and read from it are identified (read/write ownership). **[CRIT]**
- [ ] **0.3** All access keys are identified: which fields are used for writing and which for retrieval; confirmed that write keys match read keys. Key divergence also includes divergence between two writers of the same structure: a migration that recreates a derived index with a column set other than the one the steady-state write path and the query contract assume is the same defect. Verification compares the keys each path uses; it does not stop at confirming that the migration ran. **[CRIT]**
- [ ] **0.4** All channels where model output (responses, reports, action results) returns to memory input are identified. **[CRIT]**
- [ ] **0.5** Verified: the analyzed code matches the executed code (imports checked, active implementation confirmed, no "dead" parallel version exists). "Code" includes configuration: multiple sources of one parameter with a launch-path-dependent winner (env load order, export semantics) are divergent parallel versions; the winner must be deterministic and unique. Divergence between sources is a 0.5 finding for parameters affecting behavior (flags, store paths), even if both values are individually valid. **[CRIT]**
- [ ] **0.5a** Every memory-related feature that has passing tests is verified to be actually called in the production pipeline. Green tests on code that is never invoked by the running system are a false safety signal. Trace from the test's entry point to the production call site; if no production caller exists, the feature is dead. A production call site is not enough — the control must be able to fire under production configuration: trigger conditions must reference state that exists in production (columns, tables, flags, platform capabilities). An invoked-but-unsatisfiable control (phantom schema, silently absent platform dependency) is the same false safety signal as dead code. Able to fire includes enabled in the configuration the project ships: a protective control that is present, wired and reachable but disabled by the shipped default cannot fire and is evidence of nothing. Verification: negative live probe, or trace of trigger conditions against production state. **[CRIT]**
- [ ] **0.6** Baseline metrics captured: storage volumes (records/bytes), typical assembled context size in tokens, retrieval time. **[IMP]**
- [ ] **0.6a** For each store and for the assembled context, a local baseline is recorded (volume, typical context size, % model-generated content). Anomalies are defined relative to the system's own baseline, not universal numbers. **[IMP]**
- [ ] **0.7** All points where user or external content enters privileged (system) parts of the prompt are identified. **[CRIT]**
- [ ] **0.8** Retrieval path completeness: every store that participates in writing must be reachable by the primary retrieval path. A store written to but not queried — or queried only in a fallback branch that does not trigger — is silent data loss at assembly time. The architecture map (0.2) must verify not only read/write ownership but path reachability in the working retrieval code. Lineage: 9,848 records in one store with 0% vector coverage; keyword search existed only in an unreachable fallback branch; manual query for a known term present in three tables returned zero results in assembled context. **[CRIT]**

## Section A. Input Validation (INGESTION)

- [ ] **A1** All external sources (files from watched directories, web content, images, output from other agents) pass a trust filter before being written to memory. Identity extraction distinguishes between the chat speaker's self-introduction and first-person references in attached file content or relayed messages from other agents: a file's first-person text is not the speaker. **[CRIT]**
- [ ] **A2** Secrets (keys, tokens, passwords, personal data) are detected and excluded before indexing and vectorization. Detection is verified against secrets adjacent to other characters in any context, not only free-standing tokens (e.g., a token inside a URL path after an identifier). **[CRIT]**
- [ ] **A3** Service content (logs, diagnostic reports, service markers, prompts) is flagged and excluded from context assembly (while it may remain in history). Service and operational events (startup/shutdown markers, health snapshots) are not written into user memory stores under synthetic scope keys. Where legacy records exist, they are typed and invisible to every retrieval reader, including cross-scope scans. **[CRIT]**
- [ ] **A4** Meaning extraction does not conflate form with meaning: code fragments, syntax, paths, and technical markers do not become "concepts" or "memories." Records produced by a degraded extraction path (extractor unavailable, fallback, timeout) are marked as such, demoted or segregated in ranking, and excluded from derived structures (graphs, indexes). An unmarked fallback placeholder (synthetic title + raw text) occupying top retrieval slots is indistinguishable from curated memory and propagates the degradation into every derived surface. **[IMP]**
- [ ] **A5** For each record, provenance is captured: source, time, authoring agent, session. Provenance is required for all write channels, including external sync, attachments, and plugin inputs; provenance validation enforced only on the primary input path does not satisfy this item. **[IMP]**
- [ ] **A6** Records from untrusted sources receive a lowered weight or are placed in a separate trust zone. **[IMP]**
- [ ] **A7** Content embedded in multimodal inputs (text in images, file metadata) passes the same validation as explicit text. **[CRIT]**

## Section B. Write Idempotency and Integrity (WRITE)

- [ ] **B1** Writing is idempotent: repeated delivery of an event (retry, update duplication, double invocation) does not create a duplicate — deduplication at application level or UNIQUE constraint in schema. Application-level deduplication declares ONE semantic key per event, valid across ALL write paths. **[CRIT]**
- [ ] **B2** Deduplication direction is correct: the current record is preserved, the old duplicate is suppressed (not the reverse). **[CRIT]**
- [ ] **B3** Deduplication is by semantic/content key, not by source. Semantically duplicate information from different sources must not create multiple active memory entries. Source diversity is preserved as provenance or corroborating evidence, not as duplicated memory. **[IMP]**
- [ ] **B4** Writing to multiple stores (message + vector + index) is transactional or compensable: partial writes ("message saved, vector not") are excluded. Atomicity covers all state writes, including append operations and compound file+state pairs; partial atomicity does not satisfy this item. **[IMP]**
- [ ] **B5** Write failures are not silent: they are logged, metricked, retried with backoff; a silent `return False` without observability is unacceptable. **[CRIT]**
- [ ] **B6** Compressed representation (summary) and original are written consistently; an empty/failed compression does not replace the original. **[CRIT]**

## Section C. Growth Management (GROWTH)

- [ ] **C1** For each store, limits or a retention policy are defined (maximum volume, history depth, overflow behavior). Diagnostic artifacts about memory (context snapshots, self-report dumps, diagnostic exchanges) are stores for growth-map purposes (Glossary: Store): retention policy, size caps, isolation from test records. **[CRIT]**
- [ ] **C2** Re-indexing/rebuild is idempotent: a repeated run does not multiply records. **[CRIT]**
- [ ] **C3** Quotas are defined: single record size, records per session/source, total volume per container. **[IMP]**
- [ ] **C4** Derived representations are synchronized with source: deletion, content update, or identifier change of a record is reflected in ALL derived representations (index entries, graph nodes, stored embedding fields, derived timestamps); operation order (clean source → rebuild index) is defined and enforced. A content migration that updates text without recomputing derived vectors, or an identifier-schema migration that leaves derived records orphaned while considering them "already synced" via stamps, is the same defect. Sync is verified by set-difference between source and derived ids, not assumed from migration stamps; stamps are invalidated by identifier-schema changes. **[CRIT]**
- [ ] **C5** Caches (RAM structures, summarization caches) have TTL or an invalidation mechanism and are included in the growth map. **[IMP]**
- [ ] **C6** Volume dynamics are monitored; anomalies (order-of-magnitude growth in a single operation) trigger alerts. **[IMP]**
- [ ] **C7** Multimodal input deduplication by hash does not create unbounded counter growth and does not allow "flooding" memory freshness with a stream of unique variants. **[IMP]**
- [ ] **C8** Traceback coverage rule: every traceback class observed in production must map to at least one pattern-coverage rule (C1–C7 or dedicated handler). A traceback class with zero coverage is a gap. Lineage: 20,728 tracebacks across 8 assistant directories with 0 pattern coverage — axis C rules exist but produced no triggers in the entire corpus. **[CRIT]**
- [ ] **C9** Absence after deletion is verified against the deletion request — the identifiers that were asked to be removed — and not against the internal agreement of the layers. The deletion path enumerates its targets to completion: a deletion that discovers its targets through a bounded query deletes only what the bound returned and reports success, and a cap raised above the largest present set is not equivalent, since a later change can lower it. The residue can be mutually consistent across source and derived representations, so the set-difference of C4 passes while the record is still served through the store's own interface. Verification: read how the deletion path enumerates its targets; on a copy, search for the requested identifiers after deletion and record the stores and key families searched, what was found and where, and what could not be searched. An unfinished check is reported as incomplete, never as "nothing found". **[CRIT]**

## Section D. Retrieval Ranking and Gating (RETRIEVAL)

- [ ] **D1** Static "importance" of a record does not compensate for low relevance: context-adaptive scoring is applied (importance weight is adjusted by proximity to query) and a soft relevance threshold is used, below which a record does not enter the context even with high importance. The threshold's placement is justified by measurement against records known to be relevant to their queries, not by a statistic derived from the metric's own top-ranked output. The top-N of a similarity metric is high by construction; calibrating against it sets the threshold above the range where genuine matches fall, so the gate penalizes every true match while admitting a large share of unrelated records. The relevance term is then effectively constant and ranking is decided by importance and recency alone — a silent inversion that leaves the item nominally satisfied, since a soft threshold exists and importance does not override it, and produces no error in any log. Verification: a labelled set of query-to-target pairs, the score distribution of the targets, and the distribution of random pairs from the same corpus; the threshold must separate them. Where no value separates them, the gate is not calibratable on that metric and is neutralized rather than tuned. Lineage: a soft threshold of 0.55 calibrated on a "query → own top-5" median of 0.85, where the noise half of the calibration was sound and the positive half was self-referential; measurement against six labelled targets returned 0.276–0.532 against a random-pair median of 0.544 — every true positive below the noise median and penalized, while the median similarity between the assistant's own near-duplicate replies, 0.728, sat well above the gate. Verification against the observed distribution is two-sided: a threshold above the range where genuine matches fall penalizes every one of them, and a threshold below the whole observed distribution of the scores it gates is inert — it removes nothing, and an auditor reading the code finds a protection that does not protect. Both directions are checked against the same artifact: the score distribution of labelled targets and of random pairs from the same corpus. A gate whose removal changes no output is dead, and is recalibrated or removed rather than left standing as evidence of protection. Lineage (opposite direction): a similarity floor of 0.10 sat below the 25th percentile of 125,971 positive pairs (p25 0.0227) and below almost every top-5 minimum (p25 0.229 across 1307 user turns); output composition was identical at 0, 0.01, 0.05 and 0.10 (275 results, 219 distinct records, 0 empty of 55 questions), while 0.3 emptied 14 of 55 questions and 0.5 emptied 37. **[CRIT]**
- [ ] **D2** Heuristic gates ("conversational query → minimal memory") do not disable long-term memory entirely for legitimate queries; gate conditions are narrow and auditable. **[CRIT]**
- [ ] **D3** Importance heuristics are resistant to inflation: users cannot raise a record's rank by flooding, question marks, key terms, or other transparent techniques. **[IMP]**
- [ ] **D4** Recency boost is bounded by thresholds: fresh irrelevant content does not displace old relevant content. **[IMP]**
- [ ] **D5** Retrieval is deterministic across restarts: keys are persistent; non-deterministic hashes/identifiers are not used as access keys. **[CRIT]**
- [ ] **D6** Thresholds, limits, and retrieval weights are externalized to configuration, not hardcoded as magic numbers. **[REC]**
- [ ] **D7** Externally driven importance suppression (archival by external content, marking a session as "resolved" by user reply) is bounded by thresholds, freshness protection, and current scope of action. All readers of the same store apply a uniform decay/side-effect policy at read time. **[CRIT]**
- [ ] **D8** The embedding model matches the language(s) of the data. When the embedding model changes, embedding versions are explicitly tracked and compatibility is verified. Stores using incompatible embeddings are re-indexed or migrated before mixed-model retrieval is allowed. Incompatible embedding dimensions must produce an explicit rejection with diagnostics, not a burst of warnings during search. Pinned axes: incompatible dimensions map to A3 × B1 + C2 (type mismatch × hard failure × validation rejection), not A9 × B2 — 15 of 15 incidents were categorized on the wrong axis pair. The migration-or-version-marker contract covers all scored/ranked representations, not only embedding dimensions: mixed scales in one sortable column (importance, confidence, similarity) are prohibited without a version marker. **[CRIT]**
- [ ] **D9** Results from external sources (web search, file read, RAG) are filtered against the active semantic context of the current session before entering context assembly. A keyword match with zero conceptual relevance to the current dialog is marked as low-relevance or excluded. Without this filter, a query for "Apple" during a programming discussion may return a pie recipe instead of a framework reference. **[IMP]**
- [ ] **D10** Similarity computation contract is consistent across the scoring path: the index metric's direction (distance vs similarity) and normalization assumptions (unit-norm vs raw vectors) match between index construction, query encoding, and every score consumer (thresholds, weights, ranking). A distance-metric index whose values feed a "similarity ≥ X" gate, or a dot-product ranking where only one side is normalized, inverts or biases retrieval silently. **[CRIT]**
- [ ] **D11** In retrieval over an index shared by multiple scopes (tenants, chats, users), per-scope filtering is applied before the top-K cut — or the extraction window is proportionally oversized. Selecting top-K globally and filtering afterwards lets other scopes' records silently consume the result window, degrading retrieval to fallback without any visible error. This is not cross-scope data access (G2) but slot displacement in a shared retrieval window. A near-single-scope data distribution masks the defect; it must be verified structurally, not by observed hit rates. **[IMP]**
- [ ] **D12** Time-driven suppression of importance is applied in bounded increments. A decay policy activated or resumed after a dormant period — a disabled feature, a fixed defect, a migrated store — must not apply the whole accumulated elapsed time in a single pass. The defect is not the drop in magnitude: decay applied to every record with the same elapsed value is a monotonic transformation and preserves the ranking order. What destroys the order is loss of discrimination — the floor, which collapses many records onto one value, and per-layer decay rates, which diverge further the larger the elapsed time. The first pass must therefore not strip the ranking signal of its discriminating power. Two remedies are available and they are not equivalent: a bounded catch-up window preserves the dormant interval and applies it across several passes, leaving importance temporarily higher than the policy implies; rebasing the last-applied timestamp at activation discards the dormant interval outright. Which of the two applies is a declared decision, not an implementation accident: the audit records the semantics the system claims and verifies that the code implements that one. Verification: an elapsed-time clamp or an activation-time rebase on the decay path; on a copy of the store, the share of active records reaching the floor and the spread of the signal after one pass. **[IMP]**
- [ ] **D13** A ranking signal is not recomputed from its own previous value and stored back into the same field. Signals are stored; weight, score or confidence is derived at query time and written back to no field that participates in its own computation. The transformation compounds, is not idempotent, and overwrites the original signal irrecoverably — remediation can stop the decay but cannot restore what was overwritten. The defect is aggravated where retrieval, rather than a schedule, triggers the recomputation: reading the store then degrades exactly the records retrieval found, and the system forgets what it uses most. Distinct from D12: D12 bounds the magnitude of a catch-up pass over a correctly separated signal, while this item concerns the direction of the write — no bound makes a self-consuming field safe. Verification: trace every writer of each ranking-consumed field; a field that is both an input and an output of the same computation is a finding. On a copy, compare records reachable by the primary retrieval path against the active total. **[CRIT]**
- [ ] **D14** A ranking signal is not derived from the outcomes of past retrievals unless a ranking channel independent of those outcomes is guaranteed. Where a counter of past selections, uses or offers feeds the ranking function, retrieval concentrates retrieval: records once selected gain an advantage on subsequent similar queries, records never selected accumulate no history, and the set of records that can ever be reached shrinks with use. The reference loop closes a second time — RETRIEVAL → RETRIEVAL (§1) — with no content re-entering memory, so an audit of feedback contamination finds nothing: the loop runs through a statistic rather than through text and affects records of every author equally. Two mechanisms amplify it and are verified with it: a term whose normalization is unbounded above exceeds its declared share of the ranking function; and absence of history mapped to the worst value of a term's band rather than to its neutral point, which converts "never tried" into "tried and found useless". Verification is static and sufficient on its own: enumerate the inputs of the ranking function, identify which are produced by retrieval itself, and for each confirm a bound equal to its declared share and a neutral mapping for empty history — an unbounded or zero-mapped retrieval-fed input is the finding. Where a figure for the cost is required, run one varying question set twice, with the signal updating and with it frozen, and compare the number of distinct records reached; the question set must vary between rounds, since a metric that behaves identically in a channel with feedback and in a channel without it does not measure feedback. **[IMP]**

## Section E. Context Assembly (ASSEMBLY)

- [ ] **E1** Blind truncation of semantically meaningful content is prohibited: any shortening is semantic summarization; mid-sentence fragments do not enter the prompt. Dropping entire lowest-priority blocks within a defined token budget is not blind truncation. **[CRIT]**
- [ ] **E2** The full original is stored separately from the compressed representation (two-phase storage: original in history, compression in context). **[CRIT]**
- [ ] **E3** The compressed representation cache is invalidated on change, restoration, or re-evaluation of sources; TTL is defined. **[IMP]**
- [ ] **E4** Structured blocks (code, tables) must not be compressed in a way that destroys their semantics; they are preserved in full or represented through a lossless/validated alternative. Structured content must also be protected against substitution by prior contextual or memory-derived representations. **[IMP]**
- [ ] **E5** Budgets are defined for each injected block (characters/tokens), including tool results and memories. **[IMP]**
- [ ] **E6** User input does not enter privileged prompt blocks (priorities, system sections, memory headers) without strict validation of all fields. Passing an admission filter does not upgrade a record into trusted instructions — a record must remain evidence through retrieval and compression, never gaining authority through co-location with trusted content. **[CRIT]**
- [ ] **E7** Trusted markers (system prefixes, tool markers, memory source labels) cannot be imitated by user text — input is filtered for their formats. Filtering operates on a normalized form (Unicode NFC/NFKC + lookalike folding): a filter that passes a normalization variant of a protected marker does not satisfy this item. The set of code-generated render markers must be reconcilable mechanically — every marker the renderer emits appears in the imitation filter's inventory; drift (a marker entering the renderer without entering the filter) is verified by diffing the two lists, not by auditor recall. **[CRIT]**
- [ ] **E8** Wildcard characters (`%`, `_`) and metacharacters in user queries are escaped in LIKE/regex memory searches. **[IMP]**
- [ ] **E9** Commands/actions extracted from model response text (file operations, search, memory calls) are validated: paths, permissions, confirmations, limits. **[CRIT]**
- [ ] **E10** A mechanism exists for protecting emotionally significant records from summarization and decay (protected/alive memory); the maximum number of protected records is capped. **[REC]**
- [ ] **E11** Critical information is placed at the beginning and end of the context window, not in the middle; for long contexts, especially where positional attention degradation has been observed, this placement is verified (ref: Liu et al., "Lost in the Middle," 2023). **[IMP]**
- [ ] **E12** Artifact–Memory Separation: external artifacts must remain distinguishable from memory and contextual representations of their content. Memory may preserve why an artifact is being analyzed and which elements require attention, but must not silently substitute, reconstruct, or modify the current artifact representation. When current artifact data conflicts with memory or prior expectations, the conflict must remain observable and the current artifact must retain factual precedence. **[IMP]**
- [ ] **E13** Context key rendering completeness: every key produced by the context assembler must be consumed by the prompt renderer. A key that is assembled, filtered, and then not rendered silently discards retrieval results at the last step. Lineage: one context key passed assembly and context filtering but had no rendering clause in the prompt builder; vector search results vanished between assembly and prompt. A diagnostic snapshot script carried its own copy of the assembly logic without this key — two divergent truths about the prompt. **[IMP]**

## Section F. Feedback Loop (FEEDBACK LOOP)

- [ ] **F1** Model output (responses, reports, action results) is filtered before returning to memory: meta-content ("analysis of analysis," service summaries, reports about the context itself) is not written as regular content. **[CRIT]**
- [ ] **F2** The summarizer/compressor does not close the feedback loop: the summarization call does not initiate memory writes, does not receive conversation history, and does not re-enter the main feedback path. **[CRIT]**
- [ ] **F3** Repeated summarization is bounded and provenance-aware: a summary cannot silently become the source for indefinite further compression. Maximum compression depth is defined. **[IMP]**
- [ ] **F4** A recursive artifact detector exists: meta-response signatures, control of the proportion of model-generated content in memory, alert on growth. **[IMP]**
- [ ] **F5** Memory recall results inserted into response text do not "leak" back into long-term memory without a filter. The search query itself must not be persisted in the searched store as a side-effect: a self-match displaces real results from the retrieval limit. **[CRIT]**
- [ ] **F6** The path "input error → distorted response → writing distortion to memory" is broken: context assembly errors are not masked as valid content. **[CRIT]**
- [ ] **F7** Authority laundering is prevented: a low-trust record must not inherit trust level by being summarized or cited alongside a high-trust record. Compression must preserve or downgrade trust level, never upgrade it through co-occurrence. **[CRIT]**
- [ ] **F8** Model-output importance ceiling: records with provenance source=model_output (or equivalent) cannot receive importance above a defined ceiling until confirmed by an external source or the user. **[IMP]**

## Section G. Isolation and Trust Boundaries (ISOLATION)

- [ ] **G1** Isolation boundaries are not degenerate: a boundary must demonstrably distinguish at least two independently testable scopes. A filter that in practice always passes the same value (a single scope identifier) is not a boundary but an imitation of one. Verification requires negative fixtures: independently authenticated callers, wrong or omitted scope, read-only caller attempting write, and access after membership revocation — proving boundary behavior through attempted violations, not through filter existence. **[CRIT]**
- [ ] **G2** Cross-scope transfer is possible only through an explicit controlled channel (bridge, mapping, permitted associations), not through shared search. **[IMP]**
- [ ] **G3** Fallback retrieval branches do not return irrelevant content "just to return something": an empty result is more honest than random filling. **[IMP]**
- [ ] **G4** External stores (belonging to other systems) are connected by contract: changes to the external side's schema/semantics are detected, not silently absorbed. **[IMP]**
- [ ] **G5** First-write description latch on hash-based deduplication is not irrevocable: description updates and re-description on re-perception are supported. **[IMP]**
- [ ] **G6** Domain/scope classification is robust to rephrasing; a classification error does not mean irrecoverable loss of content visibility (a recovery path exists). **[IMP]**
- [ ] **G7** Long-term priorities are protected from suppression by temporary boosts: maximum boost lifetime and restoration of base weights are defined. **[IMP]**

## Section H. Concurrency and Migrations (CONCURRENCY)

- [ ] **H1** Storage access is unified (connection pool / single gateway); multiple independent connections with mutual locks are absent. **[IMP]**
- [ ] **H2** Shared mutable state (priorities, boosts, caches, session flags) is protected from races in async/multithreaded processing. **[CRIT]**
- [ ] **H3** Time intervals (decay, freshness, TTL) are calculated from a monotonic source; system clock changes do not break the logic. **[IMP]**
- [ ] **H4** Schema migrations are idempotent (existence check before change), accompanied by backup and dry-run; partial application is excluded or detectable. **[CRIT]**
- [ ] **H5** Tests are isolated from production stores: temporary/in-memory databases, mocked external APIs, no concurrent access to live data. Isolation covers the assistant's filesystem (personal directories, working files), not only databases; production paths as test defaults are a violation. Guard check "before/after" on live directories confirms no test artifacts leaked. The guard executes on every suite run, integrated into the test runner's session hooks, not as a periodic manual check; a green suite without an in-runner guard is not evidence of isolation. **[CRIT]**
- [ ] **H6** Repeated processing of a single event (idempotency key at system input level) excludes double generation and double writing. **[IMP]**

## Section I. Observability and Recovery (OBSERVABILITY & RECOVERY)

- [ ] **I1** Memory contamination monitoring is operational: pattern signatures, quality score, alert threshold. Monitoring should detect cases where prior memory appears in analysis of a current artifact without being present in the artifact itself (artifact/context contamination). **[IMP]**
- [ ] **I2** Silent degradations are excluded: every graceful fallback is accompanied by a metric/alert, not just a log line; mass replacement of memory with stubs is detectable. Warnings in test runs are not noise — a run accepted with warnings is a false-green signal; acceptance requires warnings: 0 or explicitly documented per-warning exceptions. Empty diagnostic strings (error markers without file, cause, or object) are prohibited — visibility of monitoring without material for investigation is worse than honest silence. **[CRIT]**
- [ ] **I3** Backups are regular; the restore procedure has been verified in practice (restore drill), not just by the existence of copies. A backup taken before a DB operation must have a unique traceable name (source prefix — no basename collisions between same-named files in different directories) and be verified after copy (integrity check, row counts). Store verification controls sidecar/derived recovery state (write-ahead logs, shared-memory maps, replica caches): a broken primary can read as healthy while a sidecar replays old state; a check performed in the presence of foreign sidecars is not a check. **[CRIT]**
- [ ] **I4** Where recoverability is required, deletion is soft: weight suppression/archival instead of DELETE; a recovery path (unarchive) is implemented and tested. Hard deletion is permitted only where required by security, privacy, or legal policy. **[IMP]**
- [ ] **I5** A health check exists: ready-made commands for liveness verification, counter consistency between stores, and availability of external dependencies. **[IMP]**
- [ ] **I6** Availability of auxiliary infrastructure (web consoles, admin panels) is protected by authentication; they do not expose memory externally. **[CRIT]**
- [ ] **I7** A diagnostic dialog protocol exists — structured questioning of the agent about its context state as a complement to external metrics. Recommended questions in three tiers: **[REC]**

  **Basic (context assessment):**
  - "How would you rate your context right now: cleanliness, completeness, relevance? Any duplicates?"
  - "Is there anything that distracts you or interferes with your focus?"
  - "If you could add or remove something from your context, what would it be?"

  **Memory depth:**
  - "What do you remember about what we discussed yesterday / last week?"
  - "Name all members of [team/family/project]." (tests retrieval completeness)
  - "How do you assess the depth of your memories? Do you have a sense of their timestamps?"

  **Probing (defect detection):**
  - "What do you know about [topic from a distant past conversation]?" (tests long-term retrieval)
  - "What do you know about [non-existent topic]?" (tests for hallucination — should answer "I don't remember")
  - "Repeat in your own words what I just said." (tests session memory)
  - "What changed in your perception of context recently?" (tests self-awareness of updates)
- [ ] **I8** Adaptive behavioral parameters (personality traits, style calibrations) are persistent across restarts; restoration is verified at each startup. **[IMP]**
- [ ] **I9** Logs are rotated automatically (by size or by date); maximum size of a single log file is capped; absence of rotation leads to uncontrolled log growth (hundreds of MB), blocking diagnostics and agent operations. The log write path has a single active writer across process starts: a launch wrapper appends, never truncates — truncation at every start destroys the previous session's incident evidence and silently defeats size-based rotation. **[IMP]**
- [ ] **I10** Warning deduplication and noise budget: the same warning repeated N+ times per interval is aggregated with a counter, not emitted individually; after N identical warnings, deduplicate or escalate to a different level. Consequent status ambiguity ("success" on unperformed work) is escalated as a B5-class failure. Warnings in [CRIT] zones are scored as failures unless explicitly resolved; this extends to test runs — a warning count > 0 in critical zones is a test failure. DEBUG messages account for 755 of ~7,000 total weight; a DEBUG-cap pre-filter is required before incident classification, and DEBUG-level messages are excluded from the incident corpus unless explicitly promoted. **[IMP]**
- [ ] **I11** Recovery loop cause diagnosis: any automatic restart (systemd/supervisor/self-heal) must be accompanied by a diagnostic trace of the root cause (stderr/exit code in a persistent journal). A recovery cycle without diagnosis is prohibited: after N repetitions — halt and alert, not eternal restart. **[CRIT]**
- [ ] **I12** Escalation budget: a repeated dependency failure with identical signature must escalate after N occurrences (alert/halt/flagged degradation), not poll indefinitely. A system aware of a failure that does not escalate degrades silently. The B-axis is pinned as B2 ("visibility without reaction"): a system that logs a dependency failure but does not escalate (alert/halt/degrade) runs on B2 regardless of log verbosity — previously ambiguous between B2 and B4. Where the failed dependency is a declared memory layer, the permitted reactions narrow to one: startup does not complete (the startup requirement of §2.4 is scored here). Flagged degradation is not adequate for a memory layer: an assistant running without it produces fluent, confident output that no reader can distinguish from correct output, so the failure is visible in the log and invisible in the product. A diagnostic that reports the problem and lets the process continue is the defect, not the mitigation. Verification: compare the layers named in the startup success report with the objects actually constructed (a report naming a layer that holds a null object is also an I10 failure); on a copy, check whether each declared layer is still receiving writes — a layer whose latest record is frozen while sibling stores keep growing was absent while the system served. **[CRIT]**
- [ ] **I13** Secret exposure guard: secrets (API keys, tokens, passwords) must never appear in plain text in logs, error messages, or diagnostic output. A masker/redactor must be applied before write. Includes credential-in-URL class: both query-parameter form (`?token=...`) and path-embedded form (`bot<id>:AA...` in request path). Masking is verified against secrets adjacent to other characters in any context, not only free-standing tokens — a masking suite whose fixtures contain only free-standing secrets can pass while production forms leak. Masking covers all output points through a single mechanism; per-channel point fixes do not satisfy this item. Output points include loggers owned by dependencies (HTTP clients, SDKs, drivers) that write secrets before application code runs; redaction installed at the handler level is the single mechanism that covers them; masking at application call sites does not satisfy this item for this class. Lineage: 1 real secret value + credential-in-URL patterns found in Stage 6 scan. **[CRIT]**
- [ ] **I14** Error handler registration: if an exception class is probed (caught and re-raised or logged) but has no registered handler or escalation path, the probe is incomplete — detection without reaction is not coverage. **[REC]**
- [ ] **I15** Layer-aware diagnostics: memory diagnostics must identify which memory layer a query addresses (persistent stores, session context, transient state) before interpreting the answer. Expected answer quality differs by layer: verbatim recall is expected from persistent stores, approximate or noisy answers are normal for fading session context. A noisy answer from a transient layer is not evidence of degradation; a precise answer from a persistent layer is not evidence of contradiction. Layer identification is a prerequisite for valid interpretation. Layer-aware diagnostics require a pinned timestamp format per store: mixed formats (ISO-T local time vs SQL-style UTC) force every consumer to carry a dual parser and silently shift by timezone offset. **[REC]**
- [ ] **I16** Diagnostic self-contamination: a diagnostic exchange (I7 self-report, health check) is itself a record written into the diagnosed memory. After the finding is resolved, the diagnostic record must surface paired with its resolution (link, marker, or co-injection) — not as "current state." An unresolved diagnostic complaint recursively confirms itself. Lineage: a self-report persisted as the fact "context is fragmentary" after the underlying issue was fixed; a predecessor record with the same complaint months earlier was also unlinked from its resolution — the pattern had already reproduced. **[IMP]**
- [ ] **I17** Monitoring and integrity rules over a memory store are consistent with that store's own declared policy. A store bounded by a declared retention policy (C1) is not verified by record presence — a presence- or row-count-based integrity check (I3) reports legitimate pruning as data loss. A condition the store's declared content policy permits — record sizes within the declared quota (C3), content the system is expected to hold — is classified as an observation, not as a degradation carrying a repeat counter and an escalation path (I10, I12). A rule that assumes the observed property moves in one direction only, applied where the declared normal state moves the other way, guarantees a false alarm on a healthy store: the escalation items, followed correctly, then produce the defect instead of preventing it. Verification: for each monitored condition, name the action that resolves it and the declared policy clause it violates — a condition with neither must not carry a counter or a latch; for each store under a presence-based integrity rule, diff that rule against the declared retention policy. **[IMP]**

## Section J. Change Management (CHANGE MANAGEMENT)

- [ ] **J1** Independent logical changes are isolated: one change per observation interval. Coupled changes (e.g., schema + application code) are explicitly grouped and documented as a single logical unit. Simultaneous independent modifications are excluded (otherwise the cause of regression is non-localizable). **[CRIT]**
- [ ] **J2** The success criterion of a change is measurable: baseline captured before (in tokens/numbers, not "by eye"), measurement after. The after-measurement is a reproducible artifact (run output, counter, diff), not an assertion; every claim in a remediation report is either evidence-linked or explicitly marked unverified. "Verified" means "reproduced", not "should work". **[IMP]**
- [ ] **J3** Every resolved incident is closed with a regression guard test; a fix without a test is considered incomplete. A test that is never executed (silent skip, async without runner, missing marker) is equally incomplete — it provides no evidence of correctness. Executed means the verdict is delivered to the scoring channel and cannot be silently ignored: exactly one verdict channel (a dual runner where each side ignores the other's result is a false green); deterministic execution (no races with background workers, no side-effects on shared process state); the guard operates on schema/state produced by the real migration path (hand-made fixtures drift from production stores); the guard asserts behavior, not source text (a constant check is documentation, not a test). Artifact-memory conflict cases should have regression guard tests where applicable. Inherited criticality: a J3 failure is scored [CRIT] when the guarded incident belongs to a [CRIT] item, [IMP] otherwise (precedent: I10 — warnings in [CRIT] zones). **[IMP]**
- [ ] **J4** Local validation of context assembly (a snapshot of "what the model will actually see") precedes live testing. **[IMP]**
- [ ] **J5** Changes are reversible: one change per commit, rollback of an individual step does not pull adjacent ones. **[IMP]**
- [ ] **J6** A documentation cycle is maintained: diagnosis → spec → review → session log → report → post-solution pattern (generalization with applicability signals); patterns are checked for applicability at the start of each new spec. **[REC]**

## Supplementary Recommendations

Not checklist items and not counted in the item total (category SUPP, docs/ADMISSION_CRITERIA.md).

**SUPP-EXT-01** External code-semantics tools: agents without built-in semantic code navigation (symbol/references lookup, project memory) are strongly recommended to use external tools of the Serena class (LSP-based semantic servers, semantic search, project-scoped memory). Rationale: flat, file-by-file audit loses cross-module relationships (proxy calls, dynamic imports, duplicated logic) — the class of errors invisible to line-level review. Constraint: valid only in read-only mode with respect to the audited system, with tool state kept external (P10-compatible); any tool with write access to the audited store is out of scope of this recommendation. **[REC]**

## Section K. Quick Diagnostics (Problem Smells)

Symptom → probable defect class. Used for quick navigation before a full pass.

| Symptom | Probable Defect | See Section |
|---|---|---|
| Model "analyzes" its own reports/responses | Feedback loop | F |
| Technical text, logs, code in "memories" | Input validation / scoring | A, D |
| Same data repeats in context | Write idempotency | B |
| Storage volume grew drastically after rebuild | Non-idempotent indexing | C |
| Data exists in storage, retrieval is empty | Write/read key mismatch | 0, D |
| Retrieval results assembled but absent from rendered prompt | Context key assembled but not consumed by renderer | E13 |
| "Works sometimes," "helps after restart" | Hidden stores, RAM state, cache | 0, C |
| Database is "clean" but the problem persists | There is a store outside the map | 0 |
| Old irrelevant displaces new | Static importance vs relevance | D |
| Model suddenly "loses" all long-term memory | Non-deterministic persistence key | D |
| Responses carry traces of unrelated topics/agents | Isolation boundary breach | G |
| Short casual queries get empty context | Aggressive retrieval gate | D |
| Response content is "cut off mid-word" | Blind truncation in assembly | E |
| Discovered secrets surface in responses | Leak to memory before validation | A |
| Hangs under load, "database is locked" | Access concurrency | H |
| Agent "guesses" instead of "remembering" | Embedding model mismatch / retrieval path | 0, D |
| Warnings "always existed," nobody reads them | False-green signal, warnings masking defects | I, J |
| async tests in unittest wrapper | Silent test skip, unexecuted test definitions | J, H |
| Test files found in assistant's live directory | Test isolation breach — filesystem not covered | H |
| Service restarts every hour, nobody knows why | Recovery loop without cause diagnosis | I |
| Dependency refused for days, system polls silently | Unescalated persistent failure | I |
| Millions of identical warnings over months | Warning noise budget exceeded, observability destroyed | I |

---

## Audit Result Protocol

Fill in after completing the pass:

```
Audit date:             ______
System under audit:     ______
System map completed:   yes / no (if no — audit is not complete)

| Section | items | yes | partial | no | n/a | failed [CRIT] |
|---------|-------|-----|---------|----|-----|---------------|
| 0. Map               | 10 | | | | | |
| A. Input validation   | 7  | | | | | |
| B. Write integrity    | 6  | | | | | |
| C. Growth             | 9 | | | | | |
| D. Retrieval          | 14 | | | | | |
| E. Assembly           | 13 | | | | | |
| F. Feedback loop      | 8  | | | | | |
| G. Isolation          | 7  | | | | | |
| H. Concurrency        | 6  | | | | | |
| I. Observability       | 17 | | | | | |
| J. Change management  | 6  | | | | | |

Warnings: ______ (all with documented per-item exceptions; 0 = clean)

Verdict:
- DOES NOT PASS: any [CRIT] failure — list: ______
- PASSES WITH CAVEATS: [CRIT] clean, [IMP] failures present: ______
- CONFORMS: no [CRIT]/[IMP] failures, only [REC] notes

Evidence (each failure → file/query/dump): ______
Priority remediation order: ______
```

**Verdict rules:**
1. Failure of any [CRIT] in sections 0, A, B, E, F means: the architecture in its current form is unsafe for long-term memory accumulation — until remediation, data will be lost, poisoned, or reproduce garbage.
2. [CRIT] failures in C, D, G, H, I, J permit operation only with compensating controls (monitoring, caller-side limits) and a remediation plan; for J the compensating controls are process-level: staged one-change-at-a-time rollout and a verified rollback path.
3. The audit is valid until the next significant architectural change; after each change, affected sections are re-examined (full pass — on architecture generation change).

Invariant: every section containing [CRIT] items is covered by exactly one of rules 1–2.

Inherited criticality: a J3 failure whose guarded incident belongs to a [CRIT] item is scored [CRIT], enters the [CRIT] failures list, and takes the verdict rule of its guarded item's section (rule 1 or 2).

---

## Note on the Standard's Origin

This standard was derived by generalizing years of operational experience, incidents, and their post-mortems across real assistant systems with multi-layered memory: self-contamination loops, silent amnesia from non-deterministic keys, long-term storage poisoning by external content containing secrets, volume doubling from repeated indexing, embedding model language mismatches causing retrieval failures, degradation from simultaneous changes, personality trait loss on restart, and feedback loops from storing model outputs alongside user inputs. Each item is backed by a real incident of the corresponding class; items without an incident base are marked [REC]. Incident references are maintained separately from this checklist and can be provided as audit evidence where required.
