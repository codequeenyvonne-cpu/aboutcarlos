# About Carlos — portfolio site

## Why the site looked “broken” on GitHub

1. **GitHub repo URL ≠ website**  
   Opening `github.com/.../aboutcarlos` shows the **code**, not the styled page.

2. **GitHub Pages needs `index.html`**  
   The live site URL is usually:  
   `https://codequeenyvonne-cpu.github.io/aboutcarlos/`  
   That address loads **`index.html`** automatically. A file named only `testtwo.html` does **not** load as the homepage.

3. **HTML mistakes** (fixed in this folder)  
   - `scr` → must be `src` on `<img>`  
   - Broken tag: `class="container".` and broken `img` quotes  
   - Extra junk at the end of the file (`A`, duplicate `</html>`)

4. **Wrong image paths**  
   There was no `image2/` folder in the repo. Paths now use real root files (e.g. `image2.jpeg`, `image.jpeg`).

## Deploy (GitHub Pages)

1. Replace or merge these files into your **`aboutcarlos`** repo on GitHub (keep your image files as they are).
2. On GitHub: **Settings → Pages → Build and deployment → Source**: **Deploy from a branch**, branch **`main`**, folder **`/ (root)`**.
3. Wait 1–2 minutes, then open:  
   **`https://codequeenyvonne-cpu.github.io/aboutcarlos/`**

`testtwo.html` now redirects to `index.html` so old links still work.

## Baby Carlos portfolio (design)

- **Fonts:** Fraunces + Plus Jakarta Sans (Google Fonts).
- **Icons:** Font Awesome 6 (CDN).
- **Motion:** CSS animations + `portfolio.js` scroll reveal (respects `prefers-reduced-motion`).

### Matching photos to people

Family cards use these files by default (edit `index.html` if a label doesn’t match the picture):

| Role | Image file |
|------|------------|
| Carlos (hero) | `image.jpeg` |
| Family together | `1000217426.jpg.jpeg` |
| Dad | `1000217505.jpg.jpeg` |
| Mum | `1000217521.jpg.jpeg` |
| Grandfather | `image 3.jpeg` |
| Grandmother | `image 4.jpeg` |
| More moments | `image2.jpeg`, `image 6.jpeg`, `lmage 5.jpeg`, `image.jpg` |
