---
layout: post
title: "Sunflower at the Edge is out in PMLR"
image: /assets/images/blog/sunflower-chat-screen.jpg
description: "Our AfriLang AI 2026 paper on offline speech translation for African languages on Raspberry Pi boards is now published in PMLR volume 362."
tags: [edge-ai, african-languages, raspberry-pi, publications]
---

Our paper, **Sunflower at the Edge: Offline Speech Translation for African Languages on Low-Cost Single-Board Computers**, is now published in the *Proceedings of the AI for African Languages Conference 2026* (PMLR volume 362, pages 225–241). I wrote it with Ernest Mwebaze and John Quinn.

- Paper: [proceedings.mlr.press/v362/muhanguzi26a](https://proceedings.mlr.press/v362/muhanguzi26a.html)
- PDF: [muhanguzi26a.pdf](https://raw.githubusercontent.com/mlresearch/v362/main/assets/muhanguzi26a/muhanguzi26a.pdf)
- Reviews and discussion: [OpenReview](https://openreview.net/forum?id=aqDmyqDlTt)

<figure>
  <img src="/assets/images/blog/sunflower-chat-screen.jpg" alt="A small touchscreen showing the Sunflower Chat app answering a question about photosynthesis in Luganda" width="750" height="1000" loading="lazy">
  <figcaption>Sunflower Chat running fully offline on a Raspberry Pi touchscreen, answering in Luganda.</figcaption>
</figure>

## The question

Many people who would benefit most from speech translation in African languages live and work where the internet is slow, expensive or missing. So we asked a practical question: what hardware and pipeline design makes offline, voice-to-voice translation usable on a low-cost board like a Raspberry Pi?

## What we built

We started from a first prototype that reloaded the Gemma model on every request, which was far too slow to use. From Sunbird AI's models we then built and compared new pipelines on a Raspberry Pi 4 and a Raspberry Pi 5:

- **Pipeline B** keeps a quantized Sunflower-Gemma model loaded in memory with llama.cpp, so one model does the translation.
- **Pipeline C** splits the job: a Whisper-based speech recognizer feeds a dedicated NLLB-1.3B translator running in int8 with CTranslate2.
- **Pipeline D** is Pipeline C with a compact ONNX text-to-speech voice.

<figure>
  <img src="/assets/images/blog/raspberry-pi-5-setup.jpg" alt="A Raspberry Pi 5 board with an active cooler and heatsink, connected to power, USB and HDMI" width="750" height="1000" loading="lazy">
  <figcaption>The Raspberry Pi 5 test board. The active cooler matters: sustained inference gets the board hot.</figcaption>
</figure>

## What we found

- **Speed:** Pipeline B was the fastest on the Pi 5, at about 12 seconds per conversational turn in our clip test.
- **Quality:** on 500 held-out sentences from the SALT dataset, the dedicated translator (C and D) scored 11 to 29 chrF points higher than B across six translation directions.
- **The main lesson:** translation quality depended on the pipeline, not the board. A faster board makes things quicker, but choosing the right models for each step is what makes the translations good.

The paper also covers timing and memory on each board, decoding fixes that stop Whisper from getting stuck repeating itself, and our hardware recommendations for anyone deploying something similar.

## Thanks

Thank you to my co-authors, to the Sunbird AI team whose models made this possible, and to the AfriLang AI reviewers for their feedback.

If you're working on offline language technology or edge deployment in low-connectivity settings, I'd love to hear from you. You can [book a time to talk](https://calendar.app.google/HFHYGbZwBMvAaREi6).

## Citation

```bibtex
@InProceedings{pmlr-v362-muhanguzi26a,
  title     = {Sunflower at the Edge: Offline Speech Translation for African Languages on Low-Cost Single-Board Computers},
  author    = {Muhanguzi, Joel Tibabwetiza and Mwebaze, Ernest and Quinn, John},
  booktitle = {Proceedings of the AI for African Languages Conference 2026},
  pages     = {225--241},
  year      = {2026},
  volume    = {362},
  series    = {Proceedings of Machine Learning Research},
  publisher = {PMLR}
}
```
