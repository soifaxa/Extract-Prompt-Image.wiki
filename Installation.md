# Installation

## Install from release (recommended)

Download the latest `.app` from the [Releases](https://github.com/soifaxa/Extract-Prompt-Image/releases) page.

1. Download **ExtractPromptImage-*-macos.zip**
2. Unzip and move `Extract Prompt Image.app` to `/Applications`
3. Open the app (right-click → **Open** if Gatekeeper blocks it — the release is ad-hoc signed, not notarized)

### Example (v1.0.0)

```bash
curl -L -o ExtractPromptImage.zip \
  https://github.com/soifaxa/Extract-Prompt-Image/releases/download/v1.0.0/ExtractPromptImage-1.0.0-macos.zip
unzip ExtractPromptImage.zip
mv "Extract Prompt Image.app" /Applications/
open "/Applications/Extract Prompt Image.app"
```

## Gatekeeper / “app can’t be opened”

Releases are **ad-hoc signed**, not notarized by Apple. If macOS blocks the app:

1. Right-click `Extract Prompt Image.app` → **Open**
2. Confirm in the dialog

Or remove the quarantine attribute:

```bash
xattr -dr com.apple.quarantine "/Applications/Extract Prompt Image.app"
```

## Build from source

See [Building from Source](Building-from-Source).

## Next step

Open the app and follow [Usage](Usage).
