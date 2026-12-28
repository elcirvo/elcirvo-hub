# Heavy Copper DFM Checklist

For boards with inner copper up to 12 oz and outer copper up to 20 oz.

Heavy copper is limited less by the copper foil than by etching, resin fill between conductors, and the heat the finished board has to survive. Most quotation delays come from a copper weight that is not defined as base or finished, or from a trace and space that was drawn for 1 oz.

Capability figures below follow [ELCIRVO capabilities](https://www.elcirvo.com/capabilities). Heavy-copper stacks are evaluated per design and spacing.

## 1. Define the copper

- [ ] State copper weight for every layer, and state whether the figure is **base copper** or **finished copper**. Plating adds copper to outer layers and to hole walls, so the two are not the same.
- [ ] Keep inner copper within 12 oz and outer copper within 20 oz unless engineering review has accepted a different construction.
- [ ] Do not assume the 1 oz minimum trace and space applies. Trace and space scale with copper weight.
- [ ] Mark which layers are heavy copper and which are signal layers at ordinary copper weight. Mixed constructions change the press and the etch.

Published trace / space reference values (verified per layer at quotation):

| Copper | Reference trace / space |
|---|---|
| Inner 0.5 / 1 / 2 / 3 / 4 / 5 / 6 oz | 2/2, 3/3, 5/5, 6/7, 7/10, 12/14, 12/16 mil |
| Outer 1 / 2 / 3 / 4 / 5 / 6 oz | 3/3, 6/6, 8/12, 10/16, 12/20, 15/24 mil |

Copper above 6 oz is not covered by that table. Send the intended trace, space, and copper weight for review rather than scaling the table by eye.

Standard starting point on the capability table is 0.5–2 oz. The 4/4 mil standard minimum is stated for 1 oz base copper.

## 2. Etch compensation

- [ ] Apply etch compensation for the copper weight that will actually be etched, not for the finished plated weight if those differ.
- [ ] Keep compensation consistent on a layer. Mixed compensation on one layer is a common source of local shorts and opens.
- [ ] Check isolation between heavy copper pours, especially at plane splits and around large pads.
- [ ] Confirm the finished trace-width tolerance. The capability table gives ±10% to ±15%, or ±0.5 mil for fine traces, with tighter control available for impedance lines. Heavy copper usually needs the tolerance discussed, not assumed.
- [ ] Avoid long, narrow heavy-copper traces next to large copper areas. The etch rate is not uniform across that contrast.

## 3. Trace, space, and copper balance

- [ ] Check minimum space at the copper weight of that layer, including space to the board edge and to non-plated holes.
- [ ] Balance copper within a layer and between opposite layers where the stackup allows it. An unbalanced heavy-copper stack is a bow-and-twist risk.
- [ ] Bow and twist reference: ≤0.75% for double-sided and multilayer, ≤1.0% for single-sided; ≤0.50% is an advanced target evaluated per symmetrical stackup and copper balance, per IPC-A-600 / IPC-6012.
- [ ] Call out copper thieving only if it is acceptable electrically. Do not add thieving on RF or high-voltage areas without review.

## 4. Thermal relief and current

- [ ] Use thermal reliefs on heavy copper only where soldering or rework needs them. A relief that is too narrow becomes a fuse; a relief that is omitted can make hand soldering impractical.
- [ ] State the continuous current and the allowable temperature rise if the trace is a power conductor. Do not size heavy copper from a 1 oz chart.
- [ ] Keep high-current vias counted and sized. One via rarely carries the current of a heavy-copper plane.
- [ ] Note any requirement for filled or plated-over vias under a power pad.

## 5. Resin fill and lamination

- [ ] Allow enough resin to fill the gaps between heavy copper features. Deep etched channels are a void risk if the prepreg or bondply cannot fill them.
- [ ] Review dielectric thickness between heavy copper layers. Thin dielectric plus tall copper is a fill and insulation risk.
- [ ] Keep the stackup symmetrical where bow and twist matter.
- [ ] Identify sequential lamination if buried heavy-copper structures require it.

## 6. Holes, press-fit, and plating

- [ ] Separate plated holes, non-plated holes, and press-fit holes in the drill data.
- [ ] Press-fit hole tolerance on the capability table: ±0.05 mm. Confirm the finished hole after plating, because plating reduces the hole.
- [ ] Check aspect ratio. Through-hole aspect ratio is ≤8:1 standard, up to 16:1 advanced; ratios above 10:1 use pulse plating.
- [ ] Minimum annular ring: 0.125 mm (5 mil) standard, 0.10 mm (4 mil) advanced.
- [ ] If the hole wall copper must meet a Class 3 plating requirement, state IPC-6012 Class 3 on the drawing.

## 7. Surface finish and solder mask

- [ ] Choose the finish for the assembly process, not only for shelf life. Heavy copper pads still need a finish that solders evenly.
- [ ] ENIG is available. The capability table lists ENIG at 1–3 µin Au. If the order invokes IPC-4552B/C, immersion gold is controlled to that specification: 1.6–4.0 µin (0.04–0.10 µm). State the revision on the drawing.
- [ ] Check solder-mask coverage over tall copper edges. Mask that is too thin on a heavy copper edge can crack or leave copper exposed.
- [ ] Keep mask openings clear of heavy copper sidewalls where the mask cannot follow the step.

## 8. Before release

- [ ] Fabrication drawing states copper weight by layer, base vs finished, IPC class, finish, and any impedance or current requirement.
- [ ] Drill chart matches the hole types on the drawing.
- [ ] Stackup drawing shows dielectric between the heavy copper layers.
- [ ] Engineering questions on etch compensation or resin fill are closed in writing before tooling.

Quote and file upload: [https://www.elcirvo.com/quote](https://www.elcirvo.com/quote) · [sales@elcirvo.com](mailto:sales@elcirvo.com)
