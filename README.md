# FLAME Portfolio — Vercel-Ready Site

## Quick Deploy (Vercel)
1. Drag this folder into vercel.com/new
2. Click Deploy — done. No build step needed.

---

## Adding Your Google Drive Images

Each portfolio item in `index.html` has a placeholder `data-src`. Replace them with your real Drive image URLs.

### How to get a Google Drive image URL:
1. Open the image in Google Drive
2. Right-click → "Get link" → set to "Anyone with the link"
3. Copy the link — it looks like:
   `https://drive.google.com/file/d/1AbCdEfGhIjKlMnOp/view`
4. Extract the FILE_ID (the long string between `/d/` and `/view`)
5. Use this format as your `data-src`:
   `https://drive.google.com/thumbnail?id=FILE_ID&sz=w800`

### Example:
```
Original: https://drive.google.com/file/d/1xKj3m9QrTs5vW2pA8bLcNdYeZfGh/view
File ID:  1xKj3m9QrTs5vW2pA8bLcNdYeZfGh
data-src: https://drive.google.com/thumbnail?id=1xKj3m9QrTs5vW2pA8bLcNdYeZfGh&sz=w800
```

---

## Adding More Portfolio Items

Copy this block and paste inside `<div class="masonry-grid">`:

```html
<div class="masonry-item" data-cat="CATEGORY">
  <img
    data-src="https://drive.google.com/thumbnail?id=YOUR_FILE_ID&sz=w800"
    src="data:image/svg+xml,..."
    alt="Description"
    loading="lazy"
  />
  <div class="masonry-overlay">
    <div class="masonry-cat">Category Label</div>
    <div class="masonry-name">Project Name</div>
  </div>
</div>
```

`data-cat` options: `thumbnails` | `banners` | `logos` | `illustrations` | `stickers`

---

## Update Social Links

In `index.html`, search for `social-links` and update the `href="#"` placeholders:
- Twitter/X: `href="https://twitter.com/flame_ps"`
- Instagram: `href="https://instagram.com/flame_ps"`
- Behance, Discord: add your profile URLs

---

## File Structure
```
flame-portfolio/
└── index.html   ← entire site, zero dependencies
```

Single file. No npm, no build, no frameworks.
Deploy anywhere that serves static HTML.
