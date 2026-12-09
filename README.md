# Project IGI Converter

**IGI1Conv and IGI2Conv provide desktop and command-line tools for Project I.G.I. and I.G.I. 2: Covert Strike assets.** Extract resources, convert textures, inspect models and animations, edit scripts and metadata, and rebuild supported native containers.

The desktop distribution contains two separate applications built from shared C++ parsers, codecs and Qt interface code. Use **IGI1Conv** for IGI1 files and **IGI2Conv** for IGI2 files; formats with the same extension can have different layouts between games.

[Download the latest release](https://github.com/heaven-hm/project-igi-converter/releases/latest) · [Desktop source](https://github.com/heaven-hm/project-igi-converter/tree/feature/unified-igi-desktop-qt/converters) · [Validation reports](https://github.com/heaven-hm/project-igi-converter/tree/feature/unified-igi-desktop-qt/converters/docs)

## Project background

**IGI1Conv** is a converter for Project I.G.I. assets. Its implementation is based on analysis of retail files, recovered format layouts and conversion round-trip tests. It provides inspection and editing workflows for the first game rather than relying on the original game editor.

> [!NOTE]
> **Latest: v1.11.0-rc.3 (August 2026) — Game-facing MCP release candidate**:
> - **Follow-up hardening**: every MCP output-producing operation rejects an input/output collision, including an input file contained by an output directory; HTTP sessions use bounded retention with expiry, and oversized `Content-Length` values are classified as `413 Payload Too Large` even when they exceed 32-bit integer range.
> - **Windows release bundle**: the downloadable x64 ZIP includes the Qt runtime and `vc_redist.x64.exe`; install the redistributable when the host does not already provide the MSVC runtime.

**IGI2Conv** is a native C++ reimplementation of supported asset-conversion workflows from **GConv.exe**, the original IGI2 developer conversion tool. Work uses the original executable and `gconvapi.dll` as references, together with recovered file structures, the existing C++ GConv implementation and differential comparisons of original-tool output. The released converter runs its own native code; it does not require GConv.exe or the original Windows DLL at runtime.

This reconstruction is incremental. Supported conversions are documented and tested individually; complete equivalence with every original GConv recipe, option, callback and legacy output platform remains unfinished. Both applications now share common parsers, codecs and desktop components while retaining game-specific behavior.

## Downloads

| Application | macOS Apple Silicon | Windows x64 |
| --- | --- | --- |
| IGI1Conv | `igi1conv-macos-arm64-qt.zip` | `igi1conv-windows-x64-qt.zip` |
| IGI2Conv | `igi2conv-macos-arm64-qt.zip` | `igi2conv-windows-x64-qt.zip` |

Each ZIP includes the **GUI and CLI**, Qt frameworks or DLLs, plugins and dependency notices. Extract the complete folder before running the app; moving only the executable can break its runtime dependencies. Verify downloads against the release's `SHA256SUMS.txt`.

On macOS, open the `.app` bundle or use the accompanying launcher from Terminal. On Windows, launch `igi1conv.exe` or `igi2conv.exe`; use the same executable in a terminal for CLI commands. Current desktop packages target macOS ARM64 and Windows x64. macOS bundles are ad-hoc signed, not notarized.

## Supported formats

Support describes the operations below, rather than unrestricted authoring of every possible format variant. Rebuild operations commonly use the original asset as a template to preserve its structure and unknown data.

| Asset family | IGI1 formats | IGI2 formats | Available workflows |
| --- | --- | --- | --- |
| Resource archives | `.res` | `.res` | List, extract and repack resource names and payloads. |
| Scripts | `.qvm`, `.qsc` | `.qvm`, `.qsc` | Decompile bytecode, edit source and compile back to QVM. |
| Textures, sprites and pictures | `.tex`, `.spr`, `.pic` | `.tex`, `.spr`, `.pic`, `.anm` | Decode images, including sprite frames with different dimensions, edit bitmaps and rebuild supported existing containers. Create uncompressed TEX, including optional ARGB8888 mipmaps. |
| Models | `.mef` | `.mef` | Inspect geometry, export OBJ/MTL and rebuild supported native metadata or text representations. IGI1 also bundles attached models and mapped textures. |
| Animation | `.iff`, `.bef` | `.iff` (ILFF/MINA) | Inspect and rebuild supported animation data; IGI1 converts between IFF and text BEF. Desktop playback supports the validated skeletal layouts. |
| Model and texture mappings | `.mtp`, `.dat` | `.mtp`, `.dat` | Convert mappings, export metadata and rebuild supported structures. |
| Navigation data | graph `.dat` | graph and graph-cover `.dat` | Inspect graphs and edit supported JSON fields. IGI2 also supports forest `.dat` records. |
| Object lightmaps | `.olm` | `.olm` | Extract image layers and rebuild edited lightmap data. |
| Terrain | `.hmp`, `.bit`, `.cmd`, `.ctr`, `.lmp` | `.thm`, `.tlm`, `.tmm` | Export structured data and rebuild supported terrain assets; selected fields are editable. |
| Fonts | `.fnt` | `.fnt` | Extract the atlas as PNG/TGA and repack it using the original font template. |
| Audio | IGI `.wav` / ILSF | IGI `.wav` / ILSF, `.mp3` | Extract PCM, rebuild supported audio templates, normalize MP3 and decode MP3 to WAV. |
| Speech synchronization | — | `.syn` | Export and rebuild synchronization data, including supported edited fields. |
| Standard images | `.png`, `.tga` intermediates | `.png`, `.tga`, `.bmp`, `.jpg` | Decode and convert images for asset editing workflows. |
| Preserved media | `.avi`, `.afp` | — | Copy files byte-for-byte; no AVI/AFP transcoding or editing is claimed. |

OBJ, MTL, JSON, PNG, TGA and text representations are editing/export intermediates. Exporting an intermediate does not imply that every external edit can be compiled back into a game-ready asset.

## Desktop workflows

- Browse game folders and use file context menus to inspect, export or convert assets.
- View MEF/OBJ models with rotation, zoom, wireframe and available texture mappings.
- Preview and edit textures with painting, clipboard, flip and undo tools; save supported native containers.
- View navigation graphs, script source and hexadecimal data.
- Play supported animations and audio, with transport, seeking and volume controls.
- Set editor text size through **Settings → Editor Font Size…**; preferences are saved independently for each app.

Select the active level and texture/model folders in **Settings** before applying mapped textures. IGI1 animation selection uses `objects.qsc`, the ANIMS folder and the configured models folder, including nested extracted directories.

### GUI Screenshots

**_1. Main View Interface_**  
![Main View](assets/01_main_view.png)  
*This screenshot showcases the primary **IGI Game Converter** graphical interface. It actively features the robust directory tree on the left panel, allowing seamless navigation and real-time visual inspection of game assets.*

**_2. Intelligent Model Search_**  
![Model Search](assets/02_model_search.png)  
*Demonstrates the powerful global model search functionality. By seamlessly filtering the massive directory tree, users can instantly locate specific internal game assets, drastically accelerating the workflow.*

**_3. Texture Renderer (TEX)_**  
![Texture View 01](assets/03a_tex_000_01.png)  
*Presents the native 2D image renderer displaying standard proprietary `.tex` files. This highly optimized viewer decodes internal texture chunks flawlessly, offering direct visual inspection of game assets.*

**_4. High-Res Texture Inspection_**  
![Texture View 04](assets/03b_tex_000_04.png)  
*Highlights the image viewer processing larger texture assets. It efficiently unpacks complex multi-layered game textures on-the-fly, providing critical diagnostic insights and verifying accurate decoding.*

**_5. Texture Context Menu_**  
![Texture Context Menu](assets/03c_tex_context_menu.png)  
*Reveals the interactive context menu available on `.tex` files. This vital popup menu grants immediate access to essential conversion commands, dynamically bridging the GUI with the underlying CLI.*

**_6. Texture Paint & Drawing Editor (Edit Game Assets)_**  
<p align="center">
  <img src="assets/05a_tex_paint.png" width="32%" alt="Texture Paint Tools" />
  <img src="assets/05aa_tex_paint.png" width="32%" alt="Texture Paint Canvas" />
  <img src="assets/05b_tex_paint.png" width="32%" alt="Texture Paint Brush" />
</p>
<p align="center">
  <img src="assets/05c_tex_paint.png" width="49%" alt="Editing Texture Asset" />
  <img src="assets/05d_tex_paint.png" width="49%" alt="Save Modified Asset" />
</p>
*Showcases the integrated advanced Image Editor. With this tool, we can edit Game assets directly; users can draw, paint, erase, change pen size/color, and save modified texture assets directly back to the native game format.*

**_7. Raw 3D Mesh Viewer (MEF)_**  
![3D Raw Viewer](assets/04a_mef_3d_raw.png)  
*Shows the built-in interactive 3D renderer displaying a `.mef` model without applied textures. It provides smooth camera navigation, allowing modders to closely examine the structural geometry and topology.*

**_8. 3D Model Zoom Inspection_**  
![3D Zoomed View](assets/04_mef_003_zoomed.png)  
*Displays the 3D viewer dynamically zoomed in on a specific geometric mesh component. This fine-tuned hardware-accelerated OpenGL view is essential for inspecting intricate polygonal details and deformations.*

**_9. 3D Wireframe Rendering_**  
![3D Wireframe](assets/04c_3d_wireframe.png)  
*Features the 3D viewer explicitly toggled into wireframe rendering mode. This highly technical diagnostic view uncovers the underlying polygonal topography, exposing hidden mesh complexities critical for debugging.*

**_10. Mesh Context Menu_**  
![MEF Context Menu](assets/04c_mef_context_menu.png)  
*Illustrates the interactive right-click menu tailored specifically for `.mef` 3D model files. It exposes critical workflow actions like automated texture application, batch bundle processing, and OBJ export.*

**_11. Integrated Text Editor_**  
![Text View](assets/07a_qvm_text_view.png)  
*Captures the built-in text editor actively displaying decompiled `.qsc` script files. It features an integrated file-searching utility and provides a lightweight, seamless environment for analyzing game logic.*

**_12. Hexadecimal Inspector_**  
![Hex View](assets/07a_qvm_hex_view.png)  
*Showcases the integrated Hex View inspector toggled for raw binary analysis. This specialized mode empowers developers to meticulously investigate unrecognized proprietary file structures byte-by-byte.*

**_13. UI Themes_**  
<p align="center">
  <img src="assets/08c_theme_dark.png" width="32%" alt="Dark Theme" />
  <img src="assets/08c_theme_military.png" width="32%" alt="Military Theme" />
  <img src="assets/08c_theme_solarized.png" width="32%" alt="Solarized Theme" />
</p>

**_14. About & Documentation_**  
![About Dialog](assets/09b_about_dialog.png)  
*Features the comprehensive informational dialog box. It elegantly provides crucial versioning details, integrated clickable GitHub repository documentation links, and essential architectural overviews.*
