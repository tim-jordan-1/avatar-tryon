# Next steps

This is the plan for Avatar Try-On: what is open, in order, what was decided on the way, and what is not planned yet. It started in the private notes where the project began, and it moved here with the code. When you finish or change a step, update this file in the same pull request.

## Where it stands

State after PR #4 (merged on 2026-10-29):

- The Chrome extension reads the open product page, recommends a size, and shows a t-shirt on the MakeHuman body fitted to your tape measurements. The shirt is a JoltPhysics soft body.
- The page reader handles the example shop, H&M (it fetches the whole chart from H&M's size guide) and Cotton On. The size chips show the AU size.
- A one-sweep camera scan keeps up to 11 face photos. The head mixes the detail of all of them over the skin colour measured from the photos.
- The avatar wears a drawn base layer. It has body-map camera buttons, a 4 s try-on sequence and an idle that follows the pointer.
- Version 1.0.0 is ready for the Chrome Web Store (`node extension/build.mjs --release`), but it is not submitted. The site at https://tim-jordan-1.github.io/avatar-tryon/ says "Install from source".

## Open, in order

Do step 1 first, because its results can change the rest.

1. **Test in a real Chrome, with a real camera and live shops.** These checks were done in an isolated Playwright Chromium, not by a person:
   - With the built extension loaded, before the first commit here: `chrome.scripting` read the example shop, and `chrome.storage` kept the measurements and the photos. MediaPipe and the Jolt wasm ran under the extension's security rules. The capture tab took the photos from a fake camera, and every request stayed inside the extension. That was the old three-photo capture.
   - In PR #3, the one-sweep capture was checked as a plain page only, with a fake camera that played a 3D head scan turning.

   Still open:
   - the toolbar button that opens the side panel
   - the one-sweep capture with a real webcam: tune `NEAR_DEG` (3 degrees), `PITCH_MAX` (12 degrees) and `MIN_FACE` (0.25) in `sweep-spike/sweep.js` from real video, and check that the sharpness score picks sharp frames
   - Read page on the example shop in the new panel
   - a real mouse over the stage, for the idle that follows the pointer
   - Read page on live cottonon.com and hm.com after PR #4

   `capture.js` no longer uses the three-photo state machine in `capture-core.js` (`MAX_JITTER`, `HOLD_MS`). It imports only the yaw. Remove the rest after the sweep is tuned, or keep it with a note that says why.
2. **Bring the public text up to date, then submit to the Chrome Web Store.**
   - The privacy policy (`docs/privacy-policy.html`) says "up to three face photos (front, left and right)". The sweep keeps up to 11. The comment at the top of `extension/photo-store.js` says the same.
   - The README, the store listing (`extension/store/listing.md`) and the privacy policy say the photos give the avatar your hair. The panel measures the hair, but the avatar has no hair yet (step 4).
   - The "Checked" and "Limits" parts of `extension/README.md` still describe the three-photo capture, arms-up penetration of 1 to 2%, and the forehead edge. Bring them up to date after step 1.
   - Then submit with the owner's developer account, and set `STORE_URL` near the top of the script in `docs/index.html`.
3. **Cut the cloth that goes inside the body.** On the 175 cm male test profile, with the arms hanging, 0.28% of the cloth is inside the body at idle, 0.27% on the walk, and 0.46 to 0.62% with the arms up. The physics step takes 3.2 to 3.4 ms. Before the arms hung down, idle and walk were 0%. Find where the cloth goes in with `tryon.insideNow()`. Measure with `window.clothTest(10, 'walk')` and `window.clothTest(10, 'armsUp')` on the cloth-spike page. The page takes the body from the URL, for example `cloth-spike/?height=175&chest=98&waist=84&hip=98&shoulder=45&sex=male`.

   Already tried for arms up:
   - Moving 30% of `clavicle` and 60% of `shoulder01` onto the upper arm halved the cloth in the sleeves, but it raised the total to 1.3 to 2.1%. It was reverted.
   - Up to 1 cm more clearance for vertices weighted to both the chest and the arm, because blended skinning halves their clearance as the arm rises: 0.8 to 0.9% became 0.58 to 0.63%.
   - The same extra clearance for the sleeve cap, which is skinned to the arm only while the shoulder under it is skinned to the chest only: about 0.53%.
4. **Add hair to the panel.** The twin-spike page already fits 8 MakeHuman hair meshes to the head (`twin-spike/hair-presets.js`). Show the same picker in the side panel, with the hair colour from the photos as the default. Before you ship it, move the hair files from the mirror repository (`MaximovIlya/makehuman`) to a source that you control, and check their licences.
5. **Use real garment data.** The shirt is the size's top chest value plus 8 cm of ease (`EASE_CM` in `extension/panel.js`). Read the shop's garment measurements when the page has them. Charts of garment measurements, such as Zara's, have no table type yet. Test the reader on 3 to 5 more live shops, where the size chart often sits in a pop-up. Also show the AU size on the big size label, the "We suggest" tag and the try-on card, which show only the letter size now.
6. **Make the extension smaller.** The bundled files are 43.1 MB. The segmentation model (`selfie_multiclass_256x256.tflite`, 16 MB) is needed only for the hair estimate. Download it on first use, or drop it when the shopper picks a hair preset.
7. **Small fixes.**
   - A female head with the male test face shows a small orange patch on one eye. The test face has its eyes closed, so test this again with a real face.
   - The rig has no face bones, so the reactions have no facial expressions.
   - The `cramped-padding` ignore in `.impeccable/config.json` covers all of `extension/panel.html`. Narrow it to the fabric box.
   - Check the forehead on a real face. The ragged edge came from a hard switch from photo to skin on each triangle. PR #3 replaced that switch with photo detail mixed over the skin colour, but nobody has looked at the forehead on a real face since.

Ideas from the panel mockups that lost (`ui-mockups/JUDGEMENT.md`), not built yet:

- A fit heatmap on the cloth mesh, off by default.
- Comparing two sizes in the fit table, with a sentence about the difference.
- A three-step first-run setup with "How to measure", shown only when no measurements are saved.
- Fit labels pinned to 3D points on the body. The body-map buttons from PR #3 frame the camera, but they do not pin labels.

## Decisions so far

- **Delivery:** a Chrome extension that does all its work on the device. The options and the blockers are in `feasibility.md`.
- **Body:** the MakeHuman body (CC0), fitted to the tape measurements, with MakeHuman's own skeleton and skin weights. The parametric avatar was checked against 6,068 people from ANSUR II, with a 2.5% mean implied-weight error on 3,038 held-out people. SMPL and similar models are out because of their licences.
- **Cloth:** a JoltPhysics.js soft body. The fabric values are estimates from the material text (`cloth-spike/fabric.js`).
- **Shirt fit:** a crew neckline at the neck base, lower at the front than at the back. Below the chest, the shirt keeps the chest ease, so it follows the waist and hip. Each vertex can drift 1 to 4 cm from its fitted place. On five bodies (a slim, an average and a large man, a petite and a curvy woman), the chest ease is 7.7 to 8.7 cm (8 cm asked), the waist ease is 9.1 to 12.2 cm, the neck opening is 19 to 21 cm, and no vertex is inside the body at rest.
- **Rest pose:** the body and the shirt are built with the arms hanging (upper arm 14 degrees from vertical), not in MakeHuman's A-pose with the arms about 43 degrees out.
- **Side panel:** the "Immersive Studio" layout. A separate agent scored three mockups: Studio 8.03, Guided Editorial 7.90, Fit-First Compact 6.85 (`ui-mockups/JUDGEMENT.md`).
- **Animation:** procedural, with no new download, no licence risk, and speeds that the cloth can follow (`gamify-options.md`). `avatar-poc/anim.test.mjs` keeps the hand under 2.5 m/s and the hop under 4 cm, because the soft body has no continuous collision.
- **UI revamp:** the picks from `ui-mockups/revamp/` are 1C (reactive avatar), 2C (base layer), 3B (body map) and 4B (one-sweep scan).
- **Contact:** GitHub issues, not an email address.

## Done

- **PR #4 (2026-10-29):** the Cotton On size chart, AU sizes on the size chips, `widen()` for charts with one value per size, chart types that reject bra, kids' and out-of-range tables, and page text written with `textContent`.
- **PR #3 (2026-10-28):** the one-sweep face scan, the mixed photo face with one skin colour, the drawn base layer (it replaced the painted grey briefs), the body-map buttons, the reactive avatar, and a quieter console.
- **PR #1 and #2 (2026-10-28):** the GitHub Pages site and the privacy policy page.
- **First commit (2026-10-28):** the work from the notes repository, in this order:
  - the PoC: the measured avatar, the photo twin, the fit map, the cloth spike and the extension
  - the extension checked as a loaded extension (see step 1)
  - the fitted shirt and the Studio panel
  - the arms-up clearance
  - the fit on the 175 cm male test profile: the panel picks M, with chest, waist and hip all "good"
  - the playful try-on sequence
  - the H&M reader, and the request for site access when Read page cannot reach a shop tab
  - the hanging arms, calmer cotton, a neckline that wraps, and the colour of the open variant
  - the store build (1.0.0)

## Not planned yet

- A second garment type, such as trousers.
- Self-collision of the cloth.
- Measured fabric values instead of estimates.
