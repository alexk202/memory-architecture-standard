# Rejection Log

Append-only, one entry per rejected candidate: id, date, source, the class in one sentence, the gate or §4 category it fails, and one line of reasoning. Closes the §3 reference of docs/ADMISSION_CRITERIA.md.

### R-2026-12-05-01 — guard population mismatch
Ljosha, 2026-12-05. Three times in one session a regression guard verified the
correct property over the wrong population: only accessor calls (missing bare
literals in function signatures); one source file (missing the same name in two
others); the installed unit file (missing the project copy it is generated
from). Each guard passed while the fix was incomplete. §1 and §2.2: testing
methodology, not memory architecture. At most a wording sharpening of J3;
recorded so the observation is not lost and the finding is not re-proposed.

### R-2026-12-06-01 — shared usage counter without store identifier
Ljosha, 2026-12-06. Records from two stores collided on overlapping ids (2498
vs 2490), so one store's record read another's history. §4 general
engineering: a correctness bug in one implementation; fails §2.1 and §2.3
(adjacent to I5, cross-store counter consistency).

### R-2026-12-06-02 — guard tests writing latches into diagnostics state
Ljosha, 2026-12-06. 14 latches present, 12 of them traces of tests simulating
layer failures, making a real incident indistinguishable from a rehearsal.
§1 and §2.2: testing methodology. Same ground as R-2026-12-05-01 (guard
population mismatch).

### R-2026-12-06-03 — importance saturated at the ceiling by type matching
Ljosha, 2026-12-06. Record type chosen by substring matching over the combined
text of question and answer, so the assistant's style set the importance of
the user's message; 88% of records at the ceiling, median 1.0 for assistant
records against 0.9 for others. Real and measured, and not a candidate: the
remediation was declined by the owner, because importance is stored, existing
records cannot be recomputed without a mass update of memory, and changing the
formula for new records only creates a generation gap in which everything
written before the change permanently outweighs everything after. An item
whose only available remediation causes worse harm is not a checklist
requirement. Recorded in the project journal.

### R-2026-12-06-04 — "nothing to recall" signal for empty retrieval

Ljosha, 2026-12-06. Rejected on reasoning rather than on a gate: a memory
cannot distinguish "never stored" from "not found". In the observed incident
the data was present and a closed gate prevented retrieval; the signal would
have reported an empty memory over a full store and masked the gate defect
behind a plausible explanation. A confident false negative is worse than
silence (G3 holds the honest form). Supersedes the backlog entry of 2026-12-05 that recorded the same subject as
awaiting a measurement: the 2026-12-06 decision closes it on reasoning, so it
is not a queue entry and no candidate id is assigned to it.

### R-2026-12-14-01 — endpoint reporting success with an error inside the payload

Static audit of a third-party assistant framework, 2026-12-13. Two read
endpoints import a module absent from the package; the handler catches the
import error and answers HTTP 200 with an empty collection and the error text
inside the body, so a client checking the status code sees a healthy, empty
resource. §1 and §2.2: API correctness and error handling, not memory
architecture. The memory-architecture half of the same observation — a failed
access reported as a successful empty result — is queued separately as
C-2026-12-14-01; this entry closes the endpoint-correctness framing so it is
not re-proposed under it.

### R-2026-12-14-02 — secure defaults as a checklist item

Static audit of a third-party assistant framework, 2026-12-13. Controls that
keep untrusted content out of memory and out of the privileged prompt were
shipped disabled by the configuration the project ships. §2.2: shipping a
control disabled is general engineering practice and is not specific to memory
architecture. The memory-specific half is covered by 0.5a read at its stated
scope, and is recorded as a wording extension to that item in `CHANGELOG.md`
[Unreleased] rather than as a new number.
