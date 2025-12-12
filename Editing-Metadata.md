# 🛠 Editing Metadata — How ExifPlus Writes Changes

This page explains how editing works inside ExifPlus, what is supported, and useful tips.

---

## 1) Supported editing operations

- Edit existing metadata values (EXIF / IPTC / XMP).
- Change keys (rename an existing key to a new key).
- Add new metadata rows (EXIF/IPTC/XMP placeholders).
- Delete metadata entries (right-click → Delete Row).

---

## 2) Edit flow (what happens when you click Save)

1. ExifPlus collects the current `metadata_dict` shown in the table.  
2. It maps keys to EXIF/IPTC/XMP stores depending on their namespace/tag.  
3. For supported images, it uses `pyexiv2` to modify metadata in-place.  
4. For videos, it may modify container-level metadata if supported by hachoir (usually read-only; video writing is limited).  
5. The file is overwritten atomically where possible (write to temp, then replace original).

---

## 3) Key renaming and collisions

- When renaming a key, ExifPlus checks if the new key already exists.  
- If the key exists, the UI prevents duplicate keys to avoid collisions.

---

## 4) Adding new metadata

- Use **Add Row Below** and choose EXIF / IPTC / XMP type.  
- A placeholder key (e.g., `Exif.Image.NewField`) and value will be inserted.  
- Replace with the appropriate tag name and value before saving.

---

## 5) Limitations & warnings

- Not all tags are writable — depends on format and tag type.  
- Windows: `pyexiv2` often causes crashes for write operations — prefer Linux/macOS for editing.  
- Always keep an unmodified backup of originals.

---

## 6) Best practices

- Preview changes in the UI before saving.  
- Use **Export** (CSV/JSON) before writing to file, especially on critical files.  
- Use canonical tag names when possible (standard EXIF/IPTC names).