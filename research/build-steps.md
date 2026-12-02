# Sklar SuperSomething V2 (M-L) build steps, torques and tools

Researched 2 Dec 2026. All sources accessed 2 Dec 2026. Primary sources only: SRAM/Zipp manuals (docs.sram.com, sram.com PDFs), sklarbikes.com, Park Tool repair help, milkit.bike. Facts already held in `research/build-list.md`, `research/zipp-303-xplr-s-sklar.md` and `research/zipp-sc-sl-seatpost-sklar.md` are reused, not re-researched.

Anything marked **Unverified** was not confirmed from a primary source. The full list is at the end.

## Sources (labels used below)

- **[UM]** SRAM Road AXS and XPLR AXS user manual (covers ED-RIV-E1): https://docs.sram.com/en-US/publications/6TmfV97fHWv8kvGXVegoTy
- **[BM]** SRAM HRD Brake Hose Shortening and Bleed Manual: https://docs.sram.com/en-US/publications/2wamQedjkGP8QebD5HQiiC
- **[SM]** SRAM Road AXS and XPLR AXS Disc Brake Service Manual: https://docs.sram.com/en-US/publications/3AypAkC43AlFBouXgIFsDD
- **[CH]** SRAM Chains manual: https://docs.sram.com/en-US/publications/6sfLCOGTn6FE98W8vXLqm0
- **[SPC]** 2026 SRAM Spare Parts Catalog, Rev C, p. 26 "RED FORCE RIVAL E1 AXS CALIPERS": https://www.sram.com/globalassets/document-hierarchy/spare-parts/spare-parts-catalog/2026-sram-spare-parts-catalog.pdf
- **[ZW]** Zipp Road Wheels user manual: https://docs.sram.com/en-US/publications/6s97VpCp9fBhUto8eMea31
- **[ZS]** Zipp Stems and Drop Handlebars user manual, 95-6518-000-100: https://www.sram.com/globalassets/document-hierarchy/user-manuals/zipp/stems-and-bars/zipp-stems-and-drop-handlebars-user-manual.pdf
- **[ZP]** Zipp seatpost manual, 95-6818-001-000 Rev C: https://www.sram.com/globalassets/document-hierarchy/user-manuals/zipp/stems-and-bars/95-6818-001-000-rev-c-user-manual-zipp-seatposts.pdf
- **[SK]** Sklar FAQ torque chart: https://www.sklarbikes.com/faq
- **[SH]** Sklar headset page: https://sklarbikes.com/collections/soft-goods-accessories/products/sklar-headset
- **[PH]** Park Tool, threadless headset service: https://www.parktool.com/en-us/blog/repair-help/threadless-headset-service
- **[PC]** Park Tool, fork steering column length and sizing: https://www.parktool.com/en-us/blog/repair-help/fork-steering-column-length-and-sizing
- **[PS]** Park Tool, star nut installation: https://www.parktool.com/en-us/blog/repair-help/star-fangled-nut-and-expansion-plug-installation
- **[SP]** Shimano SPD pedal dealer's manual DM-MAPD001-07: https://si.shimano.com/en/pdfs/dm/MAPD001/DM-MAPD001-07-ENG.pdf
- **[MK]** milKit FAQ: https://milkit.bike/en/pages/faq

How the docs.sram.com manuals were read: the pages are JavaScript apps, but the whole manual is in a `manual-data` JSON block in the HTML. Torque values are image captions in that JSON, so a plain text fetch misses them.

## Answers to the specific questions

**(a) Rival AXS E1 caliper bleed port: threaded bleed screw, bled with SRAM's "Bleeding Edge Bleed Procedure", threaded-port branch.**

- [SM] exploded view, Rival AXS caliper: part 2 is a "Threaded Bleed Port Screw and O-ring". RED/Force instead have a "Bleed Port Plug and Bleed Port Screw". Service step: "SRAM Rival Only: Remove the threaded bleed screw", T10, 1.6 N·m.
- [SPC] p. 26 agrees: the Rival AXS E1 caliper kit (11.5018.065.005) includes a "BLEED SCREW"; RED and Force E1 kits include a "BLEED VALVE AND CAP".
- [BM] "Caliper Identification": a port outside the caliper body bolts and farthest from the hose uses the Bleeding Edge Bleed Procedure. That procedure then splits into "Adapter bleed port" and "Threaded bleed port". The threaded-port picture matches the Rival exploded view.
- So: no Bleeding Edge adapter tool is needed. Two syringes with threaded fittings: one in the lever port (T10 screw), one in the caliper port (T10 screw). Fluid is pushed from the lever syringe, never from the caliper syringe.
- Matching the port by its position is my reading of the two drawings; confirm it against the caliper in hand.

**(b) Spare barbs/olives in the E1 box: Unverified. Part needed: SRAM fitting kit 11.5018.061.000.**

- No SRAM page read lists the contents of the E1 lever/caliper box. A SRAM support article is titled "Why does my SRAM brake hose have a silver fitting installed if the provided spare is red?", which implies a spare is normally provided, but it does not name E1 and returned 403 to a direct fetch: https://support.sram.com/hc/en-us/articles/5927120232475-Why-does-my-SRAM-brake-hose-have-a-silver-fitting-installed-if-the-provided-spare-is-red
- Yes, Stealth-a-majig. [BM]: every SRAM hose with a compression fitting "must use a new SJ (Stealth-a-majig) hose barb and a new, red SJ compression fitting upon reassembly". Old barb and fitting are never reused.
- Part: [SPC] p. 26 lists "DISC BRAKE HOSE FITTING KIT - SHORT NUT (includes 5 threaded hose barbs, 5 compression nuts, 5 red comp olives, 1 T8 TORX) - RED/FORCE/RIVAL AXS 2-PIECE", **11.5018.061.000**. One barb + one red fitting per hose end cut.
- Which end to cut: [BM] says find the compression nut (at the lever or at the caliper) and cut there; never cut at a crimped banjo. The Rival caliper has a compression nut, barb and fitting ([SM] exploded view, parts 15-17). **Unverified** whether the Rival E1 lever end also has one; [SPC] lists a "double compression" hose kit (00.5318.036.000) for these calipers, which suggests it might. Look before cutting.

**(c) Max pressure and sealant.**

- [ZW] hookless chart, "303 XPLR": 40-44 mm **51 psi / 3.5 bar**; 45-54 mm **44 psi / 3.0 bar**; 55-60 mm 36 psi / 2.5 bar. So both the 45 and the 50 are capped at **3.0 bar / 44 psi**. Never exceed the rim sticker or the tyre sidewall either. Same figures as the Zipp FAQ already in `zipp-303-xplr-s-sklar.md`.
- The limit applies to seating too: "the air compressor pressure must not exceed the rim or tire max pressure ratings" [ZW].
- Sealant: **Zipp give no volume for this wheel.** [ZW]: "Install sealant according to manufacturer's specifications". The only Zipp volume table is for wheels with the AXS Wheel Sensor, which the 303 XPLR S does not have.
- milKit's figure: **60-80 ml** per road/gravel tyre, a little more for new tyres, check after the first ride [MK].
- Starting pressures: Zipp point to https://axs.sram.com/guides/tire/pressure [ZW].

**(d) Sklar headset contents: top cap, star nut and compression ring are all included.**

- [SH] text: "Headsets ship with both a 1-1/8" crown race for our steel forks and a 1-1/2" crown race for a carbon or suspension fork and a star nut."
- [SH] annotated photo "Ships w/ all this": top cap, star nut, dust cover, compression ring, upper cup (EC34), lower cup (EC44), 1-1/8" crown race (steel forks), 1-1/2" crown race. Photo: https://cdn.shopify.com/s/files/1/0644/7625/0354/files/R0004248_copy.jpg
- Not included: spacers (the Radon set covers that).

**(e) SRAM bed-in** ([UM] and [BM], same text):

- Before the first ride. Stay seated. Never lock a wheel.
- ~20 times: accelerate to moderate speed, brake firmly down to walking speed.
- ~10 times: accelerate to a faster speed, brake very firmly down to walking speed.
- Let the brakes cool before riding on. "The caliper may need to be re-centered" afterwards.

**(f) DUB torques and preload** ([UM], DUB sections):

- BSA cups: **50 N·m** (443 in-lb), 12-notch external BB tool. Drive-side cup is reverse threaded. Sklar's chart says 40-50 N·m and "Grease threads" [SK].
- Crank bolt: **54 N·m** (478 in-lb), 8 mm hex.
- Preload adjuster, in order: torque the crank bolt first; tap the drive-side arm with a rubber mallet until seated; turn the adjuster toward **+** until it stops or touches the bearing shield; tighten its 2 mm bolt "until the adjuster edges touch" (not a ball-end key, no torque given); rock the arms to check for play.
- Still play: pull the cranks, add grease to the spindle, wind the adjuster fully back, repeat.

## Build steps

Order matters in two places: the crank and cassette must be on before the derailleur (SRAM's Full Mount setup tensions the chain before the mount bolt is torqued), and the steerer is cut last.

### 1. Frame prep and inspection

- Tools: isopropyl alcohol, rag, torch, grease.
- Check on arrival: BB shell faces are bare and square (Sklar faced and chased it), threads clean, head tube bores clean, no paint in the flat-mount bosses, seat tube free of burrs, thru-axles and seat collar in the box.
- No frame saver needed: frames are ED coated (`zipp-sc-sl-seatpost-sklar.md`).
- Dry-fit the bare seatpost ~300 mm deep with bottle cages bolted on, as that note describes.
- If a UDH hanger is fitted, it comes off in step 9.
- Mistakes: skipping the seatpost dry-fit; leaving grit in BB threads.
- **Unverified**: whether Sklar face/ream the head tube and fork crown. [SK] is silent.

### 2. Headset cups, crown race, fork

- Tools: headset press (Park HHP-2 or equivalent), crown race setter (Park CRS-1 or a tube that bears on the race), hammer, grease.
- Cups: press with flat plates, "one cup at a time" when the cups carry cartridge bearings; no cheater bar; check there is no gap between cup and head tube [PH].
- Crown race: use the **1-1/8" (30 mm) race**, not the 1-1/2" one [SH]. Drive it until the sound changes and it sits flat on the crown [PH].
- Grease: bearings and bearing seats. **Do not grease the steerer** or the inside of the stem [PH].
- Stack order, bottom up: crown race, lower bearing, (frame), upper bearing, compression ring, dust cover, spacers, stem [SH photo].
- Mistakes: pressing a cup crooked; fitting the 1-1/2" race; a compression ring upside down.
- **Unverified**: Sklar/Woodman publish no fitting instructions, press-fit dimensions or bearing orientation. Park's generic interference target is cup OD 0.1-0.25 mm over head tube ID [PH].

### 3. Bottom bracket

- Tools: 12-notch external BB tool (SRAM DUB BSA), torque wrench, grease, isopropyl.
- Clean the shell with isopropyl, then "Apply grease to the inside of the frame shell" [UM].
- Take the outer spacers off the cups first: "Failure to remove the spacer(s) will damage the bearings" [UM].
- Non-drive cup in, then drive cup (reverse thread), each to **50 N·m** [UM].
- Then the outer spacers: **2.5 mm left, 5.5 mm right** for BSA 68 Road-Wide [UM spacer chart; same as `build-list.md` §4].
- Mistakes: spacers on the wrong sides; cross-threading the drive cup by turning it the usual way.

### 4. Crank

- Tools: 8 mm hex bit, torque wrench to 54 N·m, rubber mallet, 2 mm hex (not ball-end), grease.
- Grease the spindle where the manual marks it. Keep the blue o-rings seated in the cups as the spindle goes through [UM].
- Sequence and figures: answer (f).
- Note the chainring tooth count now. It decides chain length (step 9).
- Mistakes: setting preload before torquing the bolt; crushing the adjuster with the 2 mm bolt.

### 5. Cassette and rotors on the wheels

- Tools: cassette lockring tool with guide pin (splines at least 7 mm long for XDR), torque wrench, grease.
- Cassette: grease the XDR driver threads, "Grease is critical to prevent the cassette from seizing". Thread on with inward pressure, **40 N·m** [UM]. If it gets stiff after a few turns it is cross-threaded.
- Rotors: tapered side first onto the splines, lockring **40 N·m**, "Do not exceed 40 N·m" [UM; ZW]. The Zipp lockring is the internal-spline type, so the cassette tool fits (`zipp-303-xplr-s-sklar.md`).
- Check the 12 mm end caps are fitted [ZW].
- Keep fingers and grease off the rotor faces; clean with isopropyl.
- Mistakes: dry driver threads; rotor on backwards (check the rotation arrow).

### 6. Tubeless tyres

- Tools: valve core tool, tubeless floor pump or compressor, tyre jack if needed (no metal levers [ZW]), sealant injector.
- Tape is fitted from the factory [ZW]. Valve: slot at the base perpendicular to the tyre bed, press the base down and tighten the knurled nut **finger tight, no tool** [ZW].
- Zipp's hookless method [ZW]: core out; first bead on starting opposite the valve; push beads into the centre channel; second bead on, finishing at the valve; inflate to seat (beads pop); deflate; sealant through the valve; core back in finger tight.
- Pressure: never above **3.0 bar / 44 psi** on either tyre size, seating included. Details in answer (c).
- Sealant: 60-80 ml per tyre, a little more as the tyres are new [MK]. Shake and rotate the wheel to spread it.
- Check rotation arrows, front and rear.
- Measure the mounted 50 before relying on it: ~2 mm spare against Sklar's 52 (`build-list.md` §5).
- Mistakes: seating at high pressure "to make it pop"; a tool on the valve nut.

### 7. Wheels in the frame (front now, rear in step 9)

- Tools: hex key for the axles, grease, torque wrench.
- Grease the thru-axle threads [UM; SK].
- Front: **8-10 N·m**, or the figure etched on the axle if different [SK].
- Rear: leave it for the derailleur procedure. It must be loose by one turn during setup.
- Keep the pad spacers in the calipers until a rotor is between the pads.

### 8. Stem, bar, levers

- Tools: T25, 5 mm hex, torque wrench (low range), friction paste, titanium anti-seize, isopropyl.
- Stem bolts: the Service Course SL uses titanium bolts, "Apply titanium anti-seize to the titanium bolt threads" [ZS]. Clean the steerer, stem and bar contact surfaces with isopropyl, "Do not lubricate the surfaces" [ZS].
- Fit the stem on the **uncut** steerer over the planned spacers for now. The -17° stem is fitted flipped down. Extra spacers go above it until the cut (step 17).
- Bar: friction paste inside the stem, inside the faceplate, and where the bar touches both [ZS]. Faceplate bolts one full turn at a time in a cross pattern, equal gap top and bottom.
- Torque, faceplate and steerer clamp: [ZS] prints **AL 5 N·m (44 in-lb)** and **C 6 N·m (52 in-lb)** for both. Stem, bar and steerer here are all metal, so use **5 N·m**. Sklar's chart allows 5-6 faceplate and 5-7 steerer [SK], so 5 is inside both.
  - **Unverified**: [ZS] does not say whether AL / C refers to the stem, the bar or the steerer.
- Levers: SRAM clamps and bolts only. Friction paste on the inner clamp surface, on every bar, "regardless of handlebar material" [UM]. 5 mm hex, **6 N·m** (53 in-lb) [UM]. Zipp's limit for the bar is 9 N·m [ZS].
- Lever position: bike level; on Rival the middle of the three hash marks on the outboard hood side parallel to the ground; then rotate so the inboard-top grooves are 90° to the bar centreline [UM].
- Before taping, lean on the levers. Any movement: back the bolt off two turns and re-torque [UM].
- Reach adjust: pry off the cover, 2.5 mm hex, stop when it gets stiff [UM].
- Mistakes: paste forgotten under the lever clamps; uneven faceplate gap; grease on the steerer.

### 9. Rear derailleur (Full Mount), chain sizing and joining

One procedure in SRAM's order: Prepare, Hang, Tighten [UM, "XPLR AXS System Installation"]. There are no limit or B screws.

- Tools: 8 mm hex + torque wrench to 35 N·m, chain breaker approved for Flattop, chain link pliers (optional), grease, a charged battery.
- **Chain length: 118 links** for 426 mm chainstay and a 40T or 42T ring (SRAM Full Mount Chain Length Guide, `build-list.md` §8). Re-run the guide if the ring is not 40/42: https://axs.sram.com/guides/fullmount/chain/calculator
  - "Count down from 126 to the number of chain links"; with a 114-link chain "countdown accordingly". Break at an **inner link** [UM].
  - 118 includes the PowerLock or not: follow the guide's own counting picture. **Unverified** here.
- Prepare:
  - Cage to **Setup Mode**: rotate the cage forward until the gear icon clears the Cage Mode button pin, press the button.
  - Shift to the **setup cog, gear 6 / 21T**: go fully outboard, then seven shifts inboard (left lever, or seven double-presses of the derailleur AXS button).
  - Remove the UDH if fitted: its bolt is **left-hand threaded**, turn clockwise to loosen (8 mm).
  - Take the mount bolt and bushing frame insert off the derailleur, clean the dropout, push the insert into the frame.
- Hang:
  - Knurled ring turned clockwise against its stop, the stop between the ring's horns.
  - Grease the mount bolt threads and the underside of its flange.
  - Slide the derailleur over the dropout and insert. Mount bolt to snug, then **back off one full turn**.
  - Cage to **Open Mode** (lock icon).
  - Rear wheel in, axle threads greased, axle to snug, then **back off one full turn**.
  - Chain onto the 21T cog and through the pulleys, flat edge away from the cassette, between the cage tab and the upper pulley.
  - PowerLock: arrow in the direction of chain travel. Single use. Use the Flattop "D1" PowerLock [CH].
  - Cage back to **Setup Mode** (gear icon). The cage is spring-loaded: mind fingers.
  - Lock the PowerLock: pliers, or link above the chainstay, rear brake on, push the crank down until it clicks.
- Tighten:
  - Pull the lower cage back to take out slack, keep pulling and turn the crank two turns; the chain must stay on the setup cog.
  - Still pulling back, tighten the mount bolt to **35 N·m** (310 in-lb), then let go.
  - The knurled ring mark must line up with the mark on the mount. If not, loosen one turn, ring back to its stop, repeat.
  - Rear axle to **8-10 N·m** [SK].
  - Cage to **Ride Mode**.
- Fine tune: MicroAdjust, hold the shifter AXS button and tap the paddle. Left moves inboard, right outboard. Or do it in the app [UM].
- Redo the whole procedure after any chainring or chain change [UM].
- Rear wheel removal later: Open Mode to remove; back to Ride Mode **before** tightening the axle [UM].
- Mistakes: forgetting to back off the mount bolt or the axle; torquing the mount bolt without pulling the cage back; chain cut at an outer link; chain not seated on the 21T.
- **Unverified**: the supplied Sklar 12 x 1.5 rear axle is the one intended for Full Mount (`build-list.md` §1).

### 10. Calipers

- Tools: T25, torque wrench.
- Bolts: 10 mm bosses, 160 direct, so **17 mm button-head bolts** front and rear (`build-list.md` §3). Wrong length is a crash hazard: "Choose the correct bolt length for proper thread engagement" [UM].
- Remove the pad spacer. Fit the caliper loosely. Squeeze the lever lightly (~2 kg) a few times to advance the pistons, hold, snug the bolts. Check the pads sit evenly either side. Squeeze and hold again, tighten to **5 N·m** (44 in-lb) [UM].
- Rubbing: loosen, re-centre, repeat.
- "Do not squeeze the brake lever without a SRAM pad spacer or rotor installed." "Do not lubricate or clean caliper pistons." [UM]
- If the pads close up by accident: Disc Brake Pad Gap Reset in [BM].
- Mistakes: pulling the lever with nothing between the pads; fixing a centring problem by pushing on the rotor.
- **Unverified**: which bolt lengths are in the E1 box, and whether they come with threadlock. SRAM's caliper steps name no threadlock.

### 11. Hose routing, shortening, bleed

- Tools: hydraulic hose cutter (not cable cutters), 8 mm flare-nut wrench or crowfoot, 10 mm open-end, T8, T10, 2.5 mm hex, torque wrench (1-10 N·m), two SRAM DOT syringes with threaded fittings, bleed block, DOT 5.1, SRAM hydraulic (DOT) grease, isopropyl, water, towels, gloves, glasses.
- Parts: new SJ barb + red compression fitting per cut (answer b).
- Route first, cut second: clip the hoses in Sklar's guides, leave "a gentle bend" and let the bar turn fully both ways [BM]. Decide length with the final spacer stack and stem, i.e. after the fit is settled.
- Wheel out, towel under the joint. DOT strips paint: wipe and rinse with water at once.
- Cut at the compression-nut end only. "Do not engage the lever while the hose is removed" [BM].
- New fitting [BM]:
  - Grease the barb threads, T8, thread in until flush. Do not overtighten.
  - Compression fitting over the barb **counter-clockwise** (reverse thread) until flush or just below.
  - Grease the fitting and the compression nut threads.
  - Push the hose home and tighten the nut to **8 N·m** (71 in-lb). At the caliper, hold the banjo flats with the 10 mm; at the lever, hold the valve body.
- Bleed, Bleeding Edge procedure, threaded port (answer a) [BM]:
  - Pads out, bleed block in, pad retainer bolt back in.
  - Lever syringe 3/4 full, caliper syringe nearly empty, both de-bubbled. DOT 4 or 5.1 only, never mineral oil.
  - T10 bleed screws out of lever and caliper, syringes threaded in.
  - Push gently from the lever syringe down to the caliper syringe, then pull back at the lever. Never push from the caliper syringe. Repeat until bubbles are few.
  - Caliper: syringe off, bleed screw back, **1.6 N·m** (14 in-lb) [BM; SM].
  - Lever: squeeze and release the blade; pull a vacuum then pressurise several times; equalise; clamp; syringe off; bleed screw **1.6 N·m**.
  - Rinse lever and caliper with water. Pads back in, retainer bolt **1.1 N·m** (10 in-lb, 2.5 mm) [BM], e-clip on.
  - Advance the pistons with light squeezes; re-centre the caliper (5 N·m).
- Mistakes: reusing the old barb/olive; cutting at a crimped end (new hose needed); DOT on pads or rotor (replace pads, clean rotor); forgetting the e-clip.
- **Unverified**: factory hose lengths, so whether a cut is needed at all (`build-list.md` §8). If a hose is the right length and the lever is firm, no bleed is required.

### 12. Seatpost and saddle

All from `zipp-sc-sl-seatpost-sklar.md`:

- Friction paste on the post and inside the seat tube. **No grease.**
- Seat collar **4-6 N·m**, start low [SK] (below Zipp's 6-7 [ZP], so Sklar's wins).
- Saddle clamp: 5 mm hex, alternate the two bolts to **7 N·m** [ZP], unless the saddle maker says lower.
- At least 90 mm inserted [ZP].
- Mistakes: grease on a carbon post; tightening one saddle bolt fully before the other.

### 13. Pedals

- Tools: 8 mm hex + torque wrench, grease.
- Grease the threads. Left pedal is reverse threaded [UM].
- SRAM: "Install the washer between the crankarm and pedal" and tighten to 54 N·m "unless otherwise specified by the pedal manufacturer" [UM].
- Shimano's figure for the PD-M8100 is **35-55 N·m** with an 8 mm hex and a little grease [SP]. **Unverified at the page level**: the Shimano PDF refused a direct fetch (403); the figure was read from a search excerpt of that manual.
- Check the pedal axle end does not stick out past the back of the crank arm [UM].
- Mistake: forcing the left pedal in the usual direction.

### 14. AXS pairing, firmware, app

- Charge the battery first: charger LED yellow while charging, green when full [UM]. Shifters run on coin cells (cover turns 90° with a coin).
- Pair [UM, "System Pairing"]:
  - Derailleur: hold the AXS button until the green LED blinks slowly, release.
  - Each shifter: hold its AXS button until the LED blinks quickly, release.
  - Derailleur: press the AXS button once to end, or wait 30 s.
- This has to be done before step 9, because the derailleur must shift to the setup cog. The derailleur's own button also shifts it, so pairing can wait if needed.
- SRAM AXS app: create an account, add the components over Bluetooth, update firmware ("Firmware updates are performed through the app"), set button assignments [UM]. Multi-shift is on by default.
- Pairing survives battery removal; redo it only if a component is replaced or added [UM].
- Remove the battery and fit the battery block for transport.
- Mistake: ending up with only one shifter paired because the 30 s window ran out.

### 15. Fit check before the cut

- Set saddle height and the spacer stack on the uncut steerer and ride or sit on it. Compare against `sklar.html` (the -17° stem sits much lower than the page's +6° default, `build-list.md` §8 item 4).
- Sourced nowhere, my advice: cut for the tallest stack still under consideration and run a spacer above the stem. A steerer can be cut again, not lengthened.

### 16. Steerer cut and star nut

- Tools: saw guide (Park SG-6), hacksaw with a sharp 24 TPI blade, flat file, round file or deburring tool, marker, star nut setter (Park TNS-4 / TNS-1), hammer, vice.
- Mark [PC]: with headset, spacers and stem assembled, scribe the steerer at the top of the stem (or of the top spacer), remove the fork, cut **3 mm below** the line.
- Cut [PC]: guide slot over the mark, clamp the guide in a vice, pressure on the forward stroke only. File the end flat, deburr the inside edge, bevel the outside edge.
- Star nut [PS]: thread it on the setter, hold the tool in line with the steerer, drive until the tool bottoms. Park's TNS-1 sets it "about 15 mm (9/16") below the top of the steering column". It is not removable; a crooked one gets driven deeper and replaced.
- Steel steerer, so the star nut from the Sklar headset is the right part (no expander).
- Preload [PH]: stem bolts loose; top cap bolt until play just disappears; stem straight; then stem bolts to torque. To re-adjust, always loosen the stem bolts first. Bearings "as loose as possible" without play.
- Top cap torque: Sklar **2-3 N·m**, "Sets bearing preload only" [SK]. Zipp's ceiling is 5 N·m [ZS].
- Zipp note [ZS]: "Service Course SL, SL Speed, and SL Sprint Stems: Do not install a top cap spacer; the top cap will install flush to the steerer tube." **Unverified** how that squares with a spacer above the stem and Park's 3 mm gap; it reads as being about Zipp's own top cap. Using the Sklar top cap with a 3 mm gap is the conventional setup.
- Mistakes: cutting before the fit is settled; measuring without the top spacer in place; star nut driven in crooked; torquing the top cap after the stem bolts and expecting it to do anything.

### 17. Bar tape

- Only after: hoses cut and bled, lever position final, lever clamps checked for slip.
- Tape the hoses to the bar in the bar's grooves first.
- [ZS] has a "Handlebar Tape Installation" section (pp. 39-41) which was not read in detail. **Unverified**: wrap direction and finishing are standard practice, not sourced here.

### 18. Final torque check and bed-in

- Go through the torque table once with the wrench, in table order.
- Checks: headset play (front brake on, rock the bike); crank play; both axles; caliper centring; lever firmness; shifting across all 13 cogs; PowerLock locked; tyre pressure under 3.0 bar; nothing rubbing the tyre at full steering lock.
- Bed in the brakes: answer (e). Re-centre the calipers afterwards if needed.
- After the first ride: re-check stem, bar, seat collar, crank preload, sealant level [MK], bottle bolts [SK].

## Torque table

| Fastener | Torque | Tool | Prep | Source |
|---|---|---|---|---|
| DUB BSA cups | 50 N·m (Sklar: 40-50) | 12-notch BB tool | grease threads and shell | [UM], [SK] |
| Crank bolt | 54 N·m | 8 mm hex | grease spindle | [UM] |
| DUB preload adjuster bolt | until edges touch, no figure | 2 mm hex, not ball-end | - | [UM] |
| XDR cassette | 40 N·m | lockring tool with pin | grease driver threads | [UM] |
| Centrelock rotor lockring | 40 N·m, do not exceed | cassette lockring tool | - | [UM], [ZW] |
| Thru-axles, front and rear | 8-10 N·m, or as etched | hex | grease threads | [SK] |
| Full Mount derailleur mount bolt | 35 N·m | 8 mm hex | grease threads and under flange | [UM] |
| Caliper mount bolts | 5 N·m | T25 | Unverified (threadlock) | [UM] |
| Hose compression nut | 8 N·m | 8 mm flare nut / crowfoot | DOT grease on fitting and threads | [BM] |
| Bleed screws, lever and Rival caliper | 1.6 N·m | T10 | - | [BM], [SM] |
| Pad retainer bolt | 1.1 N·m | 2.5 mm hex | - | [BM] |
| Shift-brake lever clamp | 6 N·m (bar limit 9) | 5 mm hex | friction paste | [UM], [ZS] |
| Stem steerer clamp | 5 N·m (Sklar: 5-7) | T25 | Ti anti-seize on bolts, steerer dry | [ZS], [SK] |
| Stem faceplate | 5 N·m (Sklar: 5-6) | T25 | Ti anti-seize on bolts, friction paste on bar | [ZS], [SK] |
| Headset top cap | 2-3 N·m, preload only (Zipp max 5) | hex | light grease on bolt | [SK], [ZS] |
| Seat collar | 4-6 N·m, start low | hex | friction paste on post | [SK] |
| Saddle clamp bolts | 7 N·m, alternating | 5 mm hex | - | [ZP] |
| Pedals | 35-55 N·m (SRAM default 54) | 8 mm hex | grease threads, washer | [SP] Unverified, [UM] |
| Bottle cage bolts (M5) | 4-6 N·m | hex | grease | [SK] |
| UDH hanger bolt (not used with Full Mount) | 25 N·m, left-hand thread | 8 mm hex | grease threads | [SK], [UM] |
| Tubeless valve nut, valve core | finger tight | none | - | [ZW] |

The stem bolt tool size (T25) is from the [ZS] drawing for the steerer clamp; check the faceplate bolts on the part.

## Tool list

Have or arriving (Joe, 2 Dec 2026): Park PCS-9.3 workstand, Wera Safe-Torque Speed, Vanpo 5-60 N·m torque wrench, Park BBT-79.3, hose cutter, SRAM Standard DOT bleed kit, plus his own cassette tool, hex set, chain tool and steerer tools. Not owned: headset press and crown race setter; Guten Biken is the likely shop for those.

**Needed for the build**

- Torque wrench covering ~1-10 N·m, with bits: hex 2, 2.5, 3, 4, 5, 6, 8 mm; Torx T8, T10, T25
- Torque wrench reaching 54 N·m (BB cups, crank, cassette, lockrings, derailleur mount, pedals)
- 8 mm hex socket bit
- SRAM DUB BSA 12-notch external BB tool
- Cassette lockring tool with guide pin (also does both rotor lockrings)
- Chain breaker approved by SRAM for Flattop chains; chain link pliers (optional to close, required to open)
- Rubber or plastic mallet
- Tubeless floor pump or compressor, valve core tool, sealant injector, pressure gauge reading below 3 bar accurately
- Tape measure, marker, spirit level (lever height)

**Headset and steerer** (or have a shop do these two jobs)

- Headset press
- Crown race setter
- Saw guide, hacksaw with 24 TPI blade, flat and round files
- Star nut setter, hammer, vice

**Only if a hose is cut**

- SRAM DOT bleed kit (two syringes with threaded fittings, bleed block; the Bleeding Edge adapter in the kit is not used on Rival)
- Hydraulic hose cutter
- 8 mm flare-nut wrench or crowfoot, 10 mm open-end wrench
- SRAM fitting kit 11.5018.061.000
- DOT 5.1 fluid

**Consumables**

- Grease (BB, spindle, axles, driver, pedals, mount bolt)
- Friction (carbon) paste (seatpost, bar clamp, lever clamps)
- Titanium anti-seize (stem bolts)
- SRAM DOT / hydraulic brake grease (hose fittings only)
- Isopropyl alcohol, clean rags, nitrile gloves, safety glasses
- Sealant (have: milKit), bar tape (have), spare PowerLock

## Unverified, in one place

1. Whether the E1 box includes spare hose barbs and red compression fittings.
2. Whether the Rival E1 lever end of the hose has a compression nut, i.e. which end(s) can be cut.
3. Factory hose lengths, so whether any cut and bleed is needed.
4. Caliper bolt lengths in the box, and threadlock on them.
5. Shimano pedal torque 35-55 N·m: from a search excerpt of Shimano's manual, PDF not opened.
6. What "AL" and "C" refer to in Zipp's stem torque drawing (5 vs 6 N·m).
7. Zipp's "do not install a top cap spacer" note against a spacer above the stem.
8. Sklar/Woodman headset: no instructions, press-fit dimensions, bearing orientation or torque published.
9. Whether Sklar face and ream the head tube and fork crown.
10. Chainring size in the groupset, hence the final chain length; and whether the guide's 118 counts the PowerLock.
11. Whether a UDH hanger arrives fitted, and whether the supplied rear axle suits Full Mount.
12. Sklar's axle torque row is labelled 12x148; the frame is 12x142. Use the figure etched on the axle if there is one.
13. Valves in the wheel box (`build-list.md` §5).
14. Bar tape wrap procedure.
15. Saddle maker's rail torque limit.
16. Matching the Rival caliper to [BM]'s "threaded bleed port" drawing is by eye, from two SRAM drawings.

## Videos (added 2 Dec 2026)

Title and channel confirmed through YouTube's oEmbed endpoint on 2 Dec 2026. **Unverified**: the content, none was watched. Several predate the E1 groupsets.

| Step | Video | Channel |
|---|---|---|
| 2 | [HHP-2 Bearing Cup Press](https://www.youtube.com/watch?v=fhOkzE0dJjs) | Park Tool |
| 3 | [DUB Bottom Bracket and Crankset Installation](https://www.youtube.com/watch?v=E0CDaxwbd5c) | SRAM Tech |
| 4 | [DUB Bottom Bracket and Crankset Installation](https://www.youtube.com/watch?v=E0CDaxwbd5c) | SRAM Tech |
| 5 | [XD and XDR Driver Body Cassette Installation](https://www.youtube.com/watch?v=vfyGT7uQX4U) | SRAM Tech |
| 6 | [Zipp Hookless Wheel and Tubeless Tire Setup](https://www.youtube.com/watch?v=t7My8B7JYhk) | SRAM Tech |
| 9 | [SRAM XPLR AXS System Installation](https://www.youtube.com/watch?v=MMWFsri5X5M) | SRAM Tech |
| 10 | [SRAM XPLR AXS System Installation](https://www.youtube.com/watch?v=MMWFsri5X5M) | SRAM Tech |
| 10 | [AXS Chain PowerLock Install](https://www.youtube.com/watch?v=6moO0Y3E14Q) | SRAM Road |
| 10 | [XPLR AXS: Install Your Rear Wheel](https://www.youtube.com/watch?v=Ea7BHycqGzg) | SRAM |
| 10 | [XPLR AXS: Derailleur Reset With Axle](https://www.youtube.com/watch?v=BD3sinuZgk4) | SRAM |
| 11 | [Flat Mount Disc Brake Installation](https://www.youtube.com/watch?v=6_T9lAufgUo) | SRAM Tech |
| 11 | [Road AXS: Center Brake Calipers](https://www.youtube.com/watch?v=3tJNJDibEkA) | SRAM |
| 12 | [eTap AXS HRD Hose Shortening Procedure](https://www.youtube.com/watch?v=yrcZV2XNEqQ) | SRAM Tech |
| 12 | [Road AXS and eTap AXS HRD Brake Bleed Procedure](https://www.youtube.com/watch?v=wJI5SEIc5-o) | SRAM Tech |
| 16 | [How To Cut Down A Bike Steerer Tube](https://www.youtube.com/watch?v=gI6PabGc6EM) | BikeRadar |
| 16 | [Installing a Star Nut in a Threadless Headset](https://www.youtube.com/watch?v=c_-ikObUv5A) | Park Tool |
| 17 | [How To Wrap Handlebar Tape On A Drop Bar Bike](https://www.youtube.com/watch?v=QSGjPTezjss) | GCN Tech |
| 18 | [Road AXS: Bed-in Disc Brakes](https://www.youtube.com/watch?v=3qnjqOicQN4) | SRAM |

No video found from a maker or Park Tool for: frame check, stem/bar/levers on their own, seatpost, pedals. A general SRAM chain-sizing video exists (BkENlxhLSKM) but predates Full Mount, whose chain length comes from SRAM's guide, so it is left off.
