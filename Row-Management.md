# 🗑 Row Management — Add, Delete, and Reorder Metadata Rows

This page documents how to manage metadata rows in the ExifPlus table.

---

## 1) Deleting a row

- Right-click a row → **Delete Row**
- A confirmation dialog appears.
- If you confirm, the row is removed from the table and `metadata_dict`.
- Delete only fields you understand — some fields may be required for applications.

---

## 2) Adding a row

- Right-click a row → **Add Row Below**
- Choose type: **EXIF**, **IPTC**, **XMP**
- A placeholder key-value is inserted (e.g., `Exif.Image.NewField`).
- Edit the key and value inline (double-click) and then **Save** metadata.

---

## 3) Renaming keys

- Double-click the **Key** cell to rename.  
- If the new key already exists, the UI will present an error preventing collision.

---

## 4) Reordering rows

- The UI displays rows in arbitrary order (dictionary iteration order).  
- Reordering is not persisted in the file; metadata order is not meaningful for most consumers.

---

## 5) Undo & backups

- There is no automatic undo after Save — always export or backup the original file before writing.  
- Recommended workflow:
  1. Load file
  2. Export metadata (JSON)
  3. Make edits in UI
  4. Save metadata to file

---

## 6) Edge cases

- Some metadata keys are compound or structured — editing them as flat strings may break structure.  
- Avoid editing binary-like fields or tags that contain multiple sub-values unless you understand their format.