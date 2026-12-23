---
name: cutscene-review
description: Review a cutscene, animatic or trailer cut with two independent audiences, a director who knows the intent and a first-time viewer who knows nothing, then reconcile, repair and recheck. Use for iterative review of a storyboard, animation, edit or in-engine capture. For making a scene use cutscene-animation.
---

# Review a cut with two audiences

The maker already knows what every shot means, so the maker can't tell whether it reads.

## Prepare

- Identify the exact file: stage, frame rate, duration, voices and captions, commit and a short file hash. Keep the baseline.
- Collect what the audience has really seen before this scene. Leave out future reveals and offscreen lore. For an
  opening say that nothing comes before.
- Start two read-only subagents in parallel with fresh context. Neither sees the other's findings until both are done.
- The viewer is **new every round**, gets a neutral filename and only the viewer brief. Keep script, code, boards, intended
  meaning and earlier feedback away from it.
- Use real picture evidence. If a reviewer can't play video, extract ordered, timestamped frames from the actual export,
  and state how densely. A script or a single still can't clear animation:

```sh
ffmpeg -v error -ss 9.75 -i "$cut" -vf "scale=384:-2,tile=4x4" -frames:v 1 "$scratch/contact.jpg"
```

## Director brief

1. After a first pass without notes, read script, board and timing. Say what changes during the cut, when each clue first
   reads, and whether each reaction follows its cause.
2. Look at short motions at native frame rate through anticipation, contact, release and settling. Sample both sides of
   each suspicious cut.
3. Check finger contact, wrist and elbow arcs, limb length, planted feet, weight, cloth, eyes leading the head, blinks,
   breaths, mouth timing, intersections, flicker, screen direction, framing and captions. Check sound against picture if
   it can be heard.
4. Include an ordinary walk or idle as well as an extreme reach.
5. For each finding: frame range, what is seen, effect on the viewer, severity, smallest correction. Separate defects from
   taste. State coverage and what wasn't checked. Don't edit.

## First-time viewer brief

> Go through the earlier scenes first, then this film in order, without consulting anything else. Write down your first
> impressions before replaying anything. In your own words: what happened, what did each character seem to want, what
> changed, and what do you expect next? When could you first tell what was going on? Where were you curious, amused, sad,
> bored, lost or rushed? Separate what you saw from what you guessed. Name any words you could only read on replay and any
> moment you still can't explain. Say how you inspected picture and sound. Don't propose a rewrite and don't edit.

## Decide

- Group findings by shot, symptom and time. Put first what both noticed, and anything severe on its own.
- A director's explanation doesn't resolve a viewer's confusion.
- Report **every** unclear beat to the owner, even if only one reviewer raised it: the time, how it read, what was meant,
  a short choice and a recommendation.
- Changes to meaning, shot order, staging, dialogue or story timing wait for the owner. Clear technical defects are fixed
  directly when changes were asked for.
- Fix at the source, render the changed ranges with a margin, rebuild the cut, and check length, captions, mix and both
  sides of every join.
- Recheck with both roles and a new viewer. Stop when no actionable defect remains, the owner has to choose, or something
  blocks checking. Approval by reviewers is not approval by the owner.
