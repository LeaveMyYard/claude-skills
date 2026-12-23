# Game development skills

Rules collected while making a stylised 3D co-op game with animal characters in Blender and Unity. The rules are
general; numbers from that game are marked as examples or starting points.

| Skill | Use it for |
| --- | --- |
| [character-model-quality](character-model-quality/SKILL.md) | bringing a character model up to a measured bar in review rounds |
| [cartoon-hands](cartoon-hands/SKILL.md) | proportions, poses and grips of four-fingered hands |
| [character-shading](character-shading/SKILL.md) | fur, cloth, thin details, flicker |
| [character-animation](character-animation/SKILL.md) | gameplay animation, contacts, gaze, idles, priorities |
| [cutscene-animation](cutscene-animation/SKILL.md) | staging, acting, sound and in-engine playback of story scenes |
| [cutscene-review](cutscene-review/SKILL.md) | independent director and first-time viewer reviews |

Install all of them from the root of the clone:

```sh
mkdir -p ~/.claude/skills
for s in "$PWD"/gamedev/*/; do ln -s "${s%/}" ~/.claude/skills/; done
```

Each skill is linked by itself, because Claude Code looks for skills directly inside `~/.claude/skills`. They can also be
read as plain documents.
