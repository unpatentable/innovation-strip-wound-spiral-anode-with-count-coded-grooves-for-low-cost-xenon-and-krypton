# Strip-Wound Spiral Anode with Count-Coded Grooves for Low-Cost Xenon and Krypton Hall Thrusters

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Space & Aerospace](https://unpatentable.org/innovation/?domain=space-aerospace)
**Subdomain:** [Propulsion Systems](https://unpatentable.org/innovation/?domain=space-aerospace&subdomain=propulsion-systems)

---

### Why We Invented This Technology
Docket: open problem #12279 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
A Hall thruster's anode must spread propellant evenly around an annular channel. Conventional distributors do this with drilled orifices, baffles and welded plenums. Here, one thin metal strip carrying thousands of identical etched micro-grooves is wound into a flat Archimedean spiral ring that serves as both anode and gas distributor. The spiral law converts position along the strip into radius and azimuth, so a one-dimensional groove pattern sets a two-dimensional flow map. Because each turn is slightly longer than the last, periodic tooling errors fall out of step between turns and largely cancel, while deliberate patterns add. The part supports a 3–7 kW magnetically shielded thruster designed for 1,750 s on xenon, 2,050 s on krypton, 15 MN·s and under US$500,000.

## Background & Prior Work
Hall thrusters in this class are established; low-cost repeatability on two propellants is the difficulty. [US 10,919,649](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10919649) evens flow with stacked baffles and choke rings, and cites ±5% of mean flow as a typical acceptance benchmark. [US 10,273,944](https://patents.google.com/patent/US10273944B1/en) uses plenums and choking, and porous-metal distributors are also known. [US 12,504,006](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12504006) targets inexpensive distributor fabrication.

Coiled strips exist elsewhere, in a [1930s air diffuser](https://patents.google.com/patent/US1926778) and a [mould-venting restrictor](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7179072). Coiling a strip is therefore not claimed as new. The differences here are identical grooves whose spacing alone encodes the flow map, and a design rule that uses the spiral's growing circumference to reject manufacturing errors.

## Competitive Landscape & Strategic Edge
Busek, Aerojet Rocketdyne (now part of L3Harris), Safran and Fakel have all built kilowatt-class Hall thrusters. Published distributor designs generally pursue uniformity through tighter orifices, more baffles or more plenum volume, each adding parts, welds and inspection. The blind spot is treating distributor error as something to eliminate hole by hole. This design tolerates poor individual grooves and relies on large numbers and the geometry of winding. Irrigation engineers already work this way: they place many identical drip emitters, vary their spacing to a prescription map, and audit the result with catch cans. The strategic edge is one etched part, one winding operation and one inexpensive acceptance test shared by both propellants.

## Core Concept
**Thruster baseline.** The channel has a 130 mm mean diameter and 20 mm width (82 cm² area), with a magnetically shielded field, boron nitride walls, replaceable graphite pole covers and a centre-mounted LaB₆ cathode. These features are conventional. The estimated operating points are:

| Quantity | Xenon | Krypton |
|---|---|---|
| Discharge | 5 kW, 350 V, 14.3 A | 3 kW, 400 V, 7.5 A |
| Total flow | 18.7 mg/s | 7.0 mg/s |
| Thrust | 0.32 N | 0.14 N |
| Specific impulse | 1,750 s | 2,050 s |
| Total impulse / time | 15 MN·s / 13,000 h | 7 MN·s / 13,900 h |

The magnetic circuit and power leads are sized for 7 kW at 400 V on xenon, subject to thermal testing. The channel is kept narrow for krypton: at 3 kW its anode flow per unit area, about 0.0095 mol/s·m², is estimated to match that of a 100 mm xenon thruster at 1.35 kW.

**Wound pack.** The strip is non-magnetic 316L or Alloy 625, 0.20 mm thick (t), 4.0 mm wide and about 33 m long. It is wound edge-on from radius r₀ = 57 mm to 73 mm in N = 80 turns, giving r = r₀ + tθ/2π. One face carries half-etched grooves 75 µm deep and 0.5 mm wide, slanted 66° from the thruster axis, so each groove is 9.8 mm long. The next turn closes each groove into a duct. About 14,300 grooves at a mean spacing of 2.3 mm carry gas from an 8 mm deep rear plenum to the channel. The slant lengthens the flow path and launches gas mostly sideways, slowing its first axial transit. Wall collisions soon erase this swirl, so no large ionization gain is claimed.

**Flow sizing.** Flow per groove, in pressure-volume units, is

Q = G·w·h²·v₀·p₀/(2L), with v₀ = √(2RT/M)

Here w, h and L are groove width, depth and length, p₀ is plenum pressure and G is the transitional-flow coefficient (about 1.6–1.7, reduced 10% for side walls). At 800 K, plenum pressure is about 0.9 kPa for xenon at 5 kW and 0.45 kPa for krypton at 3 kW. The estimated pressure drop from the single feed tube around the plenum is below 2% in both cases. A 2 µm gap between turns leaks negligibly, because flow scales roughly with depth squared.

**Encoding by count.** Arc length along the strip is s = r₀θ + tθ²/4π, which inverts to

θ(s) = (2π/t)·[√(r₀² + ts/π) − r₀]

The local groove density is n(s) = n₀·f(r(s), θ(s)), where f is the desired flow map. Every groove has the same geometry, temperature and inlet pressure. Changing gas or throttle therefore scales all grooves together and preserves the relative map. Maps encoded by varying hole size lack this property, because different sizes respond differently to flow regime. The primary embodiment uses f = 1 + b·[(r − 65 mm)/8 mm]², with b between 0 and −0.2. This is azimuthally uniform, needs no angular registration, and allows modest centre-weighting to be tested.

**Spiral error rejection.** Two kinds of error matter:

- *Random error.* A 10° sector contains about 400 grooves. If independent 10% depth errors cause about 24% flow error per groove, the sector error is about 24%/√400 = 1.2%.
- *Periodic error.* An etch-tool or roller error of period P becomes an azimuthal flow error only where successive turns align it. Each turn is 2πt = 1.26 mm longer than the previous one, so alignment is brief. By stationary phase, the surviving fraction is about (1/N)·√(P/2πt), or 0.23 in the worst case, P = 0.41 m.

The design rule is that **no turn circumference (0.358–0.459 m) may be an integer multiple of the fundamental tool period.** A period of 0.55–0.70 m satisfies this and lowers the surviving fraction to about 0.02. A 10% tooling ripple then leaves about 0.2% azimuthal error. Slow thickness or etch drift appears mainly as a radial trend, which b can offset. The winding thus acts like a matched filter: patterns written to the spiral law add, and others wash out.

**Manufacturing steps.**
1. Weigh a measured length of strip to find its mean thickness.
2. Generate the groove positions and photo-etch the strip reel-to-reel using a compliant tool period.
3. Wind under constant tension on an annular mandrel, with ungrooved lead-in and lead-out turns.
4. Tack-weld the tail, then vacuum-bond at about 1,050 °C inside a molybdenum hoop with a calculated cold clearance. The steel expands into the hoop and compresses the pack.
5. Laser-weld the inner and outer rims to the anode cup.
6. Perform the catch-can audit: press a 36-sector collector onto the face, flow nitrogen, and read each sector through one shared meter. Accept if every sector is within ±4% of the mean and the lowest-quarter average is at least 0.975 of the mean.

**Optional embodiment.** Adding a₁cos(θ − θₐ) to f, with a₁ ≤ 0.03, shifts the flow centroid by a₁R/2, up to about 1 mm for mean radius R = 65 mm. This could correct a measured thrust offset. It requires strip thickness known to about 0.2%, because a 2% error would rotate the outer turns' pattern by roughly 60°. Deliberate asymmetry may also increase electron leakage and reduce efficiency, so it is not part of the baseline.

## Physics & Logical Feasibility
The performance figures obey momentum and energy balance. Xenon ions accelerated through 350 V reach an ideal 22.7 km/s. Assumed losses for ionization, voltage, divergence and cathode flow, plus a small multiply-charged-ion credit, leave about 1,750 s at 55% discharge efficiency. Krypton at 400 V has an ideal 30.3 km/s. With 80% ionization it yields about 2,050 s at 47%.

The life targets imply about 870 kg of xenon or 350 kg of krypton. The anode does not create that life; magnetic shielding and pole-cover thickness do. A 6 mm cover allowed to lose half its thickness tolerates an average of 0.23 mm per 1,000 h over 13,000 h. Critical assumptions are an 800 K anode, independent groove errors and a thermally acceptable 7 kW point. Each needs measurement.

## Implementation Readiness & Key Constraints
Photo-etching, strip winding, vacuum bonding and laser welding are mature, but this combination is untested. The US$10,000 ceiling covers the enabling article and Phase 1 concept data, **not a flight-class thruster or its life test**. The estimated budget is: etched strip $3,500; winding fixture $1,500; furnace and welding $1,500; catch-can rig $1,500; coupons $1,000; contingency $800. The total is $9,800, subject to supplier quotes.

The sequence is a short grooved coupon, a full pack, a nitrogen audit, thermal cycling and a repeat audit. A successful pack would then replace the anode in an existing partner thruster for xenon and krypton firing. Prize or partner funding would support the complete prototype and testing at NASA Glenn's VF-12. The main dependencies are partner vacuum-chamber access, long-strip etching capacity and a qualified cathode supplier.

## Utility & Purpose
Satellite builders need electric propulsion that is affordable, consistent and usable with whichever propellant suits the mission budget. Variation between thrusters adds acceptance testing, calibration and operating margin. A distributor audited on a bench before assembly catches flow faults before costly vacuum firing. Keeping the same relative flow map on xenon and krypton lets one hardware build serve both. Beneficiaries include smaller satellite manufacturers, Earth-observation and communications operators, and science missions. Immediate uses are orbit raising, station-keeping, end-of-life disposal and deep-space cruise. Longer-lived, lighter satellites could lower the cost of connectivity, weather data and disaster monitoring.

## Potential Applications & Impact
The first application is a replacement anode for existing 3–7 kW thrusters, avoiding any change to spacecraft interfaces. Other sizes follow by changing the winding radius, turn count and tool period. Researchers could also write controlled flow patterns into otherwise identical anodes, making studies of propellant uniformity cheaper and more repeatable.

Beyond propulsion, the count-coding and period rule could apply to semiconductor gas showerheads, burner plates, fuel-cell flow fields, chromatography inlets and medical gas diffusers. Each needs uniform or prescribed flow over an annular or circular face. The wider contribution is a manufacturing principle: spiral winding can average out imperfect strip processing while preserving an intended pattern. If validated, it could move some precision-flow parts from tight-tolerance machining to inexpensive continuous strip production, including in regions without advanced machining capacity.

## Market/Adoption Feasibility (If Applicable)
An illustrative recurring budget, based on author estimates rather than quotes, is: anode $6,000; magnetic circuit $40,000; coils $15,000; channel $20,000; cathode $80,000; assembly and harness $60,000; acceptance firing $60,000. That totals $281,000, or about $365,000 with 30% margin, below the $500,000 limit. The anode is a small direct cost, so its larger value would come from less rework and more predictable acceptance. Adoption is eased by unchanged power-processor, feed-system and mounting interfaces. The main barriers are flight heritage, long qualification tests and customers' caution about new anodes. US production can use domestic etching, winding and furnace suppliers.

## Risk & Counterarguments
A critic may argue that baffled anodes already work. That is true; the concept must show lower cost or variation, not merely function. Carbon sputtered from chamber walls could narrow groove exits during ground testing. Slanted grooves hide most of their length, but exit inspection and repeat flow audits remain necessary. Bonding could distort grooves, thermal cycling could loosen turns, and correlated etch errors would weaken statistical averaging. Uniform gas flow cannot correct a poor magnetic field or cathode. Pole-cover erosion could still prevent 15 MN·s. Thruster technical data may fall under US export controls, so legal review should precede publication of detailed hardware files. Satellite use also requires responsible disposal planning.

## Open Questions & Future Research Directions
Priority questions are whether measured error rejection follows the predicted square-root law, and whether nitrogen audits predict xenon and krypton uniformity at operating temperature. Tests should compare packs made with compliant and deliberately non-compliant tool periods. Hot firing should measure efficiency, oscillations, plume symmetry and anode temperature against a conventional anode in the same thruster. Further work should map the best centre-weighting for krypton, the value of slanted injection, and groove clogging under carbon deposition. A short wear test must establish pole-cover margin before a 13,000-hour campaign, which is about 18 months of continuous firing. Later variants could explore variable-pitch winding or iodine-compatible alloys.

## Novelty Threshold Justification
**Medium Novelty.** This is a cross-domain synthesis with a specific new mechanism, not a new thruster class. The closest functional art is the baffled distributor of [US 10,919,649](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10919649); the closest structural art is the coiled strip of [US 7,179,072](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7179072). The searches surfaced neither (1) a Hall anode wound from grooved strip whose identical-groove spacing encodes a radius-azimuth flow map, nor (2) a tool-period rule using Archimedean circumference growth to suppress azimuthal error. Results were reviewed as search excerpts, not full texts. [US 12,504,006](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12504006) especially needs full claim review before relying on this conclusion.

## References & Prior Art Checks
- [Low-power Hall thruster, US 10,919,649](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/10919649)
- [Propellant distributor, US 10,273,944](https://patents.google.com/patent/US10273944B1/en)
- [Gas distributor for electric propulsion, US 12,504,006](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/12504006)
- [Gas venting needle, US 7,179,072](https://image-ppubs.uspto.gov/dirsearch-public/print/downloadPdf/7179072)
- [Air and gas distributing device, US 1,926,778](https://patents.google.com/patent/US1926778)
- [Segmented-anode thrust vectoring](https://link.springer.com/article/10.1007/s44205-026-00239-0)

**Prior art searched:**
1. "Hall effect thruster anode gas distributor spiral wound strip foil channels azimuthal flow uniformity patent" — used US 10,919,649 and US 10,273,944.
2. "spirally wound strip with etched grooves laminar flow element gas flow restrictor wound foil annular uniform gas distributor patent" — used US 7,179,072 and US 1,926,778.
3. "wound ribbon spiral flow distributor pattern varied along strip length to set radial and azimuthal flow distribution, Hall thruster azimuthally inhomogeneous propellant supply" — used US 12,504,006 and the segmented-anode article.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/strip-wound-spiral-anode-with-count-coded-grooves-for-low-cost-xenon-and-krypton-hall-thrusters)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-strip-wound-spiral-anode-with-count-coded-grooves-for-low-cost-xenon-and-krypton-hall-thrusters)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-strip-wound-spiral-anode-with-count-coded-grooves-for-low-cost-xenon-and-krypton-hall-thrusters)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Strip-Wound-Spiral-Anode-with-Count-Coded-Grooves-for-Low-Cost-Xenon-and-Krypton-Hall-Thrusters.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Strip-Wound-Spiral-Anode-with-Count-Coded-Grooves-for-Low-Cost-Xenon-a.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Strip-Wound-Spiral-Anode-with-Count-Coded-Grooves-for-Low-Cost-Xenon.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/dxm61SB_wqaCyAlg8WR_KNZ1WWyG_jEmpH2I9uQvsFg)
- [View Implementation Guide on Arweave](https://arweave.net/YdAwM1FB0Y5NUoQ9FAjp2x1BgfN_3ZIQMdojb2VXVbk)

**Suggested Citation:**
> Unpatentable.org (2026). *Strip-Wound Spiral Anode with Count-Coded Grooves for Low-Cost Xenon and Krypton Hall Thrusters.* Defensive Publication Series.
> https://unpatentable.org/innovation/strip-wound-spiral-anode-with-count-coded-grooves-for-low-cost-xenon-and-krypton-hall-thrusters

---

```json
{
  "domain": "Space & Aerospace",
  "subdomain": "Propulsion Systems",
  "published": "2026-12-24",
  "arweave_main_tx": "dxm61SB_wqaCyAlg8WR_KNZ1WWyG_jEmpH2I9uQvsFg",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "YdAwM1FB0Y5NUoQ9FAjp2x1BgfN_3ZIQMdojb2VXVbk",
  "value_unlocked": "$0.18B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
