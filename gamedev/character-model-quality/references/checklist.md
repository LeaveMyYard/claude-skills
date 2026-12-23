# Checklist

Go part by part and write down for each line that it was looked at.

**Still the same character**
- Silhouette, proportions, colours, markings, expression and signature props match the version you started from.
- No drift towards old concept art, and nothing taken from another game or film.
- Height and place in the line-up have not moved.

**Head**
- Skull, ears, cheeks and muzzle are one skin. No cone on a ball, no ring where a part goes in.
- An ear grows out of a wide root and leans without the root moving. Its inside has a rim and depth.
- The neck grows out of the jaw into the collar. No gap in a turn or a nod.
- Markings follow the form and don't step from triangle to triangle.
- Fur tufts are one size, lie the way hair would, and are never drawn out long. No seam at ears, neck or cheeks.
- Brows and moustaches lie on the skin and follow it in every mood. Check from the side.
- Whiskers have a root and don't pass through cheek, collar or straps.
- Nose, mouth, tongue and teeth: no gaps, nothing through the lip in any mood.

**Eyes**
- A blink **never** shrinks or flattens the eyeball. The lid slides over an eye that stays where it is.
- Lids don't stand off the head. Solid shells can look like a clam from the side; lids painted by the material don't.
- Lashes move with the lid line.
- Pupil, iris and glint are in the material, not small spheres that can sink in or poke through a lid.
- The eye meets the skin without a cut-out rim or dark gap, from the front, both sides and above.
- Half shut, shut, wide open, every mood, looking left and right.

**Clothes**
- Straps, pockets, bibs, patches and toe caps are part of the cloth. Nothing hovers or shows through the piece above it.
- A strap ends under its button, a button sits in the cloth, a tail comes out of a finished slit.
- Outlines are smooth lines with real corners. No steps, teeth or slivers of light.
- Hems and turned cuffs have thickness. Look up a sleeve and into a trouser leg.
- Hats, belts, scarves and glasses touch what they rest on.

**Stitches and laces**
- Whole stitches, evenly spaced. No half stitch at a corner or where rows meet.
- Rows keep one distance from the edge and stop where another piece covers them.

**Boots**
- One piece from sole to shaft. The trouser leg covers the edge of the shaft in every step, and the sole stays on the floor.

**Stance**
- Feet stand under the hips. Seen from the front, a leg leans out by about 7° at most in the model, equally on both
  sides, and by about 11° in a standing pose. Wider reads as the splits, above all from a high game camera.
- The gap between the boots is a quarter to a third of a boot. Boots must still pass each other in the walk and run.

**Hands**
- See the `cartoon-hands` skill.

**Materials and light**
- Everything is made of something. Nothing is left as shiny plain paint that isn't metal, eye, nose or a hard tool.
- Cloth doesn't streak under a raised arm. No sparks along a lit edge, no bright patch on a bent knee.
- A patch of light with straight edges is a fault in the normals or a hidden step below.
- Look under every light the character appears in, and through every shader that draws it.

**Mesh**
- Triangles go where the shape bends. No rows piled up at a pole, no dense caps on beads, nothing that is never seen.
- No triangle turned against its light, few slivers, no open edges except where a part goes into another.
- Nothing floats and nothing cuts through anything else at rest, in the idle or in the walk.
- What can be drawn is not modelled: thread, laces, freckles, pupils, small prints.
- Under the budget set for this game. As one example, a co-op game with eight furry characters used 50,000 triangles
  without hands and 9,000 for the head at full detail. One character went from 179,440 to 77,225 with hands.

**Distance**
- At 900 pixels tall at least 70 % of the triangles are drawn, in play no more than a quarter.
- Compare the play view with and without LODs: no part may vanish or change colour. Whiskers and thread go first.
- Small parts cast no shadow.

**Motion.** Watch, don't only sample.
- Arms through their whole range: no pinched shoulder, no hole in the armpit, straps and collar stay on the shirt.
- Walk, run, jump, carry, push, sit, fall, cheer: cloth stays outside the body, cuffs stay on the boots, and tail, ears,
  hat and tools don't pass through anything.
- Weights change smoothly along a strap and beside it.
- Every mood and a slow blink, from the front and the side.
