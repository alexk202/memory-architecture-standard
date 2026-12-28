# MAQS Test Evidence Patterns

**Purpose:** implementation patterns for producing *valid evidence* that a
guard test actually proves what it claims. MAQS is a classification standard —
it says **what** must be proven (J3: guard test executed and enforced;
0.5a: control able to fire; J2: verified = reproduced), not **how**. This
catalog is the "how": ten patterns, each derived from a measured incident
and kept out of the checklist deliberately (§1 scope anchor:
an implementation pattern catalog is not MAQS).

**Status:** non-normative companion to the checklist. Each pattern carries
its lineage commit; the checklist items they support are tagged.

**Sibling to:** `docs/patterns/POST_SOLUTION_PATTERNS.md` (when created).

---

## 1. One verdict channel for legacy runners

A guard test must have exactly ONE channel whose result is the scoring
verdict. A legacy or custom test runner that returns a bool and ignores it
elsewhere, while pytest collects the same file as "passed", produces
false-green evidence.

**Pattern:** mark legacy tests explicitly (`pytest.ini` markers), declare in
the runner protocol which result is the scoring one, and fail if both channels
exist without an explicit single-owner rule.

**Supports:** J3(a) · **Lineage:** f09ce08 (zero-warnings protocol)

---

## 2. Background branch isolation for determinism

A guard whose outcome depends on scheduling against a background worker
(frequency capping, cooldown) is green-by-timing, not green-by-behavior.

**Pattern:** disable or quiesce background workers for the duration of
assertion; require the result to be stable across ≥3 consecutive runs before
accepting the verdict.

**Supports:** J3(b) · **Lineage:** 674a54e (cooldown guard, stable only after
isolation, 3× runs)

---

## 3. Fixtures through the real migration path

Hand-made fixture schemas drift from production stores; a guard passing on a
self-made schema proves nothing about the production store.

**Pattern:** build fixture stores via production initialization (the real
migration path), never via hand-written DDL that can omit columns or indexes
that production carries (or vice versa).

**Supports:** J3(c), 0.5a · **Lineage:** 392aa80 (aligning 3 fixtures with the
`archived` column; UNIQUE index existing only in the live DB)

---

## 4. Anti-phantom contract guard

Every external call `obj.method(...)` in the audited surface must resolve to
an existing method at runtime; a route calling a dead implementation is an
invoked-but-unsatisfiable control.

**Pattern:** a registry of external call contracts, verified by a source
regex scan plus a `dir()`-based resolution probe; unresolved calls fail the
guard.

**Supports:** 0.5a · **Lineage:** de6deb4 (caught a third phantom method)

---

## 5. Negative fixtures

A boundary is proven by refusal: a wrong, absent, or foreign scope must
return empty/rejected. Filter presence proves nothing about filter behavior.

**Pattern:** for each protected boundary, fixture a set of
independently-authenticated callers, wrong/omitted scopes, and read-only
write attempts; each must be refused.

**Supports:** G1 (v1.4) · **Lineage:** 4a854de (five retrieval paths)

---

## 6. Fail-closed control probe

A control whose own check fails (exception in the guard, missing
dependency) must block the path it guards — not let it through. A negative
probe that cannot fire is the same false safety signal as dead code.

**Pattern:** inject a deliberate failure into the control itself; the guarded
path must close. Verify the negative probe can fire at least once under
production configuration.

**Supports:** 0.5a · **Lineage:** acece5a (D8 filter)

---

## 7. Conftest filesystem redirect

Diagnostics, backups, and test writes must land in a redirected tmp
filesystem; a test writing to a live file contaminates the measured state.

**Pattern:** conftest-level redirect of live data paths + a behavioral
assertion that live files did not grow during the run.

**Supports:** H5, C1 · **Lineage:** f017324

---

## 8. Source-guard + behavioral twin

A source-string guard (asserting a literal in the source) is **not evidence,
only smoke** — a green source-guard on dead code is documented in a live
incident. The scoring verdict is behavioral.

**Pattern:** a source-guard may exist as a cheap sentinel but only in a pair
with a behavioral test exercising the same behavior through the real entry
point; the behavioral twin is the scoring verdict.

**Supports:** J3(d) · **Lineage:** 0ffc8dc, 9147b97; live incident
2026-10-23 — green source-guard (`TypeHandler(Update.ALL_TYPES` in source)
while the gate was dead, service down ~30 min, TypeError on every update

---

## 9. Subprocess probe for module env contracts

Environment-dependent contracts (config override order, export semantics)
are unobservable inside an already-loaded process.

**Pattern:** verify each env contract in a clean subprocess with a controlled
environment; the subprocess exit code/output is the evidence.

**Supports:** 0.5 · **Lineage:** 45dbcdb

---

## 10. Error-vs-empty discriminator

An empty result from a negative fixture is ambiguous: it may prove that
the matcher rejects the input, or that an exception was swallowed
upstream and the query never ran. A green "returned empty" cannot
distinguish the two.

**Pattern:** inject a deliberate error into the source the fixture reads
from (a fixture/query that must raise) and assert the suite reports
failure. Only after this proof does "returned empty" mean "rejected by
matching" — an empty produced by a swallowed exception is a false green.

**Supports:** G1 (v1.4), G3, J3 · **Lineage:** anonymized local-assistant
session (2026-10-24)

---

## Note on normalization (companion to E7)

NFC/NFKC normalization alone does not fold ASCII↔Cyrillic homoglyphs
(ASCII "0" does not normalize to Cyrillic "О"). For marker filtering that
must resist lookalike bypass, the de-facto standard is the Unicode TR39
skeleton transform on top of NFC/NFKC. Without a pinned algorithm, two
auditors will filter differently.

**Status:** implementation note, not a checklist item; E7 requires
"normalized form + lookalike folding" and this pins the reference algorithm.
## 11. Native isolation available but not enabled (CANDIDATE — not canonized; logged 2026-10-26, line of 2026-10-25)

A system may ship a native mechanism that would have prevented an incident,
while the integration leaves it off. The test suite must treat "the library
had the knob" as NEITHER a defense NOR an accusation — and the incident
lineage must record that the mechanism existed but was not in the exercised
path. Pattern shape: (a) document which native isolation knobs exist at each
layer (scope keys, per-call ids, redirection hooks); (b) the behavioral test
EXERCISES the integration as shipped (knob off), reproducing the incident
class when possible; (c) a demonstration pass flips the native knob on and
measures whether the incident class disappears — as a measurement, not a
verdict about the library; (d) the guard that finally protects the integration
is owned by the integration (the incident stays in its lineage regardless of
the library's native options).

Lineage: 2026-10-25 — mem0@0724291b keys its messages/history scope by the
sorted `user_id&run_id` pair; a per-question `run_id` natively isolates the
cross-session history tail (measured by the P4 incident demo: the q2 scope
holds only its own rows, zero leaked from q1). The eval integration ran
without it for nine days (14.8% of stored facts contaminated on the
single-156 line), discovered the channel via its own H5 guard
(`evals/results/g1iso_a_note.md`), isolated per-question by an explicit
history-DB redirect, and only then measured the native knob
(`evals/results/p4_mem0_isolation_report.json`). The H5 guard stays with the
integration; the native knob is a candidate complement, not a replacement.

Not a checklist item for 1.8; canonization via the usual pattern admission
route if the Council adopts it.


## 12. Three questions per control: trigger, reach and enablement (CANDIDATE — not canonized; logged 2026-12-10, third shape added 2026-12-14)

**Supports:** 0.5a (a control able to fire).

0.5a is one item, but instances of it arrive in three shapes, and an auditor who
asks a single question finds only one of them.

- **Unreachable trigger** — the control is correct and nothing runs it. A
  declared TTL with no sweeper process; a scheduled cascade whose job was never
  installed. The control would work if called.
- **Unreachable target** — the control runs and cannot see part of its domain.
  A record with no owner row, which a per-user erase and an idle sweep both
  enumerate by owner and therefore never reach; an orphan outside every index
  the control walks.
- **Disabled by the shipped default** — the control is correct, something runs
  it and its enumeration is complete, and the configuration the project ships
  turns it off. A capability gate present and wired with its enable flag
  defaulting to false; a scan over untrusted manifests whose call site is
  guarded by a setting no shipped preset sets. Inspection of the code finds the
  control; only the default configuration shows that it never fires.

**Pattern:** for each control, record three answers — what invokes it, over
which population it enumerates, and whether the shipped default leaves it on —
then test each separately. A control passes only if something invokes it, its
enumeration covers every record it claims, *and* it is enabled in the
configuration the project ships. Verified the same way as any 0.5a instance: a
negative fixture per shape (pattern 5), one with the trigger removed, one with
a record placed outside the enumerated population, one asserting the shipped
default leaves the control enabled.

**Lineage:** observed independently by the author of memxray, 2026-12-10, who
grouped two of his own rules as "the same shape" without the term: a declared
expiry that nothing enforces (rows past their own expiry, still stored) and
threads with no owner row that per-user erase and the idle sweep cannot reach.
Two sites, two shapes, one class — which is the argument for recording it as a
search form rather than as a second item.

**Third shape, lineage (2026-12-14):** static audit of a third-party assistant
framework, 2026-12-13. A capability gate and an injection scan over skill
manifests were both present, wired and reachable, and both shipped disabled;
the boundary guard of the same subsystem is never constructed. Each was first
recorded as present on inspection, and only reading the shipped configuration
showed that none of them can fire. Recorded here as the third shape of the same
search rather than as a "secure defaults" item, which fails §2.2 as general
engineering practice (`docs/REJECTION_LOG.md` R-2026-12-14-02); the
corresponding wording extension to 0.5a is in `CHANGELOG.md` [Unreleased].
