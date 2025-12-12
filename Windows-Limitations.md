# ⚠ Windows Limitations & Workarounds

Windows users sometimes face crashes or save failures (especially with `pyexiv2`) because of native library or wheel availability issues. This page lists common problems and practical workarounds.

---

## 1) Common Windows issues

- `pyexiv2` failing to install or import (missing binary wheel)  
- Crashes when saving metadata (pyexiv2 crash in C-level code)  

---

## 2) Recommended Workarounds

### A) Use WSL (Windows Subsystem for Linux)

Run ExifPlus under WSL (Ubuntu on Windows) where `libexiv2` is available and `pyexiv2` tends to work better.

```bash
# Inside WSL
sudo apt update
sudo apt install libexiv2-dev python3-tk python3-venv
python3 -m venv .venv
source .venv/bin/activate
pip install exifplus
python -m exifplus
````

### B) Use Export → Edit → Re-import

If writing fails:

1. Export metadata as JSON.
2. Edit JSON with a text editor.
3. Re-apply changes from a Linux/macOS environment or use programmatic scripts that can write using a supported backend.
4. By Default exifplus disables write on windows to avoid crashes but you can change that by building from source code just force it to use pyexiv2, will fixed in later variants

### C) Use a Linux/macOS machine for write-heavy workflows

For bulk editing or critical writes, prefer a Linux or macOS environment where `pyexiv2` and `libexiv2` are stable.

### D) Keep backups

Always keep a copy of the original file before attempting writes. Example:

```bash
cp image.jpg image.jpg.bak
```

---

## 3) Troubleshooting tips

* If `pyexiv2` import fails on Windows, try installing a prebuilt wheel (if available) or build from source (complex).
* Check event logs or console output — C-library crashes usually print tracebacks pointing to `pyexiv2`.

