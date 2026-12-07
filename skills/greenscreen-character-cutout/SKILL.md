---
name: greenscreen-character-cutout
description: >-
  Removes solid green-screen backgrounds (#00B140) from animated character
  videos frame-by-frame into transparent WEBP sequences for 4K Remotion
  scenes without holes in dark lenses, floor shadows, jagged edges, or green
  fringe. Use when keying animated characters, generating light/dark QA contact
  sheets, or integrating character frame sequences into Remotion.
---

# Green-Screen Character Cutout (Zero-Defect Pipeline)

Based on Levi Lab's *"Personagem sem fundo, sem defeito"* workflow for
turning green-screen character clips into 4K-ready transparent WEBP sequences
for Remotion.

## Pipeline Overview (Stop at ✋ Checkpoints)

1. **Extract Full-Resolution Frames (`PNG`)**
   - Separate each character video into PNG frames at native full resolution (e.g., 1440px). Never downscale (720px causes soft/jagged edges in 4K).

2. **Key Out Green Frame-by-Frame (`WEBP` with Alpha)**
   - Run a Python script (parallelized: one process per character) applying all **5 Cutout Rules** simultaneously:
     1. **Green dominance for shadows**: Classify background where `(G - max(R, B)) / G` is high—catches both `#00B140` and dark-green/gray floor shadows.
     2. **Preserve dark glass/reflections**: Dark holes completely enclosed by the character (camera lenses, glasses, screens) are glass, not background—keep opaque.
     3. **Crevices vs. true holes**: Thin closed gaps inside the silhouette (arm-to-body shadow) stay character; large round enclosed gaps (handles, cords) stay transparent.
     4. **Remove stray islands**: Drop small disconnected shadow specks away from the main body.
     5. **Despill**: Remove green reflection on border pixels only (or full body if the character has zero green).
   - *Rule preservation*: When fixing a defect, add the new rule without reverting earlier rules, then re-verify all characters.

3. **3-Frame Smoke Test ✋**
   - Run first on **3 frames** (start, middle, end) of one character.
   - Generate a contact sheet over **both light and dark backgrounds** plus zoomed crops of hard areas (lens/glass, eyes, under feet, arm-body gap). Wait for approval before batching.

4. **Parallel Batch Processing**
   - Run the approved script across all characters in parallel (one process per character).

5. **Full QA Contact Sheet & 5-Point Checklist ✋**
   - Per character: 6 spread frames on light + dark backgrounds at final 4K display scale (~1500px).
   - Audit every character against the 5 questions in [cutout-rules-and-prompt.md](references/cutout-rules-and-prompt.md). Re-run locally (zero generation credits) if any defect appears.

6. **Remotion Scene Integration**
   - Render each character with `<Img>` swapping WEBP frames at **30 fps**, looping if the scene duration exceeds the clip.

## Subagents for This Workflow
- `greenscreen-cutter`: Frame extraction + Python WEBP alpha cutout.
- `cutout-reviewer`: Light/dark contact sheets + 5-point defect audit.
- `remotion-scene-integrator`: 30 fps `<Img>` Remotion component integration.
