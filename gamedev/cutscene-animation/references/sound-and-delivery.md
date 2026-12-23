# Timing, sound and delivery

## Edit

- Plan shots as a chain of causes. For each beat note the frames, framing, what draws attention, what changes, and what
  must match in the next shot.
- Hold an insert long enough to read once at normal speed, then return to the listener.
- Give a reaction time to cause the next action.
- Keep the sound bed running across inserts.

## Clocks

- Use zero-based half-open ranges `[start, end)` in frames. At 24 fps and 48 kHz one frame is 2,000 samples.
- Start all sound stems at frame zero, including any lead-in.
- Keep the **edit clock** (captions, sound, delivery) apart from the **action clock** (the performance), because a
  performance may hold while the edit runs on. Know which one a function takes.
- In a recut move dialogue, mouth, effects, music, captions and picture cues together. A matching total length can hide
  cuts that shifted inside.

## Voice and mouth

- Record a connected speech as one take where possible. Keep room tone under trims.
- Place each voice in the scene: distance, room, speaker, side. Change it with the camera.
- Put sounds on contacts: landing, slide, latch, cloth, liquid.
- Loudness of clean dialogue, smoothed over neighbouring frames, gives a usable jaw. It gives nothing else. Key lip
  closures, round vowels, bites, breaths and silent reactions by hand.
- Start sighs and breaths before the spoken sound.
- Listeners keep their own gaze and expression.
- Keep the times of gestures in one table, relative to the start of the line. When a voice take changes, move the words
  there first.

## Captions

- Allow reading time and split where speakers change. Label overlapping speakers.
- Keep clues out of the lower part of the picture. Check with captions and the skip prompt visible.

## Blender to Unity, sampled animation

- Bake shape keys, particles and lazy geometry before freezing the hierarchy. Check that everything with its own motion
  was recorded: a mesh can move in Blender and stand still in the game.
- When the export swaps Y and Z, reverse the triangle winding and convert rotations to `(-x, -z, -y, w)`.
- Deforming meshes need stable topology and the same corner order in every frame. Export normals as well.
- Export the **vertical** field of view. For a 36 mm horizontal sensor at 16:9 it is
  `2 × atan((36 × 9/16) / (2 × focal length))`, in radians.
- The same focus distance doesn't give the same depth of field in another renderer. Check by eye.

## Playback in the game

- Test finish and skip separately. Both must leave the same progress.
- Use a held button for skipping, so a tap or a button already held doesn't skip.
- Online, the host owns the timeline. Test a late join, pause, resume and host skip.
- Missing data or stalled playback must never strand the players.
- Restore camera, listener, interface and music. Release the scene's assets.
- Leaving early keeps the scene unseen. Replaying it doesn't change progress.
