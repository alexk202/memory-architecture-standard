# Changelog

All notable changes to the Memory Architecture Quality Standard.

**Criticality:** [CRIT] blocker — direct risk of data loss, poisoning, or uncontrolled degradation · [IMP] silent quality degradation risk · [REC] maturity and maintainability

## [Unreleased]

### Pending for the next minor release — auditor guidance for C9 (2026-12-28)

- **`docs/AUDIT_GUIDE.md`, new section "Verifying C9"** — explanatory; the text
  of C9 and its criticality do not change. Source: an external reading of C9
  after the v1.12 release, checked against the item text. Approved for the next
  minor release by the project owner; not in the guide until then. Text to land:

  > - **The target set is the request, expanded.** A request to delete a thread,
  >   a session or a user covers every record that belongs to it. The auditor
  >   states how the request expands into records, stores and key families, and
  >   searches for that set. Searching only for the identifier named in the
  >   request misses the residue.
  > - **"To completion" refers to the targets of this deletion**, not to a scan
  >   of the whole store. Deleting in batches satisfies C9 when the batches
  >   repeat until no target remains; a single bounded pass does not.
  > - **"Still served" means any path** by which the record can reach retrieval,
  >   a listing or the assembled context, not only the main search.
  > - **Soft deletion.** A record marked as deleted that no such path returns is
  >   not a C9 failure; whether keeping it is permitted is I4 and the declared
  >   retention policy.
  > - **The auditor does not run the deletion.** The verdict rests on reading
  >   how the deletion path enumerates its targets. A copy of the store taken
  >   after a deletion the project itself performed is additional evidence. If no
  >   such copy exists, the report says so, and the verdict is labeled static
  >   implementation evidence.

### Recorded for the next minor release — external case for the §2.2 marking rule (2026-12-30)

- **Corroboration, not a rule change.** The v1.12 rule (a defect reachable only
  under a supported non-default configuration keeps its verdict, with the
  precondition named) now has an external case confirmed by the audited
  project. GBrain (`garrytan/gbrain`): text extracted from images skips the
  checks applied to other content on import. Precondition: image import is off
  by default and has to be turned on by the owner. The project read the code,
  confirmed the behavior and does not consider it a security issue, on the
  ground that third-party text is information for an agent and never an order.
  The two positions do not conflict: whether something is a vulnerability is
  the project's threat model; whether the check covers the path is the audit
  verdict.
- Reported privately; the project agreed on 2026-12-30 to this description
  being published and asked that the default be stated. Code references and
  reproduction details from the private report are not published here.

### Pending for the next minor release — corrections to the Russian mirror (2026-12-30)

- **Baseline review of `translations/STANDARD_RU.md` done**: all 103 items, the
  introduction, the preparation steps, section K and the result protocol were
  read against `STANDARD.md`. The version gate compares item counts, versions
  and dates; it does not read meaning. No criticality marker, item reference or
  verdict rule differs. 24 corrections in 17 places follow; the English text is
  the reference and no requirement changes. Each replacement occurs exactly
  once in the named place. Checked by a
  second reader, whose six objections are resolved in the table. Not applied
  yet; to be applied in the release commit.

| Place | Kind | Now | To be |
|---|---|---|---|
| Glossary: Store | distorted | RAM-кэш, граф | RAM-кэш, графовая БД |
| П8 | distorted | на первом вызове вывода ошибкой | на первом обращении к модели (инференс) ошибкой |
| 0.5a | distorted | управление должно быть способно сработать | механизм должен быть способен сработать |
| 0.5a | distorted | Вызываемое, но неисполнимое управление ( | Вызываемый механизм с невыполнимым условием ( |
| 0.5a | distorted | защитное управление, которое присутствует, подключено и достижимо, но отключено в поставке | защитный механизм, который присутствует, подключён и достижим, но отключён в поставке |
| 0.8 | number | 9,848 | 9 848 |
| A1 | distorted | Извлечение идентификации различает | Извлечение сведений о личности различает |
| A4 | distorted | Извлечение смысла не совпадает с извлечением по форме: | Извлечение смысла не смешивает форму со смыслом: |
| A6 | distorted | получают понижающий вес | получают пониженный вес |
| B5 | format | «тихий return False» | тихий `return False` |
| C6 | distorted | аномалии (кратный рост за одну операцию) алертятся | аномалии (рост на порядок за одну операцию) вызывают алерт |
| C8 | number | 20,728 | 20 728 |
| C8 | missing | но не сработали ни разу. | но не сработали ни разу на всём корпусе. |
| E4 | typo | через без-потерьную/валидированную альтернативу | через альтернативу без потерь либо валидированную |
| H5 | distorted | продакшн-пути как дефолты в тестовых фабриках — нарушение | продакшн-пути как значения по умолчанию в тестах — нарушение |
| I10 | missing | агрегируется со счётчиком; | агрегируется со счётчиком, а не выводится каждый раз отдельно; |
| I13 | missing | так и встроенные в путь (`bot<id>:AA...`) | так и встроенные в путь запроса (`bot<id>:AA...`) |
| I13 | typo | пошточные исправления | точечные исправления |
| I13 | distorted | редактирование на уровне обработчика — единый механизм, их покрывающий | вымарывание секретов на уровне обработчика — единый механизм, который их покрывает |
| I13 | distorted | Маскировщик/редактор применяется | Маскирование или вымарывание применяется |
| I15 | missing | Диагностика с учётом слоя: должна идентифицировать слой памяти (персистентные хранилища, контекст сессии, транзиентное состояние) до интерпретации ответа. Дословный | Диагностика с учётом слоя: диагностика памяти должна определить, к какому слою обращён запрос (персистентные хранилища, контекст сессии, транзиентное состояние), до интерпретации ответа. Ожидаемое качество ответа зависит от слоя: дословный |
| I15 | missing | не доказательство деградации. Идентификация | не доказательство деградации; точный ответ из персистентного слоя — не доказательство противоречия. Идентификация |
| I16 | typo | сам являющаяся записью в диагностируемую память | сам является записью в диагностируемую память |
| SUPP-EXT-01 | missing | (прокси-вызовы, динамические импорты, дубли). | (прокси-вызовы, динамические импорты, дублированная логика) — класс ошибок, невидимый при построчной проверке. |

- **Procedure from now on:** at each release the changed items are read the same
  way, condition by condition, by the author of the translation and by a second
  reader. This is not a gate: the verdict of a language model on meaning is not
  reproducible and cannot block a release. A similarity score is not used; it
  barely separates a sentence from its negation.
- The mechanical comparison (criticality marker, item references, numbers, code
  fragments) was tried over all 103 items on 2026-12-30 and found no difference
  of substance; it becomes part of the guard below.

### Required for the next minor release — translation change guard (2026-12-30)

- **Owner decision: the next minor release does not ship without it.** A gate
  that keeps the Russian mirror from silently falling behind. It does not judge
  meaning; it guarantees that no changed text goes unread.
- **How it works.** A file in the repository holds, for every unit of text, a
  fingerprint of the English and of the Russian version as they stood at the
  last review. A unit is one checklist item, or one block outside the items
  (scope, glossary row, preparation step, marking rule, section K, verdict
  rules). The gate is red and names the unit when either fingerprint differs
  from the recorded one, or when a unit exists in one language only.
- **How it turns green.** The pair is read by the author of the translation and
  by a second reader, and the fingerprints of the units that were read are
  updated by name. There is no "update all" option: it would turn the guard
  into a formality.
- **Same gate, second check:** criticality marker, item references, numbers and
  code fragments are equal per item, with number formats normalized.
- **Test vectors, required with the gate:** English changed and Russian not;
  Russian changed and English not; unit missing in one language; marker
  differs; number format differs only (must stay green).
- **Order.** Tooling lands in its own commit. The first fingerprints are taken
  after the 24 corrections above are applied, so that the baseline is the
  corrected text. Then the gate is added to CI and to ADMISSION_CRITERIA §9.

### Backlog (pending)

- Backlog-only (not scheduled for 1.9): evidence linter for file:line
  references — resolved against the audited commit (the SHA from the
  report header), not the current tree; a --baseline delta mode for
  re-audits; a generator for per-item verdict rows from CSV/YAML input
- MAQS_BASE Stage 7: review of staged needs_review clusters
  (webhook-secret Permission denied ×22, context-truncate ×25);
  candidates pass the admission gate (docs/ADMISSION_CRITERIA.md §2),
  growth budget (§5) and release sync checklist (§9) before entering
  a release
- docs/VERIFICATION_QUERIES.md — example SQL/commands for
  each [CRIT] item; expand with filesystem and process checks
  (log sizes, orphaned index files, mtime divergence between
  related stores), not only SQL; on live WAL databases the
  before/after isolation guard compares rows/content, not the
  file md5 (a checkpoint changes the hash at zero row delta,
  producing a false failure signal)
- docs/CONTEXT_PROVENANCE.md — provenance labels
  (artifact_now / memory / model_output) in assembled context;
  makes E6/E12/F7 mechanically verifiable, not discipline-dependent
  (feedback from personal AI assistant)
- Section K: add "Tool" column with example verification tools
- standard.json / standard.yaml — machine-readable version
- CLI tool maqs audit — automated checking of verifiable items;
  --read-only / --external as the only permitted production mode
- Write-before-read verification (MAQS_BASE, H-section candidate)
- Regex input bound (MAQS_BASE, A-section candidate)
- Context overflow guard (MAQS_BASE, observation only)
- Type contract verification (MAQS_BASE)
- Axis C mechanism taxonomy: docs/TAXONOMY.md (MAQS_BASE)
- Single source for every version a repository declares, with a local gate:
  four drift findings in the v1.11 release — an evaluator page derived from
  SPEC v0.3, a mapping-doc heading, a dead version pin in the GitHub action,
  and a harness promise pinned to an already-released version — had one cause:
  a version claim outside any gate's scope. A version is declared once in the
  repository it belongs to; a dependent repository does not repeat it but
  references it, and the local gate compares mentions against that reference,
  never against another repository. The standard is primary: MAQS-Way carries
  the MAQS version only as `maqs_core_reference`, and the evidence repository
  carries no independent claim about it beyond the sync journal and one header
  the other files point at. Moving a reference is a release act under
  `docs/core-reference-policy.md`, not something a gate establishes.
  **Tooling, not a candidate:** the four drifts are measured and the class is
  real, but a version claim ageing inside a repository is documentation
  hygiene, not a defect of memory architecture — it fails §2.2 and is excluded
  by §1. The rule belongs in §9 (release sync) and in the gates; it must not be
  proposed as a numbered item. The §9 line shipped in
  v1.12; the gate work remains, as a separate tooling commit. Known places the
  gate does not read: per-section counts in the README, the template and the
  Russian mirror, the growth table in ADMISSION_CRITERIA §5, and the P1–Pn range
- Wording pass, no number: I1 ("monitoring is operational") and C6 ("are
  monitored") assert a runtime property an auditor cannot establish; restate
  them as what is wired and what evidence of firing exists
- Report gate: a soft check for an `n/a` verdict with no stated reason. The
  rule itself (v1.12) is a judgment the gate cannot make; an empty reason it
  can see

## [1.12] - 2026-12-28

*103 items (was 102). One new numbered item, three extensions, one protocol
amendment, one preparation step, one glossary term and an explicit scope
statement. The item from the community source is its first of 5 permitted
(ADMISSION_CRITERIA §5). Attribution: review and approval by the project
owner.*

### Added

- **C9 Deletion verified against the request** [CRIT] (section C 8 → 9):
  absence after deletion is verified against the identifiers that were asked to
  be removed, not against the internal agreement of the layers, and the
  deletion path enumerates its targets to completion. C4 does not catch the
  defect: the residue is consistent across source and derived representations,
  so the set-difference is empty while the record is still served. Lineage,
  reported and measured by the author of memxray (`github.com/mac146/memxray`):
  `langgraph-checkpoint-redis` 0.6.0 with Redis 8.12.0 — after
  `delete_thread()` on a thread of 10,050 checkpoints, 150 keys remained and
  `list()` still returned 50 checkpoints for the deleted thread; cause, a key
  search capped at 10,000 results; public issue
  `redis-developer/langgraph-redis#280`, with a reproduction script in the
  memxray repository. Full record: `docs/CANDIDATE_QUEUE.md`, C-2026-12-07-04.

- **Step P12 — the audited version is fixed** (Preparation Phase, not a
  numbered item): a commit hash or artifact digest is recorded before the
  audit begins. The report gate (R5) already requires the identifier, or an
  explicit no-SHA statement, in the report header; the standard itself did not
  ask for it. Lineage: an audit of 2026-12-13 ran against an archive with no
  repository metadata, the upstream commit was identified only afterwards, and
  one item (J1) had been scored against an artifact of the snapshot rather than
  a property of the project.

### Changed

- **§2.2 marking rules — a defect reachable only under a supported non-default
  configuration keeps its verdict**, with the precondition named in the
  evidence; `n/a` is prohibited wherever the mechanism exists and is defective.
  `docs/AUDIT_GUIDE.md` and the report template carry the same rule. Lineage:
  in the 2026-12-13 audit eight verdicts were withdrawn because the subsystem
  is disabled by default; on review three (B5, D8, 0.5) were restored, the
  `n/a` count fell from 17 to 14, and the [CRIT] count moved 44 → 36 → 39 on
  unchanged evidence.

- **I12 extended — a declared memory layer narrows the permitted reaction to
  halt.** I12 accepted flagged degradation as a sufficient reaction; for a
  memory layer it is not. The startup requirement of §2.4 now has an item to be
  scored against.

  **Lineage.** Primary — the case existing items miss: a Telegram assistant,
  2025-11-11, whose conceptual-memory layer failed to initialize (`could not
  find MARK`); the handler logged "conceptual cache unavailable, running
  without conceptual enrichment" on every message, the process started at
  18:21:07 and answered 6 API requests until a restart at 23:34:06, while
  17,836 records in `conceptual_nodes` took no part in context assembly and
  the answers looked normal from outside. Visibility was present, degradation
  was flagged, I12 as stated is satisfied, and the layer was gone.
  (`enhanced_memory_manager.log:131-132,141,153-154`; the bot's
  entry module, lines 137-153;
  `handlers/message_handlers.py:120-126`; corpus record MB-2026-89094.)

  **Supporting** — the case existing items partly catch: a Telegram assistant,
  2026-08-21 to 2026-08-31, where `VectorMemory` and `TemporalMemory` both
  failed to construct (unexpected keyword argument `db_pool`) and were set to
  null, after which the startup log reported "Enhanced MemoryManager
  initialized with VectorMemory, TemporalMemory, SemanticMemory". The process
  ran for 10 days, handled 197 updates, and its memory worker reported 406
  tasks with 0 errors. On a copy of the store taken at the end of that run:
  4,467 rows in `vector_embeddings` and 4,636 in `temporal_memories` were
  unreachable, 560 new records were written to `memories` during the window,
  and both absent stores received none — their latest `created_at` frozen at
  2026-07-14. The false success report is already an I10 failure and the
  absence of escalation is already I12; what neither covers is that the
  process started at all. (`memory_core/memory_manager.py:203-230`;
  `claude_enhanced.py:1586-1587`; corpus record MB-2026-6561.)

  **Third case, from an external audit (2026-12-13).** The audited framework
  resolves its memory backend inside a broad exception handler, logs a warning
  and returns no backend, so a misconfiguration starts the system with memory
  silently absent. It had to be recorded against 0.5a as a clarification
  because no item covered it: §2.4 of the standard requires startup to refuse,
  but it is methodology prose, and a violation had no item to be scored
  against. I12 is now that item. Two internal cases and one external, in three
  unrelated systems.

  **Corroboration, not lineage:** two further starts of another assistant with
  the same layer uninitialized (2026-08-03, 2026-09-25, corrupt pickle blobs).
  A parallel reader was serving concepts from the same database throughout, so
  the layer's records did not become wholly unreachable; the class is shown,
  the measurement is not clean.

  **Not re-proposed as a new item.** The false success report is I10
  ("success on unperformed work", escalated as a B5-class failure); the
  missing escalation is I12 as already written. Only the adequacy of flagged
  degradation for a memory layer was uncovered, which is a narrowing of an
  existing clause.

- **0.3 — extension**: write/read key divergence includes
  divergence between two writers of the same structure. A migration path that
  recreates a derived index with a column set other than the one the
  steady-state write path and the query contract assume is the same defect
  class as a reader keyed differently from its writer, and is verified the same
  way — by comparing the keys each path uses, not by confirming that the
  migration ran. Lineage: a search-index migration recreates the index with an
  extra leading column, so the ranking weights apply one column off, record
  identifiers become matchable text in the index, and rows written by the
  migration are keyed differently from rows written in steady state; fresh
  installations are unaffected and only upgraded stores carry it, which is why
  neither a schema review nor a fresh-install test shows it.

- **0.5a — extension**: "able to fire" includes "enabled
  in the configuration the project ships". A control that is present, wired and
  reachable, but disabled by the shipped default, cannot fire and is evidence
  of nothing. Lineage: in the audited framework the capability gate and the
  injection scan over skill manifests are both shipped disabled and the
  boundary guard is never constructed; each was found present by inspection
  before the default configuration was read. Recorded as an extension rather
  than a new "secure defaults" item, which fails §2.2 as general engineering
  practice — see `docs/REJECTION_LOG.md` R-2026-12-14-02. The search form is
  recorded as the third shape of pattern 12 in
  `docs/patterns/TEST_EVIDENCE_PATTERNS.md` (trigger, reach and enablement),
  alongside the unreachable trigger and the unreachable target.

- **Glossary — "Copy (of a store)"** defined: the term is used by several
  verification clauses and by P11, and a read-only connection or a replica does
  not satisfy it.

- **Scope and order of use stated explicitly** in `STANDARD.md`, its Russian
  mirror and `README.md`: what the audit reads, what it does not establish, and
  that the checklist is a floor, not a ceiling. Checked against all 102 items
  of v1.11 before release; no item contradicts it, and two loose wordings (I1,
  C6) are in the backlog.

- **Release sync (ADMISSION_CRITERIA §9)**: a version is declared once, in the
  repository it belongs to; `CITATION.cff` and `AGENTS.md` added to the list of
  files to sync. The supplementary-recommendations note no longer repeats the
  item count (it still said 98).

### Added (documentation)

- **docs/VMG_ALIGNMENT.md** — alignment and gap analysis against Verifiable
  Memory Governance (VMG), the five-primitive framework of Lin et al.,
  arXiv:2604.16548, pinned to version v6 (2026-11-23). Non-normative: it
  admits nothing and changes the status of no item. Coverage is high on write
  authorization and provenance capture; the findings are that no item requires
  an authorization decision to be recorded, that lineage need not stay
  resolvable through summarization and merge, that a restore is not required
  to return primary and derived stores to one consistent point nor forbidden
  from reinstating records erased after the recovery point, and that deletion
  requires sync (C4) but not verified absence. Two halves of VMG are recorded
  as out of scope rather than as gaps, per ADMISSION_CRITERIA §1: the
  principal/ACL policy model, and bounded reconstruction after deletion, which
  is established by attack and fails §2.4 as a checklist item.
- Four candidates from that mapping entered `docs/CANDIDATE_QUEUE.md` as
  C-2026-12-07-01…04. All four fail §2.5 — a framework in the literature is
  not a measured incident — and stay queued until an incident with
  measurements appears (C-2026-12-07-04 did so on 2026-12-10 and is C9 above).
- The roadmap entry "G8: Forgetting cascade" moved into the queue as
  C-2026-12-07-04 and lost its reserved checklist number (queue rule 1: no
  number before admission; one class, one key).
- **Pattern 12** in `docs/patterns/TEST_EVIDENCE_PATTERNS.md` (candidate): the
  questions to ask of every control under 0.5a — trigger, reach, enablement.
- Rejected from the same audit, with reasoning recorded in
  `docs/REJECTION_LOG.md`: R-2026-12-14-01 (endpoint reporting success with an
  error inside the payload — §1/§2.2, API correctness) and R-2026-12-14-02
  (secure defaults as its own item). One candidate entered
  `docs/CANDIDATE_QUEUE.md` as C-2026-12-14-01 (empty retrieval result
  indistinguishable from an unreachable store); it fails §2.5 — a static code
  reading is not a measured incident — and its §2.3 standing against
  R-2026-12-06-04 is recorded there for the owner to settle.


## [1.11] - 2026-12-06

### Added (live assistant memory remediation, 2026-12-05)

*Derived from a live audit and remediation of a local assistant's memory system
(`Ljosha`, 2026-12-04/05). Both items passed the admission criteria
(docs/ADMISSION_CRITERIA.md) with measured lineage taken on a copy of the store
opened `immutable=1`; the live bases were never opened for analysis (P10).
Growth budget: 2 of 5 permitted from a single source. Attribution: internal
review and approval by the project owner.*

**New items (2):**

- **D13 Derived ranking value persisted into its source field** [CRIT]: a
  ranking signal is not recomputed from its own previous value and stored back
  into the same field. Signals are stored; weight, score or confidence is
  derived at query time and written back to no field that participates in its
  own computation. The transformation compounds, is not idempotent, and
  overwrites the original signal irrecoverably — remediation can stop the decay
  but cannot restore what was overwritten. The defect is aggravated where
  retrieval, rather than a schedule, triggers the recomputation: reading the
  store then degrades exactly the records retrieval found, and the system
  forgets what it uses most. Distinct from D12: D12 bounds the magnitude of a
  catch-up pass over a correctly separated signal, while this item concerns the
  direction of the write — no bound makes a self-consuming field safe.
  Verification: trace every writer of each ranking-consumed field; a field that
  is both an input and an output of the same computation is a finding. On a
  copy, compare records reachable by the primary retrieval path against the
  active total. Lineage: Ljosha, 2026-12-04/05 — two independent decay writers
  persisted `importance * 0.95^days` into the field they read, one of them
  inside the recall path; of 2492 stored records 10 were reachable, and 10
  distinct records surfaced across 55 fixed questions. After deriving weight at
  query time and ranking relatively instead of gating at 0.2: 2492 reachable,
  146 distinct across the same questions. The pre-decay values remain
  unrecoverable.

- **I17 Monitoring contract matches the store's declared policy** [IMP]:
  monitoring and integrity rules over a memory store are consistent with that
  store's own declared policy. A store bounded by a declared retention policy
  (C1) is not verified by record presence — a presence- or row-count-based
  integrity check (I3) reports legitimate pruning as data loss. A condition the
  store's declared content policy permits — record sizes within the declared
  quota (C3), content the system is expected to hold — is classified as an
  observation, not as a degradation carrying a repeat counter and an escalation
  path (I10, I12). A rule that assumes the observed property moves in one
  direction only, applied where the declared normal state moves the other way,
  guarantees a false alarm on a healthy store: the escalation items, followed
  correctly, then produce the defect instead of preventing it. Verification: for
  each monitored condition, name the action that resolves it and the declared
  policy clause it violates — a condition with neither must not carry a counter
  or a latch; for each store under a presence-based integrity rule, diff that
  rule against the declared retention policy. Lineage: Ljosha, 2026-12-05 — an
  anomalous-message count (7 records over a 20,000-character threshold, a
  permanently normal state: the owner pastes documents into the dialog) carried
  a repeat counter at 2 against an escalation threshold of 3, so the next
  startup would have latched a critical verdict and the startup gate would have
  refused to start a healthy system; a feedback store bounded by TTL 90 days and
  100,000 events was classified as count-tracked, so legitimate pruning would
  have been reported as data loss — while a second store with equally legitimate
  TTL deletion had already been classified correctly, which is what exposed the
  inconsistency as one of classification rather than of arithmetic.


### Added (controlled retrieval-feedback experiment, 2026-12-06)

*Derived from a controlled experiment on a live assistant's memory during
remediation, on a snapshot opened `immutable=1`; counters were held in process
memory and the live stores were never opened (P10). Passed the admission
criteria with measured lineage and an independent control channel. Growth
budget: third of 5 permitted from this source (D13, I17, D14). Attribution:
internal review and approval by the project owner.*

- **D14 Ranking signal derived from past retrieval outcomes** [IMP]: a ranking
  signal is not derived from the outcomes of past retrievals unless a ranking
  channel independent of those outcomes is guaranteed. Where a counter of past
  selections, uses or offers feeds the ranking function, retrieval concentrates
  retrieval and the reachable set of records shrinks with use. The reference
  loop closes a second time — RETRIEVAL → RETRIEVAL — with no content
  re-entering memory, so an audit of feedback contamination finds nothing: the
  loop runs through a statistic rather than through text. Nearest existing
  items and why they miss it: F5 prohibits a write side-effect of retrieval
  into the searched store, but in its stated scope of content — recall results
  re-entering as records, the query persisted as a record, a self-match
  consuming a retrieval slot — while a usage counter creates no record, matches
  nothing and consumes no slot; F4 measures the share of model-generated
  content, which was 19% at measurement, i.e. healthy; D13 covers a derived
  value persisted into its own source field, whereas here the counter is a
  separate field correctly derived at read time. Two mechanisms amplify the
  closure and are verified with it: a term whose normalization is unbounded
  above exceeds its declared share; and absence of history mapped to the worst
  value of a term's band rather than its neutral point, converting "never
  tried" into "tried and found useless". Verification is static and sufficient
  on its own: enumerate ranking inputs produced by retrieval itself and confirm
  for each a bound equal to its declared share and a neutral mapping for empty
  history. Where a figure for the cost is required, run one varying question set
  with the signal live and frozen and compare distinct records reached; a metric
  that behaves identically with and without feedback does not measure feedback.
  Lineage: Ljosha, 2026-12-05/06 — 24 rounds of 55 questions drawn without
  repeats from a pool of 1307, two arms identical but for the counter, cosine
  control channel identical in both at 1556 distinct records: 711 against 1164
  distinct reached, a gap of 453 (39%); 979 against 1345 (366, 27%) after
  bounding each term to its declared share; 1278 against 1458 (180, 12.3%) after
  mapping empty history to the mid-band. A term with declared share 0.2
  contributed 0.200, 0.271, 0.404 and 0.553 at 6, 13, 50 and 217 offers, against
  a principal term whose maximum is 0.700. Of 69 records dropped from a
  reachable set, 68 had zero usage history. An earlier run of the same 55
  questions 25 times showed both channels flat, read at first as a lock-out and
  in fact an artifact of a deterministic ranker answering identical questions;
  the control channel exposed it, and the varying question set is part of the
  item's verification for that reason.


### Changed (live assistant memory audit, 2026-11-28)

*Derived from a live audit and remediation of a local assistant's memory system.
The extension passed the admission criteria (docs/ADMISSION_CRITERIA.md) with
measured lineage. Editorial rule applied: the extension names a failure
mechanism, not an episode; draws a boundary, not a list; is verifiable by
procedure or observation. Attribution: internal review and approval by the
project owner.*

**Extensions (1):**

- **D1** expanded: the threshold's placement is justified by measurement against
  records known to be relevant to their queries, not by a statistic derived from
  the metric's own top-ranked output. A threshold calibrated on the metric's own
  top-N sits above the range where genuine matches fall and penalizes all of
  them, while the item remains nominally satisfied — a soft threshold exists and
  importance does not override it. Where no value separates labelled targets from
  random pairs, the gate is neutralized rather than tuned.

### Changed (live assistant memory remediation, 2026-12-05)

**Extensions (1):**

- **D1** expanded, second direction: verification against the observed
  distribution is two-sided. A threshold above the range where genuine matches
  fall penalizes every true match (the clause added 2026-11-28); a threshold
  below the whole observed distribution of the scores it gates is inert — it
  removes nothing, and an auditor reading the code finds a protection that does
  not protect. Both directions are checked against the same artifact: the score
  distribution of labelled targets and of random pairs from the same corpus. A
  gate whose removal changes no output is dead, and is recalibrated or removed
  rather than left standing as evidence of protection. Lineage: a similarity
  floor of 0.10 sat below the 25th percentile of 125,971 positive pairs
  (p25 0.0227) and below almost every top-5 minimum (p25 0.229 across 1307 user
  turns); output composition was identical at 0, 0.01, 0.05 and 0.10 (275
  results, 219 distinct records, 0 empty of 55 questions), while 0.3 emptied 14
  of 55 questions and 0.5 emptied 37.

### Changed (2026-12-06)

- **§1 Reference Loop Model**: the loop is noted to close twice. Besides
  OUTPUT → INGESTION, a ranking signal fed by retrieval outcomes closes
  RETRIEVAL → RETRIEVAL. The second closure carries no content and is therefore
  invisible to a check for feedback contamination. The `Loop → Sections Mapping`
  table is corrected with it: the RETRIEVAL row gains closure of ranking on its
  own past outcomes, and the FEEDBACK row is scoped to recursion of content,
  with a pointer to D for a closure running through a ranking statistic.
  Without the table change the standard would route every feedback edge to
  Section F — the misdirection D14 measures.

- **Candidate queue and rejection log introduced**: `docs/CANDIDATE_QUEUE.md`
  holds candidates awaiting evidence under a fixed schema, with no checklist
  number reserved before admission; `docs/REJECTION_LOG.md` is the append-only
  log §3 of the admission criteria has referenced since v1.7 without the file
  existing. `docs/ADMISSION_CRITERIA.md` gains §10 describing both. The
  `[Unreleased]` backlog in this file keeps roadmap and tooling work only.
  Migration: the candidate entries previously held in the backlog list move to
  the queue and lose their reserved numbers — the "E14 Edit-state verification"
  entry becomes a queue entry targeting section E with no number, since it held
  a checklist number through two releases without having passed the gate.

## [1.10.1] - 2026-11-18

### Fixed (standard header, 2026-11-18)

- The version line in the header of `STANDARD.md` and its Russian mirror
  declared **1.9 (2026-11-03)**. It was last updated by the 1.9 release and
  was missed by both 1.9.1 and 1.10, so the 1.10 snapshot — the one archived
  under its DOI — misstated its own version while carrying 99 items. The item
  set, the markers and the pass/fail logic are unchanged: an audit run against
  1.10 stays valid, and 1.10.1 differs from it only in what the document says
  about itself.

### Added (release tooling, 2026-11-18)

- `scripts/check_version_sync.py` — a hard gate over the stated version, the
  release date and the item counts. Single source: the newest release heading
  in `CHANGELOG.md`. It checks both checklist headers, the README version and
  item badges, the README intro and total, the QUICK_CHECK header and link
  text, the report template's version field and footer, the template's verdict
  row count, `CITATION.cff` (version and `date-released`), and that both
  checklist files carry the same number of items. The hole it closes: the
  release sync checklist named items, wording and the protocol table but not
  the header line, and per-release greps searched for item counts and for
  "v1.9" with the prefix, which does not match "1.9".

### Changed (release sync checklist, 2026-11-18)

- `docs/ADMISSION_CRITERIA.md` §9: the `STANDARD.md` and RU mirror rows now
  name the version and date in the header.

## [1.10] - 2026-11-18

*Checklist 98 → 99: D12 (retrieval). Item set changed — audits must run
against v1.10; reports against v1.9 or v1.9.1 remain valid for their
own item set.*

### Added (bounded catch-up decay, 2026-11-18)

- **D12** Bounded catch-up decay — time-driven suppression of importance
  is applied in bounded increments; a decay policy activated or resumed
  after a dormant period (a disabled feature, a fixed defect, a migrated
  store) must not apply the whole accumulated elapsed time in a single
  pass. The requirement is stated in terms of discrimination rather than
  magnitude: decay applied with one elapsed value to every record is a
  monotonic transformation and preserves the ranking order, while the
  floor and per-layer decay rates destroy it. The two remedies — a
  bounded catch-up window, which preserves the dormant interval, and a
  rebase of the last-applied timestamp, which discards it — are not
  equivalent; which one applies is a declared decision the audit verifies
  against the code. [IMP] Sourced from live remediation of a personal AI
  assistant's memory system: a dormant decay control, once fixed, moved
  97% of active records to the importance floor on its first pass.

### Changed (release sync, 2026-11-18)

- `docs/ADMISSION_CRITERIA.md` §9: the release sync file list now names
  `docs/QUICK_CHECK.md`, `examples/AUDIT_REPORT_TEMPLATE.md` and the RU
  gate vectors under `tests/audit_report/` — three sync points it
  previously omitted, each of which drifts silently when the item count
  changes.

## [1.9.1] - 2026-11-11

*Checklist unchanged at 98: normative clarification of the verdict rules
(section J gains an operating consequence), Audit Result Protocol table
corrected to D = 11, gate check R8 enforcing both invariants, and an
extension of preparation step P8. No items added, removed or retagged.*

### Changed (preparation phase P8, 2026-11-09)

*Origin: an independent rerun of a behavioral isolation test on an external
memory layer. An exported provider API key took precedence over the endpoint
declared in the harness config for the chat client, but not for the embedder,
which reads the config directly. All storage channels passed and the run
aborted on the first inference call with an invalid-model error, so the
invalidation surfaced mid-run rather than at startup. Unsetting the variable
reproduced the prior verdict artifact 1:1 — config hash and every verdict,
counter and control unchanged. Measured and reproduced, so admitted as an
extension of P8 per docs/ADMISSION_CRITERIA.md §2.3 and §3: no new number,
preparation-phase gate phrase unchanged, checklist unchanged at 98.*

- **Step P8 (Runtime environment awareness) extended:** the exported
  environment variables that the audited system reads are now part of what the
  auditor records before the run. A variable may take precedence over the
  declared configuration and redirect a client silently, and that precedence
  need not be uniform across components, so a run can break mid-way rather
  than at startup. Such a run is VOID — neither a pass nor a failure of the
  audited system. EN and RU mirrored.

### Fixed (verdict rules and Audit Result Protocol, 2026-11-05)

*Origin: an external audit of the working tree against v1.9 — the standard's
own rules and protocol table had drifted from the checklist.*

- **Verdict rules: section J had no operating consequence.** Rule 1 covered
  sections 0, A, B, E, F; rule 2 covered C, D, G, H, I. A [CRIT] failure in
  J (J1, or J3 with inherited [CRIT]) still yielded DOES NOT PASS but had no
  stated operating consequence. Rule 2 now includes J and names
  process-level compensating controls for it; an inherited-[CRIT] J3
  failure takes the rule of the guarded item's section. Added the
  invariant: every section containing [CRIT] items is covered by exactly
  one of rules 1–2. (found during an external audit)
- **Audit Result Protocol table: section D item count.** The table listed
  D = 9, stale since D10 and D11 were added; corrected to D = 11. The table
  total now reconciles to 98. Enforced by `scripts/check_audit_report.py`:
  new hard check R8 (standard-internal consistency, `--standard`
  resolutions — git-tag resolutions audit reports against immutable
  snapshots and skip R8, with the skip reported) verifies both invariants:
  every section with [CRIT] items is covered by exactly one verdict rule,
  and the standard's own protocol table reconciles with the parsed
  checklist per-section and in total. Two new vectors
  (red_r8_rule_gap, red_r8_table_drift, synthetic standards carry the exact
  defect shapes); run_vectors 37 → 39.

### Notes (verdict rules and Audit Result Protocol, 2026-11-05)

- Normative clarification without changes to the item set, item tags or
  pass/fail logic.
- Protocol table updated: D = 11 (EN + RU).

## [1.9] - 2026-11-03

*Checklist 96 → 98: D10, D11 (retrieval); C4 renamed and extended;
A4 extended; D8 measured lineage only. Sourced from a live audit of a
personal AI assistant's memory system. Audits must run against v1.9.*

### Added (memory-audit wave, 2026-11-03)

- **D10** Similarity computation contract — index metric direction
  (distance vs similarity) and normalization assumptions must match
  across index construction, query encoding, and all score consumers.
  [CRIT] Sourced from live audit of a personal AI assistant's
  retrieval pipeline.
- **D11** Scope isolation in shared retrieval index — per-scope
  filtering before top-K cut or proportional oversampling; explicitly
  distinct from G2 (data access vs slot displacement). [IMP]
  Sourced from live audit of a personal AI assistant's memory system.

### Changed (memory-audit wave, 2026-11-03)

- **C4** Renamed "Vector index sync" → "Derived representations sync";
  extended trigger set: content updates and identifier-schema
  migrations require sync of all derived representations; migration
  stamps are invalidated by schema changes.
- **A4** Extended: degraded extraction paths (fallback, timeout) must
  mark records, demote in ranking, and exclude from derived structures.
- **D8** Added measured lineage: monolingual vs multilingual model
  benchmark (recall@10 0.540 vs 0.670, +24%) with morphological
  collapse evidence on non-English corpus.

### Notes (memory-audit wave, 2026-11-03)

- **Potential candidate (not adopted):** Edge-type gating in graph
  traversal — heterogeneous edge types traversed interchangeably
  fill bounded retrieval windows with temporally-adjacent but
  topically-irrelevant results. Deferred pending additional
  cross-project evidence. [IMP]

### Added (docs, 2026-10-30)

- **docs/QUICK_CHECK.md**: an entry page with 12 [CRIT] items of v1.8.1
  (0.1, A1, A2, I13, F1, C1, C4, D8, E1, E7, G1, I6), each with a symptom,
  a five-minute check, a pass criterion and a link to its section. No new
  norms; item texts unchanged; checklist unchanged at 96. Linked from the
  README Quick Start.

### Added (audit-report consistency gate, 2026-10-27)

*Incident: an agent-run static audit of an external project (2026-10-26,
against v1.7, reviewed the same day): the final verdict happened to be
correct while nearly everything supporting it was wrong — criticality
assigned by the auditor, not taken from the standard (4 items inflated
to [CRIT]: A6, C6, F8 are [IMP], E10 is [REC]; 14 actual [CRIT] failures
missing from the list), the protocol written separately from the rows
(6 of 11 sections wrong), no audited version (snapshot without .git),
"Warnings: 0" without a run, sections declared CONFORMING while holding
[IMP] failures. Procedural failures — mechanically catchable, so now
caught by a gate. Package goes to [Unreleased]; no release until the
gate has been through a live audit, owner decision.*

- **scripts/check_audit_report.py** — audit-report consistency gate
  (stdlib only, read-only, exit 0/1). Hard: R1 coverage (exactly one
  verdict row per checklist item, no unknown ids), R2 declared [CRIT]
  list = computed, R3 protocol counts = per-item rows, R4 overall
  verdict, R5 provenance. Soft (fail only under --strict): S1
  evidence-status marking, S2 "Warnings: 0" in a static audit, S3
  section claims vs failures. Standard resolution: --standard-version
  <tag> → `git show <tag>:STANDARD.md`; without the flag — the report's
  "Standard version" field; no flag and no field → hard R5 (coverage
  checks skipped). R4 reads the checked verdict line ([x]; zero or more
  than one checked → hard R4). J3 inherited criticality (v1.8.1): a
  failing J3 row naming a [CRIT] guarded item is scored [CRIT] in R2/R4
  and in the per-section [CRIT] counts — the same rule everywhere, so
  per-section codes reconcile with the list (§2.2 step 6). The gate
  checks consistency, not correctness: a wrong "yes" with a consistent
  protocol stays green — the reviewer's job.
  First live use: re-audit of a local assistant against v1.8.1
  (2026-10-28). The gate caught a missing [CRIT] entry (R2), forced
  protocol recounts (R3), and blocked a softened overall verdict (a
   [CRIT] partial scored as a failure). Russian-language support
   (markers, verdicts, labels, headings) added after this run.
   Follow-up: the gate output reports the recognized language for the
   standard and the report ("languages: report=ru, standard=ru"), and
   gate messages name the actual standard file and the criticality
   marker in the standard's language ("marked [ВАЖ] in
   translations/STANDARD_RU.md" when checked against the Russian
   standard; "marked [IMP] in STANDARD.md" for a tag resolution).
- **examples/AUDIT_REPORT_TEMPLATE.md** — header fields (Standard
  version; Audited version: SHA | no-SHA with reason and
  reconstruction; Audit type: static | behavioral | mixed; Warnings:
  <n> | not collected), per-item verdict rows (evidence-status column
  carrying the v1.7 glossary terms; dedicated guarded-item column for
  J3), protocol table computed from the rows, never hand-written.
  Pre-Audit section: P11 step (Agent audit discipline) added per
  STANDARD.md v1.8.1 — the template's P-list had lagged at P1-P10
  since v1.7. Language note: the report may be written in English or
  Russian — the accepted Russian aliases (markers [КРИТ]/[ВАЖ]/[РЕК],
  verdicts да/частично/нет/н/п, verdict labels НЕ ПРОХОДИТ /
  ПРОХОДИТ С ОГОВОРКАМИ / СООТВЕТСТВУЕТ, the "## Вердикты по пунктам"
  and "## Провалы [КРИТ]" headings, the Russian protocol-table
  header) are listed; item ids and evidence-status values stay as
  standard identifiers. Protocol note: the Failed [CRIT] column holds
  the NUMBER of [CRIT] failures per section, the item list lives in
  the Critical Failures section.
- **docs/AUDIT_GUIDE.md §2.2** — two rules: criticality is copied
  verbatim from STANDARD.md of the audited version; the protocol is
  computed after the last verdict row (by the gate or the same rule by
  hand).
- **tests/audit_report/** — synthetic vectors + runner (25 runs): GREEN
  all-yes; GREEN mixed with correct protocol; GREEN J3-[CRIT]-guard
  applied correctly; RED one per class — R1 missing/dup/unknown, R2
  inflation/omission, R3, R4 wrong-verdict/zero-checked/all-three, R5,
  S1–S3 (default + --strict), J3 inheritance. Russian-language vectors
  (added after the first live run): GREEN fully-Russian mixed report;
  RED R2 — an [IMP] item listed in "Провалы [КРИТ]"; RED R3 — text
  instead of a number in the Failed [CRIT] column; RED R4 — a [CRIT]
  partial with the softened "ПРОХОДИТ С ОГОВОРКАМИ" verdict. The
  external-project report is deliberately NOT committed. The runner also
  re-runs the RU GREEN and RU R2 vectors against the Russian standard
  itself (--standard translations/STANDARD_RU.md; the PASS line shows
  [standard=ru]) — 27 runs.
- docs/proposals/PROPOSAL_audit_report_gate.md — the proposal
  (incident anonymized per the name policy).
- Gate run on examples/AUDIT_REPORT_2026-09-01.md against v1.2
  (--standard-version v1.2): GATE RED, recorded as-is — R1: all 80
  items lack gate-format verdict rows; R2: the declared [CRIT] list
  names B4, which is [IMP] in v1.2, and 15 more items whose verdicts
  are not machine-readable in that report; R3: all 11 section rows
  mismatch; R4: two checked verdict lines (the file carries the
  2026-08-31 primary verdict and the 2026-09-01 re-audit verdict); R5:
  no commit SHA and no no-SHA statement; soft S1. Expected: the report
  predates the gate's report format; the historical report unchanged.

Checklist unchanged (96). No release: the gate ships to [Unreleased]
until it has been through a live audit (owner decision).

### Added (audit-report gate checks R6/R7/S4, 2026-10-28)

*Origin: first external audit: gate was GREEN with a [REC] item in
Important Failures, a missing [IMP] failure, and deviations accepted by
the auditor — R2 reconciled only the [CRIT] list, and nothing checked
who accepted the deviations.*

- **scripts/check_audit_report.py** — three new checks. Hard R6
  (imp-list): the Important Failures table must equal the computed
  [IMP] failures (verdict partial/no on an item marked [IMP] in
  STANDARD.md; a J3 that inherited [CRIT] belongs to R2, not here) —
  over-listing is reported per item in the R2 wording ("marked [РЕК] in
  translations/STANDARD_RU.md" against the Russian standard), omission
  as one line with the id list, and a missing Important Failures table
  with [IMP] failures on record as its own line. Hard R7
  (deviation-items): every id in the Accepted Deviations table must be
  a checklist item with a partial/no verdict — there is nothing to
  accept otherwise ("has verdict 'yes' — nothing to accept", "is not an
  item of <standard file>"). Soft S4 (accepted-by, exit 1 only under
  --strict like S1–S3): the "Accepted by" / «Кем принято» cell must be
  filled and must not equal the report's Auditor field (case- and
  whitespace-insensitive); deviation rows without the column are
  reported as well. RU report headings «## Провалы [ВАЖ]» and
  «## Принятые отступления» recognized (RU_REPORT_RE extended);
  docstring updated.
- **examples/AUDIT_REPORT_TEMPLATE.md** — Accepted Deviations gains the
  "Accepted by" column and the note: only partial/no items (R7);
  acceptance by the owner of the audited system, not by the auditor
  (S4); in an external audit without the owner's acceptance leave the
  table empty and record maintainer-declared deviations under Post-Audit
  Notes. Important Failures note: the list must equal the computed one
  (R6). Remediation Roadmap note: internal audits; for an external audit
  of a system you do not own replace it with "Suggested Priorities
  (auditor's view, non-binding)" — no sprints, no status. Language Note
  lists the new RU heading aliases and the Accepted by / Кем принято
  column. The empty template stays RED.
- **tests/audit_report/** — vectors 27 → 35 runs. New RED vectors:
  R6 imp-inflation (a [REC] item listed as an [IMP] failure), R6
  imp-omission (a failing [IMP] item missing from the list), R6
  no-table (no Important Failures section with [IMP] failures on
  record), R7 deviation-on-pass (a verdict-yes item and an id outside
  the standard listed as deviations), soft S4 auditor-accepted (default
  exit 0, --strict exit 1); RU R6 vector (a [РЕК] item in «Провалы
  [ВАЖ]») run both against the tag and against
  translations/STANDARD_RU.md, the latter asserting the message contains
  "marked [РЕК] in translations/STANDARD_RU.md". Three existing RED
  vectors corrected (they are synthetic): red_r3, red_r4_wrong, red_s3
  gained the missing Important Failures rows for their failing [IMP]
  items (H3, H3, 0.6) so each still fails with exactly its own code
  under the new R6. Follow-up (same day): gate: failure-table ids read
  from the first id-bearing cell only (free-text Evidence no longer
  yields false ids such as 0.55); "verdict is 'None'" message replaced
  with "has no verdict row (see R1)"; vectors 35 → 37.

## [1.8.1] - 2026-10-27

*Same-day criticality calibration against the §2.2 definitions;
owner decision.*

**Verdict-affecting changes relative to v1.7 (read with 1.8):**
- C1, I3: raised [IMP] → [CRIT] (kept from 1.8).
- J2: [IMP], as in v1.7 (1.8 had raised it to [CRIT]; reverted the
  same day — evidence discipline, not a direct loss/leak/poisoning/
  growth risk).
- J3: [IMP] with inherited criticality — [CRIT] when the guarded
  incident belongs to a [CRIT] item.

An audit that was PASSES WITH CAVEATS under v1.7 may become DOES
NOT PASS under v1.8.1 through C1, I3 or a J3 failure on a [CRIT]
zone. Do not use v1.8 criticality for J2/J3; audit against v1.8.1.

**Mirror sync (applied in 1.8, recorded here):** EN text of D8, I10,
I12 brought in line with the RU mirror — content present only in RU
since v1.6 (D8: axis parenthetical and the "15 of 15 incidents
categorized on the wrong axis pair" note; I10: DEBUG-cap pre-filter
before incident classification, 755 of ~7,000 weight; I12: B-axis
pinned as B2 "visibility without reaction") ported to EN; EN remains
canonical. Audits between v1.6 and v1.7 used the shorter EN wording.

## [1.8] - 2026-10-27

Superseded the same day by 1.8.1 (criticality calibration of J2/J3).

- Test-evidence pattern candidate №11 "native isolation available but not enabled" logged in docs/patterns/TEST_EVIDENCE_PATTERNS.md (2026-10-25 mem0 run_id line: the native per-question history isolation was measured by the P4 incident demo AFTER the integration's own H5 guard had found the channel; candidate only, not canonized in this release).

### Added (glossary, 2026-10-24)
*Two verdict-reclassification terms added to the Glossary (STANDARD.md),
formalizing the P4 relabel precedent: source — external reviewer feedback
(attribution withheld by request), linked to maqs-way 469e237 (audit doc
reclassification) and the mem0/letta audit relabels. The terms separate
"what code reading proves" from "what running a defined check would prove":
a static-reading audit may credit implementation evidence (file:line
references) but must not imply behavioral results; a defined-but-not-run
behavioral check is explicitly pending, and any future result must name the
tested version and setup. Both terms enter the next release with the
owner's signature per the release sync checklist.*

- **Static implementation evidence** — a verdict based on reading the code
  with file:line references: the mechanism is present and wired in the
  inspected version. It makes no claim about runtime behavior.
- **Behavioral verification pending** — the behavioral check for an item
  is defined (for example, an attempted violation that must fail) but has
  not been run. Any future result must name the tested version and setup;
  it is not a general certification of the system.

### Changed (local assistant re-audit, 2026-10-24)
*Derived from a live local-assistant audit against v1.7 and its remediation.
Each extension passed admission criteria (docs/ADMISSION_CRITERIA.md) with
measured lineage. Editorial rule applied: each extension names a failure
mechanism, not an episode; draws a boundary, not a list; is verifiable by
procedure or observation. Attribution: internal review and approval by the
project owner.*

**Extensions (6):**

- **A2 / I13** expanded: masking is verified against secrets adjacent to
  other characters in any context, not only free-standing tokens (e.g.,
  a token inside a URL path after an identifier). A masking suite whose
  fixtures contain only free-standing secrets can pass green while
  production forms leak.
  Lineage: a bot token leaked into a live log for a year while masking
  tests were green; the pattern's leading boundary anchor did not match
  the prefix-glued form; found when an embedded-form fixture failed.
- **E7** expanded: the set of code-generated render markers must be
  reconcilable mechanically — every marker the renderer emits appears in
  the imitation filter's inventory. Drift (a marker entering the renderer
  without entering the filter) is an E7 failure, verified by diffing the
  two lists, not by auditor recall.
  Lineage: 3 markers unprotected for weeks; 6 more added during
  remediation, each requiring a manual filter update.
- **H5** expanded: the before/after isolation guard executes on every
  suite run, integrated into the test runner's session hooks, not as a
  periodic manual check. A green suite without an in-runner guard is not
  evidence of isolation.
  Lineage: a test ran against live stores for 54 days across at least
  three green runs. Second case — the standard author's own project
  (2026-10-25): a guard built to this extension (live roots snapshotted
  before every runner, re-verified after, any divergence fails the run)
  found in its first full guarded run that every test had been writing
  its conversations into the live memory history store and reading a
  10-message tail of previous tests back into every extraction prompt —
  14.8% of stored facts contaminated, invisible for nine days while
  every headline metric stayed healthy; the isolated re-measurement left
  R@5 = 1.000, so it was the guard, not the green history, that surfaced
  the leak.
- **I9** expanded: the log write path has a single active writer across
  process starts. The launch wrapper appends, never truncates: truncation
  at every start destroys the previous session's incident evidence and
  silently defeats size-based rotation. (Example of the same mechanism:
  a second handler writing to the same file doubles every record.)
  Lineage: truncation at every start erased the previous session,
  including leak evidence; rotation never fired in a year.
- **§2.2.3 (audit methodology)** expanded: evidence must establish
  reachability of the claimed defect, not only presence of a pattern —
  gate conditions (flags, callers, enclosing scopes, per-instance schema)
  are part of the evidence. A pattern that exists but is unreachable is
  not a failure. Schema and key claims are verified per instance (catalog
  query), not inferred from naming. A verdict based on reading alone is
  labeled "static implementation evidence" (see Glossary). A verdict later
  found false is corrected in the same report, with the disproving check
  attached.
  Lineage: two false verdicts in one audit (schema inferred from naming;
  pattern found but gates not traced), both corrected in the report.
- **A3** expanded: service and operational events (startup/shutdown
  markers, health snapshots) are not written into user memory stores
  under synthetic scope keys. Where legacy records exist, they are typed
  and invisible to every retrieval reader, including cross-scope scans.
  Lineage: 13 of 15 "dialogs" in the memory store were shutdown markers,
  creating phantom scopes in cross-dialog recall.

**Markup (applied in this release, no change in meaning):**
- SUPP-EXT-01 shown as a recommendation without a checkbox, under a note
  "Not checklist items and not counted in the 96 (category SUPP,
  docs/ADMISSION_CRITERIA.md)"; the Supplementary section moved from
  between I and J to after J, before K. Mechanical count of checklist
  items = 96, matching README badge, text and table.
- Audit report template (examples/AUDIT_REPORT_TEMPLATE.md): per-section
  item counts synced with STANDARD.md (0: 9 -> 10, E: 12 -> 13); the
  template had lagged behind recent releases. No change in meaning; item
  count unchanged (96).

**Docs (one line each):**
- `docs/patterns/TEST_EVIDENCE_PATTERNS.md` — pattern №10
  "error-vs-empty discriminator": a negative fixture injects an error into
  the source to prove an empty result comes from matching, not from a
  swallowed exception.

### Changed (external project re-audit, 2026-10)
*Derived from a live external project re-audit case: baseline audit
followed by remediation and re-audit against the same standard version
and item set. Each extension passed admission criteria
(docs/ADMISSION_CRITERIA.md): architecturally general, memory-specific,
not already covered at stated scope, verifiable, with measured lineage
from the re-audit delta. Attribution: internal review and approval by the
project owner.*

**Extensions (4):**
- **I10** expanded: warnings in [CRIT] zones are scored as failures
  unless explicitly resolved; this extends to test runs — a warning
  count > 0 in critical zones is a test failure. Lineage: green test
  run with unresolved warnings in critical zones passed as "green" in
  baseline audit; re-audit scored it as failure.
- **A5** expanded: provenance is required for all write channels,
  including external sync, attachments, and plugin inputs. Lineage:
  records entering memory through a sync channel bypassed provenance
  validation that was enforced only on the primary input path. (Item ID
  corrected from E6 to A5 at release: E6 governs privileged prompt
  blocks; provenance is A5.)
- **B4** expanded: atomicity covers all state writes, including append
  operations and compound file+state pairs; partial atomicity does not
  satisfy B4. Lineage: append-style writes to a state file were not
  covered by the transactional wrapper that protected multi-store DB
  writes; a crash between file write and state update left
  inconsistent state.
- **I13** expanded: masking must cover all output points through a
  single mechanism; per-channel point fixes do not satisfy I13.
  Lineage: secret masking applied in log output but not in error
  messages routed through a separate channel; the same secret appeared
  in both paths, masked in one.
  Re-audit amendment (2026-10-23): output points include loggers owned
  by dependencies (HTTP clients, SDKs, drivers) that write secrets
  before application code runs; redaction installed at the handler
  level is the single mechanism that covers them; masking at
  application call sites does not satisfy I13 for this class.
  Additional lineage: bot token in every polling log line (15+30 rows
  persisted), written by the HTTP client's own logger, not by
  application code.

**Section 2.2 amendment:**
- Step 6 added: separated criticality counting — summary formulations
  must not merge failures ("no") and partial implementations
  ("partial") into a single number. Required format: "N critical
  failures (of which M in the 'partial' category) + P [CRIT]-tagged
  items with a 'partial' verdict, without double counting." Per-section
  codes must reconcile to the totals without intersections; reader
  reproducibility is mandatory. See `docs/AUDIT_GUIDE.md`.

**New documentation:**
- `docs/AUDIT_GUIDE.md` — audit procedure: units of comparison,
  standard delivery isolation, warnings and test runs, report format,
  publication modes (aggregate / full analysis / silence), responsible
  disclosure protocol, case register.
- `examples/` — aggregate and full analysis mode templates
  (structure defined; content added per case).
- `docs/patterns/TEST_EVIDENCE_PATTERNS.md` — 9 test-evidence patterns
  (one verdict channel, determinism isolation, fixtures via migration
  path, anti-phantom contracts, negative fixtures, fail-closed probes,
  conftest redirect, source-guard + behavioral twin, subprocess probes)
  — non-normative companion; MAQS classifies what to prove, patterns
  show how. Includes TR39 skeleton note pinned for E7.

### Changed (live assistant memory system re-audit, 2026-10-23)
*Derived from external re-audit of one live assistant memory system:
baseline audit → verification of a 22-commit remediation session →
full 96-item pass → 34-fix wave (233→320 passed). All candidates passed
admission criteria (docs/ADMISSION_CRITERIA.md); all classified as
extensions (litmus §6: existing wording vague enough to miss in practice).
Checklist unchanged: 96. Attribution: agent execution with internal
review and approval by the project owner.*
*Transparency: 6 candidates (J7, I17, J8, I18, C9, 0.9) rejected or
deferred per admission criteria — classification instead of growth.*
*Tagging: worst-case principle — a defect that masks a potentially
critical problem inherits its level; an invisible critical defect is
worse than a visible one. All 7 extensions tagged [CRIT].*

**Extensions (7):**

*Evidence quality:*
- **J3** expanded: "executed" = verdict delivered to the scoring channel
  and cannot be silently ignored — (a) exactly ONE verdict channel
  (a dual runner where each side ignores the other's result = false
  green); (b) deterministic — no races with background workers and no
  side-effects on shared process state (event loop, global registries);
  (c) guard operates on schema/state produced by the real migration
  path (hand-made fixtures drift from production stores); (d) guard
  asserts behavior, not source text (`assert THRESHOLD == 5` is
  constant-checking — documentation, not a test). Lineage: 4 masked
  failures under a dual-runner bool protocol; green-by-scheduling
  cooldown guard; 3 fixtures drifted from the migrated schema. Live
  lineage: green source-guard while the gate was dead — service down
  ~30 min, TypeError on every update (type-incompatible control
  registration); a behavioral guard closed the shared event loop
  (`asyncio.run()`) → 8 order-dependent failures. [CRIT]
- **0.5a** expanded: production call site is not enough — a control
  must be ABLE TO FIRE under production configuration: trigger
  conditions must reference state that exists in production (columns,
  tables, flags, platform capabilities). An invoked-but-unsatisfiable
  control (phantom schema, silently absent platform dependency) is
  the same false safety signal as dead code. Verification: negative
  live probe or trace of trigger conditions against production state.
  Lineage: phantom schema columns; platform-inert escalation gate
  (`date -d`, silently empty off GNU); dead API methods behind live
  routes; UNIQUE index existing only in the live DB (not created by
  code). Live lineage: 5th mechanism — control registered in the
  chain, invoked on every update, physically unable to fire once
  (library-version incompatibility). [CRIT]
- **J2** expanded: the after-measurement is a reproducible artifact
  (run output, counter, diff), not an assertion; every claim in a
  remediation report is either evidence-linked or explicitly marked
  unverified. "Verified" = "reproduced", not "should work". Lineage:
  "233 passed, 0 warnings" claimed with a live DeprecationWarning in
  the same run; "8/10 [CRIT] fixed" vs 2 false claims + 1 regression
  found by independent re-verification. [CRIT]

*State integrity:*
- **I3** expanded: store verification must control sidecar/derived
  recovery state (write-ahead logs, shared-memory maps, replica
  caches): a broken primary reads as healthy while a sidecar replays
  old state; a check performed in the presence of foreign sidecars
  is not a check. Lineage: corrupted primary read as healthy via
  WAL replay. [CRIT]
- **C1** expanded: diagnostic artifacts about memory (context
  snapshots, self-report dumps, diagnostic exchanges) are stores for
  growth-map purposes (per Glossary Store definition): retention
  policy, size caps, isolation from test records. Lineage: 443-row
  append-only snapshot without rotation or cap; 239 test rows mixed
  with 204 live. [CRIT]

*Configuration:*
- **0.5** expanded: "code" includes configuration — multiple sources
  of one parameter with a launch-path-dependent winner (env load
  order, export semantics) are divergent parallel versions; the
  winner must be deterministic and unique. Divergence between sources
  is a 0.5 finding for parameters affecting behavior (flags, store
  paths), even if both values are individually valid. Lineage:
  behavioral flag true/false split across two .env files (winner
  depended on launch method); DB_PATH defaults split across 7
  modules (dead vs live store). [CRIT]

*Security:*
- **E7** expanded: marker/keyword filtering must operate on a
  normalized form (Unicode NFC/NFKC + lookalike folding): filtering
  the raw string passes homoglyph/digit bypass variants; a filter
  that passes a normalization variant of a protected marker does not
  satisfy E7. Lineage: homoglyph/digit-variant instruction ("0" for
  "и") bypasses a literal-match sanitizer. [CRIT]

**Routing litmus (J3 vs 0.5a; one live incident legitimately supports
both — distinct defect classes, §2.5):**
- J3: "Remove the behavioral check, keep the source scan — does the
  evidence survive?" No → J3 not met.
- 0.5a: "Enable the control in production configuration — can it
  fire at least once?" No → 0.5a not met.

**H5 lineage note (not an extension — filesystem covered by v1.4
wording):** isolation guards must enumerate ALL live files
(idempotency journals, diagnostics, uploads), not only databases.
Lineage: test update_id written to live processed_updates.jsonl;
conftest guard covered only DB paths.

## [1.7] - 2026-10-21

### Added (live remediation session, 2026-10-21)
*Derived from full remediation of one live assistant memory system
(~10,000 records, 5 storage layers, 14 modules, ~70 public functions).
Methodology: single-system manual session — measurements are per-DB
counts with record IDs and backups, not journal corpus frequencies.
Each candidate passed admission criteria (docs/ADMISSION_CRITERIA.md):
architecturally general, not covered by v1.6, verifiable by auditor,
with measured lineage. Attribution: agent execution with internal
review and approval by the project owner.*
- **0.8** Retrieval path completeness: every store that participates
  in writing must be reachable by the primary retrieval path. A store
  written to but not queried — or queried only in a fallback branch
  that does not trigger — is silent data loss at assembly time. The
  architecture map (0.2) must verify not only read/write ownership
  but path reachability in the working retrieval code. Lineage:
  9,848 records in one store with 0% vector coverage; keyword search
  existed only in an unreachable fallback branch; manual query for
  a known term present in three tables returned zero results in
  assembled context. [CRIT]
- **E13** Context key rendering completeness: every key produced by
  the context assembler must be consumed by the prompt renderer. A
  key that is assembled, filtered, and then not rendered silently
  discards retrieval results at the last step. Lineage: one context
  key was assembled and passed through context graph filtering but
  had no rendering clause in the prompt builder; vector search results
  vanished between assembly and prompt. Additionally: a diagnostic
  snapshot script carried its own copy of the assembly logic without
  this key — two divergent truths about the prompt. [IMP]
- **I16** Diagnostic self-contamination: a diagnostic exchange
  (I7 self-report, health check) is itself a record written into the
  diagnosed memory. After the finding is resolved, the diagnostic
  record must surface paired with its resolution (link, marker, or
  co-injection) — not as "current state." An unresolved diagnostic
  complaint recursively confirms itself. Lineage: I7 self-report
  (importance 0.8, short-term layer) persisted as the fact "context
  is fragmentary" after the underlying issue was fixed; a predecessor
  record with the same complaint existed 3 months earlier (2026-07),
  also unlinked from its resolution — the pattern had already
  reproduced. [IMP]
- **P11** Agent audit discipline: the auditing agent must not invoke
  any method of the audited system that has write side-effects
  (decay, access counters, embedding insertion, lazy initialization)
  on live stores — even when the method is semantically a "read" or
  "query." Diagnostic probes run on file-level copies; any exception
  (live probe with owner permission) requires pre/post counter
  verification. Violation = audit contamination; affected
  measurements are invalid. Complements P10 (environment isolation):
  P10 constrains the environment, P11 constrains the agent's
  behavior within it. Lineage: 117 anonymous query embeddings
  written to live vector store + decay ×0.9 applied to live temporal
  records during diagnostic probes; remediation could not distinguish
  probe damage from historical mechanism damage. [CRIT]

### Changed (live remediation session, 2026-10-21)
- **A1** expanded: identity extraction must distinguish between the
  chat speaker's self-introduction and first-person references in
  attached file content or relayed messages from other agents. A
  file's first-person text is not the speaker. Lineage: a curated
  collection of first-person quotes from another agent overrode the
  owner's name in user_information; every system prompt after that
  addressed the wrong person; 846 junk personal_info rows accumulated
  from a broad regex `r'[Яя] ([А-Яа-я]+)'`. Secondary defect: a
  strict extractor pattern never fired because it did not match
  sentence-initial capitalization — broad + dead = double failure. [CRIT]
- **B1** expanded: application-level deduplication declares ONE
  semantic key per event, valid across ALL write paths. Lineage:
  605 duplicate rows — one response written by both sync and async
  learning paths with different keys (trigger_pattern vs
  response_pattern); minute-window guard was the fix, not a proper
  semantic key. [CRIT]
- **D7** expanded: all readers of the same store apply a uniform
  decay/side-effect policy at read time. Lineage: one reader applied
  importance decay on inject (−1, floor 1), another reader of the
  same store sorted by raw importance without decay — 64 legacy
  rows held top-5 position for over a year. [IMP]
- **D8** expanded: migration-or-version-marker contract covers all
  scored/ranked representations, not only embedding dimensions.
  Mixed scales in one sortable column (importance, confidence,
  similarity) are prohibited without a version marker. Same class
  as embedding reindexing: the representation scheme changed, the
  existing data was not migrated. Lineage: 64 legacy rows on a
  1–10 scale vs 3,088 rows on a ≤1 scale in one column; ORDER BY
  importance DESC without version → top-5 of every system prompt
  frozen on records from April 2025; I7 self-report: "last week —
  almost empty, a blank spot" despite fresh records existing. [CRIT]
- **F5** expanded: the search query itself must not be persisted in
  the searched store as a side-effect. Self-match (similarity 1.0)
  displaces real results from the retrieval limit. Lineage: 117
  anonymous embeddings accumulated from search queries; each query
  matched itself at rank 1, consuming one of two vector search
  slots. [IMP]
- **I3** expanded: backup before a DB operation = unique traceable
  name (source prefix, no basename collisions between same-named
  DBs in different directories) + integrity_check + row counts
  after copy. Lineage: a "backup" contained a different (older) DB —
  two same-named files in different directories, the second
  overwrote the first via basename; marked .INVALID with README. [IMP]
- **I15** expanded: layer-aware diagnostics require a pinned
  timestamp format per store; mixed formats (ISO-T local time vs
  SQL-style UTC) force every consumer to carry a dual parser and
  silently shift by timezone offset. Lineage: `_format_memory_time`
  treated naive T-strings as UTC (+3h shift); empirically T-format
  was always Python-local, space-format was always SQLite-UTC. [REC]
- **P10** expanded: `mode=ro` does not guarantee isolation when
  dependencies contain lazy-initialization write paths (table
  creation, seed data). A read-only diagnostic tool that
  lazy-initializes storage on first invocation writes to the live
  DB. Lineage: a prompt snapshot utility connected a storage layer
  with its own initialization; on a live DB the "snapshot" would
  have silently written seed data. [CRIT]

### Notes (v1.7)
- Checklist items: 93 → 96 (added 0.8, E13, I16)
- Preparation phase: P1–P10 → P1–P11 (added P11 agent audit discipline)
- Protocol table updated: 0=10, E=13, I=16
- 8 existing items expanded with new lineage
- Section K: +1 symptom row (retrieval results assembled but absent
  from rendered prompt → E13)
- Backlog: "Edit-state verification" renumbered E13 → E14 (E13 assigned
  to context key rendering)
- Source: single live system, manual session — not journal corpus;
  candidates validated by admission criteria, not MAQS_BASE pipeline
- Admission gate for future candidates codified in
  docs/ADMISSION_CRITERIA.md

## [1.6] - 2026-10-09

### Added
- **SUPP-EXT-01** External code-semantics tools: agents without
  built-in semantic code navigation (symbol/references lookup,
  project memory) are strongly recommended to use external tools
  of the Serena class (LSP-based semantic servers, semantic search,
  project-scoped memory). Rationale: flat, file-by-file audit loses
  cross-module relationships (proxy calls, dynamic imports, duplicated
  logic) — the class of errors invisible to line-level review.
  Constraint: valid only in read-only mode with respect to the
  audited system, with tool state kept external (P10-compatible);
  any tool with write access to the audited store is out of scope
  of this recommendation. [REC]

### Added (MAQS_BASE Stage 6, unanimous)
*Derived from MAQS_BASE Stage 6 empirical analysis (101,943
incidents from 8 assistant directories → 7,959 canonical).
Methodology: read-only external audit (P10), three-axis taxonomy,
lineage-backed candidates, consilium review with unanimous/majority
decisions. Attribution: agent execution with internal review and
approval by the project owner.*
- **C8** Traceback coverage rule: every traceback class observed
  in production must map to at least one pattern-coverage rule
  (C1–C7 or dedicated handler). A traceback class with zero
  coverage is a gap. Lineage: 20,728 tracebacks across 8
  assistant directories with 0 pattern coverage — axis C rules
  exist but produced no triggers in the entire corpus. [CRIT]
- **I13** Secret exposure guard: secrets (API keys, tokens,
  passwords) must never appear in plain text in logs, error
  messages, or diagnostic output. A masker/redactor must be
  applied before write. Includes credential-in-URL class: both
  query-parameter form (`?token=...`) and path-embedded form
  (`bot<id>:AA...` in request path). Lineage: 1 real secret
  value + credential-in-URL patterns found in Stage 6 scan. [CRIT]

### Added (MAQS_BASE Stage 6, majority)
- **I14** Error handler registration: if an exception class is
  probed (caught and re-raised or logged) but has no registered
  handler or escalation path, the probe is incomplete —
  detection without reaction is not coverage. [REC]
- **I15** Layer-aware diagnostics: memory diagnostics must identify
  which memory layer a query addresses (persistent stores, session
  context, transient state) before interpreting the answer. Expected
  answer quality differs by layer: verbatim recall is expected from
  persistent stores, approximate or noisy answers are normal for
  fading session context. A noisy answer from a transient layer is
  not evidence of degradation; a precise answer from a persistent
  layer is not evidence of contradiction. Layer identification is a
  prerequisite for valid interpretation. [REC]

### Changed (MAQS_BASE Stage 6, unanimous)
- **D8** pinned axes: incompatible embedding dimensions map to
  axes A3 × B1 + C2 (not A9 × B2 as previously categorized).
  15/15 incidents were in the wrong category; the correct
  assignment is: A3 (type mismatch), B1 (hard crash), C2
  (validation failure). [CRIT]
- **I10** expanded: warning noise budget — DEBUG-level messages
  contribute 755 weight out of ~7,000 total; a DEBUG ceiling
  pre-filter is required before incident classification.
  Messages at DEBUG level are excluded from the incident
  corpus unless explicitly promoted. [IMP]

### Changed (MAQS_BASE Stage 6, majority)
- **I12** Escalation budget B-axis: fixed at B2 ("visibility
  without reaction") — a system that logs a dependency failure
  but takes no escalation action (alert/halt/degrade) operates
  at B2 regardless of log verbosity. Previously ambiguous
  between B2 and B4. [CRIT]
- **Format-aware matching** expanded: incident classification
  must account for log level, file class (journal vs application
  log vs config), and negative signals (success messages
  incorrectly classified as incidents). Lineage: success-as-
  incidents 3/1,030 weight, config noise 6/28 weight. [IMP]

### Procedural (MAQS_BASE Stage 6)
- Needs-review cluster resolution: clusters are resolved by
  weight (sum of incident weights), not by count. Top-15
  clusters cover 69% of needs_review incidents.
- `_receive_event` × 1,664 — noise source identified;
  procedural deduplication rule applied.

### Notes (v1.6)
- Checklist items: 89 → 93 (added C8, I13, I14, I15)
- Protocol table updated: C=8, I=15 (the v1.6 checklist contains I1–I15)
- MAQS_BASE Stage 6: 101,943 incidents → 7,959 canonical,
  1,928 needs_review
- Numbering: I13 = Secret Exposure Guard, I14 = Error Handler
  Registration (resolved from consilium discussion)
- I11 (Recovery loop) and I12 (Escalation budget) from v1.5
  confirmed by Stage 6 data with exact lineage match
- Top needs_review clusters (webhook-secret Permission denied
  ×22, context-truncate ×25) staged for Stage 7 review
- 4 unanimous decisions, 3 majority decisions, 2 procedural rules
- Format-aware matching moved from Backlog to Changed

## [1.5] - 2026-10-05

### Added
- **E12** Artifact–Memory Separation: external artifacts must
  remain distinguishable from memory and contextual
  representations of their content. Event/research memory may
  preserve why an artifact is being analyzed and which elements
  require attention, but must not silently substitute,
  reconstruct, or modify the current artifact representation.
  When current artifact data conflicts with Content Memory or
  prior expectations, the conflict must remain observable and
  the current artifact must retain factual precedence. [IMP]
- **P9** Controlled artifact experiment (base): when artifact–memory
  contamination is suspected, prepare a new artifact of a
  different type, verify syntax independently before delivery,
  deliver without prior disclosure, and record the result. A
  clean read constitutes acceptance of the delivery channel. [REC]
- **P9 diagnostic triad** (P9-a / P9-b / P9-c): all three probes
  are one-sided — a positive result is proof, a negative result
  is inconclusive. See docs/P9_DIAGNOSTIC_GRID.md.
- **P9-a** Canary probe: unique data embedded mid-body, absent
  from all memory stores. Reproduced = proof of reading.
  Absent = inconclusive. [REC] (internal feedback)
- **P9-b** Decoy verification: plausible but false element that
  memory would expect; any mention = proof of confabulation.
  Absent = inconclusive. [REC] (internal feedback)
- **P9-c** Echo probe: memory-true element absent from artifact,
  thematically tempting. Appearing = proof of supplementation
  (E12 violation). Absent = inconclusive. [REC] (internal feedback)
- **P10** External auditor isolation: any automated or agent-driven
  audit must run from an environment that has no write-access to
  production stores and shares no runtime state (processes, caches,
  loaded embedding models) with the audited system. Audit results
  are written only to an external report. [CRIT]
- **0.6a** (clarification to 0.6): For each store and for the
  assembled context, a local baseline is recorded (volume, typical
  context size, % model-generated content). Anomalies are defined
  relative to the system's own baseline, not universal numbers. [IMP]
- **F8** Model-output importance ceiling: records with provenance
  source=model_output (or equivalent) cannot receive importance
  above a defined ceiling until confirmed by an external source
  or the user. [IMP]

### Added (MAQS_BASE empirical analysis, 2026-10-04)
*Derived from systematic pass over 10,800 journal incidents across
journald, varlog, project logs, and claude sessions. Methodology:
read-only external audit (P10), three-axis taxonomy, lineage-backed
candidates. Attribution: agent execution with internal review
and approval by the project owner.*
- **I11** Recovery loop cause diagnosis: any automatic restart
  (systemd/supervisor/self-heal) must be accompanied by a
  diagnostic trace of the root cause (stderr/exit code in a
  persistent journal). A recovery cycle without diagnosis is
  prohibited: after N repetitions — halt and alert, not eternal
  restart. Lineage: indexer service ×2422 restarts at 1.00h
  interval, 0 own messages in journal. [CRIT]
- **I12** Escalation budget: a repeated dependency failure with
  identical signature must escalate after N occurrences
  (alert/halt/flagged degradation), not poll indefinitely. A
  system aware of a failure that does not escalate degrades
  silently. Lineage: LMStudio ping ×21608, Connection refused
  for 8 days without reaction. [CRIT]

### Changed (MAQS_BASE empirical analysis, 2026-10-04)
- **I10** expanded: warning noise budget — after N identical
  warnings, deduplicate or escalate to a different level;
  ×8.5M identical NVRM GPU warnings over 100 days destroys
  observability (signal drowns in noise). I10 now covers both
  deduplication and budget enforcement.
- **D8** expanded: incompatible embedding dimensions must produce
  an explicit rejection with diagnostics, not a burst of
  warnings during search. Lineage: Incompatible dimension
  ×1000+ across months (embedding model replaced without
  reindexing — the canonical D8 example).
- **I2** expanded: empty diagnostic strings ("❌ delete_line:"
  without file, cause, or object) are prohibited — visibility
  of monitoring without material for investigation is worse
  than honest silence. Lineage: ×935 empty error lines over
  weeks (local assistant).

### Changed
- **E4** clarified by E12: structured content must be preserved
  not only against lossy compression, but also against
  substitution by prior contextual or memory-derived
  representations.
- **I1** applies to artifact/context contamination: monitoring
  should detect cases where prior memory appears in analysis of
  a current artifact without being present in the artifact
  itself.
- **J3** extended: artifact-memory conflict cases should have
  regression guard tests where applicable.

### Notes
- Checklist items: 84 → 89 (added 0.6a, E12, F8, I11, I12)
- Protocol table updated: 0=9, E=12, F=8, I=12
- Preparation phase: P1–P8 → P1–P10 (added P9 diagnostic triad, P10 external auditor isolation)
- K table: +3 symptom rows (recovery loop, unescalated failure, noise budget)
- MAQS_BASE empirical analysis: 10,800 journal incidents processed
- Edward Izgorodin (Mnemoverse) credited for negative fixtures concept (v1.4)

## [1.4] - 2026-09-26

### Added
- **F7** Authority laundering prevention: compression must not upgrade trust level through co-occurrence [CRIT] (internal feedback)
- **I10** Warning deduplication with counter; status ambiguity escalated as B5-class [IMP] (found during internal self-audit)
- **Section K** — 3 new symptom rows: false-green warnings, async test silent skip, test files in live directory
- **Audit protocol** — "Warnings" line added to verdict table

### Changed (community feedback: Edward Izgorodin, Mnemoverse)
*Architecture-level review of isolation and context-assembly sections. Not a complete audit or endorsement of the standard.*
- **G1** expanded: negative fixtures required — independently authenticated callers, wrong/omitted scope, read-only write attempt, access after revocation. Proves boundary behavior, not filter presence.
- **E6** expanded: "admitted ≠ trusted" — retrieval and compression must not upgrade evidence into instructions

### Changed (found during internal self-audit)
- **J3** expanded: unexecuted test (silent skip, async without runner) = incomplete, same as fix without test
- **H5** expanded: isolation covers assistant's filesystem, not only databases; production paths as test defaults = violation
- **I2** expanded: warnings = false-green signal; acceptance requires 0 warnings or documented per-warning exceptions

### Changed (internal feedback)
- **F2/F3** verification methodology: negative fixtures concept — proving boundary behavior through attempted violations

### Removed from backlog
- ~~D9: Retrieval precision measurement on golden set~~ → implemented in v1.3 as D9: Conceptual Gating

### Notes
- Checklist items: 82 → 84 (added F7, I10)
- Protocol table updated: F=7, I=10
- **Follow-up:** send revision link to Edward Izgorodin (Mnemoverse) — promised 2026-09-19 ✅

## [1.3] - 2026-09-15

### Added
- **Glossary** — 9 core terms (Store, Provenance, Feedback contamination, Alive memory, Blind truncation, Bare call, Decay, Bridge, Guardian)
- **Section 1** — Loop → Sections mapping table
- **P8** — Runtime environment awareness: environment issues are not counted against the standard
- **0.5a** — Dead-code detection: green tests on code never invoked in production are a false safety signal [CRIT]
- **D9** — Conceptual gating of external results: keyword match without conceptual relevance is excluded [IMP]
- **I7** — Expanded to a 10-question diagnostic dialog protocol in three tiers
- Section K problem descriptions made searchable; keywords block in README
- FAQ in README; GitHub issue template

### Changed
- Checklist items: 80 → 82 (added 0.5a, D9)
- README: version badge, sections table (0 = 8, D = 9, total 82)

## [1.2] - 2026-08-27

### Added
- **Section 2.1** Preparation Phase (7 steps: P1–P7) — mandatory for auditing live systems
- **Section 2.3** Remediation methodology (roadmap, waves, commits)
- **Section 2.4** Diagnostic startup/shutdown scripts as architectural requirement
- **D8** Embedding model language match and versioned migration [CRIT]
- **E10** Protected/alive memory mechanism with capped count [REC]
- **E11** Position-aware injection for long contexts [IMP]
- **I7** Diagnostic dialog protocol — structured agent self-assessment [REC]
- **I8** Personality trait persistence across restarts [IMP]
- **I9** Log rotation — automatic, size-capped [IMP]

### Changed
- **B3** Strengthened: "Source diversity preserved as provenance, not duplicated memory"
- **E1** Clarified: dropping whole low-priority blocks is not blind truncation
- **E4** Relaxed: structured blocks may use lossless alternatives, not only preserved in full
- **F2** Rephrased: principle-based (no memory writes, no history, no feedback) instead of implementation-specific "bare"
- **F3** Bounded instead of impossible: maximum compression depth defined
- **G1** Added testable criterion: must distinguish at least two independently testable scopes
- **I4** Added security/privacy exception for hard deletion
- **J1** Coupled changes explicitly allowed when grouped and documented as single logical unit
- **P4** Added security/privacy exception for deletion during migration
- **P5** Changed from "fix before audit" to "triage and track separately"

## [1.1] - 2026-08-21

### Added
- All 80 checklist items across 11 sections (0, A–K)
- Reference loop model
- Audit methodology
- Quick diagnostics table (Section K)
- Verdict protocol with pass/fail rules

## [1.0] - 2026-08-19

### Added
- Initial 74-item checklist (internal draft)
- Sections 0, A–J
