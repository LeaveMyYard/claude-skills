---
name: character-shading
description: Shading rules for stylised game characters - procedural fur, cloth and leather, drawn stitches, and keeping hair-thin details such as whiskers and thread from flickering at game distance. Use when writing or reviewing character shaders, choosing anti-aliasing, or when fur looks stretched, thin parts shimmer, or a character looks different in a mirror, portal or menu. Examples are Unity URP.
---

# Character shading

## Fur, cloth and leather

- Store a point in the space of the fibres for every vertex, **taken at rest**, so nothing swims when a limb bends.
- Store the direction the hair points and smear round noise a little along it. Combing the whole noise space instead
  pulls tufts long and thin around a nose.
- Fade out anything finer than a pixel and let broader tufts take over at a distance.
- Keep the modelled shapes, colours and outline. Don't thin the silhouette into loose hairs: a shader can't tell a fold
  inside the face from the outline, so cheeks get holes, and the grain makes shapes less cartoonish.
- Where two fur colours meet, store the distance to the line and let tufts cross it by a few millimetres.
- Where a limb stretches cloth one way, fade the weave instead of drawing it into streaks.
- On a sharp bend a smooth normal can swing past the outline before the cloth does and spark. Clamp it there.
- List for every material what it is made of. Anything unlisted shows up as plain paint, which makes gaps easy to find.

## Hair-thin parts

A whisker or thread of 2–4 mm can be thinner than a pixel at the play camera. Drawn as it is, it falls between samples
and breaks into dashes that jump with every step.

1. Model it at its real thickness. Thickening it for the play camera makes it bold up close.
2. On import, find separate thin pieces and store their width and the colour and normal of the surface beneath.
3. In the shader, widen them to about one pixel and mix in that surface by the same proportion. The part keeps the same
   weight in the picture from any distance and is exactly the model up close.
4. Turn off their shadows.

Anti-aliasing:
- MSAA samples the detail. SMAA and FXAA smooth a finished frame, after detail between samples is already lost.
- Don't stack SMAA on MSAA without measuring. In our test it crawled more than MSAA alone.
- Use `centroid` interpolation for normals under MSAA, or rim light sparkles on round edges.
- Ambient occlusion noise that is rolled again every frame needs temporal anti-aliasing. Without it, use a stable pattern.
- A pass drawn after the MSAA resolve has to fade its own edges.

Measured flicker beyond a perfect picture, eight characters walking at the play camera, 1080p (lower is better; near thin parts):

| Before (SMAA) | MSAA 4x | MSAA 4x + widening | SMAA + widening | FXAA + widening |
| ---: | ---: | ---: | ---: | ---: |
| 16.5 | 10.0 | **8.4** | 13.3 | 11.4 |

MSAA 4x cost about 18 % more GPU time than SMAA there. Measure in your own game.

**How to measure flicker:** render the same moving frames as the game does, and again as the average of many slightly
shifted frames, which stands in for a perfect screen. Compare how much each changes from frame to frame.

## Every shader that draws the character

Portals, mirrors, water, menu stages and film shaders each need the same eye, fur and thin-part code. Keep it in shared
includes and keep a list of the shaders that must include them. Otherwise eyes go blank or fur turns flat in one place.

## Checks

- Compare flat paint and the full material on the same poses: select screen, close, face, play.
- Watch it moving. Shimmer doesn't show in a still.
- Raise the importer version when stored vertex data changes, or old meshes stay in the cache.
