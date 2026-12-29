# Surface Finish Selection & DFM Checklist

For choosing between ENIG, ENEPIG, and immersion silver on fine-pitch, RF, and wire-bonded boards.

Canonical article: [ENIG vs ENEPIG vs Immersion Silver](https://www.elcirvo.com/insights/enig-vs-enepig-vs-immersion-silver-pcb-finish/)

For most fine-pitch and BGA boards, ENIG is the default flat finish with a long storage window. ENEPIG adds an electroless palladium layer between the nickel and the gold, and it is the finish to look at when the same board needs soldering and gold wire bonding, or when extra margin against nickel corrosion is required. Immersion silver is flat and has no nickel, which is why some RF boards use it, but it needs tighter control of packaging, storage and handling. The choice depends on the soldering or bonding process, how long the boards will sit before use, the service environment, and the operating frequency.

## 1. Compare the finishes

| Criterion | Lead-free HASL | OSP | Immersion tin | Immersion silver | ENIG | ENEPIG |
|---|---|---|---|---|---|---|
| Layer stack | Lead-free solder over copper | Organic coating over copper | Immersion tin over copper | Immersion silver over copper | Electroless nickel + immersion gold | Electroless nickel + electroless palladium + immersion gold |
| Governing specification | No standalone IPC-455x spec; board acceptance per IPC-6012 and solderability per J-STD-003 (per order) | IPC-4555 | IPC-4554 (no longer maintained; confirm agreed spec on drawing) | IPC-4553A (no longer maintained; confirm agreed spec on drawing) | IPC-4552B | IPC-4556 |
| Planarity for fine pitch and BGA | Poor: solder domes on pads | Excellent | Generally planar, flatter than HASL | Excellent | Excellent | Excellent |
| Nickel in the finish | No | No | No | No | Yes | Yes |
| Storage sensitivity | Low | High: shortest window, limited reflow cycles | Moderate: intermetallic growth over time | Sensitive to sulfur and humidity | Low | Low |
| Wire bonding | Not used | Not used | Not used | Limited; confirm with the bonding process | Limited for gold wire on thin immersion gold | Often specified for gold wire; confirm bond type |
| Main risk to control | Uneven pad surface | Handling damage, multiple thermal cycles | Tin whiskers, copper-tin intermetallic | Tarnish and creep corrosion | Nickel hyper-corrosion (black pad) | Cost and process control |
| ELCIRVO availability | Standard | Standard | Standard | Standard | Standard | Advanced, confirmed per order |
| Relative cost | Low | Low | Low to moderate | Moderate | Moderate to high | Highest |

ELCIRVO lists lead-free HASL, ENIG, OSP, immersion silver and immersion tin as standard finishes. ENEPIG, electroplated soft or hard gold, hard-gold fingers, and mixed finishes are advanced finishes, confirmed per order. See [ELCIRVO capabilities](https://www.elcirvo.com/capabilities).

## 2. Match the finish to flatness, RF, and bonding

- [ ] **Fine pitch:** state the finest pitch and the package type on the drawing if the finish choice is still open. HASL leaves a domed solder surface, and on fine-pitch BGA and QFN lands the height difference between pads makes paste printing and coplanarity harder to control. ENIG, ENEPIG and immersion silver are thin, conformal layers, so the pad surface follows the copper. OSP is also flat.
- [ ] A 0.5 mm pitch BGA is a common point where this question comes up. HASL is not automatically rejected at that pitch, but most programs that care about paste volume consistency specify a planar finish.
- [ ] **RF:** check the loss budget. Nickel is more resistive than copper or silver, and it is magnetic. Mid-phosphorus Ni-P, the range commonly used for ENIG, is weakly ferromagnetic, so its magnetic loss adds to the resistive loss. Higher-phosphorus Ni-P is less magnetic, but phosphorus content is a process parameter, not something a finish name guarantees.
- [ ] The effect depends on frequency, trace geometry, copper roughness and nickel thickness. It is not a fixed percentage, and ENIG is not automatically wrong for RF. Where the loss budget is tight, compare immersion silver and say so on the drawing. Review laminate loss, foil roughness and solder mask over RF traces as well; see the [Rogers / PTFE hybrid DFM checklist](rogers-ptfe-hybrid-dfm-checklist.md).
- [ ] **Gold wire bonding:** generally favors ENEPIG or electroplated soft gold over standard thin-gold ENIG. Thin immersion gold on ENIG is usually not the bonding surface a gold-wire process is qualified on.
- [ ] **Aluminum wedge bonding:** do not assume it follows the gold-wire choice. It is an ultrasonic wedge process, often bonded to nickel or aluminum surfaces, whereas gold wire bonding is usually a thermosonic ball process that needs a bondable gold surface.
- [ ] If the board is soldered in one area and wire bonded in another, write both processes on the drawing. ENEPIG is commonly considered for that mix. Confirm bond requirements, including any thickness window, with the bonding process.
- [ ] **Ceramic substrates:** review metallization and finish with the ceramic construction; do not copy a rigid FR-4 finish note. See the [ceramic PCB DFM checklist](ceramic-pcb-dfm-checklist.md).

## 3. Specify thickness with units

| Drawing callout | Thickness basis |
|---|---|
| ENIG, standard capability table | 1–3 µin Au |
| ENIG per IPC-4552B: immersion gold | 1.6–4.0 µin (0.04–0.10 µm) |
| ENIG per IPC-4552B: underlying electroless nickel | 3–6 µm, confirmed per drawing |
| ENEPIG | No fixed thickness published; confirm nickel, palladium, and gold per drawing and the named IPC specification. For wire bonding, confirm these windows with the bonding process |
| Immersion silver | No thickness published; confirm per drawing and the named IPC specification |

- [ ] Write the unit on every thickness callout. 1 µin is 0.0254 µm. A callout of "2" without a unit could mean 2 µin or 2 µm; 2 µm is about 79 µin.
- [ ] Confirm the thickness basis. If the drawing names IPC-4552B, the order is reviewed against the 1.6–4.0 µin window. If the drawing only says ENIG, the capability-table range is the starting point, and the written quotation states the thickness basis.
- [ ] Do not copy an ENIG gold number onto an ENEPIG or immersion silver callout.
- [ ] Do not specify thicker gold to get a stronger solder joint. ENIG immersion gold protects the nickel and dissolves into the solder during reflow; the joint forms between the solder and the nickel through the nickel-tin intermetallic. Longer displacement dwell increases nickel attack, and excessive gold can embrittle small solder joints.

## 4. Control nickel corrosion

Black pad is hyper-corrosion of the electroless nickel during the immersion gold step. The gold bath attacks the nickel locally, often along nickel grain boundaries. After soldering, the joint can look acceptable from the outside and still be weak at the nickel interface. A board inside the gold thickness window can still fail if the nickel underneath was corroded.

- [ ] Name the governing specification and any corrosion or thickness inspection that the incoming check will use. Do not write "black pad free" as a finish requirement. Invoking IPC-4552B asks for nickel corrosion control, not only a gold thickness number.
- [ ] Confirm process control of the nickel bath, the gold bath and the dwell time, which keep corrosion in range.
- [ ] If ENEPIG is chosen to reduce nickel attack, confirm palladium thickness and bath control. Palladium separates the nickel from the immersion gold, but no finish is immune.
- [ ] Separate plating requirements from board acceptance. Board-level acceptance follows IPC-6012 for the agreed class, with IPC-A-600 as the visual and microsection acceptability reference; neither replaces the ENIG plating specification.

## 5. Set storage and packaging

Shelf life is not a fixed number for any finish. It depends on packaging, storage humidity, sulfur exposure and how many thermal cycles the finish sees before soldering. The storage row above is a relative comparison, not a shelf-life guarantee.

- [ ] **Immersion silver:** in sulfur-rich or humid environments, silver sulfide tarnish degrades solderability. Copper/silver sulfide corrosion products can creep out from exposed or thinly plated copper edges across the solder mask, risking leakage or shorts between adjacent conductors.
- [ ] Specify sulfur-free bags, limited exposure after opening, and a stated storage condition. If immersion silver boards will be stored before use, put the packaging and storage requirement on the order.
- [ ] **OSP:** confirm handling and the number of thermal cycles. OSP has the shortest storage window and limited tolerance for multiple reflow cycles.
- [ ] **Immersion tin:** consider tin whiskers and copper-tin intermetallic growth, which can consume the solderable tin if the deposit is thin or the boards are stored for a long time.

## 6. Check press-fit holes, contacts, and edge fingers

- [ ] Confirm the connector requirement before locking the finish. Press-fit pins and mating contacts can call for a finish other than ENIG; insertion force, hole-wall condition and the contact specification belong to the connector requirement. See also the [heavy copper DFM checklist](heavy-copper-dfm-checklist.md).
- [ ] Edge fingers that see repeated mating are usually specified as hard gold, not as ENIG.
- [ ] Show mixed-finish areas on a drawing layer, for example ENIG on the solderable pads and hard gold on the fingers, or ENIG with selective OSP, so CAM does not have to guess the boundary.

## 7. Before release

- [ ] Fabrication notes state the finish name and governing specification, with revision, for example "ENIG per IPC-4552B".
- [ ] Thickness requirement is stated where it matters, with the unit written out (µin or µm).
- [ ] Mixed-finish areas are shown on a drawing layer.
- [ ] Soldering, wire-bonding or press-fit process is stated if it affects the finish choice. Gold wire or aluminum wire is named if bonding is required.
- [ ] Storage and packaging requirement is stated if immersion silver is used and the boards will be stored.
- [ ] IPC class, and any finish inspection such as an XRF thickness report, are named at RFQ.
- [ ] Advanced or mixed finishes are confirmed for the order.
- [ ] When comparing quotes, each quote names the same finish and the same thickness basis. See the [Gerber / RFQ release checklist](gerber-rfq-release-checklist.md).

## References

Cited for background only. Confirm the applicable revision on your drawing.

- IPC-4552B: Specification for electroless nickel/immersion gold (ENIG) plating for printed boards
- IPC-4556: Specification for electroless nickel/electroless palladium/immersion gold (ENEPIG) plating for printed boards
- IPC-4553A: Specification for immersion silver plating for printed boards (no longer maintained; confirm agreed spec on drawing)
- IPC-4554: Specification for immersion tin plating for printed boards (no longer maintained; confirm agreed spec on drawing)
- IPC-4555: Performance specification for high temperature organic solderability preservatives (OSP)
- IPC-6012: Qualification and performance specification for rigid printed boards (Class 2 and Class 3)
- IPC-A-600: Acceptability of printed boards
- J-STD-003: Solderability tests for printed boards

Canonical source: [https://www.elcirvo.com/insights/enig-vs-enepig-vs-immersion-silver-pcb-finish/](https://www.elcirvo.com/insights/enig-vs-enepig-vs-immersion-silver-pcb-finish/)

Quote and file upload: [https://www.elcirvo.com/quote](https://www.elcirvo.com/quote) · [sales@elcirvo.com](mailto:sales@elcirvo.com)
