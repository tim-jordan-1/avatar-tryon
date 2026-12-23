# CLAUDE.md — Avatar Try-On

Avatar Try-On builds a 3D avatar of the shopper from their tape measurements, so they can try on clothes from a shopping website and see the fit from every angle before they buy. The avatar is rigged and animated, and the garment moves with it, driven by the fabric data on the product page. It ships as a Chrome extension that does all its work on the device.

The proof of concept (PoC) is done when it has three things:

- a measurement-accurate avatar in the browser: built, with a 2.5% mean weight error on 3,038 ANSUR II people
- a size-chart fit map that is right on real garments: the fit map reads real shop size charts, but it is not yet checked against garments that someone has worn and measured (`feasibility.md` suggests ten)
- one garment that drapes and moves on the avatar: built, a t-shirt

## Who

Solo project.

## Where things are

| Stage | Where |
|---|---|
| Feasibility, approaches, blockers | `feasibility.md` |
| Avatar PoC (measurements to rigged 3D body, tests) | `avatar-poc/` |
| Photoreal twin (face photos to 3D head, hair estimate, MakeHuman body fit in `mhavatar.js`) | `twin-spike/` (your own photos go in its git-ignored `.private/`) |
| One-sweep face scan (the sharpest photo for each 10 degrees of one head turn) | `sweep-spike/` |
| Size charts and the fit for each size | `fit-map/` |
| Cloth simulation (Jolt soft-body t-shirt on the rigged MakeHuman body) | `cloth-spike/` |
| Chrome extension (reads a product page, tries the tee on the avatar, takes the face photos) | `extension/`, with the demo page `example-shop/` |
| Animation options and the choice | `gamify-options.md` |
| Design mockups and the judge's scores | `ui-mockups/` (`JUDGEMENT.md`; the later revamp is in `ui-mockups/revamp/`) |
| GitHub Pages site and privacy policy | `docs/` |
| Next steps, in order, and the decisions so far | `next-steps.md` |

`README.md` has the build and test commands. Each code folder has its own README.

## Working rules

- Fit before beauty. A pretty render with the wrong size is worse than no render.
- Every accuracy claim needs a test that measures the mesh, not the generator's own numbers. See `avatar-poc/verify.test.mjs`.
- Use commercial-safe models only: Anny (Apache-2.0) or MakeHuman CC0 assets. Do not use SMPL, SMPL-X, STAR or FLAME (pre-2023 Open) without a paid licence.
- Body measurements and face photos are sensitive data. Keep them on the device unless the owner decides otherwise.
- This repository is public. Never commit personal details, your own photos or your own measurements. Test with the sample photos in `twin-spike/samples/` and with the body profiles in the tests.
- When you finish or change a step, update `next-steps.md` in the same pull request.
