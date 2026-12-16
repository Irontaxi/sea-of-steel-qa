# Formation movement research references

Sea of Steel · Q404-A · 15 December 2026

[Research report and Unreal proposal](Research-and-Proposal.md)

## Naval practice

1. [Multinational Maritime Tactical Signal and Maneuvering Book, MTP 1(D), Volume II](https://nato-radio-scanner.ru/images/pdf/MTP_2.pdf) (public copy, third-party mirror). See article 134 for limitations on course changes, [137–139 for forming by sequence or current position](https://nato-radio-scanner.ru/images/pdf/MTP_2.pdf#page=54), 143 for following a column leader, 146 and 148 for wheels involving a pivot or several lines, and 601 and 700 for the distinction between a shared turn and a wheel. Use article numbers if the viewer counts cover pages differently. The guide is a positional reference. The manual allows several ways of assigning a sequence.
2. [The Yankee Mining Squadron](https://www.gutenberg.org/files/74827/74827-h/74827-h.htm), Project Gutenberg edition, around printed page 59. The account describes a combined maneuver with concurrent turns within individual divisions, followed by a change from column to a broad front. This is a historical example of sequencing, not a specification for the game.

## Geometry, assignment and path planning

3. Shiyu Zhao, [Affine Formation Maneuver Control of Multi-Agent Systems](https://eprints.whiterose.ac.uk/127409/1/affine.pdf). Describes changing a formation through a shared affine map. The report derives the specific consequence for a straight rank becoming a box.
4. Carnegie Mellon University, [Statistical OT, Lecture 3, One-Dimensional Transport and Convex Analysis Background](https://stat.cmu.edu/~siva/teaching/738/lec3.pdf). Mathematical background for matching ordered projections. The report provides the finite squared-cost argument for fixed destination slots.
5. Patrick MacAlpine, Eric Price and Peter Stone, [SCRAM, Scalable Collision-Avoiding Role Assignment with Minimal-Makespan for Formational Positioning](https://ojs.aaai.org/index.php/AAAI/article/download/9424/9283), AAAI 2015. Motivates measuring the last ship's arrival. The point-agent model does not establish hull safety.
6. M. Turpin, N. Michael and V. Kumar, [Computationally Efficient Trajectory Planning and Task Assignment for Large Teams of Unlabeled Robots](https://publications.ri.cmu.edu/computationally-efficient-trajectory-planning-and-task-assignment-for-large-teams-of-unlabeled-robots), ICRA 2013. Connects assignment with motion priorities. Our ships have persistent identities and roles.
7. Qing-yang Chen and colleagues, [Path planning for UAVs formation reconfiguration based on Dubins trajectory](https://doi.org/10.1007/s11771-018-3944-z), Journal of Central South University 25, 2664–2676 (2018). An example of planning with turn constraints. Our ships can also pivot in place and reverse.

The proposed station permutations, maneuver selection, tie handling and Unreal integration are engineering recommendations. None of these sources validates the proposed game behavior. Original publications remain with their respective publishers and are linked here for review.
