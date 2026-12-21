<h1 align="center">Hi, I'm Rachellwell 👋</h1>

<p align="center">
  <strong>Open source, privacy-first: conservation, multimodal ML, and the occasional hardware build.</strong><br />
  I build reproducible tools for messy field problems.<br />
  Right now I'm focused on AeroEye for bird surveys and TurtleEye-Web for turtle conservation.
</p>

> **Code-only by default.** Both conservation repositories are open source and ship no real observation data, model weights, GPS coordinates, or personal information.

<p align="center">
  <a href="https://github.com/Rachellwell/aeroeye-bird-conservation">
    <img src="promo/aeroeye-demo.gif" alt="AeroEye local demo: simulated image, birdsong, and video predictions" width="100%">
  </a>
</p>

<p align="center">
  <sub><b>30-second AeroEye demo</b> (simulated data) · <a href="https://github.com/Rachellwell/aeroeye-bird-conservation">AeroEye code</a> · <a href="https://github.com/Rachellwell/turtleeye-conservation">TurtleEye code</a></sub>
</p>

---

## 🛠️ Tech stack

<p align="center">
  <img alt="Python" src="https://img.shields.io/badge/Python-2E7D32?style=flat-square&logo=python&logoColor=white" />
  <img alt="FastAPI" src="https://img.shields.io/badge/FastAPI-00695C?style=flat-square&logo=fastapi&logoColor=white" />
  <img alt="PyTorch" src="https://img.shields.io/badge/PyTorch-00695C?style=flat-square&logo=pytorch&logoColor=white" />
  <img alt="C / C++" src="https://img.shields.io/badge/C_%2F_C%2B%2B-37474F?style=flat-square&logo=cplusplus&logoColor=white" />
  <img alt="RP2040 / Raspberry Pi Pico" src="https://img.shields.io/badge/RP2040_%2F_Pico-37474F?style=flat-square&logo=raspberrypi&logoColor=white" />
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-1565C0?style=flat-square&logo=javascript&logoColor=white" />
  <img alt="WeChat Mini Program" src="https://img.shields.io/badge/WeChat_Mini_Program-1565C0?style=flat-square&logo=wechat&logoColor=white" />
  <img alt="SQLite" src="https://img.shields.io/badge/SQLite-00695C?style=flat-square&logo=sqlite&logoColor=white" />
  <img alt="ONNX" src="https://img.shields.io/badge/ONNX-00695C?style=flat-square&logo=onnx&logoColor=white" />
</p>

---

## 🧪 Featured projects

### [AeroEye](https://github.com/Rachellwell/aeroeye-bird-conservation)

[![CI](https://github.com/Rachellwell/aeroeye-bird-conservation/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Rachellwell/aeroeye-bird-conservation/actions/workflows/ci.yml)
[![stars for Rachellwell/aeroeye-bird-conservation](https://img.shields.io/github/stars/Rachellwell/aeroeye-bird-conservation?style=flat-square&label=stars&logo=github&logoColor=white&color=2E7D32)](https://github.com/Rachellwell/aeroeye-bird-conservation)

An open-source multimodal baseline for bird conservation and biodiversity surveys, combining image and birdsong branches in one reproducible fusion pipeline.

- **Multimodal by design:** a ResNet18 image encoder and a log-Mel + ResNet34 audio encoder each output 512-d features; the projected features are concatenated into a 1,024-d vector for an MLP classifier.
- **Leakage-aware splits:** a synthetic-data generator plus a grouped train/val/test split.
- **Two demo paths:** an offline single-file web demo and a FastAPI demo API, with optional experimental video inference.
- **Quality checks:** pytest/ruff CI; MIT licensed.

**Stack:** Python · PyTorch · ResNet18 / ResNet34 · FastAPI · pytest · ruff

### [TurtleEye-Web](https://github.com/Rachellwell/turtleeye-conservation) <sub><code>turtleeye-conservation</code></sub>

[![CI](https://github.com/Rachellwell/turtleeye-conservation/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/Rachellwell/turtleeye-conservation/actions/workflows/ci.yml)
[![stars for Rachellwell/turtleeye-conservation](https://img.shields.io/github/stars/Rachellwell/turtleeye-conservation?style=flat-square&label=stars&logo=github&logoColor=white&color=00695C)](https://github.com/Rachellwell/turtleeye-conservation)

A native WeChat Mini Program and FastAPI backend for turtle conservation, with optional local ONNX inference and a demo-first workflow.

- **Native Mini Program:** identify, history, detail, and knowledge pages built with WXML/WXSS/JS and no third-party UI dependencies.
- **Server-side flow:** FastAPI + SQLite, token auth, and WeChat `code2session` handled on the server only.
- **Optional ML:** local ONNX inference plus optional Ultralytics/CBAM training tools.
- **Safe demo mode:** on by default with explicit `is_mock=true`; raw images are not persisted by the application, and GPS/collection points, secrets, weights, and thresholds are excluded.
- **Release gate:** `release_check.py` plus pytest CI; MIT licensed.

**Stack:** Python · FastAPI · JavaScript / WeChat Mini Program · SQLite · ONNX

**Also in the workshop:** [ChuniDeck](https://github.com/Rachellwell/ChuniDeck) is RP2040 / Raspberry Pi Pico firmware for CHUNITHM controllers: 32-channel capacitive touch, six ToF/IR air sensors, NKRO HID keyboard, WS2812 lighting (31 logical lights, compatible with 16 controllers), Windows HID LampArray, and a single-file Web Serial configurator (input monitor, configuration write, light tests, BOOTSEL). C++ · MIT.

---

## 📊 GitHub stats

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api?username=Rachellwell&show_icons=true&include_all_commits=true&hide_border=true&theme=github_dark&title_color=7EE787&icon_color=39C5BB&text_color=C9D1D9&bg_color=0D1117" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api?username=Rachellwell&show_icons=true&include_all_commits=true&hide_border=true&theme=default&title_color=2E7D32&icon_color=00695C&text_color=24292F&bg_color=FFFFFF" />
    <img alt="Rachellwell's GitHub stats" src="https://github-readme-stats.vercel.app/api?username=Rachellwell&show_icons=true&include_all_commits=true&hide_border=true&theme=default&title_color=2E7D32&icon_color=00695C&text_color=24292F&bg_color=FFFFFF" width="495" />
  </picture>
  <br />
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Rachellwell&layout=compact&langs_count=8&hide_border=true&theme=github_dark&title_color=7EE787&text_color=C9D1D9&bg_color=0D1117" />
    <source media="(prefers-color-scheme: light)" srcset="https://github-readme-stats.vercel.app/api/top-langs/?username=Rachellwell&layout=compact&langs_count=8&hide_border=true&theme=default&title_color=2E7D32&text_color=24292F&bg_color=FFFFFF" />
    <img alt="Rachellwell's most-used languages" src="https://github-readme-stats.vercel.app/api/top-langs/?username=Rachellwell&layout=compact&langs_count=8&hide_border=true&theme=default&title_color=2E7D32&text_color=24292F&bg_color=FFFFFF" width="495" />
  </picture>
</div>

---

## Contribution snake

<div align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/Rachellwell/Rachellwell/output/snake-dark.svg" />
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/Rachellwell/Rachellwell/output/snake.svg" />
    <img alt="A snake moving through Rachellwell's GitHub contribution graph" src="https://raw.githubusercontent.com/Rachellwell/Rachellwell/output/snake.svg" width="100%" />
  </picture>
  <br />
  <sub>auto-updated by GitHub Actions</sub>
</div>

---

## 📫 Contact

- **GitHub:** [@Rachellwell](https://github.com/Rachellwell)
- **Project issues:** [AeroEye](https://github.com/Rachellwell/aeroeye-bird-conservation/issues) · [TurtleEye-Web](https://github.com/Rachellwell/turtleeye-conservation/issues) · [ChuniDeck](https://github.com/Rachellwell/ChuniDeck/issues)
- **Email:** [tanghx0822@outlook.com](mailto:tanghx0822@outlook.com)
