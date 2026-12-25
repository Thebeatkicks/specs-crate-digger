---
status: approved
---

# Design brief: Crate Digger AR

<!-- Filled in by plan-lens from the learner's interview. Use the learner's words. Mark any value they didn't choose as (default). -->

## The one spatial moment
You walk into a record store corner and flip through a crate of LPs (or scan the records hanging on the walls) with an invisible scanner that stays completely out of your way on ordinary records—until a valuable pressing hits jackpot, lighting up with a glowing border, a floating value tag (e.g. "$300"), and a soft spatial chime so you can pinch to inspect its details, lift it closer, and flip it over to see exactly what to verify on the back sleeve.

## Why it belongs on glasses
- Uses: shares your view, draws in the world, leaves your body free
- Why it's better than the phone or laptop version: Flipping through a vinyl crate takes your hands and your eyes stay on the sleeves—pulling out a phone to photograph and look up every ordinary record breaks the flow. Glasses keep your hands free and stay completely silent and invisible until a rare, valuable record is right in front of you, placing the value tag, info card, and back-cover verification callouts directly on the record itself.

## Product or overlay
- Type: overlay (it responds to real physical LP records in a second-hand store or record shop)
- What the real version would sense: Physical 12-inch LP record sleeves (front cover recognition for initial spotting and back-cover / catalog / pressing details when flipped over) combined with live market pricing data (e.g. Discogs / collector price database).
- Stand-in for the preview: A real-scale virtual record store corner containing both a wooden/milk-style vinyl crate and wall-mounted LP displays stocked with virtual 12-inch record sleeves (cover artwork + back covers) backed by built-in hard-coded sample pricing and verification data. The Lens fakes the recognition step (it already knows which virtual sleeves are ordinary and which are valuable jackpots) and runs the real spatial highlight, audio, inspection, lift, and back-cover verification experience.

## Where things live
- Where the user is looking during the main task: Slightly downward into a record crate in front of them while flipping sleeves, or straight ahead and side-to-side scanning LP sleeves hanging on the surrounding walls of the record store corner.
- Virtual record crate: Anchored on the floor / low stand in front of the user at comfortable browsing height (~85–95 cm high to the top of the crate, ~0.7–1.0 m away, slightly below eye level so arms stay low) (default); sized around 35 cm wide × 40 cm deep × 34 cm tall to hold a stack of 6–8 real-scale 31 × 31 cm LP sleeves (mix of ordinary records and 2 jackpot records) (default).
- Wall-mounted record displays: Anchored along virtual store walls ~1.2–2.2 m away (front and side walls of the corner) at roughly eye level to slightly below eye level (~130–165 cm high) (default); real-scale 31 × 31 cm LP sleeves mixing ordinary records with 2 jackpot records, including at least one jackpot positioned on a side wall slightly outside the starting field of view so the off-screen cue can be tested (default).
- Glowing border: A clean luminous frame (~1–1.5 cm wide) hugging the outer edges of the 31 × 31 cm jackpot sleeve (default), anchored directly to the record so it moves with the sleeve when lifted.
- Floating value tag: Compact additive-safe badge (~14 × 6 cm, high-contrast light text such as "$300") (default) anchored ~4–6 cm just above the top edge of the marked LP sleeve (default), acting as the pinch target to open the info card.
- Compact info card: Spatial panel (~28 × 24 cm, additive-safe light text on translucent dark backdrop) (default) anchored ~6–8 cm beside the marked record (default), gently oriented toward the user and kept inside the narrow ~37° × 32° view. Displays title, estimated value & sold price range, pressing details, what needs to be verified/checked, and big action buttons ("Flip Over", "Put Back" when lifted, and "Close").
- Back-cover verification highlight: A glowing visual marker/callout anchored directly on the back of the LP sleeve over the specific detail to check (such as the catalog number or pressing marker) (default), revealed once the record is spun 180°.
- Sample catalog data: Built-in hard-coded sample dataset of ordinary low-value LPs (never highlighted) plus 3–4 distinctive jackpot LPs with front/back sleeve visuals, titles, estimated values (e.g. $150–$450 range), sold ranges, pressing details, and back-cover verification notes (default).

## Hands and input
- Flip through the crate: Single pinch on the front of the crate flips one record forward at a time.
- Open info card: Single pinch on the floating value tag opens (or toggles) the compact info card beside that record.
- Lift and move a marked record: Pinch-and-drag on a marked record lifts it smoothly out of the crate or off the wall so it follows your hand closer for inspection.
- Flip record over (180°): Single pinch on the "Flip Over" button (on the info card / right next to the record) smoothly spins the record 180° to show the back cover, highlights what to check on the back, and updates the info card; pinching "Flip Over" again turns it back to the front.
- Return record / dismiss: Single pinch on "Put Back" smoothly returns a lifted record to its original crate or wall spot and closes the info card; single pinch on "Close" closes the info card.
- Targets are big and highlight when aimed at.
- Voice (if any) and the button that does the same job: None (single pinch and grab/drag carry the entire experience).

## When things show
- Ordinary records: Never show anything—zero borders, zero value tags, zero sounds, zero floating HUD.
- Glowing border and floating value tag (crate): Fade in smoothly ~0.3 seconds after a jackpot LP cover becomes the visible front sleeve in the crate (quick scan lock-on beat); disappear immediately as soon as the user flips to the next record.
- Glowing border and floating value tag (wall): Fade in smoothly after a ~0.3–0.4 second lock-on beat only once the wall jackpot is inside the user's field of view and within browsing distance (~0.5–3 m); fade out smoothly ~1.5 seconds after the user looks away or walks out of range.
- Compact info card: Never auto-opens; opens only when the user pinches a record's value tag. Only one info card can be open at a time (opening another closes the previous one). Closes when pinching "Close" or "Put Back", flipping past the record in the crate, or walking away (~2 m).
- Back-cover verification highlight & deeper info update: Appears only once the record is flipped 180° to its back cover, accompanied by a tiny soft confirmation tick; hides when flipped back to the front or put back.
- Spatial lock-on chime: A soft, warm spatial audio chime emanates from the jackpot record's 3D position when it locks on.
- If something needs attention out of view: No permanent arrows or radar HUD. When walking close to a nearby wall jackpot that sits just outside the field of view, trigger a single brief (~1 second) subtle directional shimmer at the left or right edge of view paired with a very quiet spatial chime—once per approach, then back to total visual silence if ignored.

## Done criteria
Each one can be checked in Lens Studio's preview.
1. **Quiet by default:** Walking into the record store corner and flipping past ordinary records in the crate shows zero UI—no borders, no value tags, no sounds, and no floating HUD.
2. **Crate jackpot & clean reset:** Pinching the front of the crate to reveal a valuable LP triggers the glowing border, floating value tag (e.g. "$300"), and soft spatial chime after the ~0.3 s lock-on beat—and flipping to the next ordinary record immediately clears the border and tag.
3. **Wall gem & restrained off-screen cue:** Walking near a valuable wall record just outside your view triggers the single brief (~1 s) edge shimmer and quiet directional chime; turning to look at it locks on its border and value tag (within ~0.5–3 m), and looking away or backing out of range fades them away cleanly (~1.5 s).
4. **On-demand info card (one at a time):** Pinching a value tag opens a readable info card beside that record with title, sold price range, details, and what to verify. Opening a different record's info card, pinching "Close", or walking away (~2 m) cleanly closes the previous card so only one card is ever open.
5. **Lift, flip over, back-cover verification, and put back:** Pinching and dragging a marked record lifts it smoothly out of the crate or off the wall; pinching "Flip Over" rotates it 180° to the back cover, highlights the specific verification detail on the back sleeve (e.g. catalog number / pressing marker) with a soft confirmation tick, and updates the info card with the deeper check; pinching "Put Back" returns the record cleanly to its spot and dismisses the card.

## Out of scope
- Live camera computer vision / image comparison on real physical records.
- Live external API calls or web scraping (e.g. live Discogs lookups); this version uses built-in sample data so the preview demo is always reliable.
- Other collectible categories beyond LP/vinyl records (trading cards, shoes, furniture, art—future expansion after proving the vinyl workflow).
- Custom two-hand crate-leafing or wrist-flip hand gestures.
- Saving finds or persisting wantlists / history across sessions.

## Risks and open questions
- **Feel unproven (real glasses only):** Comfort during extended browsing, real hand-tracking precision when lifting/pinching in a crowded store, and real-world readability on the additive display under varied shop lighting can only be validated on physical SPECS hardware.
- **Recognition gap (stand-in vs production):** Real-world sleeve detection, glare on plastic outer sleeves, partially occluded sleeves in tight crates, and reading small matrix/catalog print on back covers are bypassed by the preview stand-in and would need dedicated vision + database pipelines in a production version.
- **Crate vs wall interaction overlap:** Keeping the crate's "pinch to flip forward" target cleanly separated from "pinch value tag" and "pinch-and-drag lifted record" will need generous hitboxes so flipping doesn't accidentally grab a record (and vice versa).

## Build notes for CLAD
- Build for SPECS so it runs and can be demonstrated in Lens Studio's preview. No SPECS device is available.
- Use Spectacles Interaction Kit (SIK) and UI Kit for all interactions, so they work with the mouse in Interactive Preview and with LEAF.
- Build any stand-in exactly as described above, and keep it obvious in the scene.
- Use real-world scale in centimeters. Keep content inside the user's view during the main task.
- The display is additive: black renders as transparent. Don't rely on black or very dark content to be seen; keep text light and readable from where the user stands.
- Get the basic flow working first, then add detail.
- Write LEAF scenarios for each done criterion, run them in preview, and report which pass. Say which criteria have no test.
- Don't record, identify, or follow people.

## After the build: judge it
This part is for you, after CLAD finishes.

1. **Does it work?** Ask your agent which LEAF tests passed and which done criteria have no test.
2. **Walk around it.** Open the preview in Interactive Preview. Use WASD to move, Q and E to go down and up, and right-drag (or hold Shift) to look around. Clicking acts as a pinch. Stand where a user would and look at the task.
3. **Ask the three questions.**
   - Does it use what I'm looking at?
   - Does it put something in my space, where it belongs?
   - Does it free my hands or let me keep my eyes up?
   - Would it be just as good on a phone? If so, what would make it need the glasses?
4. **Check comfort.**
   - Everything I need is in view while I do the task. Nothing sits at the edges, behind me, or stuck to my face.
   - Every control is within reach of someone standing there.
   - Text reads easily from where I stand. No dark UI disappearing.
   - Things show when needed and get out of the way.
5. **Label what you know.** Write "logic proven" next to anything the tests and preview show working, and "feel unproven" next to anything only real glasses could tell you (comfort over time, real hand tracking, real recognition).
6. **Fix with design notes, not code.** Tell your agent what to change in design terms, for example: "Move the step card 15 cm lower and next to the pan. Make the Next button twice as big. Re-run the tests." If a fix takes under a minute, like nudging a panel, do it yourself in the scene.
7. **Submit.** Record a video under 3 minutes of your Lens in the preview, public on YouTube. Make your repo public with your Lens Studio project and this `devpost/` folder. Details are on the hackathon site: https://learn-specs.devpost.com/resources
