# Pipas and jigs, revision B: change log

29 December 2026. For the next review of "Pipa • Round 4 • pipa-A • REVISE".

**Nothing here approves a build, a powered cut or any tuning.** Everything below comes from drawings and arithmetic. Nothing has been cut, held, loaded or strung.

**No acceptance test below has been carried out with real parts.** "Changed" means that the drawing or the steps changed. It does not mean that the finding is closed.

Triples are small / standard / large (25 / 28 / 31.5 in strings).

| Design | Saved version | Files |
|---|---|---|
| Small pipa, revision B | 1798586910-f444 | `pipa/small/` |
| Pipa, revision B (standard) | 1798586909-fad2 | `pipa/standard/` |
| Large pipa, revision B | 1798586976-a0ac | `pipa/large/` |
| Pipa jigs, revision B | 1798587330-9552 | `pipa/jigs/` |

Part files are in each folder's `source/`, named like `bridge.part.txt`. Steps are in `source/build_it.tab.txt` and, in plain text, `build-plan.md`. Longer notes with every figure are in `details-pipas.md` and `details-jigs.md`. Revision A was not changed: its file hashes, taken before this work, still matched at the end (`revision-A-hashes.txt`).

## At a glance

| ID | Level | Finding | State in revision B |
|---|---|---|---|
| PI-01 | Blocker | The installed back plate hits the cradle | Changed. Needs the dry fit. |
| PI-02 | Blocker | Peg station does not establish positive restraint | Changed. Needs the power-off grip test. |
| PI-03 | Blocker | Bridge peel capacity and string limits remain unknown | OPEN. Partly reduced, not resolved. Needs physical tests on every size. |
| PI-04 | Blocker | Neck and pegbox need three independent load checks | OPEN. Needs physical tests on every size. |
| PI-05 | Major | Bass string misses the last eight frets | Decided by the owner. Documented. |
| PI-06 | Major | Speaking contacts and compensation are unresolved | Drawing corrected. Real pitch is open. |
| PI-07 | Major | Stock schedule cannot deliver the specified overheight | Changed. Needs the real boards measured. |
| PI-08 | Major | The purchase list needs a hardware reconciliation | Changed. Needs a check against the real parts. |
| PI-09 | Major | The first two maple rips consume the drill plate blank | Changed. Needs the real board. |
| PI-10 | Blocker | Shaper screw length differs from the modeled clamp | Changed, twice. Needs inspection and a jam test. |
| PI-11 | Blocker | Flip registration and hold-down lack a complete cut sequence | Changed, twice. Needs a rehearsal in foam or softwood. |
| PI-12 | Major | Post does not yet bear on the back in CAD | Fitting method added. Needs contact marks. |
| PI-13 | Major | Wall samples do not bound final shell thickness | Changed. Needs the real wall measured. |
| PI-14 | Major | Sled height includes an undocumented abrasive allowance | Changed. Needs a full witness row. |
| PI-15 | Major | Comb sequence depends on an empty nut seat | Changed. Needs a dummy fit. |
| PI-16 | Blocker | Small-parts holder requires positive restraint across block heights | Changed, twice. Needs the pull test. |
| PI-17 | Major | Reamer, shaper and winding need a shared stop gauge | Changed. Needs a chalk fit. |
| PI-18 | Blocker | Router retention remains incomplete for internal waste | Changed. Needs the real toolpaths. |
| PI-19 | Major | Bridge clamp reach depends on the support path | Changed. Needs a pressure test. |

## Decisions that remain

1. Bridge peel, every size (PI-03). Two sample joints, pulled in a closed box, before any stringing.
2. Neck and pegbox strength, every size (PI-04). The same kind of test.
3. Someone qualified to agree the test limits. 125 lb held and 250 lb short are proposals only.
4. The real cutter, clamps, sander, reamer and winch, which decide several of the fits above.

## Findings one by one

### PI-01: The installed back plate hits the cradle (blocker)
- **State:** Changed. Needs the dry fit.
- **Files:** `pipa/jigs`: `cradle_25/28/31`, `shelf_pad`, `main.asm`, `build_it`. `pipa/small`, `pipa/standard`, `pipa/large`: `build_it`
- **Change:** Pegbox shelf lowered 1/4 in, with a loose corked pad: in while the bare pegbox is glued, out before the back plate goes on.
- **Method and result:** Exact overlap check at four build stages per size. Plate to shelf 0.73 mm overlap before, 5.62 mm clear after. No overlap at any stage.
- **Disagreement:** None. The overlap is confirmed.
- **Still open:** Real cork thickness and squeeze, rocking, transfer marks, lift-out after gluing.
- **Acceptance test, as the review wrote it:** Compare dry seats before and after a plate dummy on each lined cradle. Require simultaneous intended support with no rock, transfer marks on the plate or forced extraction. Remove cauls and lift vertically after a protected glue trial.
- **Acceptance test result:** not run. It needs real parts.

### PI-02: Peg station does not establish positive restraint (blocker)
- **State:** Changed. Needs the power-off grip test.
- **Files:** `pipa/jigs`: `station_base`, `station_frame`, `drill_plate`, `tower_plate`, `backer`, `push_pad`, `slot_block`, `hold_pad`. `pipa/small`, `pipa/standard`, `pipa/large`: `build_it`
- **Change:** The plate now clamps the pegbox itself; a shaped pad pushes both cheeks; solid backing under all four holes; depth collars; the pegbox stays clamped through the flip.
- **Method and result:** Overlap check in drilling and both reaming positions, all sizes: pads touch at 0 mm (2.54 mm gap before), nothing collides. Rods pass all four axes both ways up.
- **Disagreement:** The front screws ran into the string slot; they did not stop 2.858 mm short of the work. They held nothing either way.
- **Still open:** Grip, lift, breakout and repeatability under real loads.
- **Acceptance test, as the review wrote it:** With power isolated, gauge grip, engagement, exit and lift on a shaped solid dummy. Prove no shift under qualified loads, then compare four through axes before and after inversion. Stop on movement or breakthrough into hardware.
- **Acceptance test result:** not run. It needs real parts.

### PI-03: Bridge peel capacity and string limits remain unknown (blocker)
- **State:** OPEN. Partly reduced, not resolved. Needs physical tests on every size.
- **Files:** `pipa/small`, `pipa/standard`, `pipa/large`: `bridge`, `string_*`, `back_plate`, `build_it`
- **Change:** Glued tail 1/2 in longer, scoop filled; highest tuning and thickest strings stated and engraved on the back plate; bridge covered while first brought to pitch; shielded pull tests come first.
- **Method and result:** Stiffness model on two grids. Glued area about 5 to 7.5 sq in. Average lift over the last 5 mm of the tail about 0.38 to 0.14 MPa. No strength data was found for this joint, so no margin is claimed.
- **Disagreement:** None.
- **Still open:** Bridge peel on all sizes. Someone qualified must agree the proposed 125 and 250 lb test limits. Lopsided pull and humidity are not covered by the model.
- **Acceptance test, as the review wrote it:** Require a qualified margin under asymmetric, sustained and excessive pull for each size using conditioned coupons and a shielded representative joint. Reject any growing edge gap, crack, slip or permanent set. No live tuning pending evidence.
- **Acceptance test result:** not run. It needs real parts.

### PI-04: Neck and pegbox need three independent load checks (blocker)
- **State:** OPEN. Needs physical tests on every size.
- **Files:** `pipa/small`, `pipa/standard`, `pipa/large`: `build_it`
- **Change:** No shape change. Tests of the neck joint, and of one cheek alone, added before stringing.
- **Method and result:** Simple bending estimate at 82 lb: about 7 MPa near the nut on every size; nut end moves 0.38 / 0.44 / 0.53 mm.
- **Disagreement:** None.
- **Still open:** Glue creep, cheek splitting, peg wedge force, one-sided string load, damp.
- **Acceptance test, as the review wrote it:** Require demonstrable margins and stable loaded alignment on each conditioned joint, including one-sided string and peg loads. Dry transfer both cheeks and shoulders first. Reject gapping, rocking, cracks or residual rotation.
- **Acceptance test result:** not run. It needs real parts.

### PI-05: Bass string misses the last eight frets (major)
- **State:** Decided by the owner. Documented.
- **Files:** `pipa/small`, `pipa/standard`, `pipa/large`: `build_it`
- **Change:** Frets 25 to 32 are for the upper three strings only. Fret shapes unchanged.
- **Method and result:** String center against fret end at every fret. Lowest string misses frets 25 to 32 by 12.1 mm; the 3rd string has 5.3 mm to spare; all four strings land on frets 1 to 24.
- **Disagreement:** None.
- **Still open:** How far the 3rd string can be bent up there. Try it by hand.
- **Acceptance test, as the review wrote it:** Overlay all four centerlines and bend envelopes on all 32 tops per size. Verify every claimed stop has agreed edge margin and is reachable without pulling sideways to find a fret.
- **Acceptance test result:** not run. It needs real parts.

### PI-06: Speaking contacts and compensation are unresolved (major)
- **State:** Drawing corrected. Real pitch is open.
- **Files:** `pipa/small`, `pipa/standard`, `pipa/large`: `string_*`, `back_plate`, `build_it`
- **Change:** Strings now rest on the nut and saddle in the drawing; contact edges named; a setup step measures the notes and says how to adjust. Fret places not moved.
- **Method and result:** Gap check: string to saddle 0.305 to 0.026 mm. Before finger stretch, notes are about 10 to 13 cents flat at fret 12 and 23 to 29 at fret 32.
- **Disagreement:** None.
- **Still open:** Real pitches with real strings. Whether the compensation is enough is not known.
- **Acceptance test, as the review wrote it:** Once structurally cleared, log all open and allowed stopped pitches against A440 equal temperament at agreed action and force, light and strong attack. Compare 12th harmonic and stopped octave. Require agreed cents limits, clean decay and relief through 32.
- **Acceptance test result:** not run. It needs real parts.

### PI-07: Stock schedule cannot deliver the specified overheight (major)
- **State:** Changed. Needs the real boards measured.
- **Files:** `pipa/small`, `pipa/standard`, `pipa/large`: `build_it`
- **Change:** Frets 7 to 10 come from a 0.9 in strip. All cuts listed with saw cuts and one spare.
- **Method and result:** Layout with a 1/8 in saw cut. Fret 7 was 0.018 in short; frets 7 to 10 now have at least 0.13 in to spare.
- **Disagreement:** Brace stock was already enough: revision A bought two 24 in lengths.
- **Still open:** Caliper the real strips.
- **Acceptance test, as the review wrote it:** Nest all 26 numbered lengths plus spares and all five braces with measured kerf. Caliper the lowest usable thickness of each strip and prove the specified oversize before tapering.
- **Acceptance test result:** not run. It needs real parts.

### PI-08: The purchase list needs a hardware reconciliation (major)
- **State:** Changed. Needs a check against the real parts.
- **Files:** `pipa/small`, `pipa/standard`, `pipa/large` and `pipa/jigs`: `build_it`, `build-plan.md`; `dowel`
- **Change:** Hardware counted from the model; lengths worked out; head pins shown as birch; one more bone blank; test and drilling supplies added.
- **Method and result:** Count of every bought part in the jigs matches the list.
- **Disagreement:** Strings and head pins, and the jigs' hardware, were already in the design's own buy list. They were missing only from the plain-text plan.
- **Still open:** Reamer shank; dry-gauging every thread and blind hole.
- **Acceptance test, as the review wrote it:** Account for all installed instances and stock separately. Dry gauge every thread and blind seat, check head pins for glue escape and verify kerf layouts with the declared spare retained.
- **Acceptance test result:** not run. It needs real parts.

### PI-09: The first two maple rips consume the drill plate blank (major)
- **State:** Changed. Needs the real board.
- **Files:** `pipa/jigs`: `build_it`
- **Change:** The drill plate blank is crosscut first, at full width.
- **Method and result:** Layout: 4.19 in left of the 5.0 in needed before, 5.5 in after.
- **Disagreement:** None.
- **Still open:** The board must measure 5.5 in wide.
- **Acceptance test, as the review wrote it:** Lay out all six blanks on one measured board in sequence, subtract every kerf and trim, and preserve the full drill plate screw and tab margins.
- **Acceptance test result:** not run. It needs real parts.

### PI-10: Shaper screw length differs from the modeled clamp (blocker)
- **State:** Changed, twice. Needs inspection and a jam test.
- **Files:** `pipa/jigs`: `cap_screw`, `shaper_block`, `shaper_cap`, `throat_guard`, `entry_guard`, `build_it`
- **Change:** 1 in screws with room below them. After the safety check: the throat, the slot over the edge and the far end are guarded, and the entry guard is the right way up.
- **Method and result:** Arithmetic and overlap check: 0.30 in under the screw (0.05 before), 0.40 in of thread.
- **Disagreement:** The review did not list the open edge, or the upside-down entry guard, which is in revision A too.
- **Still open:** Blade hold in a jam, insert pullout, shavings clearing. The entry hole stays open for the peg, with the blade 1/4 in inside.
- **Acceptance test, as the review wrote it:** Qualified inspection must show positive bottom reserve and thread engagement at both screws, full blade retention under credible jam load and guarded entry and withdrawal. Reject blade movement or guard contact before any use.
- **Acceptance test result:** not run. It needs real parts.

### PI-11: Flip registration and hold-down lack a complete cut sequence (blocker)
- **State:** Changed, twice. Needs a rehearsal in foam or softwood.
- **Files:** `pipa/jigs`: `cradle_25/28/31`, `peg_dowel`, `build_it`, `try_it`. `pipa/small`, `pipa/standard`, `pipa/large`: `build_it`
- **Change:** One sequence: first side flat on the spoilboard, unbroken 3/8 in skin, flip onto four fixed pins and six bolts, whole blank lifts off, skin sawn by hand. After the safety check: wider blanks (13 / 14 3/8 / 15 3/4 in), and stubs and clamps for the bolt recesses.
- **Method and result:** Arithmetic: 0.375 / 0.125 / 0.125 in of cutter reach to spare. Wood outside the cut 0.50 / 0.52 / 0.50 in (0 / -0.04 / 0 before). No overlap of blank, pins, bolts and cradle.
- **Disagreement:** None. The review did not list the narrow blanks.
- **Still open:** Real cutter, collet, hood and clamps against the toolpath; bolt pullout; skin strength. The standard blank clears the bed-screw recesses by only 0.025 in.
- **Acceptance test, as the review wrote it:** Prove both sides with actual tool, collet, hood, bolts and clamps in a swept stock comparison. Require intact tabs, positive bed clearance, rated engagement and full retained surfaces. On a dummy check diagonal pin registration, no rock and thickness after each cut. Stop at any conflict.
- **Acceptance test result:** not run. It needs real parts.

### PI-12: Post does not yet bear on the back in CAD (major)
- **State:** Fitting method added. Needs contact marks.
- **Files:** `pipa/small`, `pipa/standard`, `pipa/large`: `main.asm`, `build_it`
- **Change:** The post's foot is shaped to the curved back, then trimmed until the dry board sits flat.
- **Method and result:** Gap check: 0.02 to 0.03 mm before, 0.010 to 0.022 mm after.
- **Disagreement:** A gap this small is harmless in the drawing. The missing method was the real fault.
- **Still open:** Contact marks and a flat board on the real parts.
- **Acceptance test, as the review wrote it:** Check contact transfer over the intended bearing areas and compare clamped and free flatness. Require no spring-up, rocking, unintended brace contact or preload beyond a defined limit.
- **Acceptance test result:** not run. It needs real parts.

### PI-13: Wall samples do not bound final shell thickness (major)
- **State:** Changed. Needs the real wall measured.
- **Files:** `pipa/small`, `pipa/standard`, `pipa/large`: `cavity`, `build_it`
- **Change:** The hollow is now 1/4 in from the outside measured square to the slope.
- **Method and result:** About 160,000 to 220,000 points per size. Thinnest wall 5.20 / 5.18 / 5.25 mm before, 6.22 / 6.23 / 6.25 mm after.
- **Disagreement:** Worse than the review said: its 6.35 mm was measured front to back.
- **Still open:** The 0.23 and 0.22 in shop limits are not a proven strength.
- **Acceptance test, as the review wrote it:** Map normal and shortest residuals including rim, hollow end and neck transition against a qualified minimum. Correlate with a sectioned dummy and reject any breach.
- **Acceptance test result:** not run. It needs real parts.

### PI-14: Sled height includes an undocumented abrasive allowance (major)
- **State:** Changed. Needs a full witness row.
- **Files:** `pipa/jigs`: `sanding_beam`, `sled_rail`, `build_it`
- **Change:** Paper allowance stated; two stop pins limit the travel.
- **Method and result:** Overlap check and arithmetic: at least 1.62 in of beam past the last crest at full travel.
- **Disagreement:** The extra 0.015 in was a deliberate paper allowance, not a height error. It was missing from the steps.
- **Still open:** Real paper thickness under load.
- **Acceptance test, as the review wrote it:** Run a full witness row without instrument glue. Require both rails bearing at both lateral extremes, all tops marked across usable width and measured heights within the agreed action budget after removal.
- **Acceptance test result:** not run. It needs real parts.

### PI-15: Comb sequence depends on an empty nut seat (major)
- **State:** Changed. Needs a dummy fit.
- **Files:** `pipa/jigs`: `neck_deck_25/28/31`, `build_it`. `pipa/small`, `pipa/standard`, `pipa/large`: `build_it`
- **Change:** The neck comb is engraved NO NUT YET and the steps give the order and the reason.
- **Method and result:** Overlap check with and without the nut.
- **Disagreement:** None.
- **Still open:** Real saw cut width, glue thickness and pitch check.
- **Acceptance test, as the review wrote it:** Seat both rails across every numbered part on a dummy at actual kerf and glue thickness. Verify 6-to-7/19/32 within the stated 1/64 in and every note within the pitch budget. Lift after cure with no shifted fret or trapped hook before fitting the nut.
- **Acceptance test result:** not run. It needs real parts.

### PI-16: Small-parts holder requires positive restraint across block heights (blocker)
- **State:** Changed, twice. Needs the pull test.
- **Files:** `pipa/jigs`: `holder_jaw`, `jack_screw`, `holder_base`, `build_it`. `pipa/small`, `pipa/standard`, `pipa/large`: `build_it`
- **Change:** A jack screw keeps the jaw level at any block height. After the safety check: drum direction engraved, only the scoops are sanded, slopes and the nut block are done by hand.
- **Method and result:** 18 positions, all touching at 0 mm with no overlap.
- **Disagreement:** None.
- **Still open:** Real drum pull and T-nut pullout. A sander that turns the other way needs a mirrored holder.
- **Acceptance test, as the review wrote it:** Power isolated, check the extremes and intermediate blanks with actual hardware through full travel and release. Require positive bearing and retention against qualified sanding reactions, with clear jaw, hands and handles. Reject any lift.
- **Acceptance test result:** not run. It needs real parts.

### PI-17: Reamer, shaper and winding need a shared stop gauge (major)
- **State:** Changed. Needs a chalk fit.
- **Files:** `pipa/small`, `pipa/standard`, `pipa/large` and `pipa/jigs`: `build_it`
- **Change:** One 1:30 reamer cutting 0.350 to 0.410 in for the pegbox, scrap gauge and shaper; one collar setting; all four holes drilled while solid, then the slot, then reaming.
- **Method and result:** Hole, peg and shaper sizes compared; rods through all four axes.
- **Disagreement:** None.
- **Still open:** The bought reamer's true taper and shank; turning with neighboring string wraps. The overlap check could not settle the full turn of one peg.
- **Acceptance test, as the review wrote it:** Gauge both cheeks and the shaper with the same taper. Verify full chalk bands, safe ligament to all bores and free rotation with cap and adjacent wraps. Reject creep past the stop or rubbing at tune.
- **Acceptance test result:** not run. It needs real parts.

### PI-18: Router retention remains incomplete for internal waste (blocker)
- **State:** Changed. Needs the real toolpaths.
- **Files:** `pipa/jigs`: `station_base`, `station_frame`, `tower_plate`, `tower_bar`, `drill_plate`, `press_caul`, `build_it`
- **Change:** Every inside waste piece now has a stated hold and release, or is cut to chips.
- **Method and result:** Part files read for inside cutouts, by eye, and lengths by arithmetic. Not a toolpath check.
- **Disagreement:** None.
- **Still open:** Tab strength, bed screws, the planer's own shortest length.
- **Acceptance test, as the review wrote it:** Review every waste island, screw and tab against tool and holder travel under the machine instructions. Require no free slug or short feed at any stage, including the final pass and demount.
- **Acceptance test result:** not run. It needs real parts.

### PI-19: Bridge clamp reach depends on the support path (major)
- **State:** Changed. Needs a pressure test.
- **Files:** `pipa/jigs`: `press_beam`, `press_caul`, `press_rod`, `press_knob`, `cradle_25/28/31`. `pipa/small`, `pipa/standard`, `pipa/large`: `bridge`, `build_it`
- **Change:** A press bolts across any cradle and bears on the whole glued foot. Tighten by finger until it just grips.
- **Method and result:** Overlap check with the plated pipa in all sizes.
- **Disagreement:** Off the cradle, 4 in clamps do reach the bridge's middle.
- **Still open:** Pressure under the whole foot, board flatness, and the safe clamping force.
- **Acceptance test, as the review wrote it:** Dry fit both complete clamps, supports and cauls. Verify distributed pressure by transfer, no board deformation beyond budget, unobstructed sound hole and accessible removal after cure.
- **Acceptance test result:** not run. It needs real parts.

## Safety check of revision B

A safety check on 29 December 2026 read the drawings and steps of all four designs. A check like this can miss things, and it isn't an engineer's approval. These points came out of it and led to changes, which haven't been tried:

| Point | Change | ID |
|---|---|---|
| Small neck and nut blocks taped to a stick at the sander | Clamping holder for the scoops, handwork for the rest | PI-16 |
| Pegbox slot routed on a curved face | Offcut taped back so it lies flat, rails and clamps, skin sawn by hand | PI-02, PI-17 |
| 3/4 in bit over open holes, blank not clamped | Dowel stubs, blank clamped, far end on a stand | PI-11 |
| Blank too narrow for the outline cut | Wider blanks | PI-11 |
| Hands in line with the test pull | Winch in a closed box, crank out of the side | PI-03, PI-04 |
| Tuning limit only in the plan | Engraved on the back plate | PI-06 |
| Fingers could reach the peg shaper's blade | Guards at the throat and far end | PI-10 |
| String ends cut short before tuning | Trimmed last, at pitch | none |
| Oval head block freed beside the band-saw blade | Freed with a coping saw | none |

The check's suggested side boards for the standard size, 4 5/8 in, leave 0.46 in of waste. Revision B uses 4 11/16 in.
