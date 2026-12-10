---
name: view-to-render
description: Create a polished architectural or landscape render from a supplied Rhino model or fixed-view image. Use when the user requests a render or asks to match a visual reference. Preserve the supplied geometry and camera unless the user explicitly allows changes. Do not use for creating a new design from no source or for engineering analysis.
---

# View to Render

Create an actual image file from the user's Rhino scene or fixed-view image. The user may provide a visual reference for lighting, materials, atmosphere, and image quality. Treat it as a style reference unless the user explicitly identifies it as the project geometry.

## Before rendering

1. Identify the source file, requested view, style reference, desired output, and objects or relationships that must stay fixed.
2. For a `.3dm` source, check that Rhino 8 and its renderer are available. For image-to-image work, check that a real image generation or editing tool is available. A prompt, text response, or screenshot of the app is not an image output.
3. Confirm the tool can make the requested visual change. A default white Rhino render cannot satisfy a photoreal material and planting reference by itself. Do not describe a preview or tone-adjusted massing image as photoreal.
4. Keep the supplied model untouched. Work on a copy when scene changes are needed. Do not add buildings, people, trees, furniture, or other design elements unless the source includes them or the user asks for them.
5. If a required input or capability is missing, stop before claiming completion. Name the missing item and do not invent a file path.

## Workflow

1. Compare the source view with the brief. Record the camera/projection and visible geometry anchors that will be checked.
2. Separate fixed items from permitted visual changes. Keep the camera, massing, footprint, openings, and visible object relationships fixed unless the user says otherwise.
3. Run the verified renderer or image-editing tool with the actual source file. Record the tool, relevant settings or request, and its returned output path.
4. Save a new PNG under `examples/output/` or the user-specified folder. Never overwrite the source model, source image, or earlier run.
5. Open the saved PNG and compare it with both the source and style reference. Check that the requested material and lighting change is visible, the main geometry and camera remain consistent, and the image is sharp, well exposed, and free of distracting render noise.
6. Report the output path, actual tool, checks that passed, visible mismatches, and anything that could not be verified.

## Acceptance for a photoreal reference

- The output is a real, readable PNG created from the supplied source.
- Materials, daylight, shadows, and environmental detail reach the requested reference quality.
- The source camera and specified geometry anchors remain in place.
- The image is not washed out, visibly noisy, or blurred by post-processing.

If any item fails, label the render `NOT ACCEPTED`, explain the specific gap, and do not present it as a finished result. A visually plausible but geometrically changed image also fails.

## Error handling

- Missing source or required target style: ask for the specific missing file or choice.
- No verified renderer or image-editing tool: stop and state which capability is missing.
- Renderer completes but the image fails the visual criteria: keep the actual render as evidence, mark the run as failed, and revise the rendering setup or use a suitable verified tool before reporting success.
- Tool returns no file, or the PNG cannot be opened: mark the run as failed and do not fabricate a link.

## Evidence

For every run, record the date, source file, user request, exact Skill invocation, actual tool, output file, expected conditions, observed result, pass/fail status, and evidence location in `tests/test-log.md`. Keep the source model and original render outputs unchanged.
