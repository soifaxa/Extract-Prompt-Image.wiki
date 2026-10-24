# Usage

## Open images

| Action | Result |
|--------|--------|
| Drop files on the drop zone | Extract prompts and list them in the sidebar |
| **Open** in the toolbar / `⌘O` | Choose one or more images via the file picker |
| Select a row in the sidebar | Show details for that file |

Supported extensions: `png`, `jpg`, `jpeg`, `webp`, `tif`, `tiff`, `heic`, `gif`.

## Tabs

| Tab | Contents |
|-----|----------|
| **Prompt** | Positive prompt, negative prompt, system prompt (when present) |
| **Parameters** | Size and generation settings (steps, sampler, seed, …) |
| **Raw** | Raw parameter string or pretty-printed ComfyUI / workflow JSON |
| **All metadata** | Flattened PNG text chunks + ImageIO properties |

## Copy

- **Copy Prompt** (toolbar or header button) copies the positive prompt
- Each section also has a **Copy** control for that block

## Appearance

The UI follows **System Settings → Appearance** (Light / Dark / Auto). No in-app toggle.
