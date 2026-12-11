# Textures and Materials

Prompts for surface textures and reference-based maps used in material workflows. For the depth and surface-normal prompts, attach the base-color image directly to each request.

For the Nano Banana Pro roughness and height-map edits, attach the material texture as a reference. The height-map prompt was demonstrated on stone. The ChatGPT floor-texture prompt also requires a reference image. For the customizable clothing pattern, replace the final instruction with your desired pattern details.

## Table of Contents
- [Nano Banana 3](#nano-banana-3)
- [Nano Banana Pro](#nano-banana-pro)
- [SDXL](#sdxl)
- [Midjourney (version unspecified)](#midjourney-version-unspecified)
- [Midjourney V3](#midjourney-v3)
- [ChatGPT (version unspecified)](#chatgpt-version-unspecified)

---

## Nano Banana 3

### Tileable top-down albedo texture with recessed material detail
**Prompt:**
```
Seamless tileable orthographic top-down PBR albedo texture of [YOUR MATERIAL — e.g. heavily weathered overlapping clay barrel roof tiles with mossy crevices]. Deep recessed channels and dramatic stepped undercuts with crisp macro detail. Flat neutral overcast lighting, no directional cast shadows, 1:1 square, fills entire frame edge-to-edge with zero borders.
```
**Source:** [@Atomic0111 (prompt); NoGLoryd on Reddit (11 December 2026)](https://www.reddit.com/r/TopologyAI/comments/1yi4vta/texturing_is_solved_one_click_parallax_materials/)

### Rainbow-encoded depth map from a base-color image
**Prompt:**
```
[TASK: MONOCULAR_METRIC_DEPTH] Produce a pixel-aligned metric depth map registered 1:1 to this image, using a continuous rainbow color gradient for true distance in meters: black at 0m, dark red at 0.38m, red at 0.80m, orange at 1.28m, yellow at 1.83m, yellow-green at 2.47m, green at 3.23m, aquamarine at 4.14m, cyan at 5.28m, sky blue at 6.73m, blue at 8.71m, violet at 11.6m, magenta at 16.5m, pink at 27.4m, pale pink at 50m, and white at infinity.
Calibrate foreground ground distance to camera geometry (close-ups ~0.5-2m, indoor rooms ~1.5-8m, large halls ~2.5-20m, outdoor streets starting around ~5-7m cyan/sky blue at the bottom border and receding to 30-80m+ pale pink and white sky) with sharp silhouettes and smooth planar gradients, zero textures, original colors, or shadows.
```
**Source:** [@Atomic0111 (prompt); NoGLoryd on Reddit (11 December 2026)](https://www.reddit.com/r/TopologyAI/comments/1yi4vta/texturing_is_solved_one_click_parallax_materials/)

### Camera-space surface normals from a base-color image
**Prompt:**
```
[TASK: SURFACE_NORMAL_ESTIMATION] Generate a camera-space 3D surface normal map aligned 1:1 with every pixel of this image (+x right, +y up, +z toward viewer; R = (1 - nx)/2 * 255, G = (1 + ny)/2 * 255, B = (1 + nz)/2 * 255): camera-facing (+Z) is light blue (128, 128, 255), left-facing (-X) is pinkish red (255, 128, 128), right-facing (+X) is teal (0, 128, 128), upward-facing (+Y) is light green (128, 255, 128), downward-facing (-Y) is purple (128, 0, 128), tilted up+camera is pale cyan (128, 218, 218), tilted down+camera is indigo-violet (128, 37, 218), tilted left+camera is orchid pink (218, 128, 218), and tilted right+camera is medium blue (37, 128, 218).
Preserve flat planes, smooth curved surfaces, thin structures, and sharp orientation boundaries while stripping away all lighting, shadows, and textures.
```
**Source:** [@Atomic0111 (prompt); NoGLoryd on Reddit (11 December 2026)](https://www.reddit.com/r/TopologyAI/comments/1yi4vta/texturing_is_solved_one_click_parallax_materials/)

---

## Nano Banana Pro

### Roughness map from a reference material texture
**Prompt:**
```
Generate the roughness map.
```
**Source:** [Nuno Silva on YouTube (12 January 2026, 8:07)](https://www.youtube.com/watch?v=i3UbOzrAgLk&t=487s)

### Medium-contrast height map for slanted and chipped stone faces
**Prompt:**
```
Generate the height map texture. Many of the individual stone faces have slanted or chipped appearance, medium contrast.
```
**Source:** [Nuno Silva on YouTube (12 January 2026, 8:20)](https://www.youtube.com/watch?v=i3UbOzrAgLk&t=500s)

---

## SDXL

### Wood planks with paint splashes
**Prompt:**
```
wood planks with paint splashes texture
```
**Source:** [isa_marsh on Reddit (July 2023)](https://www.reddit.com/r/StableDiffusion/comments/151b9es/sdxl_for_texture_generation/)

### Roses and vines printed fabric texture
**Prompt:**
```
roses and vines print fabric texture
```
**Source:** [isa_marsh on Reddit (July 2023)](https://www.reddit.com/r/StableDiffusion/comments/151b9es/sdxl_for_texture_generation/)

---

## Midjourney (version unspecified)

### Stylized hand-painted rock texture for a game material
**Prompt:**
```
stylized-seamless 2D texture of hand-drawn rock. Hand Painted, Blender, Substance designer
```
**Source:** [waizubr on Reddit (25 September 2022)](https://www.reddit.com/r/Unity3D/comments/xnh9ke/i_am_using_an_ai_to_generate_textures_for_my/)

### Customizable repeating clothing texture pattern
**Prompt:**
```
intricate pattern, clothing pattern, texture, perfectly seamless 8k texture, repeatable pattern, *enter any specific direction you want the texture to go*
```
**Source:** [wrld_bld on Reddit (12 September 2022)](https://www.reddit.com/r/aiArt/comments/xc2x5q/creating_seamless_textures_with_midjourney/)

### Square Calacatta marble slab texture
**Prompt:**
```
large slab of calacatta marble texture --tile --ar 1:1
```
**Source:** [Curved Axis (5 February 2024)](https://www.curvedaxis.com/news/9-practical-ai-uses-in-architectural-visualisation)

---

## Midjourney V3

### Tileable underwater tie-dye caustics
**Prompt:**
```
underwater tyedye caustics. --tile --v 3
```
**Source:** [Omni_artist on Reddit (15 March 2023)](https://www.reddit.com/r/midjourney/comments/yoqo24/seamless_patterns_in_v4_without_tile/)

---

## ChatGPT (version unspecified)

### Extract a seamless game-floor texture from a reference image
**Prompt:**
```
ChatGPT, I have a request from you.
I’m going to add the floor tile you see in this image to my game. I just want you to generate a textured image of this floor tile — only the tile's texture, nothing else in the scene.
Make sure it’s seamless.
```
**Source:** [AnadoluSaykodeli on Reddit (9 April 2025)](https://www.reddit.com/r/ChatGPT/comments/1juxe2c/chatgpt_can_generate_seemless_textures/)
