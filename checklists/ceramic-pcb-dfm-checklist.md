# Ceramic PCB DFM Checklist

For Al₂O₃, AlN, and Si₃N₄ substrates, metallized by DBC, DPC, or AMB.

Ceramic substrates are used where thermal conductivity, insulation, or temperature stability matters more than the cost of an FR-4 board. The design limits are different: copper is thick and is pulled back from the ceramic edge, the substrate is brittle, and voids under the copper are a reliability issue that a visual inspection will not find.

This checklist covers alumina (Al₂O₃), aluminium nitride (AlN), and silicon nitride (Si₃N₄). It does not treat silicon carbide as a ceramic PCB substrate.

## 1. Choose the ceramic and the metallization together

- [ ] Name the ceramic: Al₂O₃, AlN, or Si₃N₄. Do not write only "ceramic".
- [ ] Name the metallization: DBC (direct bonded copper), DPC (direct plated copper), or AMB (active metal brazed).
- [ ] Match the pair to the job. DBC is the usual thick-copper route on alumina and AlN. AMB is used where a brazed copper joint and higher thermal cycling capability are required, including on Si₃N₄. DPC is used where finer circuitry is required than DBC etching can hold.
- [ ] State ceramic thickness. It drives thermal resistance, mechanical strength, and warp.
- [ ] State copper thickness on each metallized side. Front and back copper do not have to be equal, but an unequal pair affects flatness.

## 2. Copper pullback and pattern

- [ ] Keep copper pulled back from the ceramic edge and from tooled or scribed edges. Copper to the edge is a chipping and insulation risk.
- [ ] State the pullback on the drawing. Do not leave it to a default.
- [ ] Check minimum trace and space for the chosen metallization and copper thickness. DBC etching of thick copper cannot hold the fine lines that DPC can.
- [ ] Avoid sharp internal copper corners where the process allows a radius. Stress concentrates at sharp corners during thermal cycling.
- [ ] If vias through the ceramic are required, say so explicitly. Through-ceramic vias are a separate process from organic PCB drilling, and not every ceramic construction accepts them.

## 3. Warpage and flatness

- [ ] Review copper balance between the two faces. A thick copper pattern on one side only is a warp driver.
- [ ] State the flatness or bow requirement if the substrate will be soldered or sintered to a baseplate or a die.
- [ ] Account for the thermal expansion difference between the ceramic, the copper, and whatever the substrate is attached to.
- [ ] Si₃N₄ is often chosen for thermal cycling robustness relative to alumina. That does not remove the need to balance copper and to control the attachment process.

## 4. Voids and ultrasonic inspection

- [ ] Specify void inspection where the copper-to-ceramic bond is thermally critical. A void under a power device raises local thermal resistance.
- [ ] **Ultrasonic scanning (SAM, scanning acoustic microscopy)** is the usual non-destructive check for bond voids. State the acceptance: maximum single void, and maximum total void area, if the project has those limits.
- [ ] Do not rely on visual inspection or electrical test to find bond voids.
- [ ] Ask for the inspection record with the shipment when the order requires it.

## 5. Surface, insulation, and handling

- [ ] State the surface finish on the copper. Confirm it is available on the chosen metallization.
- [ ] Keep creepage and clearance consistent with the working voltage. Ceramic is an insulator, but copper pullback and contamination still set the practical spacing.
- [ ] Note edge quality: laser cut, scribed, or diced, and any chip limit.
- [ ] Ceramic is brittle. Panelization, packing, and assembly support should avoid point loads.

## 6. Before release

- [ ] Drawing names ceramic, thickness, metallization, copper thickness, pullback, finish, and flatness.
- [ ] Outline drawing and copper artwork use the same origin and units.
- [ ] Void inspection requirement is written down if it applies.
- [ ] Quantity, prototype or volume, and any thermal requirement are in the RFQ.

Quote and file upload: [https://www.elcirvo.com/quote](https://www.elcirvo.com/quote) · [sales@elcirvo.com](mailto:sales@elcirvo.com)
