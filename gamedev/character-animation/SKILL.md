---
name: character-animation
description: Rules for believable in-game character animation - contacts, arms and wrists, feet, gaze, expressions, idles that show personality, which motion wins, and tests that catch snapping. Use when adding, fixing or reviewing gameplay animation, procedural posing or IK, or when characters snap, slide, twist a wrist, clip a prop or all feel the same.
---

# Character animation in play

## Principles

1. **A repeated fault needs a system.** If hands or sleeves break again in another move, find the general cause. Patching
   poses one by one never ends.
2. **Check the shape first.** If a limb looks wrong in every pose, the model is wrong.
3. **Change limits for everyone**, not for one character or one pose.
4. **The game rules own movement, reach, ownership and timing.** Animation shows them and never changes them.
5. **Judge at full speed, then frame by frame**, from the game camera and from a second angle.

## Contacts

- Drive the hand from the prop, or the prop from one hand. Never key both separately.
- Body first, then arms, then fingers, then clothing.
- At a handover match position and rotation on the exact frame ownership changes. The receiver closes before the giver lets go.
- Start a pickup from the item's last visible place, and a throw from the visible grip. Let the hand follow through.
- Two hands on a tool sit on its axis. Keep the same handle direction in carry and work, or the hand flips on the first frame.
- Tune by type of hold (box, handle, tool, small, heavy), not by item.
- Measure bellies, aprons and sleeves, and slide a gesture along the surface instead of through it.

## Arms and wrists

- Measure upper arm and forearm for each side. If a target is too far, move the feet, chest or shoulder before
  stretching the arm.
- An empty hand continues the forearm. If a gesture faces the wrong way, move the elbow before twisting the wrist.
- Interpolating between two rotations changes its mind near half a turn. Key such a roll as angles.
- Cues for review, not hard failures: wrist bent over 90°, palm rolled over 120°, elbow folded over 145°, upper arm over
  150° back from the front of the chest, any part turning more than 25° in one frame at 60 Hz.

## Feet

- A planted foot stays fixed to the surface through the whole weight transfer. Check heel and toe.
- Drive the walk from distance travelled, not from time.
- Lift the sole before a turn pulls it off its mark. Check starts, reversals and stops, not only the loop.
- Match step rate and length to speed and leg length, including under load.

## Eyes and face

- Eyes go first, then the head with a smaller turn, then the chest. As the head catches up, the eyes come back to centre.
- Look at what matters: an incoming throw, then the work, then a set target, then nearby activity.
- Drop a target that leaves, goes behind a wall or passes behind the back.
- Vary the blink clock by character. Hold the blink through a throw.
- Let ears and tail arrive a little late.

## Personality

- Give each character a stance, a rhythm and a few habits of their own. From a high camera, elbows, head tilt and feet
  have to say who it is.
- Vary speed and settling too: one snaps, one pours, one overshoots, one moves with a late, heavy arm.
- Show strength through the same action: lean, stride and speed under the same load.
- The first step ends a habit at once. Let the stance peel off underneath the stride in about 0.2 s, with the planted
  foot staying until the gait lifts it.

## Which motion wins

Decide it in one place, in layers that can be tested without a rig:

1. **Whole body:** suspended or riding, then work contact, then slip, then normal movement.
2. **Upper body:** transfers and work beat reactions and gags.
3. **Overlays:** greetings, breaks and cheers need a settled character and give way to any real action.
4. **Accents and gaze:** one accent at a time, over the idle stance.

Set every blended part each frame. A part the live pose doesn't set keeps the mixed value and drifts away.

## Scripted scenes in the game world

- Make a pose a function of absolute scene time, so seeking and playing give the same frame.
- Without state from frame to frame nothing eases by itself. Average look angles and torso bend over a short window.
- Give a walk its duration from its length and a speed. Turn the short way round at the last corner.
- Start a gesture before the last one lets go, or the hand drops in between. Allow at least 0.3 s for one.
- Nobody may jump across a cut or on the return to play. Match the mark, then ease from the last scene pose in about 0.4 s.

## Checks

- Build a rehearsal view: any character, any move, slow motion, frame step, turnable camera.
- Sample every move for every character at 60 Hz and list snaps, foot slides, bad arms and bodies in each other. Keep the
  worst frame of each incident.
- Record accepted poses as a reference. Read the difference before accepting a new one.
- Try the extremes: tallest with smallest, longest and shortest arms, widest belly, heaviest load.
- Photograph close-ups of every character as well. Contact tests have passed visibly distorted thumbs.
- Film old and new versions of the same move side by side.
