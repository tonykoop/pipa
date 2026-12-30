# Pipa · Revision B

**REVISE · 29 December 2026**

Retested 19 earlier findings. Closed 0 and added 2. 9 blockers, 12 major and 0 minor findings remain open. New IDs include PI-20, PI-21.

Pipa B remains a drawing packet, L1. All 19 prior tests remain open or need physical evidence. Two new findings bring the total to nine blockers and twelve majors. Physical tests NOT RUN. No build, powered machining, proof loading, tuning or publication clearance.

1. Hold the proposed winch trials. At the proposed endpoint the scale has no indicated headroom, one cable could take its full minimum rating at half the total, and containment and controlled unloading lack qualified evidence. Resolve PI-20 first. Keep size-specific bridge, neck and cheek gates under PI-03 and PI-04.
2. Retain the lowered shelf, removable pad, wider blanks, jack screw, guards and two-rod press. Check independent peg restraint during inversion and reconcile the shaper taper with the actual reamer and bearing before any tooling trial. The plate clears the shelf by 5.62 mm only in the intended pad-out state. A successful rigid pose cannot establish retention or clamp pressure.
3. Preserve the documented owner choice of upper three courses only on 25–32. Agree bend margins, action and pitch limits. Correct the saddle datum and adjustment sign in PI-21 before setup. Moving the contact back makes a flat octave worse.

Next review should start with a dimensioned shaper section and insertion sequence, a restrained flip sequence and a qualified rig assessment. Require separate approval before physical work.

The five files are VERDICT.md, engineering.md, review.json, review.md and coverage.md. Verified strict comparison against revision A passed with 51 coverage rows. See the ledger for exact tests and the engineering note for sample limits.

## Review record

- [Retest findings](review.md) with the original acceptance criteria and evidence for each decision
- [Engineering checks](engineering.md) with assumptions, limits and follow-up measurements
- [Coverage](coverage.md) by size and operation
- [Designer response](designer-response.md) from this export
- [Prior ledger](baseline.json) and [current ledger](review.json) for the next comparison

## Design packet

[Download pipa-revision-B-portable.zip](pipa-revision-B-portable.zip) and extract into an empty folder. Source references in the current ledger start at the extraction root. The embedded manifest is `pipa-revision-B/MANIFEST.sha256`. The prior ledger references the previous revision. Any reviewer command names in the engineering notes describe local audit runs. Temporary work files and the reviewer environment are outside the design packet.

The portable ZIP replaces export-machine paths in 16 supporting scripts and updates their manifest entries. All other payload files are unchanged. Both archive digests are in packet.json. The public ledger cites the portable manifest. The original manifest SHA-256 was `1b5ebb6a7971203fb02c325c89b10587cf18b748585b2f35846ef7cb36ec39c5`.

The [packet record](packet.json) identifies the source archive and embedded response. Verify this directory with `sha256sum -c SHA256SUMS` from a checkout. Treat any bundled programs as evidence for inspection.

Instrument Reviewer 1.1.0 checked the current ledger against its predecessor with strict history and source hashing. Engineering Analysis grades apply to individual claims. No physical tests were performed during this review. No build or use approval is granted.
