# 🤝 Contributing to ExifPlus

Thanks for your interest in contributing! We welcome bug reports, feature requests, and pull requests.

---

## Getting started

1. Fork the repo: https://github.com/ZahidServers/ExifPlus  
2. Clone your fork:
   ```bash
   git clone https://github.com/<your-username>/ExifPlus.git
   cd ExifPlus
   ````

3. Create a branch:

   ```bash
   git checkout -b feat/your-feature
   ```
4. Set up a dev environment:

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   pip install -r requirements.txt  # if available
   pip install -e .
   ```
5. Make changes & run locally:

   ```bash
   python -m exifplus
   ```
6. Run tests (if any):

   ```bash
   pytest
   ```
7. Commit, push, and open a PR against `main`.

---

## Guidelines

* Follow PEP8 and sensible naming conventions.
* Keep GUI changes minimal and documented (screenshots help).
* Include tests for logic-critical changes.
* Document any new features in `docs/` and `README.md`.

---

## Code of Conduct

All contributors must follow the project's Code of Conduct (see `CODE_OF_CONDUCT.md`).

---

## Where to get help

* Open an issue on GitHub
* Join issues/discussions on the repository
* For security-sensitive reports (vulnerabilities), follow responsible disclosure and contact the author directly.