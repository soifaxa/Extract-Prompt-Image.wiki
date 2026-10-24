# FAQ

## No prompt found

1. Confirm the file still has metadata (many web downloads strip PNG text / EXIF).
2. Check the **All metadata** and **Raw** tabs — something may be present under an unusual key.
3. Midjourney Discord downloads and many social re-uploads typically have **no** prompt embedded.
4. Open an [issue](https://github.com/soifaxa/Extract-Prompt-Image/issues) with a sample file if you believe the format should be supported.

## ComfyUI shows the whole JSON instead of the prompt

Update to the latest release. The extractor looks for `inputs.prompt`, `inputs.text`, `system_prompt`, and similar fields — not only classic `CLIPTextEncode` `text`.

## Size is missing in Parameters

Update to the latest release. Size is taken from the workflow when available, otherwise from the image pixel dimensions.

## The app was blocked by Gatekeeper

See [Installation](Installation) — releases are ad-hoc signed, not notarized. Use right-click → **Open**, or clear the quarantine attribute.

## Does the app upload my images?

No. Everything is processed locally. The sandbox only allows reading files you open or drop.

## Will this work on the App Store?

It could in principle (no private APIs), but current releases are distributed as ad-hoc signed builds from GitHub Releases, not through the App Store.

## Can I batch-export prompts to a file?

Not yet — copy is per image / per section. Feature requests are welcome via [Issues](https://github.com/soifaxa/Extract-Prompt-Image/issues).
