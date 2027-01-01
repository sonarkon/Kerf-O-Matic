![Kerf-O-Matic – laser-cut living hinges for cylinders and lampshades](readme-banner.png)

A browser tool for laser-cut kerf bending (living hinge) patterns, made for **cylinders and pendant lampshades**. Everything is metric and runs in a single HTML file – no install, no build step, nothing is uploaded.

**Live:** https://sonarkon.github.io/Kerf-O-Matic/

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/S7Z228X1UL)

![Creative mode with bands and a wave modulator](kerf-o-matic-2d.jpg)

## Contents

- [Quick start](#quick-start)
- [Modes](#modes) – Simple · Creative · Test Pattern · Lamp
- [Board and cylinder](#board-and-cylinder)
- [Preview](#preview)
- [Bendability estimate](#bendability-estimate) · [Material limits](#material-limits)
- [Export and files](#export-and-files)
- [Tips for acrylic](#tips-for-acrylic)
- [Run locally](#run-locally) · [Version](#version) · [Credits](#credits) · [License](#license)

## Quick start

1. Enter the **width (= circumference)** and **height** of the board – or the diameter you want, and the width is calculated.
2. Choose the **material** and its **thickness**, then a **shape** and the **slot** values.
3. Check the **bendability** on the right and the preview (try *3D* and the lamp button).
4. Cut a few **test strips from this design** to find the laser settings and check that it holds.
5. **Save SVG** and cut. For a lamp, switch to **Lamp** and save the complete cut set.

Every section has a **↺** button that resets just that section to its defaults (for example only the lamp settings); *Reset settings* at the bottom resets everything.

## Modes

| Mode | What it is for |
|---|---|
| **Simple** | One even pattern across the board. |
| **Creative** | Bands and modulators for lampshade designs on the same slot grid. |
| **Test Pattern** | Labelled test strips from your design: find the laser settings, check the design, calibrate the material. |
| **Lamp** | The parts for a lamp around the Simple/Creative shade: E27 pendant, Astera Titan or Helios Tube. |

### Simple

- **Shapes:** pill (one closed path with true arcs), **dogbone** (round relief holes at the slot ends), **S-slot** (constant width, exact arcs), line, meander, ellipse, rectangle, diamond, hexagon, chevron, cross.
- **Slots:** length, width, vertical and horizontal gap.
- **Vertical offset:** top-aligned, centered (top and bottom edges mirror each other) or a custom value.

### Creative

Everything from Simple, plus per-slot variation on the same grid, so the shade still bends evenly:

- **Bands** – horizontal zones from top to bottom, each with its own shape and optional slot size (mix pill, dogbone, S-slot …).
- **Modulators** – a source drives a slot property:
  - sources: linear gradient (any angle, optionally mirrored), radial, waves, noise, or a greyscale **image**;
  - targets: slot width, slot length, **vertical shift** (moves each slot up or down – with noise the bridges get an irregular, organic rhythm; slots in a column always keep the minimum gap), remove slots, swap the shape;
  - they stack from top to bottom with adjustable strength.
- Drag a band or modulator by its header to reorder it (or use ↑ / ↓); click the header to collapse or expand it.
- ⧉ duplicates a band or modulator; the checkbox in a modulator's header switches it off for a moment without deleting it.
- With **Seamless** on, radial, waves and noise wrap around the cylinder, so the design continues across the glue seam.
- **Image source:**
  - *Stretch*, *Fit* (no distortion), *Fill* (cropped) or *Tile* (whole tiles around the cylinder with *Seamless*); outside a fitted image the modulator has no effect.
  - A preview in the board's proportions shows the image as it reaches the pattern (levels, blur, invert) – drag it to move it, use the wheel or the *Size* slider to scale it.
  - *Levels*: a histogram of the image with markers for black point, mid-tones (gamma) and white point – drag them to spread a flat photo over the full range; double-click resets.
  - *Blur* (mm) smooths out single pixels.
- Strength, threshold, angle, phase and the radial centre are sliders with their value next to them.
- An image is stored (downscaled) with the design, so it reloads completely.

### Test Pattern

Click **Test strips from this design** (next to the bendability values in Simple, Creative and Lamp), then work through the kinds of test in this order:

1. **Laser: find speed and power** – one small card (about 70 × 65 mm) instead of whole strips: speed from left to right, power from top to bottom, both engraved. Every field has a few short slots with the slot width and the bridges of your design. In the LightBurn project every field is a layer with its speed and power already set; in the SVG it is a colour and layer of its own to set by hand. Click the best field in the app – the fastest one whose pieces fall out on their own with clean bridges, or one step slower for reserve – and its values become the setting for this material, thickness and laser power. If no field cut through, *Make a slower card* continues below the slowest speed. If the pieces are cut but stick because the plastic melted (typical for PETG), check the lens and the air assist. No cut goes above the *highest power allowed* (90 % by default, which spares the laser tube).
2. **Check this design** – one strip cut out of your design where the strain is highest (with its bands, modulators, wall slots and the gap *Seamless* gives it). The app names the diameter it has to survive and where its limit is expected.
3. **Calibrate the material** – a pattern chosen so that the strips should fail at about Ø 25–90 mm, where everyday objects are at hand. It depends only on the kind of material and the thickness, so the results stay valid whatever you design.

**Own series** varies one value of your choice. *Back to the design* returns to where you came from. Strips get higher on their own when long slots need it (in an own series the app warns instead).

- **Own series:** strips that vary one value (horizontal gap, slot length, vertical gap or slot width) from *From* to *To*; *Count* can also be 1.
- Each strip is engraved with the varied value, all slot values (`Pill L 20 W 2 Gap V 4 H 2`), the laser settings (`90% 23mm/s 1x 90W`, can be switched off; they come from the *Cutting* section and are what the LightBurn export uses – with an SVG, set the same values in your laser software) and the project name – lines shrink to fit, and wrap on short strips.
- The panel lists the smallest inner diameter per strip that should stay within the material's “good” range.
- **Calibrate the material:** bend every strip around smaller and smaller round objects and enter the inner Ø at which it cracked, turned white or stayed bent (or *held*). The app turns that into strains with the same estimate it uses everywhere: *max* is 90 % of the weakest strip's strain, *good* 60 %. *Save as my material* stores the limits as an own material, so bendability and **Optimize** work with your sheet and laser instead of datasheet values. At least 3 failed strips are recommended; the app warns if there are fewer or if they disagree by more than 1.5×. Measurements stay in the browser.

### Lamp

![Lamp mode: the assembled pendant in 3D, exploded, with the light on](kerf-o-matic-lamp.jpg)

Parts for a **pendant lamp with an E27 socket** around the shade from Simple or Creative (whichever was used last):

- **Parts:** a list like the bands – by default a spider at the top and a ring at the bottom. Each part is a spider with socket hole, disc with socket hole, disc or ring, sits at the top or bottom and can be moved inward by an **offset**, or sits in the **middle** of the shade and stays there when the height changes; add more parts (for example stiffening rings in long lamps), drag, collapse, duplicate or delete them. The socket hole defaults to Ø 40 mm (E27 shade ring – check yours, 40–42 mm is common).
- **Adjustable:** inner Ø of the rings (empty = as wide as the spider's rim; choosing an Astera tube sets it so the rings fit around the tube's end caps), spokes, spoke and hub width, rim width of the spiders, fit clearance; kerf compensation applies.
- **Attachment** – set per part. At the end (offset 0):
  - **Glued in** – the part sits inside the cylinder.
  - **Tabs & slots** – the shade gets tabs on that edge (edge slots under a tab are left out); the part sits on the end with matching slots. The tabs also appear in the Simple/Creative shade file while *Cut Lamp tabs* (under Output) is on – turn it off when you are not making a lamp. The Lamp mode always adds them.
  - **Edge interlock** – no extra tabs: the part gets curved slots on the wall's exact curvature for the wall pieces between the open edge slots and reach through those slots to an outer rim. Needs open edges whose slots are at least one material thickness deep. The part slides down the wall pieces until the first horizontal bridge stops it – the app places it there (in 3D and for the diffuser too), which looks good and makes the lamp stiffer. With *wide fingers* (on for new designs) the short edge slots stay closed and the long ones get wider down to where the short ones would end: half as many slots in the parts, each about twice as wide, so they drop out more easily, and shoulders that stop the part at the same depth. With a cut order against heat, neighbouring slots in the part are never cut right after each other.
- **With an offset** the part sits inside the tube (no outer rim) and is either **glued in** – *Engrave part positions on the shade* (under Output) engraves a line at its height on the shade, only on the material between the slots – or held by **tabs through the wall**: the part gets tabs reaching through matching slots cut into the shade; pattern slots crossing them are shortened above and below, so only a narrow solid band stays around each wall slot (rigid in the Flex view).
- … or by **fingers in the pattern slots**: one finger in every pattern slot (pill, rectangle, dogbone) whose straight part spans the part's height. They keep the part centred, but the slots are longer than the part is thick, so it can slide. With *Rest on a bridge* (on when you choose fingers) the app moves the part to the nearest height where at least three fingers, spread around the shade, sit just above the end of their slots: the bridge there carries the part. Otherwise the panel reminds you to glue it as well. It also warns about fingers narrower than 1.5 mm.
- The panel warns when a part leaves the shade or two parts overlap.
- **Diffuser:** an engraved ring groove in the parts holds a rolled-up diffuser (paper, thin plastic) – set the groove width and its distance to the shade; the engraving power sets the depth. Parts between others get the groove on both sides: the second one is on the layer *Engrave – back side*, which comes after the outer cut – leave the parts in the sheet, flip them in their opening and run that layer. The panel lists the sheet size of each diffuser section (with a glue overlap and the groove depth); *Cut diffuser sheets* (under Output) adds them on their own layer for cutting separately. In 3D the groove is recessed into the parts (about a third of the thickness deep, on the side towards the diffuser) and the diffuser shows as a translucent cylinder that glows with the light on; the STL/OBJ assembly keeps the parts without the groove.
- **2D view and SVG** contain the complete cut set – the flat shade plus the parts. Each part gets the project name (if set) and its own name (number, end and offset, e.g. `Living room · 3 TOP 60`) engraved along an arc at the bottom, and a short tick at the top where the shade's seam goes – both inside the widest ring of material that no hole, window, slot or groove touches, so nothing is engraved over the pattern (without room, or with *Engrave part names and seam tick* under Output turned off, the name stays on the *Parameters* layer, like the diffuser numbers). In the SVG the shade and every part are each **one group** (e.g. *Part 2 · Top +60 mm · Ring*) with their engraving, cuts and outline inside – select one to cut it on its own.
- **Light inside:** a bulb in an E27 socket, or an **Astera Titan Tube** (1035 mm) or **Helios Tube** (550 mm) ¹. The app places the top and bottom spider (or disc) so the distance fits the tube, adjusts the shade's height if the tube does not fit, and shows the tube in the 3D view and the drawing:
  - Both parts are **plugged into the wall** by default (tabs through slots), so the lower one cannot fall out. With screws and a plastic shade the lower slots are a little taller, so the shade can expand when it gets warm.
  - **Parts pushed onto both ends, resting on the upper cap** – edge interlock at the top and bottom, glued in, so the outer rims hold the shade together. The upper spider lies on the upper cap (hole for the hook, smaller than the cap); the tube hangs on its own hook and goes in from below through the lower part, which guides the lower cap. No screw. How deep the parts sit follows from the pattern: *Fit the slot length* changes it slightly so the lower part meets the cap.
  - **Shade rests on the upper end cap** – the tube hangs on its own hook, screwed straight into the cap; the upper spider lies on the cap (hole for the hook, smaller than the cap) and carries the shade on tabs through the wall, a ring guides the lower cap. Pull the tube out downwards to charge it, no screw to undo. The panel checks the hole, the attachment and that the ring sits at the cap.
  - Or hold the tube at one end only and let it run through the other parts – a **ring**, or a spider with *Tube passes through* (spiders in the middle always do). Screwed on at the bottom only, one screw frees the shade from the tube, for example for charging. The tube may then be longer than the shade, and the panel says how far it sticks out.
  - **M5 screws in the end caps** – the parts sit on the outside of the caps, their inner faces exactly one tube length apart, with a Ø 5.5 mm hole in the middle for a screw into the cap's thread.
  - **End caps pushed through the holes** – each part grips the middle of its cap (Ø 43–43.4 mm). This only centres the tube; secure it against sliding out.
  - The tubes get up to 70 °C hot outside. Astera says not to cover the light, to use it only where it is ventilated, and to add a second, independent attachment when hanging it. Measure your own tube before cutting, including the depth of the thread.
  - ¹ Length and Ø: [Titan](https://astera-led.com/wp-content/uploads/FP1_Titan-Tube_Datasheet_V3.pdf) and [Helios](https://astera-led.com/wp-content/uploads/FP2_Helios_Tube_Datasheet_V3.pdf) data sheets. Cap length 14 mm: Astera's STEP model (Titan), measured in the data sheet's drawing (Helios). The STEP model shows Ø 42.4 mm for the Titan's caps, the data sheet 43.4 mm. Not affiliated with Astera.
- **3D view** shows the assembled lamp with the light at the socket; the **Explode** slider lifts the parts off.
- **Drawing** (next to 2D and 3D) is a dimensioned technical drawing on one sheet: side view (height, outer Ø, the parts' positions, parts inside the shade dashed), top view (outer and inner Ø, socket hole), a pattern detail (slot length and width, vertical gap and bar, enlarged), a 3D view, an exploded view, the cut parts – the board (turned lengthwise when tall) with the parts and diffuser sheets in rows below it, each dimensioned, inside a dimensioned rectangle showing the material this layout needs and a title block (project, material, shade, flat board, pattern, parts list, bend values of the closed shade – strain, material limit, minimum inner Ø –, date and version). Choose the paper format (A4 – A1): every view drawn to scale gets the largest standard scale that fits (1:1, 1:2, 1:2.5, 1:5 …, or enlarged 1.5:1 … for the pattern detail), shown in its title and next to its scale bar; all dimensions carry their unit. A tall, slim lamp is drawn broken in the side view: the ends and every part, each with a little of the shade around it, with a break for each plain stretch between (dimensions in real length); in the exploded view every part, also one deep inside the shade, comes out past its end. A QR code in the title block opens the lamp in the web app: the link carries the settings, compressed (designs with an image modifier get none – images are too large for it). The side and top views are parallel projections of the 3D model with edge lines. *Save PDF* writes a vector PDF in the chosen paper format – print it at 100 % and the scales hold. *Save PNG* exports it at 3200 × 2260 px on white or, with *Transparent*, on a transparent background.
- **STL/OBJ** export the whole assembly.

![Drawing view: dimensioned sheet with side and top view, pattern detail, 3D and exploded view, cut parts and title block](kerf-o-matic-drawing.jpg)

## Board and cylinder

- **Cylinder sizing:** enter the inner, mid-plane or outer diameter; the width (circumference) is calculated on the material's mid-plane.
- **Target arc** (Simple/Creative): for a kerf that is not a closed cylinder, enter the angle and the inner radius – *Set width and Bend for this arc* makes the board width the arc length (on the mid-plane) and sets **Bend** to the angle, so the bendability values and **Optimize** refer to that arc (e.g. 90° around an inner radius of 40 mm → 65.2 mm wide at 3 mm).
- **Seamless:** adjusts the horizontal gap so an even number of columns fills the circumference – the pattern continues across the glue seam. Without side margins and with no seam joint, a glue tab or the pattern join, the seam runs through the middle of a slot column: both edges end in half slots that become whole slots when glued, so no thin half-bar strip is left at the edge to break.
- **Seam joint:** a glue tab past the circumference, finger joints (fingers on one edge, matching notches on the other; a full bar stays at the edge they hang on), a **dovetail** joint (trapezoid tails on one edge, wider outside, snap into matching sockets on the other, with 0.1 mm play – the seam holds without glue; about 3× the material thickness deep), or a **pattern join**: the seam runs through the pattern – along the middle of the first two slot columns, switching once per row, so no thin half bars are left – so both ends get fingers one column wide and one row high that interlock and the pattern continues across the seam (glue the fingers; needs *Seamless*, side margins are ignored).
- **Open edges** (on by default): slots run out through the top and bottom edges, so no continuous solid strip is left. When off, slots that would cross an edge are left out; the strip that remains bends like the uncut board (strain = thickness ÷ mid-plane diameter), which the bendability estimate counts and warns about.
- **Kerf compensation:** slots are drawn smaller and the outline larger by half the laser kerf, so the cut part has the nominal size.
- **Cut order:** *laser software* (the default – it decides the order itself), zigzag, **columns in 2 or 3 groups** (1, 4, 7 … then 2, 5, 8 … – each column's neighbours are cut a whole pass later; with 3 groups the heat build-up drops to about a third of the zigzag for hardly any extra travel), or **spread out** – a simple heat model: every cut leaves heat in proportion to its length, which spreads to its surroundings and fades with time; the next cut goes where it is coolest. **Priority** chooses *Coolest* (most travel), *Balanced* or *Short travel*; a line below (also for the groups) shows the travel and the heat build-up compared with zigzag (e.g. “Travel 12 m (zigzag 9.5 m) · heat build-up 10 % of zigzag”). The SVG lists the cuts in this order; laser software that optimises the path itself has to keep the file order – the app reminds you as soon as you choose an order: turn off path optimization in your laser software (LightBurn: *Optimization Settings → Optimize Cut Path*).
- **Cut preview** (under the cut order, in every mode): a slider and ▶ play button step through the cuts in that order – done cuts in red, the current one highlighted with the jump from the previous one, and – with the thermometer button at the top right – the heat of the model as a warm overlay, to compare zigzag and spread out; the outer contour comes last.
- **Laser and cutting time:** enter your laser's power in watts (default 90 W); the app suggests speed and number of passes for the material and thickness and estimates the cutting time from the cut length, the travel (300 mm/s) and the passes – so you also see what a cut order costs. Type your own speed, passes or power to override; they are remembered in the browser per material, thickness and power. The suggestions are starting points for CO₂ lasers, interpolated from published tables: acrylic, wood and MDF at 90 % power (3 and 5 mm, 40–150 W⁸), PETG at 65 % (2 and 3 mm, 80–300 W¹⁰, slowed down to match our own test: 10 mm/s for 3 mm at 90 W). Engraving and slowing down in corners are not included.
  - **Acrylic:** one strong, rather slow pass gives the clear, polished edge; several passes make it matt or stepped. Strong air makes it a little milky⁹ – on machines where it cannot be adjusted, leave it on anyway: it keeps flames down and protects the lens. Against heat in dense patterns use the cut order, not more passes.
- **Sheet:** enter the size of your sheet; the app says whether the design fits, fits turned by 90° or has to be split up. *Arrange on the sheet* places the board and the lamp parts one by one (turned by 90° where that helps, 5 mm apart) and repeats the design as often as you like – 0 copies means as many as fit. The 2D view, the SVG and the cutting time then show the whole sheet; if you need more copies than fit, the file holds one full sheet and the app tells how many sheets it takes. Diffuser sheets are another material and stay below the sheet. The laser's bed (default 1140 × 800 mm) limits the usable area; sheet and bed are kept in the browser.
- **Undo / redo:** ↶ ↷ at the top or Ctrl/Cmd + Z and Ctrl/Cmd + Shift + Z, for all design settings (up to 100 steps, until the page is reloaded).
- The SVG lists the layers in laser order: engrave first, then the inner cuts, the outer contour last – so the part stays in place until it is finished.
- Side margins, optional outer border, 90° rotated output.

## Preview

- **2D / 3D** switch at the top left.
- At the top right:
  - **Bend** (Simple/Creative) – the angle the board's width is bent to, from 0° (flat) to 360° (a closed cylinder); also used for the bendability estimate and the STL/OBJ export.
  - **Explode** (Lamp, 3D) – lifts the lamp parts off the shade.
  - **Lamp** – glowing slots on a dark background, in 2D and 3D.
  - **Flex** (bent-strip icon) – strain heatmap per slot: good / borderline / too high / rigid.
  - **Heat** (thermometer) – the heat of the cut order during the cut preview.
- **3D** shows the extruded part with its real thickness – the same closed solid as the STL/OBJ export. Acrylic is semi-transparent, wood is opaque. Drag to orbit, right-drag to pan, wheel to zoom. three.js is loaded only when 3D is opened.

![3D preview: a board bent half way with the Flex heatmap – three bands (pill, diamond, dogbone) and a wave modulator on the slot length make good, borderline, too high and rigid zones](kerf-o-matic-3d.jpg)

## Bendability estimate

Strain in the twisting bridges between the slot columns, computed for every slot-to-slot link and scaled with **Bend** (360° = closed cylinder, 180° = half the curvature). The panel shows the maximum strain and the smallest inner diameter that stays “good” for the chosen material. **Max. bend (good)** turns that into an angle: how far this board can be bent and stay good (its width as an arc of the smallest good radius) – handy when the kerf is for something other than a closed cylinder.

It is a rough guide based on Saint-Venant torsion and does not replace a test cut.

**Lamp tabs:** with open edges, the edge slots under each tab are left out, so the wall stays solid there. The Flex view shows that zone as rigid – opaque as deep as no column has a slot, then fading out where only some columns are solid – and the panel names the flat facet it forms (≈ tab width² ÷ (4 × diameter)).

**Optimize** appears when the strain is borderline or too high. It first turns on *Open edges* if solid strips along the edges would limit the bend, then moves parts held by tabs through the wall (up to half a row up or down) to where their wall slots cost the least bending – the position matters a lot – and only then lengthens the slots just enough to reach “good” (up to half the board height, as long as the slots still interlock) and, if that is not enough, shortens the vertical gap (down to 1.5 mm). In Creative mode, band slot lengths and slot-length modulators scale along. Thickness and diameter are never changed. The panel lists what was changed, with **Undo**; if “good” is out of reach, it names the inner diameter that would work.

**Thickness** enters in two ways:

- **Bridge cross-section** (the main effect): each bridge is a small bar, as wide as the gap between the slot columns and as thick as the material. In torsion the *shorter* side of that cross-section governs the strain. While the material is thinner than the bridge is wide, the strain grows almost in proportion to the thickness; once it is thicker, the bridge width governs and more thickness adds little strain – the shade mainly gets stiffer.
- **Reference diameter**: everything is computed on the mid-plane (inner Ø + thickness), which links the width (circumference) to the diameter.

Example with the default pattern (2 mm bridges, inner Ø 44.7 mm, acrylic):

| Thickness | Strain | Smallest “good” inner Ø |
|---|---|---|
| 1 mm | 0.98 % | 57 mm |
| 2 mm | 1.42 % | 83 mm |
| 3 mm | 1.78 % | 103 mm |
| 4 mm | 1.95 % | 112 mm |
| 6 mm | 2.06 % | 117 mm |

Not modelled: forces – how hard the shade is to bend and how strongly it springs back – which grow with thickness.

### Material limits

Each material has two strain limits: up to **good** the hinge should bend reliably, up to **max** it is borderline, and above that it will probably crack. The limits are shown under *Material*.

| Material | Good ≤ | Max | Reference point |
|---|---|---|---|
| Acrylic (PMMA) | 0.8 % | 1.5 % | breaks at about 4–6 % (cast, datasheets¹); craze tests bend it to 0.5–1 %² |
| Plywood | 0.5 % | 0.8 % | breaks at about 0.75–0.8 % (bending strength ÷ stiffness³) |
| PETG | 1.5 % | 2.5 % | yields at 4 % (Vivak, ISO 527⁶) and only breaks above 35 %, so it bends rather than cracks; the limits stay well below yield, as the twisted bridges also creep when warm |
| MDF | 0.4 % | 0.8 % | breaks at about 0.85–1.1 % (bending strength ÷ stiffness³ ⁵); fibres bond only weakly, so twisted bridges fray |

**These are estimates, not tested hinge values.** They are derived from published material data: the limits stay below the strain at break and, for acrylic, near the strain where crazing (fine cracks) becomes a concern. No source gives allowable strains for laser-cut hinges directly, and the data come from bending tests, while the bridges of a hinge twist. Grade (cast vs. extruded acrylic), plywood quality and glue, grain direction (slots across the face grain bend better), temperature and the laser settings all change the real limit. In practice wood is also more forgiving than acrylic, which is brittle and sensitive to notches.

Sources:
1. Cast PMMA datasheets: [APSO PMMA GS](https://www.apsoparts.com/media/downloads/asset//std.lang.all/0_/en/PMMA-GS_00_007-00_EN.pdf) (4 %, ISO 527), [Polycast](https://modernplastics.com//wp-content/uploads/2015/03/Polycast-Perfume-Resistant.pdf) (6 %, ASTM D638)
2. Solvent-crazing test at 0.5 / 1.0 % outer-fibre strain: [J-STAGE](https://www.jstage.jst.go.jp/browse/koron1944/23/257/_contents)
3. Modulus of rupture and elasticity of wood-based panels: [Journal of Wood Science](https://jwoodscience.springeropen.com/articles/10.1007/s10086-017-1632-5/tables/4)
4. Torsion design of lattice hinges (acrylic data from MatWeb, 60 % of the torsional yield stress for repeated bending): [DefProc](http://marksabino.com/defproc/blog/2011/laser-cut-lattice-living-hinges/)
5. MDF datasheets (EN 622-5 minimum values for thin boards: 23 N/mm², 2700 N/mm²): [Kastamonu MEDEPAN](https://www.kastamonuentegre.com/uploads/2023/01/004-ts-eng-001-2-medepan-technical-specifications.pdf), [Swiss Krono](https://www.swisskrono.com/pl-en/products/interiors/mdf-boards/technical-data/), [Pfleiderer](https://www.pfleiderer.com/file_pim/Dokumente/technical-data-styleboard-mdf-plus-im0016459.pdf)
6. PETG sheet datasheet: [Vivak (Exolon Group, 2022)](https://www.materialfactory.de/_upl/_artikel/petg_vivak_datenblatt.pdf) – strain at yield 4 %, elongation at break > 35 %, E 2020 MPa, Vicat 80 °C, max. service temperature 65 °C
7. Fire behaviour of PLEXIGLAS (B2 to DIN 4102, class E to EN 13501): [Röhm, Brandverhalten](https://www.materialfactory.de/_upl/_artikel/211_10_de_das_brandverhalten_von_plexiglas-7.pdf)
8. Cutting speeds by laser power: [GWEIKE, CO₂ laser cutting parameters guide](https://www.gwklaser.com/co2-laser-cutting-parameters-guide.html) (“best speed”, 90 % power)
9. Acrylic in one pass and with little air: [Trotec, material handling acrylic](https://www.troteclaser.com/en/helpcenter/materials/material-usage-hints/material-handling-acrylic)
10. PETG cutting speeds: BRM Lasers' values as listed by [EngraveSettings](https://engravesettings.com/material/plastic-petg/) (e.g. 3 mm: 16 mm/s at 80 W, 18 mm/s at 100 W, 24 mm/s at 150 W, 70–80 % power); same range, one pass and strong air: [HF Laser](https://www.hflaser.com/perfect-laser-settings-for-cutting-acrylic-petg-more-cheat-sheet.html) (3 mm: 15 mm/s with 40–60 W)

**Own materials:** *Duplicate to edit* copies the selected material; you can then rename it and set your own limits – ideally by [calibrating with test strips](#test-pattern). Own materials are kept in the browser and saved with every design, so a loaded SVG/OBJ/PNG brings its material along.

**PETG** melts and strings more easily than acrylic under a CO₂ laser: cut it in one pass with moderate power (the edge stays slightly frosted¹⁰) and spread the heat with the cut order (e.g. *Columns in 3 groups*); it melts instead of evaporating, so the air has to blow the melt out of the cut. In first tests at 90 W (3 mm), 65 % at 10 mm/s in one pass worked best; more power or more passes only melted more. Wide openings help most: pieces 4 and 5 mm wide came out easily after bending the cold sheet gently, 2 mm ones often stuck. In a lamp it is only good up to about 65 °C – use LED bulbs. Fire class: the Vivak PETG sheet the limits come from is **B1** (DIN 4102, flame-retardant, 0.6–12 mm⁶), while standard acrylic is B2 (normally flammable⁷) – worth knowing for lamps in public spaces; check the datasheet of the sheet you buy.

## Export and files

The **Save** button exports in the format chosen from its menu:

| Format | Content |
|---|---|
| **SVG** | The cut file for the laser (true size in mm). |
| **LightBurn** | A ready-made project (`.lbrn`) with named layers, power, speed, passes and the cut order – see [below](#lightburn-project). |
| **STL** / **OBJ** | A closed 3D solid with real thickness, bent as set with *Bend* (Lamp: the whole assembly). Zero-width cuts get a 0.2 mm kerf; OBJ has welded vertices for Blender. The bend follows the circle within 0.01 mm, so small parts for 3D printing come out round too. |
| **PNG** | A mask texture (white = material, black = hole), the size in mm in the file name. Simple: a seamless, square 2048 px tile of the pattern. Creative: when the design only changes from top to bottom (bands, gradients and waves at 90°), a stripe of two columns over the full height that repeats around the cylinder (`_stripe_`); otherwise the whole board (`_texture_`, seamless around with *Seamless* on). |

**All parameters are saved with the design** – in the file name, as a *Parameters* layer and as metadata. **Load** restores a design from a saved SVG, LightBurn, OBJ or PNG file (STL cannot hold the parameters). An optional **project name** becomes the file-name prefix and the first line of the parameter layer. Below the parameters, the SVG also carries a **QR code** that opens the design in the web app (not for designs with an image modifier).

### SVG layers

| Layer | Colour | Use |
|---|---|---|
| Cuts | red | cut |
| Outer border | red | cut |
| Engrave | black | engrave (labels on test strips and lamp parts) |
| Parameters | blue | information only – turn its output off in your laser software, or save with the layer hidden |

### LightBurn project

Choose **LightBurn** in the save menu and open the `.lbrn` file in LightBurn. The layers run in this order:

| Layer | Contents | Settings in the file |
|---|---|---|
| Engrave lines | position marks, part names, test strip labels (single-stroke letters, no font needed) | estimated: 20 % power, lines about 0.3 mm deep |
| Engrave groove | diffuser groove, filled | estimated: 40 % power, about a third of the thickness deep |
| Cut slots, Cut outline | slots first, outlines last | speed, passes and power from the *Cutting* section |
| Groove, back side · Diffuser | separate jobs: flipped parts, other material | output off; the diffuser layer has no suggested values |
| Info | sheet outline and names | tool layer, never cut |

- **Check power and speed before you start.** They are guide values for a CO₂ laser of the power you entered; the engraving values are only estimated from the cutting energy. The file name ends with that laser power (`…_90W.lbrn`). The app shows this while LightBurn is the chosen format, and the file carries the same notes for LightBurn to show when it opens.
- Each lamp part is a group of its own. Without *Arrange on the sheet* the design sits 5 mm from the lower left corner of the bed; with it, the sheet starts at the corner.
- With a **cut order** chosen, the file turns path planning off so the order stays; with *Laser software*, LightBurn plans the path.
- Kerf compensation is already in the drawing – leave LightBurn's kerf offset at 0.
- **Load** opens the file as a project again. The settings are also in the project notes, as a link, so a file saved again by LightBurn (`.lbrn` or `.lbrn2`) should load too, as long as that link stays in the notes. Changes made in LightBurn itself are not taken over, and designs with an uploaded image have no link.
- There is no official description of the format, but LightBurn [says](https://forum.lightburnsoftware.com/t/is-lightburn-file-format-lbrn2-documented-or-open-sourced/56221/2) `.lbrn` was made readable so that people can create such files themselves. The export follows files written by LightBurn and the exporter of [msr-boxmaker](https://github.com/Multipad-cyber/msr-boxmaker) (MIT); the letters are the Hershey Simplex font. Licences: [THIRD-PARTY-NOTICES.md](THIRD-PARTY-NOTICES.md).
- LightBurn is a trademark of its owner. Kerf-O-Matic is an independent project, not affiliated with or endorsed by LightBurn Software.

## Tips for acrylic

- Cast acrylic (GS) tolerates more bending than extruded (XT).
- Bending with a heat gun or in an oven (~90 °C) greatly reduces the residual stress.
- Round slot ends (pill, dogbone) are less prone to cracking than pointed ones.
- Use **LED bulbs** in acrylic lamps – acrylic softens at about 80 °C (Lamp mode shows this next to the bendability values).
- Cut a few test strips first; the bendability estimate is only a guide.

## Run locally

Open `index.html` in any modern browser. The 3D view and the STL/OBJ export load small libraries from a CDN on first use; everything else works offline.

## Version

The footer of the app shows the version – the date of the last update (e.g. *v2026.10.16*). It is also stored in every saved file (metadata and the last line of the parameter layer), so you can tell which version a design was made with.

## Credits

Inspired by [KerfSmith](https://kerfsmith.com/web-app.html).

## Support

If Kerf-O-Matic is useful to you, you can buy me a coffee:

[![ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/S7Z228X1UL)

## License

MIT – see [LICENSE](LICENSE).
