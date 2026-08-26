# Dataset format

A Clover style dataset is a Diffusers **imagefolder**: a directory with an
`images/` folder and a `metadata.jsonl` file that pairs each image with a
caption. The trainer is designed for style LoRAs, so the images should share a
recognizable visual language while varying the subjects, settings, and
compositions.

```text
data/example-storybook-anime/
├── images/
│   ├── gpt_storybook_anime_0001.png
│   ├── gpt_storybook_anime_0002.png
│   └── …
└── metadata.jsonl
```

Each line of `metadata.jsonl` is one JSON object with two fields:

```json
{"file_name": "images/gpt_storybook_anime_0001.png", "text": "Storybook Anime Style, an original young man with messy brown hair and tired eyes, wearing a faded blue jacket, sitting on stone steps outside a village shop, holding a small paper parcel, afternoon sunlight, no text, no watermark"}
```

- **`file_name`** — path to the image, relative to the dataset directory.
- **`text`** — the caption. If you use a trigger phrase, start every caption
  with the same phrase (here `Storybook Anime Style`) so the adapter learns to
  attach the style to it. In the GUI, the trigger field is optional: when left
  blank, the trainer infers the prefix before the first comma in the first
  caption. At inference, write that phrase before the rest of the prompt.

## What images make a good style dataset?

| | |
|---|---|
| **Image** | 512×512 or larger, preferably square, clean, and free of watermarks or readable text. The local examples are 1024×1024 and get resized to 512 during training. |
| **Coverage** | Keep the style consistent, but vary people, animals, objects, interiors, landscapes, lighting, distance, and composition so the LoRA learns a style rather than one repeated scene. |
| **Caption** | `trigger, subject, then a few lighting/mood/environment cues`. Describe what is visible; do not write an instruction about how to paint it. |
| **Consistency** | Use one exact trigger phrase at the beginning of every caption. Avoid mixing unrelated art styles or caption conventions in the same set. |

For a storybook-anime adapter, good image subjects include:

```text
Storybook Anime Style, two friends walking through a village market, warm afternoon light, gentle storybook mood
Storybook Anime Style, a small cat curled on a sunlit porch, garden plants nearby, cozy atmosphere
Storybook Anime Style, a quiet train platform after rain, puddle reflections, soft lantern glow
```

Aim for **50–150 pairs** for a single style. Consistency of style across the
set matters more than raw count.

## The bundled example

`example-storybook-anime/` holds the first 10 image-caption pairs as a small
excerpt from [`neonforestmist/GPT_Storybook_Anime_Style_Images`](https://huggingface.co/datasets/neonforestmist/GPT_Storybook_Anime_Style_Images),
which contains the full 100-pair synthetic dataset. The excerpt is intended to
make the required folder structure and the kinds of useful images/captions
concrete; use a larger, varied set for actual training. Validate any dataset
before training:

```bash
python prepare_dataset.py data/example-storybook-anime --trigger "Storybook Anime Style"
```

The command-line wrapper can train from a local folder or a Hub dataset id. The
desktop GUI currently expects a local folder so it can validate and preview the
images before training. See the top-level [README](../README.md) for the CLI
workflow.
