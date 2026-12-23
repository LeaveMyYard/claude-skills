---
name: character-model-quality
description: Bring a stylised 3D game character up to a production bar through rounds of independent review and fixing, with a checklist for head, eyes, clothes, boots, stance, materials, mesh, LODs and motion and a measured definition of done. Use when building, polishing or reviewing a character model, when a model looks like stuck-together parts, or when asked whether a character is game-ready.
---

# Character model quality

The goal is a production-grade version of **the character that already exists**: it holds up when a cutscene fills the
screen with it and costs little in play. It is not a redesign.

## Principles

1. **One character first.** Take a single character all the way, get it approved, then repeat the same process on the
   others. Changing the whole cast at once hides what is wrong. Run characters in parallel only once the process is proven.
2. **Look large.** Judge pictures at about three times game size, cut into pieces. A whole figure on one sheet hides
   everything but the worst faults.
3. **Shape before pose.** If a body part looks wrong, study drawing guides, measure proportions and compare with the
   concept art before touching animation.
4. **General cause before single fix.** A fault that comes back, or shows on several characters, gets a system or a
   shared fix, not another patch.
5. **Measure and look.** Numbers miss ugly shapes and eyes miss cost. A model needs both.
6. **Done is a list, not a mood.** Don't ask the owner "are you happy with it?". Report pass or fail against the bar.
   Ask them about taste and direction, with pictures.

## Roles

| Who | Does | Never |
| --- | --- | --- |
| Lead | keeps the list of findings, looks at every picture, sets the order | models |
| Author, the same one every round | fixes, and checks each fix on a picture of its own | decides that a finding doesn't count |
| Reviewer *look* | what a player sees: head, face, fur, clothes, boots, props | changes files |
| Reviewer *mesh and motion* | the net, weights, LODs, cost, every pose | reads the author's explanations before looking |
| Last reviewer | the whole list on the finished commit | has seen the character before |

With subagents, make each a separate one. Alone, keep the order and do the review passes separately from the fixing.

## A round

1. **Round 0:** photograph the character as it is and review the whole [checklist](references/checklist.md) before
   changing anything. Expect a long list. A short one means nobody looked closely.
2. **Order the list:** structure (one surface, one boot, sewn-on clothes), then shapes, then materials, then stitches.
   A stitch on a boot that will be replaced is wasted.
3. **Fix** in groups. Look at a close picture of each fix *and of what lies next to it*.
4. **Review again** on fresh pictures: is each finding gone, then the whole checklist once more. New faults come from fixes.
5. Repeat until done. After six rounds stop and report what is left and why.

### A finding

```
M-14 | High | Trousers, back pocket | r2/close-0007.png, 1240,2280 300x230
The stitch at the upper left corner is split in two.
Expected: whole stitches on both rows.
```

No picture, no finding. Write what is seen first and the guessed cause second.

| Severity | |
| --- | --- |
| Blocker | broken, or no longer the same character: a hole, a part that comes off in a move, another face |
| High | seen at once on a select screen or in a cutscene: floating parts, a cut-out edge, streaked cloth |
| Medium | seen when the picture is large: a split stitch, a kinked outline, light along triangle edges |
| Low | seen only in the wireframe, or by someone who knows it is there |

## Done

All of these, on one commit:

- No open Blocker, High or Medium. Open Lows are written down.
- A reviewer new to the character went through the whole list and found nothing above Low.
- The mesh checks are clean and triangle counts are under the project's bar.
- No other character changed. Compare pictures from before and after.
- The project's character tests pass.

Hand in a turnaround, face, moods, a slow blink and moves, before beside after; the wireframe before and after; triangles
at cutscene, select and play size; what is left open; what was and wasn't tested.

## Building techniques

See [building.md](references/building.md) for one-piece heads, sewn clothes, sleeves, eyes, levels of detail and
working on several characters at once.
