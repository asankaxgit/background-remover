<div align="center">

# 🖼️ Remove Background · Python

### Strip the background out of any image in one clean call.

A tiny, dependency-light Python tool that removes image backgrounds using the
**[remove.bg](https://www.remove.bg) API** — perfect for product shots,
portraits, profile pictures, and design assets.

<br>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![remove.bg](https://img.shields.io/badge/API-remove.bg-00C16E?style=for-the-badge&logo=icloud&logoColor=white)
![Requests](https://img.shields.io/badge/HTTP-requests-2C2D72?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/Use-Educational-blue?style=for-the-badge)

![Stars](https://img.shields.io/github/stars/asankaxgit/Remove-Background-Python-OpenCV?style=flat-square&color=yellow)
![Forks](https://img.shields.io/github/forks/asankaxgit/Remove-Background-Python-OpenCV?style=flat-square&color=blue)
![Last Commit](https://img.shields.io/github/last-commit/asankaxgit/Remove-Background-Python-OpenCV?style=flat-square)

</div>

---

```text
   ┌─────────────┐          ┌─────────────┐
   │  ███ INPUT  │          │   OUTPUT    │
   │  ██ 🧍 ███  │  ──►──►  │      🧍      │
   │  ███████████│  remove  │ (transparent)│
   └─────────────┘   .bg    └─────────────┘
```

## 📖 Overview

This tool sends an image to the **remove.bg** cloud API and saves the returned
cutout — the subject isolated on a transparent background — to disk. It's
intentionally minimal: just `requests` and `shutil`, a single function, and
clear success/error messages.

> **Note on the name:** this project uses the hosted **remove.bg API** for
> high-quality results rather than a local OpenCV pipeline. No heavy computer
> vision dependencies are required.

## ✨ Features

| | Feature |
|:--:|:--|
| 🎯 | **One-call background removal** via the remove.bg API |
| 🪶 | **Lightweight** — only `requests` + `shutil` |
| 🧾 | **Clear feedback** — readable success and error messages |
| 🖇️ | **Streamed download** — writes the result efficiently to disk |
| 🔌 | **Easy to integrate** into larger scripts and pipelines |

## 🧰 Prerequisites

- 🐍 **Python 3.x**
- 📦 **`requests`** library
- 🔑 A **remove.bg API key** — grab a free one at [remove.bg/api](https://www.remove.bg/api)
- 🖼️ An **input image** (`.jpg`, `.png`, …)

## 🚀 Installation

```bash
# Clone the repository
git clone https://github.com/asankaxgit/Remove-Background-Python-OpenCV.git
cd Remove-Background-Python-OpenCV

# Install the only dependency
pip install requests
```

## ⚙️ Usage

1. Open `removebg.py` and set your key and paths:

```python
api_key           = "your-api-key-here"
input_image_path  = "input.jpg"
output_image_path = "output.png"
```

2. Run it:

```bash
python3 removebg.py
```

3. Your cutout is saved to `output.png`. ✅

## 🔒 Best Practices

| Topic | Recommendation |
|:--|:--|
| 🔑 **API key** | Store it in an environment variable, **not** in source code |
| 📊 **API limits** | Check your remove.bg plan for monthly usage caps |
| ⚖️ **Legal use** | Follow the remove.bg Terms of Service and applicable laws |

<details>
<summary>💡 Tip: load your key from the environment</summary>

```python
import os
api_key = os.environ["REMOVEBG_API_KEY"]
```

```bash
export REMOVEBG_API_KEY="your-api-key-here"
```

</details>

## ⚠️ Disclaimer

> For **educational and research purposes only**. Comply with all applicable
> laws and the remove.bg API terms of service. Use at your own risk.

## 📄 License

© 2025 **asankaxgit**. All Rights Reserved. See [`LICENSE`](LICENSE) for details.

## 📬 Contact

Open an [issue](https://github.com/asankaxgit/Remove-Background-Python-OpenCV/issues)
or email **asankax@proton.me**.

<div align="center">

---

Made with 🐍 · ⭐ Star the repo if it saved you some clicks!

</div>
