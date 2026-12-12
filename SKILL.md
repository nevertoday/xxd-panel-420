---
name: xxd-panel-420
description: "XXD Panel 420｜Duotone Event Diptych: turns a photo into a vertical two-part poster: the upper half keeps its photographic look, while the lower half cuts out the central subject and repeats it over a flat pastel field in a duotone drawn from the photo's dominant hue. The subject fades into the field near its top and runs off the bottom edge. Oversized white block letters sit offset at the left, a calligraphic swash loops diagonally around the subject from the upper right, and thin concentric arcs spread on both sides; one complementary-colour square accents the composition. Archive numbers, a place-or-object title, smaller English, dot-marked micro labels and date ticks make the lower half read like an event ticket, without reflective copy. Outputs PNG comparisons, design-only images or device wallpapers, from one photo or a folder. Use when the user invokes xxd-panel-420 or asks for a pastel duotone event poster with a cutout subject from a photo."
---

# XXD Panel 420

Create finished PNG artwork from the current user-supplied photograph or image directory. Read `references/original-prompt/zh-CN.md` completely immediately before every generation. That Chinese source brief is the sole creative and aesthetic authority; never summarise, translate, blend, or replace it with this file, a README, a sample, or another Panel.

Read `references/soldier-runtime.md` completely immediately before building every generation request. It is the sole family runtime contract for parameters, preference reuse, directory batches, preflight, prompt assembly, bitmap execution, output isolation, and acceptance. This Skill must not write a second art direction or a second runtime.

## Panel-specific overlay

The upper half keeps the photograph's true photographic look; the lower half becomes a full-bleed, single-colour pastel field in a mid-high key hue taken from the photo. Cut out the core subject and stand it upright on the central axis, bleeding off the bottom edge, with its upper part fading into the flat field. Use duotone mapping and a gradient mask so image and field meet softly. Keep a symmetrical central structure, with giant white letters offset at the upper left and lower left, cropped by the edges; set one calligraphic swash diagonally at the upper right as a counterweight, looping around the subject and partly disappearing behind it. Thin concentric arcs spread from both sides, while the full composition stays dense yet orderly. Interweave type and subject in front and behind. Keep the hue tied to the photograph's dominant colour, with crisp white type and one small square in a complementary colour. The lettering reads like an event ticket stub: an archive number, a title taken from a place or object in the photo, smaller English beside it, dot-marked micro labels and date ticks along both sides. Text may be in any language; Chinese, when used, is in simplified characters. Keep the mood romantic, uplifting and airy, without reflective copy. Reject reflective copy, a non-photographic upper half, a horizontal split, off-axis subject placement, and colours outside the photo-led pastel duotone with its single complementary square.

These overlay rules add to `references/soldier-runtime.md`. They never replace the source brief or the family runtime contract.

Write every selected final PNG directly inside one fresh task directory under `~/Desktop/xxd/xxd-panel-420/` (or the explicit `--out` root). Use collision-safe filenames; do not create source, mode, or size subdirectories and do not generate an automatic contact sheet.

## References

- `references/soldier-runtime.md` — family runtime contract used at generation time
- `references/original-prompt/zh-CN.md` — canonical source brief used at runtime
- `references/original-prompt/README.md` — translation index and authority note
- `references/runtime-preferences.md` — safe delivery-preference reuse
- `references/sample-workflow.md` — sample-artwork maintenance only; never a runtime prerequisite
- `references/xxd-panel-420-prompt.zh-CN.md` and `.en.md` — delivery adapter notes matching the family runtime blocks
