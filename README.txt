Font Merge — website folder

Keep all files in this folder together (index.html, manifest.json, names.png, p/, fonts/).

The page loads its images with fetch(), so double-clicking index.html (file://) will NOT work.
Open it in one of these ways:

1) Local preview
   In Terminal:   cd path/to/FontMerge
                  python3 -m http.server 8000
   Then open:     http://localhost:8000

2) Put it online
   Upload the whole folder to any static host (GitHub Pages, Netlify, your own site, etc.)
   and open the folder's URL.

Download TTF needs an internet connection (it loads JSZip from cdnjs.cloudflare.com).
