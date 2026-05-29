# ComfyUI JILIGULU GPT-Image

[简体中文](README.md) | English

`ComfyUI-JILIGULU-GPT-Image` is a custom ComfyUI node package that brings JILIGULU's aggregated `GPT-Image` capability into ComfyUI.

With one API Key, you can call the model capabilities behind JILIGULU directly from ComfyUI. After installation, the `JILIGULU GPT-Image-2` node can be used for:

- Text-to-image generation
- Multi-reference image generation
- Image generation with resolution tiers and aspect ratios

## Installation

Go to your ComfyUI `custom_nodes` directory:

```bash
cd ComfyUI/custom_nodes
```

Clone this plugin:

```bash
git clone https://github.com/XYQC-LH/ComfyUI-JILIGULU-GPT-Image.git
```

Then restart ComfyUI.

## What Is JILIGULU

JILIGULU is not a single model site. It is an AI model aggregation and supply platform built for developers and creators.

You can think of it as a unified model infrastructure layer:

- It provides one consistent entry point for different model capabilities
- It connects to different suppliers and model sources under the hood
- It handles model differences, parameter compatibility, supplier routing, and result delivery in the middle layer

For users, the value is simplicity.

You do not need to study each model source separately, handle aspect-ratio differences manually, convert sizes yourself, switch suppliers by hand, or manage result downloads. With one API Key, you can access the model capabilities behind the unified JILIGULU entry point.

This plugin connects to the `GPT-Image` capability provided by JILIGULU. In ComfyUI, you only need to provide the prompt, reference images, resolution tier, and aspect ratio. Model routing, supplier selection, and result delivery are handled by the JILIGULU backend.

## Quick Start

The flow is simple:

1. Register and log in to JILIGULU
2. Open the Agent Key page:
   [https://jiligulu.art/account?tab=agent-keys](https://jiligulu.art/account?tab=agent-keys)
3. Create a new Agent Key
4. Copy the generated Key
5. Go back to ComfyUI and paste it into the `api_key` field of the `JILIGULU GPT-Image-2` node
6. Enter a prompt or connect reference images, then run the workflow

If this is your first time using the plugin, start with this path:

- Import `examples/text-to-image/workflow.json`
- Fill in your `api_key`
- Keep the default parameters and run the minimal example first
- After it works, try the multi-reference workflow

If you do not want to fill in the key every time, you can set an environment variable before starting ComfyUI:

```powershell
$env:JILIGULU_API_KEY = "your-api-key"
```

The default base URL is:

```text
https://jiligulu.art
```

## Screenshots

### Text To Image

![Text to image workflow](examples/text-to-image/preview.png)

### Multi Reference

![Multi reference workflow](examples/multi-reference/preview.png)

## Node

This plugin currently provides:

- `JILIGULU GPT-Image-2`

Supported inputs:

- Up to `16` reference images
- `1K / 2K / 4K` resolution tiers
- Common aspect-ratio options

In the ComfyUI node, you only need to focus on:

- `prompt`
- Reference image count
- `resolution`
- `aspect_ratio`

The actual backend source, supplier routing, and final pixel size are automatically handled by JILIGULU.

## Examples

- Text to image: `examples/text-to-image/workflow.json`
- Multi reference: `examples/multi-reference/workflow.json`

For the first test, use `examples/text-to-image/workflow.json`.
