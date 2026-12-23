# Building techniques

Learned on scripted Blender characters exported to Unity. The ideas carry over to other tools.

## One piece, not a heap of solids

A model made of solids that stand in each other passes in a film shot and fails up close in a game: cones stuck on a
ball, straps hovering over a shirt, boots in two halves, thousands of triangles nobody sees.

- **Head:** melt skull, ears and neck into one surface and lay a new, even quad net over it, with rows along the rim of
  each ear and rings down the neck. Cut it only where a control needs its own part, and let the skins overlap by one row
  under the edge, or light shines through.
- **Markings:** cut a second fur colour into the finished net as one line, instead of colouring whole triangles.
- **Sewn-on pieces:** cut the outline of a pocket, strap or toe cap into the finished cloth and raise what lies inside it
  by its thickness, with a soft edge. It takes its weights from the cloth, so it can't float or poke through.
- **Stitches and laces:** store how far along a row and how far from it each point lies, and let the material draw the
  dashes.

## Clothes that move

- Make a shirt **one closed cloth from cuff to cuff**, without slits, doubled layers or a strip behind the sleeve. Cut
  armholes and sew the sleeves in.
- Share the turn of the arm between chest and sleeve over a row of joints. A single blend pinches the shoulder shut on an
  overhead reach.
- Solve weights over a set of reaches instead of painting them for one pose. Average normals over the same reaches.
- Open the cloth hidden in the armpit as the arm goes up.
- Trousers: both legs join one seat and share the inseam vertices. The cuff follows the foot, the waist follows the hips.
- Keep subdivision before the armature so weights follow the cloth.
- Keep stiff things (brushes, rulers, buckles) on their own controls.

## Eyes

- Keep the eyeball's shape constant and move only the lid.
- Draw iris, pupil and glint on the eyeball by material. Move the picture to look, scale it to dilate.
- Where eyes run round the side of the face, draw the lids on the eyeball too.
- Every shader that shows the character (portals, mirrors, menus) needs the same eye code, or the eyes come out blank.

## Sizes

- Keep one table of character heights for the game, menus and film. Fit each mesh to it at load.
- Leave the player root and the world at unit scale. Fit clothing to its wearer. Keep props in world units and solve for wrists.
- Keep collision and gameplay reach separate from visual size.

## Levels of detail

- Use one model with lighter versions, full in cutscenes and light in play. With one skeleton and one set of animations
  there is nothing to keep in step.
- Count draws as well as triangles. Shadows can draw each part several more times, so turn them off for small parts.

## Several characters at once

- Each character has its own branch and its own files.
- Put a change to shared code in its own commit, with a parameter whose default keeps the old behaviour. Merge it the
  same hour, not at the end.
- Never work around a shared fault for one character. The others have it too.
- Make builds repeatable, so an unchanged character exports to the same bytes. Unordered sets and changing thread counts
  break this.
- After a shared change, prove by comparison that no other character changed.
- Split ownership of hands, sleeves and models explicitly when different people work on them at once.
- A bigger tail or wider cuff can touch a door frame or a neighbour. Replay existing scenes before merging.
