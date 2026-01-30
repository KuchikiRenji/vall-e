# VALL-E: Zero-Shot Text-to-Speech | PyTorch Implementation

<p align="center">
<img src="./vall-e.png" width="500px" alt="VALL-E neural codec language model for text-to-speech synthesis"></img>
</p>

**Unofficial PyTorch implementation of VALL-E** — a neural codec language model for zero-shot text-to-speech (TTS) and voice cloning. Train and synthesize natural speech from text using a single 3-second reference audio sample.

[!["Buy Me A Coffee"](https://www.buymeacoffee.com/assets/img/custom_images/orange_img.png)](https://www.buymeacoffee.com/enhuiz)

---

## What is VALL-E?

**VALL-E** (Neural Codec Language Models) is a zero-shot text-to-speech synthesizer from Microsoft Research. Given a short audio prompt of a speaker, it can generate high-quality speech that matches the speaker's voice from arbitrary text — enabling **voice cloning** and **personalized TTS** without fine-tuning. This repository provides an open-source PyTorch reimplementation based on the [EnCodec](https://github.com/facebookresearch/encodec) neural audio codec.

**Keywords:** text-to-speech, TTS, zero-shot TTS, voice cloning, neural codec, speech synthesis, VALL-E, PyTorch, EnCodec, autoregressive, non-autoregressive

---

## Features

- **Zero-shot text-to-speech** — Generate speech in a target voice from a single reference utterance
- **AR + NAR models** — Autoregressive (AR) and non-autoregressive (NAR) transformer architectures
- **EnCodec tokenizer** — Uses Facebook's EnCodec for neural audio quantization
- **DeepSpeed training** — Scalable training with DeepSpeed
- **Synthesis CLI** — Command-line interface for inference and voice cloning

---

## Requirements

This trainer uses [DeepSpeed](https://github.com/microsoft/DeepSpeed#requirements). You need:

- A GPU supported by DeepSpeed
- CUDA or ROCm compiler installed

---

## Installation

Install from GitHub:

```bash
pip install git+https://github.com/enhuiz/vall-e
```

Or clone with submodules:

```bash
git clone --recurse-submodules https://github.com/enhuiz/vall-e.git
```

> **Note:** Tested with Python 3.10.7.

---

## Quick Start: Train Your Own VALL-E Model

### 1. Prepare Data

Place your data in a folder (e.g. `data/your_data`):

- Audio files: `.wav` suffix
- Text files: `.normalized.txt` suffix

### 2. Quantize Audio

```bash
python -m vall_e.emb.qnt data/your_data
```

### 3. Generate Phonemes (G2P)

```bash
python -m vall_e.emb.g2p data/your_data
```

### 4. Configure Training

Create `config/your_data/ar.yml` and `config/your_data/nar.yml`. See `config/test` and `vall_e/config.py` for examples. Model presets (e.g. `ar-quarter`, `ar-half`, `ar`) are in `vall_e/vall_e/__init__.py`.

### 5. Train AR or NAR Model

```bash
python -m vall_e.train yaml=config/your_data/ar_or_nar.yml
```

Type `quit` in the CLI to stop; the latest checkpoint is saved automatically.

---

## Export Trained Models

Export AR or NAR checkpoints:

```bash
python -m vall_e.export zoo/ar_or_nar.pt yaml=config/your_data/ar_or_nar.yml
```

---

## Synthesis (Text-to-Speech / Voice Cloning)

Run zero-shot TTS with a reference audio file:

```bash
python -m vall_e <text> <ref_path> <out_path> --ar-ckpt zoo/ar.pt --nar-ckpt zoo/nar.pt
```

---

## Colab Demo

> [Open in Google Colab](https://colab.research.google.com/drive/1wEze0kQ0gt9B3bQmmbtbSXCoCTpq5vg-?usp=sharing) — toy example that overfits a single utterance under `data/test`. Not for production. Pretrained checkpoints coming later.

---

## Roadmap

- [x] AR model for first quantizer
- [x] Audio decoding from tokens
- [x] NAR model for remaining quantizers
- [x] Trainers for AR and NAR
- [x] AdaLN for NAR model
- [x] Sample-wise quantization level sampling for NAR training
- [x] Synthesis CLI
- [ ] Pre-trained checkpoint and demos on LibriTTS

---

## License & Citations

**EnCodec** is licensed under [CC-BY-NC 4.0](https://github.com/facebookresearch/encodec). If you use this code for audio quantization or decoding, comply with their license.

**VALL-E (Microsoft):**

```bibtex
@article{wang2023neural,
  title={Neural Codec Language Models are Zero-Shot Text to Speech Synthesizers},
  author={Wang, Chengyi and Chen, Sanyuan and Wu, Yu and Zhang, Ziqiang and Zhou, Long and Liu, Shujie and Chen, Zhuo and Liu, Yanqing and Wang, Huaming and Li, Jinyu and others},
  journal={arXiv preprint arXiv:2301.02111},
  year={2023}
}
```

**EnCodec (Meta):**

```bibtex
@article{defossez2022highfi,
  title={High Fidelity Neural Audio Compression},
  author={Défossez, Alexandre and Copet, Jade and Synnaeve, Gabriel and Adi, Yossi},
  journal={arXiv preprint arXiv:2210.13438},
  year={2022}
}
```

---

## Related Keywords

text-to-speech · TTS · zero-shot TTS · voice cloning · VALL-E · neural codec · speech synthesis · PyTorch · EnCodec · zero-shot speech · voice synthesis
