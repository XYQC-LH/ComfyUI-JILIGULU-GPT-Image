# Publishing

This note is for maintainers publishing `ComfyUI-JILIGULU-GPT-Image` to Comfy Registry.

## Registry Metadata

Current Registry package name:

```text
jiligulu-gpt-image
```

Expected Publisher ID:

```text
xyqc-lh
```

Before publishing, make sure the Publisher ID exists in Comfy Registry:

```text
https://registry.comfy.org/
```

If the actual Publisher ID is different, update `PublisherId` in `pyproject.toml` before the first publish.

## Publish

Install `comfy-cli` in your publishing environment:

```bash
pip install comfy-cli
```

Publish from the repository root:

```bash
comfy node publish
```

The command will ask for a Comfy Registry API key. Create that key in Comfy Registry; it is different from the JILIGULU Agent Key used by the ComfyUI node.
