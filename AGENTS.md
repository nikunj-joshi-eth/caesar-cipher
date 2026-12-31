# Project conventions

- Keep the educational cipher dependency-free at runtime. Keep I/O in
  `src/caesar_cipher/cli.py` and pure transformations in `cipher.py`.
- Preserve Python 3.9 compatibility, public imports, CLI flags and the
  source launcher. Shift only ASCII letters and preserve case.
- From the repository root, run `python -m pip install -r requirements-dev.txt`
  and `python -m pytest -q`. For packaging changes, also run
  `python -m pip install .` and `caesar-cipher --help` in a virtual environment.
- Never run `scripts/build-git-history.sh` for maintenance. It deletes the
  working tree, restores only selected files and creates synthetic history.
