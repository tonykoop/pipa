# Pipa B engineering checks

All triples follow small, standard, large. L1 drawing evidence only. Physical tests NOT RUN. Require qualified review before any physical trial.

## PI-17 • Can a tool meeting just the listed range reproduce the shaper?

**No guarantee.** Before accepting the shared tool specification, require the complete tapered section up to the modeled relief to lie inside the guaranteed cutting interval. This is a dimensional requirement for reproducing the drawing. It does not establish how much bearing a real peg needs.

Jig plan 26–27 specifies a 2.900 in block and a 0.775 in exit relief. The stock list guarantees 0.350–0.410 in at 1:30 diameter taper. The shaper_block source specifies a 0.4066 in entry. With axial distance u in inches and the entry at zero,

    D(u) = 0.4066 − u/30
    tapered length = 2.900 − 0.775 = 2.125 in
    D(2.125) = 0.33577 in
    reach to 0.350 = 30 × (0.4066 − 0.350) = 1.698 in
    nominal uncovered length = 0.427 in

Independent replay used opposed intersections through STEP jig 1.115 at X = −3, Y = −19.5 + u, Z = 1.95 inches along X. OCP face intersection tolerance 0.000001 mm. Subtract the signed distances and convert mm to inches.

| u (in) | CAD diameter (in) |
|---:|---:|
| 0.010 | 0.405936 |
| 1.698 | 0.349933 |
| 1.700 | 0.349867 |
| 2.100 | 0.336596 |
| 2.124 | 0.335800 |
| 2.126 | 0.500000 |

The source line starts at −0.010 in with full entry radius. Linear interpolation over 2.135 in instead of 2.125 explains the roughly 0.00033 in smaller diameter at the mouth. The CAD crossing of 0.350 is about 1.696 in. At the plan's rounded 0.407 entry the ideal uncovered length is still 0.415 in. Even an entry at the upper tool bound leaves 0.325 in. At the other limit, a real tool reaching 0.335 would cover the modeled diameter interval if the flutes and insertion route also permit it.

The peg source runs only 1.700 in from shoulder to tip. The last portion could be intended as clearance. A 0.3125 pilot alone does not provide that clearance. The pegbox itself requires only 0.400 − 1.400/30 = 0.35333 in at the narrow cheek. Check the actual tool profile, lead, shank, stop and passage through the bearing against both drawings before accepting either process. A documented alternative relief and matching gauge could change the conclusion. The rigid peg pose alone cannot.

**E3, minimum specification fails the drawing coverage criterion.** Independently rerun calculation and STEP sections. Model fit 3, input quality 3, verification 3, reproducibility 3, validation 0, uncertainty 2, applicability 3. Dimensions are identifiable and the entry discrepancy is traceable. No independent calibrated gauge, manufacturing tolerance study or physical tool.

## PI-06 and PI-21 • Does the stated saddle move correct either error sign?

**No.** Compare the same stopped fret after restoring the open note. The criterion is reduction in absolute cents error. Use ideal flexible strings, fixed fret and nut, no changes in action, stretch or stiffness. From STEP nut 1.45 minimum Z, saddle 1.48 maximum Z and the mean Z bounds of fret 1.24 or 1.44, take L = nut − saddle and x = nut − fret. Distances are projected on Z. For semitone number n and added length d in inches,

    error = 1200 log₂((L + d)/(L + d − x)) − 100 n   cents
    derivative = −1200 x / (ln(2) (L + d) (L + d − x))

For x > 0 the sign is negative. At x = 0 the shift vanishes. The drawn 0.120 in saddle puts its center 0.060 behind the speaking edge. Placement step 12 uses the center distance without naming it.

| Size | L (in) | x12 (in) | 12 now (¢) | 12 at +1/16 (¢) | 32 now (¢) | 32 at +1/16 (¢) |
|---|---:|---:|---:|---:|---:|---:|
| Small | 24.93 | 12.375 | −12.46 | −16.72 | −28.89 | −51.45 |
| Standard | 27.93 | 13.875 | −11.12 | −14.93 | −25.78 | −45.98 |
| Large | 31.43 | 15.625 | −9.89 | −13.28 | −22.93 | −40.93 |

The initial results agree with details-pipas PI-06 to 0.1 cent. A 0.060 in shift alone gives −50.55/−45.18/−40.21 cents at 32. The proposed direction could help sharp notes. It worsens flat notes in this comparison. Actual finger stretch may reverse the initial error. After structural clearance, compare reversible witness positions under agreed force and action with open retuning and both attacks. Require improvement at the octave and compliance at every allowed stop before permanent changes.

**E3, signed prediction reproduced, real pitch undetermined.** Model fit 2, input quality 3, verification 3, reproducibility 3, validation 0, uncertainty 2, applicability 2. No player, material or loaded geometry data.

## PI-03, PI-04 and PI-20 • Load interpretation

For one flexible wire T = (2Lf)²μ in N with L in m, f in Hz and measured linear density μ in kg/m. A whole tone at fixed L and μ multiplies tension by 2^(4/12) = 1.260. This agrees with the large plan warning. A hypothetical 10% higher μ on all strings increases 83 lbf to 91.3 lbf at fixed pitches. The corresponding horizontal overturning moment at the proposed 0.70 in witness changes from 58.1 to 63.9 lbf·in. This uses a horizontal resultant on the combined bridge and anchors, counting each outgoing string once. It excludes vertical components, local lip reactions and torsion. No measured masses support a maximum or a ranking by size.

In the proposed rig, neglecting cable angles, one leg carrying fraction p of a 300 lbf total sees 300p lbf. Equal sharing gives 75, two equal active legs give 150 each, and p = 0.60 gives 180, exceeding the listed minimum rating by 30. This is a counterexample to relying on total indication alone. Actual sharing, dynamic loads, termination capacity and shield performance are unknown. A holding gear fixes position but does not demonstrate constant force during creep. Neither the enclosed crank nor the nominal scale checks the window attachment or controls overshoot.

**E2 for the illustrative leg loads, acceptance undetermined.** Model fit 2, input quality 1, verification 2, reproducibility 3, validation 0, uncertainty 2, applicability 1. The split is assumed. Require qualified design review of independent limits, force distribution, containment and unloading before any rig use. No proposed load is endorsed.

## Reproduction and sampling

Sources and individual SHA-256 values are in review.json. The 225 entries in pipa-revision-B/MANIFEST.sha256 were checked with `sha256sum --quiet -c MANIFEST.sha256` in the revision directory. Manifest SHA-256 is `1b5ebb6a7971203fb02c325c89b10587cf18b748585b2f35846ef7cb36ec39c5`. The engineering evidence screen expects manifest.json, which this export lacks. No solver replay credit. No packet code executed.

Reviewer calculations used Python 3.12.3, OCP 7.8.1.1, bytecode disabled. The local copy of the reviewer STEP helper uses TDF_LabelSequence for this OCP version. With E set to the evidence root, reviewer commands included `python3.12 -B work/base.py`, `python3.12 -B work/numbers.py`, `python3.12 -B work/fast.py`, `python3.12 -B work/ray.py`, `python3.12 -B work/bore.py` and `python3.12 -B work/comb.py`. Use the following definitions independently of working files.

- Preserve STEP occurrence placements in mm. Convert inches by 25.4. For cradle comparisons map instrument (x,y,z) to (C+x,15.4+z,H−y) inches, C = −19/0/19 and H = 2.50/2.75/2.75. Shoulder Q = 27.5/30.875/34.75. Register loose pad from standard by differences in C,Q,H. Register press caul origin at (C,15.4+b,H), b = 2.085/2.46/2.835. Large plate pair and wrong-pad control completed before stopping the expensive whole-face distance run.
- For peg station compare (z−Q−25,−17−y,1.5125+x) with 1.90,103,105,106,109. The finished pegbox lacks the solid material present at drilling. Register peg 1 in the shaper with its shaft along negative jig Y and cheek reference at (−3,−19.3,1.95). Use shortest distances and Boolean common volumes separately. Comb rail origins follow facts.json H0 and slope about the nut front, correcting the upside-down display orientation. Distances are static.
- PI-13 uses the first inner shell hit at (X,Z) = (0,10), (0.8,e−0.35), (1,e−0.5), (1.2,e−0.6), (0,e−0.12) inches with e = 19.49/22/24.89. Cross surface derivatives, orient toward positive Y and intersect the shell beyond 0.01 mm. No interpolation into an unsampled minimum.
- PI-05 projects straight speaking segments from the four string source files onto STEP top spans at mid-Z. PI-07 sorts lengths longest first within each class, assigning the first available strip with 0.125 in loss per piece. Tall, wide and narrow lanes used are 1/3/2 small and standard, 1/4/3 large. The split tall strip provides its spare. Standard wide groups 12,11,13 then 14–17 then 18–21 use 14.555, 18.500 and 18.500 in. Standard braces 10.2 + 8.4 + 5 plus three losses consume 23.975 in. Each remaining 6.7 joins two 8 in test bars for 23.075 in. These are layouts without end trim.

Additional pose control used `python3.12 -B work/peg.py`. Correcting the initial lateral datum to the bore axis at X = −3 in gave the guard gaps in PI-10. In all sizes the fitted peg overlaps the block 3.244 mm³ at shoulder entry and has only 0.002 mm separation 0.4 mm farther out. The ideal tapered diametral change over that withdrawal is 0.0133 mm. This is a sensitive stop, with no demonstrated working tolerance. Do not treat that offset as a shop setting. The separate neck beam check registered the three-land datum at Q, with the instrument face at zero.
