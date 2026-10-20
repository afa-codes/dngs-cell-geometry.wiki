English text.

**DGGS-4N Delphi consultation · Round 01 · Geometry panel**

## Introduction

You have been invited to join the geometry panel of a Delphi consultation on the cell shape of discrete national grids (DGGS-4N). A discrete national grid divides the territory into hierarchical cells identified by codes, and serves as a common basis for statistics, cadastre, remote sensing, addressing and the integration of public data.

The consultation has two panels. This one, with a mathematical and computational profile, assesses **the degree to which each cell shape (square, triangular and hexagonal) satisfies each property**. The other panel, made up of users of GIS, statistics and related fields, assesses how much each property matters to each application. The two assessments are combined afterwards.

Answers are individual and remain anonymous while the consultation is open. At the end of each round, you receive the median and dispersion of the panel's answers, together with the anonymised justifications, and may revise your own. Well-founded disagreements are as valuable as agreements.

Estimated time: 20 to 30 minutes.

**Deadline:** ____ / ____ / ______

**Coordination contact:** ________________________

## Part 1A — Profile and consent

While the consultation is open, your answers are identified only by a pseudonymous code (R001, R002, …) assigned by the coordination, and no name is disclosed, not even to the other panellists. The mapping between codes and people is kept outside the public repository, in accordance with the Brazilian General Data Protection Law (LGPD, Law 13.709/2018). Those who answer both questionnaires keep the same code. After closure, disclosure follows the level you choose in question 1A6.

**1A1. Main field of work** (tick one)

- [ ] Mathematics (geometry, topology, combinatorics)
- [ ] Computational geometry or spatial data structures
- [ ] Geodesy or mathematical cartography (projections, reference systems)
- [ ] Interval analysis or numerical methods
- [ ] Computer science (indexing, databases, space-filling curves)
- [ ] Other: ________________________

**1A2. Type of institution:** [ ] university or research institute · [ ] public agency · [ ] company · [ ] international organisation · [ ] other

**1A3. Years of experience in the field:** [ ] less than 5 · [ ] 5 to 10 · [ ] 11 to 20 · [ ] more than 20

**1A4. Familiarity with discrete grids** (tick all that apply): [ ] ISO 19170 or OGC API DGGS · [ ] H3, ISEA or other hexagonal grids · [ ] S2, quadtrees or tiles · [ ] triangular grids (QTM, HTM etc.) · [ ] Morton or Hilbert curves · [ ] none

**1A5. Conflict of interest.** Do you have, currently or in the last three years, any link with a company or institution that supplies solutions based on geocode systems and/or grid systems? Consider employment, partnership or ownership, consultancy, funding or participation in development.

- [ ] No
- [ ] Yes. Describe the nature of the link and the solution involved: ________________________

This declaration is mandatory. It is published in aggregate by field of work for anonymous participants and individually for the others.

**1A6. Disclosure level after the consultation closes** (tick one)

- [ ] **Anonymous.** Only my field of work is disclosed.
- [ ] **Named.** My name and institution appear in the public list of the panel, but my answers are not attributed to me.
- [ ] **Public.** My name, institution, answers and justifications are published individually.

You may change the chosen level until the consultation closes. Once published, names and answers become part of the permanent record of the standard and cannot be withdrawn. Breakdowns of results by field of work or by item are published only when they include at least three anonymous respondents, so that their answers cannot be deduced by subtraction.

Name and institution (only for the named and public levels): ________________________

**1A7. Consent**

- [ ] I have read and agree to take part. I authorise the use of my answers and justifications in the reports of the consultation, according to the disclosure level chosen above.

## Part 1B — The cell shapes assessed

| Shape | Hierarchy considered |
|---|---|
| **Square** | Binary refinement: the square splits into two 1:2 rectangles, and each rectangle into two squares. Equivalent to a quadtree every two levels. |
| **Triangular** | Aperture-4 refinement: each triangle splits into four triangles, with alternating orientations. |
| **Hexagonal** | Aperture 3, 4 or 7 hierarchies, as in H3 and ISEA3H, in which the child hexagons cover the parent only approximately. |

Consider the grid defined on an equal-area planar projection, with national extent.

## Part 1C — Grades on the judgment properties

Give each shape a grade from **0** (not satisfied) to **1** (fully satisfied), in steps of 0.1. Leave blank anything outside your competence. Justifications are very useful, especially for extreme grades.

| Code | Property | Operational definition |
|---|---|---|
| P1b | Usable approximate hierarchy | There is a queryable parent-child relation between levels, with compact and uncompact operations, even if the edges do not coincide exactly. |
| P2 | Raster alignment | Cells coincide with image pixels and tiles without resampling. |
| P3 | Prefix geocode | Truncating a cell identifier yields exactly the identifier of the parent cell, and a space-filling curve preserves proximity. |
| P4 | Uniform neighbourhood | All neighbouring cells are at the same distance and share an edge. |
| P8 | Compatibility with the cartographic legacy | Cells fit with map sheets, web service tiles and existing statistical grids. |

**1C1.**

| Property | Square | Triangular | Hexagonal | Justification |
|---|---|---|---|---|
| P1b Usable approximate hierarchy | | | | |
| P2 Raster alignment | | | | |
| P3 Prefix geocode | | | | |
| P4 Uniform neighbourhood | | | | |
| P8 Compatibility with the cartographic legacy | | | | |

## Part 1D — Objective properties

The grades below follow from geometric proof or calculation and are therefore not put to a vote. They may, however, be revised in the light of evidence. If you disagree with any of them, record the objection with the proof, counterexample or reference that supports it.

| Code | Property | Square | Triangular | Hexagonal | Basis |
|---|---|---|---|---|---|
| P1a | Exact nesting between levels | 1 | 1 | 0 | No aperture partitions a hexagon exactly into smaller hexagons. |
| P5 | Congruent orientation | 1 | 0.5 | 1 | Triangles alternate orientation; squares and hexagons are congruent under translation. |
| P6 | Compactness (IPQ normalised to the hexagon) | 0.87 | 0.67 | 1 | IPQ = 4πA/P²: hexagon 0.907, square 0.785, triangle 0.605. |
| P7 | Interval subpaving | 1 | 0.4 | 0.2 | Interval arithmetic operates natively on boxes, that is, Cartesian products of intervals. |

**1D1. Objections, with evidence:**

> 

## Part 1E — Definitions and new properties

**1E1. Is any definition in parts 1C or 1D ambiguous, imprecise, or does it conflate two distinct properties?** Propose the wording you consider correct.

> 

**1E2. Which relevant geometric or computational properties are missing?** For each, give its name, an operational definition, whether it is objective or a matter of judgment, and the grade you would give each shape. **Properties that favour hexagonal or triangular cells are explicitly welcome.**

> 

**1E3. Other comments, including on possible biases in the design of this consultation:**

> 

*Thank you for taking part. You will receive the anonymised summary of this round and the questionnaire for round 02.*