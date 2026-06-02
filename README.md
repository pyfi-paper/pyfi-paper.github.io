# Academic Project Homepage Template

A simple, clean template for creating academic project homepages on GitHub Pages.

---

## Quick Start

### Option A: Start from Scratch

1. Create repo `yourprojectname.github.io`
2. Clone this template and push to your repo
3. Modify `index.html` — update title, authors, links, sections
4. Replace images in `static/images/`
5. Enable GitHub Pages: Settings → Pages → Source: main, / (root)

Access at: `https://yourusername.github.io/yourprojectname`

> **URL Format**: When repo is `yourprojectname.github.io`:

> - Account `yourusername` → `https://yourusername.github.io/yourprojectname`
> - Org `yourorgname` → `https://yourorgname.github.io/yourprojectname`

> - Account `yourprojectname` → `https://yourprojectname.github.io/` (direct, no subpath)
> - Org `yourprojectname` → `https://yourprojectname.github.io/` (direct, no subpath)

> **Example**: To get `https://pyfi.github.io/`, create org `pyfi` and repo `pyfi.github.io`.

---

### Option B: Use an Example

1. Copy an example from `examples/` folder:
   - `manitwin.github.io/` — research project with video and carousel
   - `mmmu-benchmark.github.io/` — benchmark page with leaderboard

2. Customize content, images, and links

3. Push to `yourprojectname.github.io`

4. Enable GitHub Pages (Settings → Pages → Source: main, / (root))

---

## File Structure

```
├── index.html              # Main page
├── static/
│   ├── css/index.css       # Custom styles
│   ├── js/index.js         # Custom scripts
│   └── images/             # Your images
├── files/                  # Optional: paper PDF, datasets, videos
└── examples/               # Reference implementations
```

---

## Key Sections in index.html

| Section | Description |
|---------|-------------|
| `<title>` + meta | Page title, description, keywords |
| Hero/Header | Project name, teaser image, abstract |
| Authors | Author list with affiliations |
| Links | Paper, Code, Demo buttons |
| BibTeX | Citation block |

---

## Adding Content

**New section:**
```html
<section class="section" id="your-section">
  <div class="container">
    <h2 class="title is-3">Section Title</h2>
    <div class="content">
      <!-- Your content -->
    </div>
  </div>
</section>
```

**Video embed:**
```html
<iframe width="560" height="315" src="https://youtube.com/embed/VIDEO_ID" frameborder="0" allowfullscreen></iframe>
```

---

## Troubleshooting

- **Site not loading?** → Check repo name is `yourprojectname.github.io` and GitHub Pages is enabled
- **Images 404?** → Use relative paths like `./static/images/your-img.png`
- **CSS/JS not applied?** → Ensure files are in `static/` folder and paths are correct

