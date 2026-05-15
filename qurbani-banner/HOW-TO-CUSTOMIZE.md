# Qurbani Bangladesh 2026 — X-Banner Customisation Guide

## Print Specs
| Item | Value |
|------|-------|
| Banner size | **60 cm × 160 cm** (standard X-banner) |
| Resolution | 150 dpi minimum; 300 dpi for crisp print |
| Color mode | Convert to **CMYK** before sending to printer |
| Bleed | Add **3 mm** on all sides |

## How to Export a Print-Ready PDF
1. Open `qurbani-bangladesh-banner.html` in **Google Chrome**
2. Press `Ctrl + Shift + P` → choose **Print**
3. Set paper size to **Custom → 60 cm × 160 cm**
4. Set margins to **None**
5. Tick **Background graphics**
6. Click **Save as PDF**

---

## Replacing the Photo Placeholders

Inside the HTML file, look for the three `<!-- PHOTO N -->` comment blocks.

For each one, find:
```html
<div class="photo-placeholder ...">
  ...
</div>
```
Replace it with:
```html
<img src="YOUR-PHOTO.jpg"
     alt="Description of photo"
     style="width:100%; aspect-ratio:3/4; object-fit:cover; display:block;">
```

### Photo 1 — Elderly Support
Replace with a photo of your elderly beneficiaries / volunteers supporting elders.

### Photo 2 — Student Aid
Replace with a photo of students receiving support (books, bags, etc.).

### Photo 3 — Quran Distribution
Replace with a photo of Quran donation / distribution activity.

**Recommended minimum photo size:** 500 × 650 px (portrait orientation).

---

## Updating the QR Code

The QR code currently points to `https://hopeineverysmile.org/donate`.

To point it to the exact Bangladesh donation page:

1. Open the HTML file in any text editor
2. Find this line:
   ```
   ?data=https://hopeineverysmile.org/donate
   ```
3. Replace with your exact URL, e.g.:
   ```
   ?data=https://hopeineverysmile.org/donate/bangladesh
   ```
4. Save the file and re-export the PDF.

---

## Updating the Organization Logo

The banner currently uses a 😊 emoji as the logo placeholder.  
To use your real logo:

1. Find `<div class="logo-circle" ...>😊</div>`
2. Replace with:
   ```html
   <div class="logo-circle" style="padding:0; overflow:hidden;">
     <img src="logo.png" alt="Hope in Every Smile" style="width:100%;height:100%;object-fit:cover;">
   </div>
   ```

---

## Color Reference

| Color | Hex | Used for |
|-------|-----|----------|
| Deep Green | `#005A3C` | Headers, backgrounds |
| Mid Green | `#007A52` | Accents, borders |
| Gold | `#F2B200` | Headings, highlights |
| Red (BD flag) | `#D01A2A` | Badge, stripe |
| Off-white | `#F9F5EC` | Hero background |
