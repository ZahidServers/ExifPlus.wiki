# 🌐 Opening Images From URL

ExifPlus supports downloading and opening web images.

## ⚠ Why some URLs fail?
Common reasons:
- Hotlink protection (403)
- CDN token requirements
- Image served via blob: or data:
- EXIF stripped server-side

## ✔ If a URL fails
ExifPlus will:
- show an error
- suggest opening in browser
- let you save manually
