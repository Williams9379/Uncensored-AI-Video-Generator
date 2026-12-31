# Uncensored AI Video Generator

Short clips of your own fictional adult character: in the browser without a GPU, or locally with open video models. 18+ only.

> **What this is:** a guide to making short AI clips on [Joi AI](https://dchai.in/g/github.com/sn), a browser platform for 18+ companions, and with open-weight models.
> **What this is not:** a video downloader or a site scraper. It saves nothing from any video site; the only code is a small prompt builder that prints text. Last checked: December 2026.

## Think in seconds

An AI clip lasts a few seconds. Plan it like a single shot in a film, not like a scene.

| Second | What happens | In the prompt |
| --- | --- | --- |
| 0 | A clear starting pose | "standing in a doorway" |
| 1 to 3 | One movement | "slowly turns and smiles" |
| Last | A pose that can hold | "ends looking at the camera" |

Three movements in one prompt usually give you none of them.

## Camera words

| Phrase | Effect | Difficulty |
| --- | --- | --- |
| static shot | Only the character moves | Easiest |
| slow push-in | Adds tension | Easy |
| gentle handheld | Feels like a phone video | Medium |
| slow orbit | Shows depth, bends faces | Hard |
| fast pan | Mostly blur | Avoid |

## Join clips into a sequence

1. Write three shots with the same outfit, place and light: `--template storyboard`.
2. Make each one as its own clip.
3. Cut on movement: end the first clip mid-turn, start the next one after it.
4. Add sound last. Room noise hides more flaws than music.

## In the browser

1. [Open Joi AI](https://dchai.in/g/github.com/sn) and sign up (18+).
2. Choose or create a character, realistic or anime.
3. Ask for a photo first. If the look is right, ask for a short video of the same moment.
4. Change one detail per attempt; videos cost more Neurons than pictures.

## On your own GPU

| Model | Good for |
| --- | --- |
| [Wan 2.2](https://github.com/Wan-Video/Wan2.2) | Text-to-video and image-to-video; the 5B version runs on consumer cards |
| [HunyuanVideo](https://github.com/Tencent-Hunyuan/HunyuanVideo) | Large text-to-video model, needs a lot of memory |
| [LTX-Video](https://github.com/Lightricks/LTX-Video) | Speed; quick drafts |

Run them in [ComfyUI](https://github.com/Comfy-Org/ComfyUI). Start with image-to-video: a good still fixes the face, so the model only has to add motion. Read each model's license and use policy.

<div align="center">

**[Open Joi AI →](https://dchai.in/g/github.com/sn)**

</div>

## Prompt builder

`prompt_builder.py` in the repository root prints ready-made requests from `prompts.json`. It needs Python 3.8 or newer and nothing else.

```text
python prompt_builder.py -n 3
python prompt_builder.py --template storyboard
python prompt_builder.py --template loop
```

Every request describes an adult character (25+), and that part cannot be changed with `--set`.

## Cost of the hosted route

Free account with limits. Premium is about $13.99 for 1 month, $20.99 for 3 months or $47.99 for 12 months (third-party reviews, December 2026), with roughly 1,000 to 1,500 Neurons a month for pictures and videos; extra packs start at about $9.99 for 500 Neurons.

## FAQ

<details>
<summary><b>Can I animate a photo of a real person?</b></summary>

No. Use fictional adult characters only.
</details>

<details>
<summary><b>Can I download videos from other sites with this?</b></summary>

No. There is no downloader in this repository.
</details>

<details>
<summary><b>Why does the face change halfway?</b></summary>

The movement is too large or the clip too long. Shorten it, use a static shot, or start from a still.
</details>

## Adults only

- 18+ only, and only where adult content is legal for you.
- Characters must be adults: no school settings, school uniforms or childlike looks.
- No content of real, identifiable people without their consent.

## Disclosure

Independent guide, not an official Joi AI repository, and not affiliated with any video site. Joi AI links here are affiliate links: the author may earn a commission if you subscribe through them, at no extra cost to you.
