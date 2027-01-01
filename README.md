# ELCIRVO PCB DFM & Stackup Engineering Hub

Reference checklists for engineers releasing custom PCB data for quotation and fabrication.

Maintained by [ELCIRVO](https://www.elcirvo.com) (Shenzhen ELCIRVO Electronic Technology Co., Ltd.). The notes are written for design and hardware engineers who are preparing high-layer, heavy copper, RF/hybrid, rigid-flex, or ceramic boards, and who want the fabrication questions settled before the files go out.

They are checklists, not a substitute for the fabrication drawing. Where a number is given, it is a published capability limit or a widely used process reference. Limits are not simultaneously combinable on every design. Final stackup, tolerances, and lead time are confirmed in a written quotation after engineering review.

## Checklists

| File | Use it when |
|---|---|
| [Heavy copper DFM checklist](checklists/heavy-copper-dfm-checklist.md) | Inner copper up to 12 oz, outer copper up to 20 oz: etch compensation, trace and space, thermal relief, resin fill, press-fit, and surface finish |
| [Rogers / PTFE hybrid DFM checklist](checklists/rogers-ptfe-hybrid-dfm-checklist.md) | RO4350B, RO4003C, or PTFE laminated with FR-4: symmetry, CTE, hole-wall preparation, IPC-6018, and impedance |
| [Ceramic PCB DFM checklist](checklists/ceramic-pcb-dfm-checklist.md) | Al₂O₃, AlN, and Si₃N₄ substrates with DBC, DPC, or AMB metallization: copper pullback, warpage, and ultrasonic void inspection |
| [Surface finish selection & DFM checklist](checklists/surface-finish-dfm-checklist.md) | ENIG, ENEPIG, and immersion silver: fine-pitch flatness, RF loss, wire bonding, black pad control, thickness callouts, and storage |
| [Rigid-flex PCB DFM pre-release checklist](checklists/rigid-flex-dfm-checklist.md) | Prototype and volume stackups, bend radius, bend-zone routing, rigid-to-flex transitions, coverlay, stiffeners, and IPC-6013 |
| [Gerber / RFQ release checklist](checklists/gerber-rfq-release-checklist.md) | The data package itself: Gerber RS-274X or ODB++, IPC-D-356 netlist, stackup drawing, IPC-A-600 Class 2/3, impedance table, and export documents |

## Capability reference

Published limits used in these notes are taken from the ELCIRVO capability table: [https://www.elcirvo.com/capabilities](https://www.elcirvo.com/capabilities).

A few anchors, so the checklists can be read on their own:

- Rigid layer count: 2–10 layers is the typical quoting window; up to 64 layers, reviewed per stackup.
- Copper weight (rigid FR-4): inner layers up to 12 oz; outer layers up to 20 oz.
- Controlled impedance: ±10% standard; ±5% at 50 Ω and above, or ±4 Ω below 50 Ω, verified on a TDR coupon.
- Acceptance: IPC-A-600 / IPC-6012 Class 2, or Class 3 when the purchase order specifies it.

Advanced limits are upper bounds across audited partner production lines. A design that combines several extreme tolerances, a specialty laminate, or an unverified stackup needs a pre-production DFM review.

## ELCIRVO capabilities and engineering guides

Shenzhen ELCIRVO Electronic Technology Co., Ltd. supplies custom PCB solutions to OEMs and EMS providers worldwide, with engineering review in Shenzhen. See [About ELCIRVO](https://www.elcirvo.com/about/) and the full [capability table](https://www.elcirvo.com/capabilities).

| PCB type | Specification reference | Engineering guide |
|---|---|---|
| High-layer PCBs | [High-layer PCB capabilities](https://www.elcirvo.com/high-layer-pcb) | [4-layer vs 6-layer PCB stackup guide](https://www.elcirvo.com/insights/4-layer-vs-6-layer-pcb-stackup-guide/) |
| HDI PCBs | [HDI PCB capabilities](https://www.elcirvo.com/hdi-pcb) | — |
| Heavy copper PCBs | [Heavy copper PCB capabilities](https://www.elcirvo.com/heavy-copper-pcb) | [Heavy copper PCB DFM guide](https://www.elcirvo.com/insights/ai-server-power-pcb-heavy-copper-dfm/) |
| High-frequency PCBs | [High-frequency PCB capabilities](https://www.elcirvo.com/high-frequency-pcb) | [Rogers / PTFE and FR-4 hybrid stackup guide](https://www.elcirvo.com/insights/rogers-ptfe-fr4-hybrid-high-frequency-pcb-stackup-dfm/) |
| Ceramic PCBs | [Ceramic PCB capabilities](https://www.elcirvo.com/ceramic-pcb) | [AlN vs Al₂O₃ ceramic PCB selection guide](https://www.elcirvo.com/insights/aln-vs-al2o3-ceramic-pcb-engineering-selection-guide/) |
| Rigid-flex PCBs | [Rigid-flex PCB capabilities](https://www.elcirvo.com/rigid-flex-pcb) | [Rigid-flex PCB design and DFM pitfalls](https://www.elcirvo.com/insights/rigid-flex-pcb-design-dfm-pitfalls/) |
| Flexible PCBs | [Flex PCB capabilities](https://www.elcirvo.com/flex-pcb) | — |
| Metal-core PCBs | [Metal-core PCB capabilities](https://www.elcirvo.com/metal-core-pcb) | — |

Further guides for releasing files and evaluating quotations:

- [PCB RFQ and DFM checklist](https://www.elcirvo.com/insights/pcb-rfq-dfm-checklist/)
- [ENIG vs ENEPIG vs immersion silver](https://www.elcirvo.com/insights/enig-vs-enepig-vs-immersion-silver-pcb-finish/)
- [High-reliability PCB acceptance: FAI, TDR and microsection](https://www.elcirvo.com/insights/high-reliability-pcb-fai-tdr-microsection-acceptance-guide/)
- [How to compare PCB quotes](https://www.elcirvo.com/insights/how-to-compare-pcb-quotes/)
- [All ELCIRVO engineering insights](https://www.elcirvo.com/insights/)

Official ELCIRVO profiles: [LinkedIn](https://www.linkedin.com/company/elcirvo/) · [YouTube](https://www.youtube.com/@elcirvopcb)

## Sending files

Upload Gerber (RS-274X) or ODB++ at [https://www.elcirvo.com/quote](https://www.elcirvo.com/quote), or email [sales@elcirvo.com](mailto:sales@elcirvo.com).

Include the drill chart, stackup and impedance requirements, finished thickness, copper weight, surface finish, quantity, and IPC class. If a mutual NDA should be in place before files are reviewed, say so in the RFQ.

## Corrections

If a checklist disagrees with a released drawing or with a current IPC revision, the drawing and the standard govern. Corrections can be sent to [sales@elcirvo.com](mailto:sales@elcirvo.com).
