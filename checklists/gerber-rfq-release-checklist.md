# Gerber / RFQ Release Checklist

For the data package sent out for custom PCB quotation and fabrication.

A complete package lets engineering review the stackup, the holes, and the acceptance class without a first round of questions. Missing netlist, an undefined copper weight, or an impedance target with no table are the usual causes of delay.

## 1. Fabrication data

- [ ] **Gerber RS-274X** (extended Gerber), or **ODB++**. One format is enough if it is complete. Do not send a mix of incomplete exports.
- [ ] Copper layers, solder mask, legend, paste if relevant to fabrication notes, board outline, and drill data.
- [ ] Drill files separate plated, non-plated, and press-fit holes, or the drawing makes that distinction unambiguous.
- [ ] Units, origin, and polarity are consistent across layers.
- [ ] Layer order is identifiable from file names or from a readme in the package.
- [ ] Panelization: say whether the fabricator should panel, and give rails, fiducials, and breakaway if the panel is already designed.

## 2. Netlist

- [ ] Include an **IPC-D-356** netlist when electrical test should be checked against the design intent, not only against the Gerber copper.
- [ ] The netlist revision matches the Gerber revision.

## 3. Drawings

- [ ] Fabrication drawing: finished thickness, thickness tolerance, copper weight by layer, surface finish, solder mask and legend colours, IPC class, and any special process (controlled impedance, backdrill, edge plating, castellations, press-fit).
- [ ] **Stackup drawing**: layer order, dielectric thicknesses, copper weights, and material family.
- [ ] Outline drawing with dimensions, slots, and tolerances.
- [ ] State base copper versus finished copper where plating changes the outer copper.

## 4. Acceptance class

- [ ] Specify **IPC-A-600 Class 2 or Class 3**, and IPC-6012 Class 2 or Class 3, on the drawing or the purchase order.
- [ ] For flex and rigid-flex, specify IPC-6013 Class 2 or Class 3.
- [ ] For high-frequency boards, state IPC-6018 if that specification applies.
- [ ] If no class is stated, Class 2 is the usual default. Do not assume Class 3.

## 5. Impedance table

- [ ] Layer, single-ended or differential, target impedance, tolerance, finished trace width, and reference layer.
- [ ] Standard controlled impedance is ±10%. ±5% is available at 50 Ω and above; ±4 Ω is available below 50 Ω. TDR coupon verification should be requested if a report is required.
- [ ] Say whether the fabricator may adjust trace width to meet impedance.

## 6. Commercial and export documents

- [ ] Quantity, delivery destination, and requested lead time.
- [ ] IPC class, test reports required (FAI, CoC, TDR, microsection), and any certificate copies requested.
- [ ] Export documents, when required for the shipment: **HS 8534.00**, Certificate of Conformity (CoC), Certificate of Origin (CoO), RoHS declaration, and REACH declaration.
- [ ] If files are confidential, request a mutual NDA before engineering review.

## 7. Final consistency check

- [ ] Revision letter is the same on Gerber, drill, netlist, stackup, and fabrication drawing.
- [ ] Hole count on the drill chart matches the drill file.
- [ ] Impedance table matches the stackup.
- [ ] No layer is missing, and no unused layer is left in the archive without explanation.

Send the package at [https://www.elcirvo.com/quote](https://www.elcirvo.com/quote) or to [sales@elcirvo.com](mailto:sales@elcirvo.com).
