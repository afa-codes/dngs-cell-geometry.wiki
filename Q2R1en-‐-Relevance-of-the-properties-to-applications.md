English text.

**DGGS-4N Delphi consultation · Round 01 · Applications panel**

## Introduction

You have been invited to join the applications panel of a Delphi consultation on discrete national grids (DGGS-4N). A discrete national grid divides the territory into hierarchical cells identified by codes. It can serve as a common basis for official statistics, cadastre, remote sensing, addressing, health, logistics and data integration among public agencies.

In this questionnaire, we ask you to judge **how much each property of a grid matters to each application**. You do not need to know which cell shape satisfies each property: that assessment is the task of another panel, with a mathematical profile. What is asked here is what each application requires in practice.

Answers are individual and remain anonymous while the consultation is open. At the end of each round, you receive the median and dispersion of the panel's answers, together with the anonymised justifications, and may revise your own. Well-founded disagreements are as valuable as agreements.

Estimated time: 30 to 45 minutes. You may skip the applications you are not familiar with.

**Deadline:** ____ / ____ / ______

**Coordination contact:** ________________________

## Part 2A — Profile and consent

While the consultation is open, your answers are identified only by a pseudonymous code (R001, R002, …) assigned by the coordination, and no name is disclosed, not even to the other panellists. The mapping between codes and people is kept outside the public repository, in accordance with the Brazilian General Data Protection Law (LGPD, Law 13.709/2018). Those who answer both questionnaires keep the same code. After closure, disclosure follows the level you choose in question 2A6.

**2A1. Main user group** (tick one)

- [ ] Official statistics
- [ ] Cadastre and land registry
- [ ] Remote sensing and environmental monitoring
- [ ] Addressing, postal services and logistics
- [ ] Health surveillance and emergency services
- [ ] Academia (GIS, cartography, spatial data infrastructure)
- [ ] Other: ________________________

**2A2. Type of institution:** [ ] national public agency · [ ] state or provincial · [ ] municipal · [ ] university or research institute · [ ] company · [ ] civil society organisation · [ ] international organisation · [ ] other

**2A3. Years of experience in the field:** [ ] less than 5 · [ ] 5 to 10 · [ ] 11 to 20 · [ ] more than 20

**2A4. Have you worked with discrete grids?** (tick all that apply): [ ] statistical grids (IBGE, INSPIRE etc.) · [ ] H3 or other hexagonal grids · [ ] S2, quadtrees or tiles · [ ] geocodes (Geohash, Plus Codes, DIGIPIN etc.) · [ ] no

**2A5. Conflict of interest.** Do you have, currently or in the last three years, any link with a company or institution that supplies solutions based on geocode systems and/or grid systems? Consider employment, partnership or ownership, consultancy, funding or participation in development.

- [ ] No
- [ ] Yes. Describe the nature of the link and the solution involved: ________________________

This declaration is mandatory. It is published in aggregate by group for anonymous participants and individually for the others.

**2A6. Disclosure level after the consultation closes** (tick one)

- [ ] **Anonymous.** Only my group is disclosed.
- [ ] **Named.** My name and institution appear in the public list of the panel, but my answers are not attributed to me.
- [ ] **Public.** My name, institution, answers and justifications are published individually.

You may change the chosen level until the consultation closes. Once published, names and answers become part of the permanent record of the standard and cannot be withdrawn. Breakdowns of results by group or by item are published only when they include at least three anonymous respondents, so that their answers cannot be deduced by subtraction.

Name and institution (only for the named and public levels): ________________________

**2A7. Consent**

- [ ] I have read and agree to take part. I authorise the use of my answers and justifications in the reports of the consultation, according to the disclosure level chosen above.

## Part 2B — Definitions

### Relevance scale

| Grade | Meaning |
|---|---|
| **0** | Irrelevant: the application works equally well without this property. |
| **1** | Desirable: it helps, but its absence can be worked around without significant cost. |
| **2** | Important: its absence imposes significant cost, rework or loss of quality. |
| **3** | Essential: without it, the application is compromised or requires another solution. |

### Properties

| Code | Property | What it means |
|---|---|---|
| P1a | Exact nesting | Each cell of a level is exactly the union of its child cells, with no gaps or overlaps. |
| P1b | Usable approximate hierarchy | There is a queryable parent-child relation between levels, even if the edges do not coincide exactly. |
| P2 | Raster alignment | Cells coincide with image pixels and tiles without the need for resampling. |
| P3 | Prefix geocode | Truncating a cell code yields exactly the code of the parent cell; nearby codes tend to indicate nearby places. |
| P4 | Uniform neighbourhood | All neighbouring cells are at the same distance and share an edge. |
| P5 | Congruent orientation | All cells are identical to one another by simple translation, with no alternating orientation. |
| P6 | Compactness | The cell is close to a circle, that is, it has little perimeter relative to its area. |
| P7 | Interval subpaving | Cells are Cartesian products of coordinate intervals, which allows interval arithmetic and a guaranteed inner cover of a polygon. |
| P8 | Compatibility with the cartographic legacy | Cells fit with map sheets, web service tiles and existing statistical grids. |

## Part 2C — Relevance of the properties per application

For each application, first state your familiarity with it. **If your familiarity is low, skip to the next application.** Otherwise, give each property a grade from 0 to 3. Comments are optional, but very useful for grades 0 and 3 and whenever you disagree with the description of the application.

### A01 · Official statistics and disclosure control

Gridded dissemination of data, with adaptive aggregation of cells until the minimum number of units that protects statistical confidentiality is reached.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

### A02 · Inter-census comparability

Cells fixed in time, which allow successive censuses to be compared regardless of changes in census tracts and municipal boundaries.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

### A03 · Remote sensing

Integration of satellite imagery and derived products (land use, deforestation, vegetation indices) into the national grid.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

### A04 · Environmental and rural land registries

Representation and aggregation of declared polygons, such as those of Brazil's Rural Environmental Registry (CAR), and their combination with environmental data.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

### A05 · Municipal and sectoral indicators

Health, education, social assistance and urban planning indicators that are comparable across municipalities of different sizes and boundaries.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

### A06 · Epidemiological surveillance

Analysis of disease diffusion, cluster detection and modelling of spread between neighbouring areas.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

### A07 · Addressing and postal codes

A hierarchical postal code or geocode, whether new or the reform of an existing system (such as Brazil's CEP), in which the code identifies the delivery region.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

### A08 · Logistics and mobility

Routing, origin-destination flows, accessibility analysis and distribution of freight and passengers.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

### A09 · Emergency services

Location of calls and analysis of the coverage of fire brigades, ambulances, civil defence and police.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

### A10 · Demarcation by inner cover

Representation of a parcel or boundary as three sets of cells: certainly inside, undetermined boundary and certainly outside. The inner core can be registered as undisputed, and the most costly analysis is confined to the boundary fringe.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

### A11 · Cadastral overlap detection

Comparison, at national scale, of the inner covers of distinct parcels. Any intersection indicates an inconsistency in titles or surveys.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

### A12 · Data federation

Use of the cell code as a common key across cadastres, statistics, environmental data and addressing, with each agency keeping its own database and its own confidentiality.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

### A13 · Distributed partitioning

Organisation of storage and institutional responsibility by territorial subdivisions, based on code prefixes.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

### A14 · Risk triage

Rapid screening of areas exposed to disasters, environmental risks or irregularities, to prioritise detailed analyses.

Familiarity: [ ] high · [ ] medium · [ ] low (skip)

| Property | Relevance (0–3) | Comment |
|---|---|---|
| P1a Exact nesting | | |
| P1b Approximate hierarchy | | |
| P2 Raster alignment | | |
| P3 Prefix geocode | | |
| P4 Uniform neighbourhood | | |
| P5 Congruent orientation | | |
| P6 Compactness | | |
| P7 Interval subpaving | | |
| P8 Cartographic legacy | | |

## Part 2D — Requirement of exact nesting

Some applications produce results with legal or accounting effect, or depend on a unique key. In them, a grid without exact nesting (P1a) may be inadmissible, whatever its performance on the other criteria.

For each application, state whether it **requires** exact nesting, that is, whether a merely approximate hierarchy would make it unworkable, and not just worse. Answer only for the applications you are familiar with.

| Application | Required? (yes / no / don't know) | Justification |
|---|---|---|
| A01 Official statistics and disclosure control | | |
| A02 Inter-census comparability | | |
| A03 Remote sensing | | |
| A04 Environmental and rural land registries | | |
| A05 Municipal and sectoral indicators | | |
| A06 Epidemiological surveillance | | |
| A07 Addressing and postal codes | | |
| A08 Logistics and mobility | | |
| A09 Emergency services | | |
| A10 Demarcation by inner cover | | |
| A11 Cadastral overlap detection | | |
| A12 Data federation | | |
| A13 Distributed partitioning | | |
| A14 Risk triage | | |

## Part 2E — Proposals

The assessment is only reliable if it represents the needs of all users well. **Applications in which neighbourhood, distance or the roundness of cells are decisive are explicitly welcome.** Proposals will be submitted to the whole panel in the next round.

**2E1. Missing applications.** For each: name, short description, institutional users and the properties you consider decisive.

> 

**2E2. Needs not covered.** Is any practical requirement of your applications not represented by properties P1a to P8? Describe it in terms of use; the geometry panel will translate it into a property, if appropriate.

> 

**2E3. Is any application in the list poorly defined, duplicated, or should it be split?**

> 

**2E4. Other comments, including on possible biases in the design of this consultation:**

> 

*Thank you for taking part. You will receive the anonymised summary of this round and the questionnaire for round 02.*