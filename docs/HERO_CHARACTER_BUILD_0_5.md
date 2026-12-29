# Hero Character Asset Integration — Build 0.5

## Selected hero model

- Asset: Realistic medieval knight in Gothic plate armour, rigged
- Source: https://vibeassets.io/a/lvj49vzlzd
- Runtime GLB: https://vibeassets.io/download/lvj49vzlzd
- License: CC0 / public domain, as stated on the asset page
- Format: GLB
- Size: 7.9 MB
- Rig: 24 joints, rig identifier `cb3e6af4`
- Visuals: 15th-century Gothic plate armour, fluted breastplate, sallet helmet, articulated gauntlets, tassets, greaves, sabatons and mail at the joints
- Character faces +Z; origin at feet; approximately 1.9 m tall.

## Animation source

- Asset: Hooded medieval inquisitor, rigged + 10 animations
- Source: https://vibeassets.io/a/k6bdm27lba
- Runtime GLB: https://vibeassets.io/download/k6bdm27lba
- License: CC0 / public domain, as stated on the asset page
- Rig: 24 joints, same rig identifier `cb3e6af4`
- Build integration: idle and attack clips are cloned and retargeted to the knight skeleton by matching rig-node names. The original inquisitor meshes are hidden and disposed after transfer.

## Runtime integration

- Babylon.js imports the knight GLB as the player model.
- The previous primitive humanoid remains only as a failure fallback; it is hidden when the rigged hero loads successfully.
- A simple procedural walk-cycle is generated against matching leg/arm rig nodes where available.
- The camera and player movement remain controlled by the existing game code.
- The prototype inventory shows the planned equipment slots, but their buttons are intentionally disabled until separate, correctly rigged armor meshes are integrated. Primitive box armor is not used as a visual substitute.

## Known limitations / validation gates

- The remote GLB downloads and browser CORS behavior must be confirmed in the deployed GitHub Pages runtime. A successful GitHub Pages build alone does not prove that the external asset host serves the model successfully to the browser.
- The attack clip is a retargeted general attack motion from the shared 24-joint rig. It is not yet a bespoke sword-swing animation authored for ETERNAL REALMS.
- The selected knight asset is one complete armor mesh, not individually detachable armor pieces. A matching under-armor base and separate armor-part meshes are still required for the planned modular equipment system.
- The animation retarget and generated walk cycle require in-browser visual inspection and tuning for hand/foot orientation, root motion and timing.
- A dedicated realistic longsword asset is available at https://vibeassets.io/a/i6qxdomxi0 (CC0), but is not yet attached to the knight's hand in this build.

## Intended next production steps

1. Confirm the knight and retargeted animations load correctly in the live browser.
2. Tune model scale, facing direction, ground contact and sword grip.
3. Integrate the matching gambeson/mail under-armor model (asset ID `bgvqztpyki`) as a base layer.
4. Split or replace the full armor with independently rigged helmet, shoulders, chest, gloves, pants and boots.
5. Author bespoke idle, walk, run, dodge, hit-react and Wuchtschlag animations.
