# Delayed-Echo Culvert Reflectometry for Sizing Hidden Track Voids Through Open Joints

> **Note:** This README is an ultra-condensed summary of the research reports published by Unpatentable.org. To view the full innovation documentation and explore the complete research, use the links at the bottom of this document.

**Domain:** [Construction & Infrastructure](https://unpatentable.org/innovation/?domain=construction-infrastructure)
**Subdomain:** [Structural Health Systems](https://unpatentable.org/innovation/?domain=construction-infrastructure&subdomain=structural-health-systems)

---

### Why We Invented This Technology
Docket: open problem #12519 from the problem list (no invention yet). Multi sibling 1/3.

### The Innovation
## Abstract
Water that removes soil through a separated culvert joint leaves an opening between the pipe bore and the void. This invention uses that opening as the sensor port. Two hoods close the culvert ends, and a low-frequency sound sweep travels along the air space. Echo arrival time identifies the joint. The extra delay of the echo, caused by air resonating in the void, gives the void's volume without knowing the gap shape. Passing trains then squeeze the void, and the pressure rise in the closed barrel shows how weak its roof is. Crews get a joint-by-joint triage rating from outside the track, without entering the pipe or stopping traffic.

## Background & Prior Work
The NTSB attributed the Bordulac derailment to a void at separated culvert segments that inspection had missed. It [recommended interior inspection](https://www.ntsb.gov/investigations/AccidentReports/Reports/RIR2607.pdf) on foot, by camera or by remote vehicle. Cameras can show a gap but not the volume behind it. The closest patent found, [US6386037B1](https://patents.google.com/patent/US6386037B1/en), compares acoustic resonance against a reference band for the pipe. This design instead sends sound through the joint and solves for void volume without a healthy-pipe reference.

**Incumbent and margin:** against interior visual inspection, this design measures a hidden void's volume, which the incumbent cannot do, at about one-twentieth of an illustrative collapse-scale void.

**Basis:** camera, no volume reading behind the wall (line-of-sight limit); this design, 50 L estimated floor; illustrative dangerous void, 1,000 L; 1,000 ÷ 50 = 20.

## Competitive Landscape & Strategic Edge
Camera crawlers inspect surfaces. Track-mounted ground-penetrating radar must see through ballast, wet soil and cover. Pipe-penetrating radar and [backscatter-type tools](https://www.sciencedirect.com/science/article/abs/pii/S0886779822000803) work locally and must be moved along the wall. Acoustic sewer tools (recalled: SL-RAT and University of Sheffield reflectometry) mainly target blockages and bore condition. The shared blind spot is treating an open joint only as a defect to be seen. It is also an acoustic neck leading to the cavity that threatens the track. One setup at the pipe ends can therefore interrogate every air-connected joint, and railways can add it to culvert visits they already make.

## Core Concept
**Inverted assumptions.** Conventional methods look through soil for a void and treat trains as interference. Here the void is reached through the defect that created it, the culvert is the instrument, and the train is the test load. The primary range is circular or near-circular culverts 0.45–1.8 m in diameter and up to 40 m long, with at least 20% air headspace.

**Apparatus.** Each end receives a flanged hood of 12 mm plywood or composite with a closed-cell foam gasket. The hood extends 0.3 m beyond the pipe rim, so erosion paths emerging beside the pipe at the headwall also fall inside the enclosure. A weighted rubber skirt hangs 50–100 mm into any flowing water, sealing the air while letting water pass. Each hood carries a sealed 380 mm (15-inch) loudspeaker and three infrasound-capable microphones on a boom, at 0, 0.5 and 1.5 m. An outside reference microphone and a headwall geophone record wind and train arrival. Channels are sampled synchronously at 4 kHz, and microphone positions are swapped once to cancel phase mismatch.

**Echo measurement.** Each speaker in turn plays logarithmic sweeps from 8 to 220 Hz, repeated for 60–120 s at about 10 Pa. The upper limit stays below the first cross-mode, f = 1.84c/(πD), which is 223 Hz for a 0.9 m pipe. The microphones separate outgoing and returning waves, giving reflection from both ends and transmission between them. End-to-end arrival time measures sound speed directly, removing temperature error. Resolution is approximately c/(2B), or 0.8 m at full bandwidth, so echoes can be assigned to joints at known segment spacing.

**Why the echo is late.** A joint with a void behaves as a branch with impedance:

Z = R + jωM + 1/(jωC + G)

Here M is the inertia of air in the gap, C = V/(ρc²) is the void's springiness, R is loss, and G is leakage from the void upward into ballast. In a barrel of air area S, its reflection is:

r = −Z₀/(Z₀ + Z), with Z₀ = ρc/(2S)

Consider a 0.9 m pipe with a gap 25 mm wide over a 1 m arc, an effective neck length of 0.15 m and a 1 m³ void. M is 7.2 kg/m⁴ and resonance occurs at 22 Hz. With R estimated at 100 Pa·s/m³, |r| is about 0.76. The echo's added delay is 2M/(Z₀ + R), or 34 ms, so it appears about 5.8 m farther away than the joint. A gap against intact soil lacks this long, low-frequency delay.

**Volume without gap geometry.** Resonance alone cannot give volume because the neck shape is unknown. The method uses two bands. Above resonance, |r| ≈ Z₀/(ωM), so the early echo yields M. Around resonance, the delayed echo yields ω₀. Then:

V = ρc²/(ω₀²M)

With M = 7.2 and ω₀ = 140 rad/s, V = 1.0 m³. Gap width, arc and wall thickness are not needed.

**Inversion procedure.**
1. Enter diameter, length, water depth, segment spacing and cover height H.
2. Measure sound speed and wall attenuation from transmission.
3. Build a transfer-matrix model of barrel sections, with one possible branch at each joint and an adjustable air area between joints.
4. Locate early echoes using 100–220 Hz data. For larger pipes, use the available band below cut-on.
5. Add one branch at a time and fit M, C, R and G jointly to both reflections and the transmission. Stop when the fit no longer improves by a set information criterion.
6. Separate debris from voids. A constriction acts as series inertia and gives a positive-pressure low-frequency reflection. A void acts as a shunt and gives a negative one.
7. Reject data with coherence below 0.9, and report uncertainty for every V.

For voids resonating below 8 Hz, a slow sweep measures total enclosed air. Subtracting the surveyed barrel volume gives the excess. A 2% survey error in a 12.7 m³ barrel is about 0.25 m³, so this mode is reserved for large voids.

**Train-breath measurement.** With the hoods in place, a passing axle depresses the void roof and pushes air into the barrel. Below 5 Hz the closed barrel acts as a pressure gauge:

Δp ≈ ρc²ΔV/(V_barrel + V)

One millimetre of average movement over 1 m² displaces 1 L and produces about 10 Pa in the example. The outside microphone removes wind and train-pressure effects, and the geophone aligns axles. The output is litres displaced per axle. This separates a stiff cavity from one whose roof is moving, a distinction static imaging does not make.

**Submerged joints.** Water in the gap blocks the ordinary echo, so the speakers also sweep 0.2–5 Hz. The water plug becomes the moving mass. For the same gap and a 0.5 m³ air pocket with 0.5 m² of water surface, resonance is near 1.1 Hz if trapped, or 0.3 Hz if vented. This detects and sizes a void but cannot identify the joint, because the wavelength greatly exceeds the pipe length. A positive result triggers temporary drawdown and a repeat echo test. Full pipes must be drawn down before any test.

**Triage output.** Borrowing emergency triage, each culvert receives a tag using equivalent hemispherical span s = (12V/π)^(1/3). Proposed starting thresholds, requiring calibration, are:

- **Red:** s/H ≥ 1, detectable leakage G into ballast, or at least 0.5 L displaced per axle. Stop or restrict traffic under railway rules and expose the void.
- **Amber:** V ≥ 0.05 m³ without a red trigger. Repair on priority and retest.
- **Green:** all checks valid and no trigger.
- **Grey:** blockage, wind, water or poor coherence prevented a valid test. Grey can never be recorded as green.

## Physics & Logical Feasibility
The echo model uses established plane-wave duct acoustics and Helmholtz resonance. Producing 10 Pa at 15 Hz in the example barrel needs about 0.16 L of peak volume displacement, or 2 mm of cone travel, which is within ordinary loudspeaker capability. The sound pressure is far too small to load the embankment.

The main assumption is an air or water connection between void and barrel, including the hooded headwall annulus. Soil plugs add resistance and may hide the resonance. A fully isolated cavity is outside this method and needs radar or probing. Soil porosity and heat exchange can make V read high, which is conservative. The 50 L floor assumes a 10 mm gap over a 1 m arc: resonance falls at 63 Hz and |r| is about 0.3 with an estimated 10% loss factor.

## Implementation Readiness & Key Constraints
Speakers, microphones and portable computing are available now. The hood, inversion software and calibration are the new work. Estimated programme:

- **Months 0–9:** scale-pipe tests with adjustable gaps and known cavities.
- **Months 9–20:** buried full-scale concrete and corrugated-metal culverts, dry and submerged.
- **Months 20–36:** blind trials on railway culverts already scheduled for excavation.
- **Months 36–48:** production kits, crew training and rule adoption.

Estimated development cost is $20 million, well below the $500 million ceiling. The critical dependency is excavated ground truth, since thresholds cannot responsibly be set from simulation alone. Setup must stay outside the track fouling zone, and hoods need quick-release fixings and upstream water-level monitoring. No test should run during storm flow.

## Utility & Purpose
The system addresses the failure identified at Bordulac: inspections happened often enough, but their method did not reveal the danger. [Investigators saw voids at joint E3-4](https://data.ntsb.gov/Docket/Document/docBLOB?ID=18273133&FileExtension=pdf&FileName=RRD24LR012+Bordulac+-+Track+Factual+Report.pdf) after the accident. Inspectors would leave each valid test with a joint location, estimated volume, roof response and required action. Train crews, trackside communities and passengers benefit from earlier repair. First uses are culverts with past separations, shallow cover, recent flooding or unexplained track settlement. Railways with few specialists also benefit, because crews place equipment and follow quality checks instead of interpreting radar images.

## Potential Applications & Impact
The same kit could screen highway culverts, storm drains, levee pipes and airport drainage. It could also verify repairs: grout should remove the delayed echo and the train-breath signal, so a before-and-after test gives direct evidence that the cavity was filled. Emergency crews could use it after floods to decide which lines need excavation before reopening.

Over time, comparable readings of volume, leakage and roof movement could replace broad condition labels with measured inputs to risk models. Repeated surveys would show whether a void is growing. Because each reading is tied to a joint, researchers could compare construction types and learn which separate early. The wider change is methodological: a leak path becomes a measurement port instead of an obstacle to inspection.

## Market/Adoption Feasibility (If Applicable)
A two-person kit is estimated at $20,000 in production, with about 25 minutes on site for a typical culvert. Allowing for travel, 12 culverts per day is plausible. For an illustrative network of 40,000 culverts, that is 3,333 crew-days, or 17 crews working 200 days. At an assumed $2,000 per crew-day, field cost is about $167 per culvert. Adoption is helped by existing inspection visits and by the NTSB's call for rating guidance. Barriers include unusual headwalls, flooded pipes, remote access and railway approval. Waiting for a train adds time on quiet lines, so the echo test can be completed alone and marked accordingly.

## Risk & Counterarguments
The most serious failure is a false green. Isolated voids, tightly plugged joints and very lossy soil can escape detection, so green means "no connected void detected," not "embankment sound." Lateral pipes may resemble voids and must be mapped by camera. Two adjacent voids may merge into one estimate, especially in large pipes. Wind and hood leakage can corrupt low-frequency readings. Skirts could trap debris if left unattended, so hoods must be removed after every test. A red result may stop traffic unnecessarily, yet ignoring one creates safety and legal exposure. Railways should therefore agree on response rules before deployment and retain inspection records for audit.

## Open Questions & Future Research Directions
Field work should establish soil loss factors, false-negative rates and minimum detectable volume by pipe type. The effects of partial plugs, irregular cavities and moist ballast need controlled testing. Train-breath thresholds must be related to axle load, speed, cover and observed collapse behaviour. Corrugated-metal culverts need a separate baseline because the pipe itself may flex. An optional permanent version could leave microphones at high-risk sites and listen to each train, but open ends would weaken the pressure signal and need different calibration. Another extension is higher-order sound modes, which might reveal whether the gap is at the crown, side or invert.

## Novelty Threshold Justification
**Medium Novelty:** the acoustic principles are known, but their combination produces a new measurement. [US6386037B1](https://patents.google.com/patent/US6386037B1/en) is the closest identified art and relies on a reference resonance band. [US20150362465A1](https://patents.google.com/patent/US20150362465) sends sound down a conduit to assess it, and [US7694567B2](https://patents.google.com/patent/US7694567) relates peak frequency to cavity dimensions. New relative to the reviewed excerpts are: using the separated joint as the acoustic neck; combining early-echo inertia with delayed-echo resonance to calculate volume without gap geometry; and using passing axles to measure roof movement through closed-barrel pressure. Full claims were not reviewed, so this is not a legal novelty opinion.

## References & Prior Art Checks
- [NTSB/RIR-26-07](https://www.ntsb.gov/investigations/AccidentReports/Reports/RIR2607.pdf) and [Track Factual Report](https://data.ntsb.gov/Docket/Document/docBLOB?ID=18273133&FileExtension=pdf&FileName=RRD24LR012+Bordulac+-+Track+Factual+Report.pdf)
- [US6386037B1](https://patents.google.com/patent/US6386037B1/en), [US7694567B2](https://patents.google.com/patent/US7694567), [US20150362465A1](https://patents.google.com/patent/US20150362465)
- [Void-detection comparison near buried pipes](https://www.sciencedirect.com/science/article/abs/pii/S0886779822000803)
- [Selamet and Lee, resonator neck effects](https://mae.osu.edu/sites/default/files/2021-11/J52.pdf)
- Recalled, not searched: SL-RAT; University of Sheffield acoustic sewer research.

Search results were reviewed as excerpts, not full documents.

**Prior art searched:**
1. "acoustic reflectometry culvert sewer pipe detect void behind open joint Helmholtz resonator side branch cavity volume estimation." Used Selamet and Lee; no direct culvert-void match.
2. "patent acoustic pulse inside pipe or culvert detect soil void outside joint gap low frequency resonance cavity volume railway embankment." Used the three patents and the comparison study.
3. "NTSB RIR-26-07 Bordulac derailment culvert separated void acoustic OR radar inspection railroad culvert void detection train loading air pressure." The tool reported shortening this query and omitting the method terms. Used the NTSB documents; train-breath prior art therefore remains largely unsearched.

---

### About the Reports
Each innovation on Unpatentable.org is published as a three-part open documentation set:
- **Innovation Report** – the master blueprint describing the first principals concept, mechanism, and rationale behind the invention.
- **Implementation Guide** – a step-by-step, practical manual detailing how to build or prototype the innovation. Includes estimated cost breakdown.
- **Industry Impact Report** – an analytical overview exploring the potential economic, industrial, and societal effects of the innovation.

Together, these documents form a complete public disclosure package — enabling researchers, developers, and policymakers to understand, replicate, and build upon each invention.

---

### Explore this Innovation
- [Innovation Report](https://unpatentable.org/innovation/delayed-echo-culvert-reflectometry-for-sizing-hidden-track-voids-through-open-joints)
- [Implementation Guide](https://unpatentable.org/innovation/implementation-guide-delayed-echo-culvert-reflectometry-for-sizing-hidden-track-voids-through-open-joints)
- [Industry Impact Report](https://unpatentable.org/innovation/industry-impact-report-delayed-echo-culvert-reflectometry-for-sizing-hidden-track-voids-through-open-joints)

### Download PDFs
- [Innovation Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Delayed-Echo-Culvert-Reflectometry-for-Sizing-Hidden-Track-Voids-Through-Open-Joints.pdf)
- [Implementation Guide (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Implementation-Guide-Delayed-Echo-Culvert-Reflectometry-for-Sizing-Hidden-Track-Voids-Throu.pdf)
- [Industry Impact Report (PDF)](https://unpatentable.org/wp-content/uploads/2026/12/Industry-Impact-Report-Delayed-Echo-Culvert-Reflectometry-for-Sizing-Hidden-Track-Voids-Thr.pdf)

---

**Timestamps:**
- [View Main Innovation Report on Arweave](https://arweave.net/B6CHX5U0EjZbidEOBR01QP_O2xDQ0m8752pTqD2Gm34)
- [View Implementation Guide on Arweave](https://arweave.net/MujawbCo72NBZRBi-vHPA0bFFrVY0ARG3qRrCEfYJ5E)

**Suggested Citation:**
> Unpatentable.org (2026). *Delayed-Echo Culvert Reflectometry for Sizing Hidden Track Voids Through Open Joints.* Defensive Publication Series.
> https://unpatentable.org/innovation/delayed-echo-culvert-reflectometry-for-sizing-hidden-track-voids-through-open-joints

---

```json
{
  "domain": "Construction & Infrastructure",
  "subdomain": "Structural Health Systems",
  "published": "2026-12-30",
  "arweave_main_tx": "B6CHX5U0EjZbidEOBR01QP_O2xDQ0m8752pTqD2Gm34",
  "license": "CC BY 4.0",
  "arweave_implementation_tx": "MujawbCo72NBZRBi-vHPA0bFFrVY0ARG3qRrCEfYJ5E",
  "value_unlocked": "$2.7B"
}
```

Unpatentable.org is a public library of timestamped defensive publications —
open innovations released into the commons to prevent monopolization, democratize knowledge, and accelerate human progress.

License: CC BY 4.0
