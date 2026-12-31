<div align="center">

<img src="assets/logo.svg" alt="Caesar Cipher" width="120"/>

# Caesar Cipher

A clean, well-tested Python implementation of the classic Caesar cipher — usable as a **CLI** or an **importable library**.

![Python](https://img.shields.io/badge/python-3.9%2B-blue)
![License](https://img.shields.io/github/license/nikunj-joshi-eth/caesar-cipher)
![Release](https://img.shields.io/github/v/release/nikunj-joshi-eth/caesar-cipher)
![Stars](https://img.shields.io/github/stars/nikunj-joshi-eth/caesar-cipher?style=social)

</div>

---

**For education only.** The Caesar cipher has just 25 nonzero shifts. It offers no meaningful security. Never use it to protect sensitive data.

## ✨ Features

- 🔐 Encode & decode any text with a configurable shift
- 🔤 Handles upper/lowercase, preserves punctuation, digits, and spaces
- 🌀 Correct wrap-around across the alphabet (`z + 1 → a`)
- 🧪 Tests with `pytest`, including edge cases
- 🖥️ Simple CLI powered by `argparse`
- 📦 Zero runtime dependencies

---

## 🚀 Quick start

### Install

```bash
git clone https://github.com/nikunj-joshi-eth/caesar-cipher.git
cd caesar-cipher
python -m pip install .
```

Use Python 3.9+ in a virtual environment. Installation provides the library and the `caesar-cipher` command. To run directly from the checkout without installing, replace `caesar-cipher` below with `python main.py`.

### Use the CLI

```bash
caesar-cipher --encrypt --shift 3 --text "Hello, World!"
# → Khoor, Zruog!

caesar-cipher --decrypt --shift 3 --text "Khoor, Zruog!"
# → Hello, World!
```

Run without arguments for interactive mode.

### Use as a library

```python
from caesar_cipher import encrypt, decrypt

encrypt("Attack at dawn", shift=7)   # 'Haahjr ha khdu'
decrypt("Haahjr ha khdu", shift=7)   # 'Attack at dawn'
```

---

## 🧪 Running tests

```bash
python -m pip install -r requirements-dev.txt
python -m pytest -q
```

---

## 📂 Project structure

```text
caesar-cipher/
├── src/caesar_cipher/     # Core library
│   ├── cipher.py          # encrypt / decrypt logic
│   └── cli.py             # CLI entry point
├── tests/                 # Pytest suite
├── examples/demo.py       # Usage demo
├── main.py                # CLI launcher
└── README.md
```

---

## 📖 How it works

The Caesar cipher shifts each letter in the plaintext by a fixed number of positions in the alphabet. With a shift of `3`:

```text
A → D    H → K    Z → C
```

Only ASCII letters (A–Z and a–z) shift. All other characters pass through unchanged.

---

## 📜 License

MIT © [Nikunj Joshi](https://github.com/nikunj-joshi-eth)
