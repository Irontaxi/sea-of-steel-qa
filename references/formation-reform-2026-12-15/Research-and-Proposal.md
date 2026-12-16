# Sea of Steel | Formation changes

15 December 2026 · Q404-A · Research and proposed Unreal implementation for Producer review

[Annotated research references](References.md)

**Recommendation. Choose the maneuver before assigning stations.** Preserve established roles on an ordinary wheel. When the requested geometry changes, preserve the spatial relationships compatible with it. When the group has not formed, use one snapshot of the ships that actually exist. Hold ownership through execution unless the player replaces the order or membership changes.

This is a design proposal. No gameplay changes, new timing results or multiplayer passes are claimed.

## What fleets actually did

The public [Multinational Maritime Tactical Signal and Maneuvering Book, MTP 1(D), Volume II](https://nato-radio-scanner.ru/images/pdf/MTP_2.pdf) distinguishes the commander ordering a maneuver from the ship used as the formation's reference, called the guide. The lead ship can be the guide. Its movement alone does not always direct the others. These are documented practices from a particular manual, not universal rules for every navy or period.

| Method | How it works | What it explains in the game |
|---|---|---|
| Turn together, art. 601 | The order specifies the side and either the amount or new course. Ships turn concurrently. | With matching turns, the ships keep their geographic arrangement while their headings change. The rear of a column becomes the front after 180°. |
| Wheel in column, art. 143 | The leader turns and the followers trace its wake in sequence. | A 90° bend keeps the column and the same leader. A sufficiently wide U-turn can do so too. |
| Wheel abreast, arts. 146 and 700 | A pivot ship provides the reference. Others adjust course and speed to recover their relative stations. | Outside ships need more travel. The pivot may need to slow. A rigid object rotating at cruise speed is a poor physical model. |
| Several lines, art. 148 | Individual lines can follow their own guides and start at different times. | Rows can execute a maneuver in stages while preserving a shared plan. |
| Forming, [arts. 137–139](https://nato-radio-scanner.ru/images/pdf/MTP_2.pdf#page=54) | The commander can prescribe the sequence or allow ships to form according to their actual positions around the guide. | A fleet with assigned roles and a scattered selection warrant different treatment. |

Article 134 cautions against large simultaneous turns with dissimilar turning characteristics. Its maneuver limits depend on formation. Do not transfer naval distance limits into the game. The useful precedent is to test whether a maneuver fits this particular fleet.

An actual example appears in [The Yankee Mining Squadron, pp. 59–60](https://www.gutenberg.org/files/74827/74827-h/74827-h.htm). Ships turned together within divisions, divisions acted successively to make a column, then a further turn deployed the group across a wide front. This is especially relevant because the formation change was achieved through the turns themselves.

## The geometry that changes our design

Draw all diagrams in fixed world coordinates. Four equal ships face north with A leading.

    Start          Right together 90°       Wheel right 90° (after completion)
      A                  A →                       D C B A →
      B                  B →
      C                  C →
      D                  D →

In the middle case the column is already a line abreast relative to east. With equal initial velocities and identical turn profiles every ship adds the same displacement to its position, so every pairwise position difference stays constant. No lateral exchange is required. A wheel instead changes the geographic arrangement to maintain the same roles relative to the new heading.

For a line, a 180° turn together reverses the leading end. A wheel can retain the original leader. We already chose rear-becomes-front for deliberate reversals in Sea of Steel. Retain that interaction. A short U-shaped route through intermediate waypoints should still support following the original leader around a bend.

### Why a universal matrix rotation fails

[Zhao, Affine Formation Maneuver Control of Multi-Agent Systems](https://eprints.whiterose.ac.uk/127409/1/affine.pdf) describes continuous transformations of a reference pattern. A local station x becomes c + R x under translation and rotation. Independent scales and shear extend the model. But if all initial stations are p + t v, any one affine map gives A p + b + t A v. They are still on a line. **A straight rank cannot become a genuine box by one affine transform.** We need a discrete choice of which ships take the second row and a physical transition.

For an unformed fleet going abreast, let r be the target right vector, c a shared origin and uᵢ = (pᵢ − c) · r. Sort u and match it to sorted station coordinates. For a ≤ b and x ≤ y, assigning a to y and b to x instead adds 2(b − a)(y − x) to squared lateral travel. Removing inversions therefore minimizes that cost for fixed slots. See [CMU's one-dimensional optimal transport lecture](https://stat.cmu.edu/~siva/teaching/738/lec3.pdf). This also minimizes squared Euclidean endpoint cost on one transverse line because the longitudinal term is independent of the chosen slot. It does **not** prove minimum turn time, hull clearance or safe paths. With hull-dependent spacing, evaluate the resulting layout again.

[MacAlpine, Price and Stone, SCRAM](https://ojs.aaai.org/index.php/AAAI/article/download/9424/9283) studies how to minimize the last arrival for interchangeable point agents. [Turpin, Michael and Kumar](https://publications.ri.cmu.edu/computationally-efficient-trajectory-planning-and-task-assignment-for-large-teams-of-unlabeled-robots) connect assignment to path priorities. Borrow the last-arrival measure and the idea of planned precedence. Their guarantees do not transfer to ships with momentum, finite hulls and fixed roles. [Chen et al.](https://doi.org/10.1007/s11771-018-3944-z) illustrate why heading and turn radius matter for reconfiguration. A fixed-radius forward-only model would exclude our allowed stationary pivots and reverse departures.

## Proposed behavior

These are game design choices. The manual does not prescribe the letter assignments below.

| Initial state and request | Expected result in the original world view | Execution |
|---|---|---|
| A B C D abreast north → box north | B C in front, A D behind | Inner pair continue. Outer pair create longitudinal space before merging inward. |
| A B over C D north → abreast north | C A B D | Rear pair widen before catching up. |
| A B over C D north → abreast south | A C D B from west to east, or B D C A from the new port side | C D lead out. A B move to the wings. Check both turn directions for clearance. |
| Column north → abreast east | Same north-to-south order | Test a shared right turn before considering any reassignment. |
| Column north → box north | Leading pair take the front, trailing pair the rear | Break symmetric left/right ties by existing roles, then stable ship ID. |
| Abreast north → column north | Centre pair merge first, wings follow when clear | Explicit merge precedence prevents both centre ships aiming for the same gap. |
| Scattered ships → abreast south | Preserve geographic left-to-right order except for near ties | Use physical positions and feasible turns. A scattered group has no reliable common initial heading. |

**A subtle counterexample.** Four ships exactly abreast all project to the same longitudinal coordinate when forming a column straight ahead. Sorting on that coordinate alone leaves all 24 permutations tied. Likewise, a box expanding into a line has two ships tied in each lane. We need a deliberate tie policy. A stable ID alone would recreate arbitrary assignments. Round-trip identity is a useful test for symmetric examples. A line loses information about previous rows, so universal reversibility requires history and cannot be assumed.

### Mid-maneuver replacement

1. On a replacement order, capture current centres, velocities, headings, hull characteristics and prior roles once. On append, use the preceding planned endpoint and its actual geometry. Never use today's scattered positions to plan a future waypoint behind another queued order.
2. Assess station error in the group's current frame after removing common translation. Measure longitudinal and lateral error in local spacing units and count order inversions. A ship lagging along its correct lane can still have a trustworthy lateral role. Avoid a single fleet-wide confidence cutoff. Calibrate thresholds from replays.
3. For a formed group preserve roles on normal rotations. For a real shape change or an unformed selection, establish the new ordering once per maneuver choice. For the blob reversal, project onto the target transverse axis once, use short predicted turns only for genuinely close ties, then lock. Avoid angle-by-angle resorting. An initial drag can begin at an arbitrary angle, so establish the reference from the current fleet axis with a discrete reversal or quarter-turn choice and hysteresis. For an incoherent selection use the first meaningful drag direction, with a visible, deliberate sector change if needed. Compare this policy with exact target sorting at release in telemetry only. Never silently change the displayed assignment at release.
4. For a fixed destination compare the two feasible turn sides at 180°. Favor a shared side when safe. If the turns would conflict, stagger the affected rows or delay a merge. Never force a player to complete the old order first.
5. Check predicted simultaneous hull separation, not just intersections of drawn paths. Prefer a safe timing change to swapping stations. Permit the existing minor-overlap escape when necessary for progress. Preserve the shoreline pivot rule, center travel, boundaries, and actual loading/unloading exceptions.

## Unreal code proposal

Current canonical sources inspected on 15 December. In **SeaFormationPreview.cpp** lines 33–78, frontage changes but the normal continuing path copies Reference or reverses it before generating offsets. **SeaFormationPolicy.cpp** uses different traversal orders for line ahead and other grids, and balances incomplete groups. The same numeric index can refer to a different side. **SeaFormationPreview.cpp** lines 120–122 already store the ordered membership per placement. Reuse that.

1. **Instrument first.** In SeaFormationOrdersTests.cpp create identity-labeled fixtures and record start state, ghost station, committed station, waypoint station and physical trajectory per ship. Preserve a control from the unchanged build. Verify the four-destroyer recording against simulated IDs. Displayed numbers alone are insufficient.
2. **Add a pure C++ helper in the existing formation policy.** Take a frozen source snapshot, actual source and destination slot coordinates, turn intent and stable member IDs. Return a permutation and optional merge precedence. Keep preview-only state in FSeaDebugFormationPlan. No new gameplay owner, replicated component, tick system or navigation service is needed. The group already owns the route and stations.
3. **Use the helper in SeaBuildDebugFormationPlan before SeaFormationLayout.** Derive rows and columns from actual offsets. Keep the original reference immutable across width changes. Cache by selection revision, source placement, target topology and discrete maneuver. Reuse the exact permutation on commit subject to existing validation. Check menu SetFormation and SeaForwardFormation separately for a second assignment. Temporary transit compression must not replace saved destination ownership.
4. **First implementation scope.** Equal ships, one line ↔ rectangular grid, ordinary turns and deliberate reversals. For line → box, partition sorted ships into contiguous destination lanes with capacities taken from the target cells. Within a lane prefer aligned ships forward, then inward folds behind. For box → line, expand each side from front to back with front ships nearest the centre. Handle column cases by ordering along the other axis with explicit merge ties. For uneven shapes and general grid ↔ grid, compare lane-first and row-first candidates using actual cells. Keep existing behavior for unsupported shapes until fixtures pass. Never assume every row is full.
5. **Then execution.** In SeaFormationNavigation.cpp reuse existing speed coordination and predictive relevance grid. Compare role violations and avoidable crossings before delay or distance. Estimate time to clear each shared lane using current braking and turn limits. Release a following merge as soon as safe. Bound waiting, detect lack of progress and replan timing while preserving assignments. Clear pending transitions on replacement. Add persistent timing state only if it cannot be reconstructed on restore.

Proposed flow, illustrative only

    source = Append ? PreviousPlacement : FrozenPhysicalAndRoleSnapshot
    intent = ResolveManeuver(source, targetGeometry, reversalState)
    order  = ReuseOrBuildAssignment(source, targetGeometry, intent)
    slots  = SeaFormationLayout(shape, order, frontage, ...)
    plan   = ValidateExistingRouteAndSlots(order, slots)
    on acceptance store placement and execute with coordinated speed

### Multiplayer and cost

SeaCoopBridge.cpp around 1023 rebuilds placement on the authority with a reversal hint. Guest reconstruction around 1424 uses queued ranks and axis. Two machines can disagree on a physical sort because the ships moved between preview and receipt. Determinism alone cannot fix different inputs. The reconstructed queued placement sets axis and members but omits shape and frontage. Supply those when required and check membership revision. Test a shared, versioned snapshot or a server-confirmed assignment associated with the preview when physical ordering is needed. Never trust arbitrary client ranks. Preserve immediate replacement, including under delay. Do not ship a guest preview that silently commits different identities.

Single-axis matching costs O(n log n) time and O(n) temporary storage per new assignment. No new world queries are necessary for sorting. This is not a budget for the whole maneuver. Count candidate comparisons, grid queries, worst-case dense pairs, planning time, simulation time and bytes per order separately. Keep planning out of the per-frame drag path when the topology is unchanged. Reuse existing placement storage and verify new-save restoration before claiming no serialization changes.

## Evidence required for integration

| Gate | Verification |
|---|---|
| Identity | Four equal ships, then 5, 6, 7, 8, 12 and 24, plus mixed lengths. Test both turn sides, 0°, 90°, 180°, reversal boundaries, uneven rows and repeated width changes. No unexpected ownership changes or duplicate stations. |
| Physical movement | Compare against original four-ship detour. Record worst ship, time to final arrival, detour, minimum hull gap, simultaneous conflicts, braking reversals and stalled time. Require physical arrival for every ship. No avoidable crossing in symmetric open water. |
| Interrupted movement | Replace at early, middle and late stages, including one straggler and contradictory headings. Test a queued order separately, then remove a member. No stale merge wait or lockout. |
| Shoreline and traffic | Restore both Dawn Reef destroyer checkpoints. Repeat individual and group departures with physical arrival proof. Run Midnight Lagoon, congestion, escort and randomized regressions. |
| Authority and performance | Compare guest ghost, server commit and client results under latency, pause/rate, save/load, late join and reconnect. Measure baseline and candidate at matching fleet sizes and seeds, including dense traffic. Preserve Full/Demo policy and require applicable authenticated co-op checks before promotion. |

**Decision requested for the next slice:** authorize an isolated baseline and equal-destroyer prototype first. Prove the maneuver selection and physical result before expanding to general grids, guest transport changes or new UI. Producer retains integration and release scheduling.

