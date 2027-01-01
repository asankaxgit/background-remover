<div align="center">

# ðŸ–¼ï¸ Remove Background Â· Python

### Strip the background out of any image in one clean call.

A tiny, dependency-light Python tool that removes image backgrounds using the
**[remove.bg](https://www.remove.bg) API** â€” perfect for product shots,
portraits, profile pictures, and design assets.

<br>

![Python](https://img.shields.io/badge/Python-3.x-3776AB?style=for-the-badge&logo=python&logoColor=white)
![remove.bg](https://img.shields.io/badge/API-remove.bg-00C16E?style=for-the-badge&logo=icloud&logoColor=white)
![Requests](https://img.shields.io/badge/HTTP-requests-2C2D72?style=for-the-badge&logo=python&logoColor=white)
![License](https://img.shields.io/badge/Use-Educational-blue?style=for-the-badge)

![Stars](https://img.shields.io/github/stars/asankaxgit/background-remover?style=flat-square&color=yellow)
![Forks](https://img.shields.io/github/forks/asankaxgit/background-remover?style=flat-square&color=blue)
![Last Commit](https://img.shields.io/github/last-commit/asankaxgit/background-remover?style=flat-square)

</div>

---

```text
   â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”          â”Œâ”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”
   â”‚  â–ˆâ–ˆâ–ˆ INPUT  â”‚          â”‚   OUTPUT    â”‚
   â”‚  â–ˆâ–ˆ ðŸ§ â–ˆâ–ˆâ–ˆ  â”‚  â”€â”€â–ºâ”€â”€â–º  â”‚      ðŸ§      â”‚
   â”‚  â–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ–ˆâ”‚  remove  â”‚ (transparent)â”‚
   â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜   .bg    â””â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”€â”˜
```

## ðŸ“– Overview

This tool sends an image to the **remove.bg** cloud API and saves the returned
cutout â€” the subject isolated on a transparent background â€” to disk. It's
intentionally minimal: just `requests` and `shutil`, a single function, and
clear success/error messages.

> **Note on the name:** this project uses the hosted **remove.bg API** for
> high-quality results rather than a local OpenCV pipeline. No heavy computer
> vision dependencies are required.

## âœ¨ Features

| | Feature |
|:--:|:--|
| ðŸŽ¯ | **One-call background removal** via the remove.bg API |
| ðŸª¶ | **Lightweight** â€” only `requests` + `shutil` |
| ðŸ§¾ | **Clear feedback** â€” readable success and error messages |
| ðŸ–‡ï¸ | **Streamed download** â€” writes the result efficiently to disk |
| ðŸ”Œ | **Easy to integrate** into larger scripts and pipelines |

## ðŸ§° Prerequisites

- ðŸ **Python 3.x**
- ðŸ“¦ **`requests`** library
- ðŸ”‘ A **remove.bg API key** â€” grab a free one at [remove.bg/api](https://www.remove.bg/api)
- ðŸ–¼ï¸ An **input image** (`.jpg`, `.png`, â€¦)

## ðŸš€ Installation

```bash
# Clone the repository
git clone https://github.com/asankaxgit/background-remover.git
cd Remove-Background-Python-OpenCV

# Install the only dependency
pip install requests
```

## âš™ï¸ Usage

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

3. Your cutout is saved to `output.png`. âœ…

## ðŸ”’ Best Practices

| Topic | Recommendation |
|:--|:--|
| ðŸ”‘ **API key** | Store it in an environment variable, **not** in source code |
| ðŸ“Š **API limits** | Check your remove.bg plan for monthly usage caps |
| âš–ï¸ **Legal use** | Follow the remove.bg Terms of Service and applicable laws |

<details>
<summary>ðŸ’¡ Tip: load your key from the environment</summary>

```python
import os
api_key = os.environ["REMOVEBG_API_KEY"]
```

```bash
export REMOVEBG_API_KEY="your-api-key-here"
```

</details>

## âš ï¸ Disclaimer

> For **educational and research purposes only**. Comply with all applicable
> laws and the remove.bg API terms of service. Use at your own risk.

## ðŸ“„ License

Â© 2025 **asankaxgit**. All Rights Reserved. See [`LICENSE`](LICENSE) for details.

## ðŸ“¬ Contact

Open an [issue](https://github.com/asankaxgit/background-remover/issues)
or email **asankax@proton.me**.

<div align="center">

---

Made with ðŸ Â· â­ Star the repo if it saved you some clicks!

</div>
