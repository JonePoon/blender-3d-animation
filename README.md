# blender-3d-animation

A Claude/agent skill for making 3D animation in Blender that **actually moves** — rigging, pose keyframes, camera moves, deterministic rendering — plus the hard-won gotchas that cost a full day to find.

## Why this exists

I asked an agent to "make a 3D animation." It built a scene with four keyframed props and eight static cameras, exported it with `--skip-video`, and handed me a manifest full of `null` playblasts. The AI video model it fed only ever saw a single still frame, so it invented the motion from the prompt. The result looked like a slideshow of blocky figures.

This skill is the checklist I wish I'd had. Every rule below is there because breaking it produced a specific, measurable failure.

## What's inside

| Section | What it covers |
|---|---|
| Rigging | Vertex groups + Armature modifier (never bone parenting) |
| Pose animation | `rotation_euler` keyframes, BEZIER interpolation |
| Joint seams | Spheres at joints to fill gaps when rigid parts rotate |
| Camera moves | Closed-form distance solve, not heuristic auto-framing |
| Narrow sets | Corridor clamp so side/orbit cameras don't end up inside the wall |
| Materials & lighting | Materialize a blockout for EEVEE rendering |
| FX & culling | Why slash arcs and mist blow out the frame; per-shot character culling |
| Duration alignment | Retime the whole timeline to match target length |
| Handoff to AI video | Three H3 paths (AICG3D nodes / cloud API / native nodes), limits, prompt split |
| Assembly | Normalize before concat |
| Verification | The one hard metric that proves it moved |
| Performance | Measured EEVEE vs Cycles on an integrated GPU |

## The one metric that matters

```python
# first frame vs last frame, per shot
diff = sum(1 for p in px if p > 12) / len(px) * 100   # must be > 5%
```

**Below 5% means nothing moved.** This is the only check that catches "I think I made an animation" when you didn't. It caught a shot sitting at 1.8% that looked plausible in a thumbnail but was four seconds of a static blockout.

## Three mistakes worth the whole skill

**1. `autoframe` is wrong for close-ups.**
"Subject must fit entirely within frame" pushed a 120mm face close-up from 2.35m to 14.6m. Four of eight shots were ruined. Solve the distance from subject bounds and desired fill instead:

```
d = (need / fill) / (2 · tan(fov / 2))
```

**2. Bone parenting flies apart; armature modifiers don't.**
Bone parenting depends on an exact `matrix_parent_inverse`. Get it slightly wrong and limbs detach on the first rotation. Rigid skinning (every vertex weight 1.0 to one bone) is the boring, correct answer.

**3. A blocky white model cannot be repainted into a photoreal human.**
Downstream video models only add material — they don't fix proportions. If the output needs to look human, the first frame has to start photoreal. Use the blockout to lock motion, not appearance.

**4. Clamping the camera's height is not enough — clamp its sideways position too.**
In a 4.6 m wide alley, the closed-form solve pushed five of fourteen cameras inside the wall solids: pure black frames, no error. Rotate the camera back into the corridor around the subject, and apply that clamp to **every frame** of the move, not just the base position.

**5. Turn off EEVEE Next raytracing on integrated GPUs.**
5.5 s/frame with it, 2.0 s/frame without — a 14-shot film drops from two hours to 47 minutes, and the blockout looks the same. Cycles CPU measured 37.8 s/frame on the same machine: not an option without a discrete GPU.

## Install

Copy `SKILL.md` into your agent's skills directory:

```bash
mkdir -p ~/.config/alma/skills/blender-3d-animation
cp SKILL.md ~/.config/alma/skills/blender-3d-animation/
```

Or point your skill installer at this repo.

## Requirements

- Blender 3.6+ (4.5 LTS recommended)
- Pure `bpy` + stdlib — no pip packages
- ffmpeg for encoding frames to mp4

## License

MIT
