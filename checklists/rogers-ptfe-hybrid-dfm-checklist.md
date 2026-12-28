# Rogers / PTFE Hybrid DFM Checklist

For RO4350B, RO4003C, or PTFE constructions laminated with FR-4.

A hybrid stack fails in ways a pure FR-4 stack does not: the two materials move differently with temperature, the bond line is a different resin system, and a PTFE hole wall does not accept copper the way an epoxy hole wall does. The checks below are the ones worth closing before the stackup is frozen.

Laminate family and the exact grade are confirmed at order. This note does not replace the laminate datasheet.

## 1. Stackup symmetry

- [ ] Draw the stackup with every dielectric named: core or prepreg, thickness, and whether it is Rogers, PTFE, or FR-4.
- [ ] Keep the construction symmetrical about the centre where bow and twist matter. A Rogers layer on one side and FR-4 on the other is a warp risk after lamination and after reflow.
- [ ] Balance copper on corresponding layers. Hybrid boards are less forgiving of a heavy plane opposite a sparse signal layer.
- [ ] State the finished thickness and the tolerance. High-frequency boards can be built up to 12.0 mm on the capability table; that is an upper limit, not a default.
- [ ] High-frequency layer count: 2–10 layers standard, core range 2–20 layers, up to 36 layers advanced. Above the typical range, review the stackup before quoting.

## 2. CTE and dimensional movement

- [ ] Compare the in-plane and z-axis expansion of the RF laminate with the FR-4 used in the same stack. A mismatch shows up as registration shift, via stress, and warp.
- [ ] Do not copy FR-4 scaling factors onto the RF layers. Ask for the scaling to be confirmed for the hybrid construction.
- [ ] If the board will see lead-free reflow, check that the bond between the RF laminate and FR-4 is specified for that thermal cycle.
- [ ] For PTFE, remember that the material is soft. Mechanical support, panel rails, and handling after depaneling affect flatness.

## 3. Hole-wall preparation: activation is not desmear

These are different operations. Mixing the gas recipes is a process error.

- [ ] **FR-4 / epoxy desmear** removes resin smear from the hole wall after drilling. Wet desmear is typically permanganate. Plasma desmear of epoxy smear commonly uses **CF₄/O₂**.
- [ ] **PTFE hole-wall activation** is done because the fluoropolymer surface is difficult to wet and plate. It is not the same step as epoxy desmear. A reducing plasma such as **H₂/N₂**, or argon plasma, is used to defluorinate and activate PTFE. Sodium-naphthalene etch is the older wet alternative.
- [ ] Do not specify CF₄/O₂ desmear as the PTFE activation step, and do not specify H₂/N₂ activation as the epoxy desmear step.
- [ ] On a hybrid hole that passes through both PTFE and FR-4, both preparations have to be compatible. Call this out for engineering review.
- [ ] RO4350B and RO4003C are hydrocarbon/ceramic laminates, not PTFE. Their hole-wall preparation follows the fabricator's process for that laminate, which is not automatically the PTFE activation process.

## 4. Drilling and plating

- [ ] PTFE drills differently from FR-4. Smear, nail-heading, and hole-wall roughness should be reviewed on the first article if the via is electrically critical.
- [ ] Check annular ring and registration across the hybrid bond. Minimum annular ring on the capability table is 0.125 mm (5 mil) standard, 0.10 mm (4 mil) advanced.
- [ ] If backdrill is used, state the stub requirement. Backdrill depth control on the capability table is ±0.075 to ±0.10 mm, reviewed per stackup.
- [ ] Confirm plated-hole copper if the board is IPC Class 3.

## 5. Impedance

- [ ] Provide an impedance table: layer, single-ended or differential, target, tolerance, trace width, and reference plane.
- [ ] Use the dielectric constant of the actual laminate and the actual dielectric thickness, not a generic FR-4 Dk, for traces referenced to Rogers or PTFE.
- [ ] Controlled impedance on the capability table: ±10% standard; ±5% at 50 Ω and above, or ±4 Ω below 50 Ω. Verified with a TDR coupon.
- [ ] Place the TDR coupon on the panel and say so on the drawing.
- [ ] Keep reference planes continuous under controlled-impedance traces. A split under an RF trace is a design issue, not a fabrication adjustment.

## 6. IPC-6018 and acceptance

- [ ] If the board is a microwave or high-frequency printed board, state whether **IPC-6018** applies, and the class.
- [ ] Otherwise state IPC-A-600 / IPC-6012 Class 2 or Class 3, as required by the purchase order.
- [ ] Call out any requirement for microsection, TDR report, or dielectric-withstand test.
- [ ] Surface finish: confirm compatibility with the RF laminate and with any wire-bond or solder requirement. ENIG thickness, when IPC-4552B/C is invoked, is 1.6–4.0 µin gold.

## 7. Before release

- [ ] Stackup drawing, impedance table, drill chart, and fabrication drawing agree on materials and thicknesses.
- [ ] Hybrid bond layers are identified.
- [ ] Hole-wall treatment is not specified with the wrong gas family.
- [ ] Material availability and lead time are confirmed in the written quotation. Specialty RF laminates should not be assumed to be in stock.

Quote and file upload: [https://www.elcirvo.com/quote](https://www.elcirvo.com/quote) · [sales@elcirvo.com](mailto:sales@elcirvo.com)
