# Rigid-Flex PCB DFM Pre-Release Checklist

For releasing rigid-flex PCB data for prototype or volume fabrication.

Canonical article: [Rigid-Flex PCB Design Pitfalls](https://www.elcirvo.com/insights/rigid-flex-pcb-design-dfm-pitfalls/)

Most rigid-flex failures are decided before the files are released, in the stackup, the bend definition and the rigid-to-flex transition. A rigid-flex can pass its first batch and still crack at the rigid-to-flex joint on a later batch. Acceptance for flex and rigid-flex is IPC-6013 Class 2 or Class 3 per order. Design guidance for the flexible construction is in IPC-2223.

## 1. Release summary

| Check | What to confirm | Why it matters | Where to document |
|---|---|---|---|
| Stackup | Rigid and flex layer counts, flex position, materials (polyimide, adhesiveless, coverlay, no-flow prepreg) | Drives process steps, bend behavior and cost | Stack drawing |
| Bend type and radius | Static or dynamic, inner radius, fold direction | Sets allowable flex thickness and copper type | Bend drawing |
| Bend zone features | No vias or plated holes in the bend; trace direction; crosshatched rather than solid planes where the area bends | Reduces copper cracking | Layout and fabrication notes |
| Transition zone | Via and mounted-part keep-out agreed with the fabricator; corner radii; opening method (window or slot) as agreed | Common crack location | Outline and fabrication notes |
| Coverlay and stiffeners | Coverlay on flex, opening sizes, stiffener material and thickness | Registration and mechanical support | Coverlay and stiffener drawings |
| Feature combination | Blind vias, via-in-pad, Class 3 and high layer count reviewed together | Compounded process risk | DFM review |
| Acceptance | IPC-6013 Class 2 or Class 3; microsection if required | Defines pass or fail | Purchase order and fabrication notes |
| Data package | Gerber or ODB++, drill, stack, outline, bend, coverlay, stiffener | Avoids engineering questions and delays | RFQ package |

## 2. Confirm the construction and stackup

- [ ] Confirm that rigid-flex is the right construction. It earns its process cost when it replaces board-to-board connectors, lets the circuit fold into a three-dimensional enclosure, or removes a separate interconnect that has to be fitted and inspected. If one rigid board fits the enclosure, it is usually the simpler construction. A rigid board plus a separate flex circuit, or two rigid boards with a cable, can be the better split when the flex length, layer count or bend is awkward.
- [ ] Plan rigid and flex layers together before layout. Flex layer count, and whether the flex sits on inner or outer layers, changes the process steps, the bend behavior and the cost.
- [ ] For multilayer rigid-flex, ask for the preferred stackup and its design rules before layout is finished. Keeping the flex on inner layers is a common fabricator preference, because the flex is protected through outer-layer processing.
- [ ] Check symmetry on the rigid sections together with the flex layers.
- [ ] Specify materials: polyimide, adhesiveless base, coverlay and no-flow prepreg where they apply. Flexible copper-clad base materials are specified under IPC-4204, and coverlay and bonding materials under IPC-4203.

ELCIRVO's published limits ([capabilities](https://www.elcirvo.com/capabilities)):

| Item | Published limit |
|---|---|
| Standard rigid-flex range | 2–6 layers |
| Advanced rigid-flex, prototype | Up to 26 rigid layers / 20 flex layers |
| Advanced rigid-flex, volume | Up to 14 rigid layers / 10 flex layers |
| Minimum flex thickness | 0.10 mm for prototype; 0.15 mm for volume |
| Flex trace and space | 2.5/2.5 mil |
| Rigid-zone hole and pad | 0.15/0.40 mm |

Advanced figures are upper limits, confirmed per design. Flex limits above are also confirmed per design.

- [ ] Check the prototype stack against the volume limit before the design is frozen. A prototype above the volume limit needs a volume plan before the design is treated as released.
- [ ] Do not carry rigid 1 oz rules onto the flex layers without checking the flex limits.

## 3. Define the bends

- [ ] Separate static bends from dynamic bends. A static bend is formed once, or a few times, to install the board. A dynamic bend is flexed repeatedly in service. The allowable radius is not the same.
- [ ] State the bend type, the inner radius and the fold direction on the bend drawing, and show the installed shape.
- [ ] Choose the copper foil for the bend. Rolled annealed copper is more ductile than standard electrodeposited copper and is the usual choice where the flex must bend.
- [ ] Confirm the radius with the fabricator against the actual stackup and IPC-2223 guidance. Bend radius is discussed as a multiple of the total flex thickness in the bend zone. Published multiples depend on layer count, copper type and whether the bend is static or dynamic. No single ratio fits every stackup, and none is a blanket IPC acceptance requirement.
- [ ] Do not copy a radius from a different layer count or a different copper type.

## 4. Route the bend zone

- [ ] Route traces perpendicular to the bend line where the layout allows, so each conductor crosses the fold over the shortest path and bends uniformly across its width rather than seeing uneven edge shear.
- [ ] Keep vias and plated holes out of the bend area.
- [ ] Avoid abrupt trace-width changes in the bend.
- [ ] Use crosshatched copper (typically oriented at 45° to the bend line) rather than a solid plane where the area must bend. A solid plane increases stiffness in the flex zone and concentrates bending strain at the plane boundary.
- [ ] Stagger conductors on adjacent flex layers where both layers carry traces through the bend, so the copper is not stacked in the same line through the thickness.

These are layout practices. They do not replace the bend drawing.

## 5. Define the rigid-to-flex transition

The transition, where rigid material ends and the flex continues, is a common crack location. A crack there does not point to one cause on its own: laser parameters, lamination, corner shape and how the rigid material was opened over the flex can all contribute.

- [ ] Keep vias, plated holes and mounted parts away from the transition. Agree the keep-out with the fabricator for the actual stackup; keep-out distances quoted online vary widely, and IPC-6013 does not set one universal numeric clearance.
- [ ] Avoid sharp internal corners where the outline meets the transition. A radius at that corner reduces the stress riser.
- [ ] Consider strain relief, such as a controlled bead at the interface, only if the fabricator agrees it is part of the construction. It is not a default.
- [ ] Check short flex sections. A very short flex, on the order of a few millimeters, is hard to process and hard to bend without loading the transition. If the overall footprint cannot grow, recessing the rigid-to-flex boundary inward into the rigid section can add usable flex length; confirm the recess geometry and corner radii on the outline drawing.
- [ ] Ask what the supplier means by window opening or slot opening, and how the transition will be finished. Fabricators do not all use these terms the same way, and neither is a universal fix.
- [ ] Agree how the opening is made. It can be pre-cut in the no-flow prepreg or rigid material before lamination, or formed after lamination by routing or laser cutting. The method changes the edge condition and the stress left at the transition.
- [ ] If a previous build cracked at the joint, ask how the transition was processed and put the transition, corner radii and opening method on the drawing for the next build.

## 6. Check coverlay and stiffeners

- [ ] Use coverlay on areas that bend. Flex areas normally use coverlay, a polyimide cover film bonded over the copper. Liquid solder mask on a flex area can crack when the flex is bent. On rigid areas, the normal covering is liquid photoimageable (LPI) solder mask.
- [ ] Size coverlay openings and flex pads for coverlay registration, which is looser than solder-mask registration. A pad designed to solder-mask registration can end up partly covered, or the opening can run into the adjacent copper.
- [ ] Leave room for coverlay adhesive squeeze-out as well as registration. Adhesive can squeeze out of the opening onto the pad during lamination.
- [ ] Show stiffener material, thickness and location on a drawing, including stiffeners under connectors or mounted parts on flex tails. A stiffener that exists only in a mechanical model will not be built.
- [ ] Release flex coverlay as its own layer, with openings. Solder mask layers exported for rigid areas do not automatically become coverlay on flex layers.

## 7. Review combined advanced features

- [ ] List combinations of high rigid layer count, multilayer flex, blind vias, via-in-pad and Class 3 acceptance. Registration, plating and etch risks add up when these are combined.
- [ ] Separate the requirements into must-have and negotiable, and ask for a pre-production DFM review.
- [ ] Ask for microsection evidence on the features that carry the risk.
- [ ] Check for registration, cross-section and etch risks. A 22-layer rigid section with a 4-layer flex, blind vias, via-in-pad and IPC-6013 Class 3 is a useful illustration: builds of that kind have failed on registration, on cross-section issues such as hole-fill depression and wrap, and on over-etch. This illustrates compounded risk; it is not a statement about what any one supplier can or cannot build.

## 8. Acceptance

- [ ] Specify IPC-6013 Class 2 or Class 3 on the purchase order and fabrication notes. IPC-6012 alone does not cover the flex layers or the rigid-to-flex transition. IPC-A-600 is the visual and microsection acceptability reference used alongside the performance specification.
- [ ] Specify First Article Inspection (FAI), Certificate of Conformity (CoC), and microsection reports on the order if required.
- [ ] Define the transition regardless of class. Class 3 raises the acceptance bar on the construction that was released; it does not repair an undefined transition.
- [ ] If the program requires a certification such as ISO 13485, confirm it for the order. Such certifications are held by audited partner manufacturing facilities and matched to each order.

## 9. Before release

In addition to Gerber or ODB++ and drill data (see the [Gerber / RFQ release checklist](gerber-rfq-release-checklist.md)), include:

- [ ] A layer stack drawing that shows rigid zones and flex zones, layer by layer
- [ ] An outline that marks rigid-to-flex boundaries
- [ ] A bend drawing with radius, direction and installed shape
- [ ] Coverlay drawings, including openings on flex pads
- [ ] Stiffener drawings, with material and thickness
- [ ] IPC-6013 Class 2 or Class 3
- [ ] Material callouts for polyimide, adhesiveless base, coverlay and no-flow prepreg where they apply
- [ ] Clear layer names, so the flex copper, coverlay and stiffener cannot be confused with rigid solder mask and legend

## References

Cited for background only. Confirm the applicable revision on your drawing.

- IPC-6013: Qualification and performance specification for flexible and rigid-flexible printed boards
- IPC-2223: Sectional design standard for flexible and rigid-flexible printed boards
- IPC-4203: Cover and bonding material for flexible printed circuitry
- IPC-4204: Flexible metal-clad dielectrics for use in fabrication of flexible printed boards
- IPC-A-600: Acceptability of printed boards
- IPC-6012: Qualification and performance specification for rigid printed boards (Class 2 and Class 3)

Canonical source: [https://www.elcirvo.com/insights/rigid-flex-pcb-design-dfm-pitfalls/](https://www.elcirvo.com/insights/rigid-flex-pcb-design-dfm-pitfalls/)

Quote and file upload: [https://www.elcirvo.com/quote](https://www.elcirvo.com/quote) · [sales@elcirvo.com](mailto:sales@elcirvo.com)
