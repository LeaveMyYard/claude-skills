---
name: cartoon-hands
description: Proportions, poses, grips and checks for four-fingered cartoon hands (three fingers and a thumb) on stylised 3D or 2D characters. Use when modelling, rigging, posing or reviewing cartoon hands or paws, or when hands look too long, too wide, stiff, like a rake or claw, or stuck to a prop.
---

# Cartoon hands

**Fix the shape before the pose.** Rake fingers on a flat palm look wrong in every pose, and tuning joint angles never
cures it. Measure first.

## Measure

Hand open, fingers straight, from the back, no perspective ([diagram](assets/target_hands.png)):
**P** palm length from wrist to the bottom of the finger gaps, **F** *visible* middle finger from gap to tip,
**L** = P + F, **W** palm width at the finger roots without the thumb, **t** finger thickness at half length.

Check in this order. The first one out of range is nearly always the thing to fix.

| Ratio | Typical | Heavy build | Light build | Out of range looks like |
| --- | --- | --- | --- | --- |
| L/W | 1.8–2.0 | 1.5–1.8 | 2.0–2.2 | paddle, or rake |
| F/P | 0.90–1.05 | 0.85–1.0 | 0.95–1.05 | stub, or spider |
| W/P | 0.95–1.10 | 1.05–1.20 | 0.88–1.0 | wide slab |
| t/F | 0.34–0.40 | 0.40–0.46 | 0.32–0.38 | twigs |
| three t / W | 0.85–1.05 | 0.95–1.05 | 0.85–1.05 | fork |
| little / middle finger | 0.68–0.78 | 0.72–0.82 | 0.68–0.75 | comb |
| wrist / W | 0.55–0.70 | 0.70–0.85 | 0.45–0.60 | pipe |

- A finger that looks too long is often only too thin. Check t before shortening F.
- Too wide with a low finger sum: narrow the palm, don't spread the fingers.
- The little finger's root sits 0.15–0.20 P lower than the others.
- The thumb is short (free part 0.5–0.7 F), a little thicker than a finger, and rooted at the wrist.
- The palm is a cushion with arched knuckles, not a board.
- The forearm is part of the hand's shape. The wrist is narrower than both palm and forearm.

[One error at a time, drawn](assets/wrong_hands.png). The ranges are starting points, some from few drawings. The guide
marks each number as sourced, measured or opinion.

## Pose

- At rest every finger is bent, the index least and the little finger most, and the wrist is slightly bent. Two fingers
  together, one apart. Never equal gaps.
- Walk: open, relaxed hands that trail the arm. Run: loose fists.
- A fist is a ball. Curled fingers get visibly thicker, and the thumb lies across the front.
- Wrap palm and fingers **round the object**. Never push a prop through a finished fist.
- A handle is about one finger thick and lies diagonally across the palm, roughly 110–120° to the forearm.
- A pail hangs from a hook grip: knuckles nearly straight, outer joints bent, straight wrist.
- Fingers too short for the handle: thin the handle where it is held, seat it deeper, then let the tips rest on its
  front. Stretch fingers last.

## Work order

1. Read the section of the [full guide](references/guide.md) for the job: proportions (2), construction (3), poses with
   joint angles (4), bare paws (5), mistakes (6), 3D joints and topology (7).
2. Build **one** character's hand, open and flat, and look at it large beside the character's concept art. Concept art
   can have bad hands too; the ratios win.
3. Show it open, flat, loose and as a fist, from the back, palm, side and thumb side. Get it approved before starting a second character.
4. Put it in the game and film the same moves with the old and the new hand side by side.
5. Repeat the same process for each character. Vary size and wrist first, finger shape second.

## In a rig

- Put the knuckle pivot 0.15–0.25 P **below** the visible gap. At the gap, fingers hinge like a lid.
- Give each knuckle a helper bone that turns half as far as the joint, so a bent finger keeps its thickness.
- For many props, close the fingers by a system: each joint bends until its pad touches simple collision bodies fitted to
  the prop, then the thumb looks for the best place opposite. Fix a bad grip in the system, not for one prop.
- Test every hand on every prop for fingers inside it, fingers hanging loose, and twisted or pinched joints. Tests
  can't tell whether a hand looks natural, so photograph it as well.

## Final look

1. Black silhouette at game distance: can you count thumb plus three, or read "fist" or "holding"?
2. Fuse the three fingers in your mind. A bad mitten shape can't be saved by fingers.
3. Turn the camera all the way round. A thumb that is right from the front can grow from the back of the hand.
