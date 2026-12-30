# Diamond 3D science explainer — visual source

> **Source snapshot:** [Download the complete source archive](diamond-3d-science-source.zip), then extract it. The ZIP preserves the original code folder structure and included notices. SHA-256: `28bc7ec65db672d5869f386f9206f556c059607de293d2a67667a6a04de34746`. The complete source is inside the ZIP. Extract it before following the instructions below.

A 24-second animated science demonstration with procedural Blender meshes and a custom EGL OpenGL rasterizer. The reaction and flames are schematic visual illustrations, not experimental instructions. The scientific context is carbon oxidation in oxygen; actual combustion conditions vary.

## Requirements
Blender 4.3+ (NumPy in its Python), Python 3 with a virtual environment, EGL/OpenGL 3.3 or compatible software renderer, FFmpeg built with libass, and a Devanagari font such as Noto Sans Devanagari for the Hindi text.

## Run (project directory)
```sh
python -m pip install -r requirements.txt
blender -b --python export.py
python gl_render.py test
python gl_render.py
python encode.py
```
The export regenerates editable Blender scenes and geometry; the test mode makes one preview per scene. For a single scene, use `blender -b --python export.py -- 1` and `python gl_render.py test --scene 1`. Full visual output is `Diamond_Visual_Silent.mp4`.

Original technical references: [GIA diamond care](https://www.gia.edu/diamond-care-cleaning), [ACS chemistry reference](https://pubs.acs.org/doi/10.1021/ed200276c).
The generated .blend files, previous narration script, voice synthesis and soundtrack encoder were deliberately omitted.

## Source release status
This is an audited visual/code-only archive, not the original finished narrated video. No project-level software license was supplied; no new license is granted by this archive. Third-party licenses, where present, remain with their respective content. Generated frame sequences and video outputs are excluded.
