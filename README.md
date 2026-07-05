# Tzlil Ovadia — Portfolio site

Static academic portfolio. Drop into any static host (GitHub Pages, Netlify, Vercel) and it works as-is.

## Structure
- `index.html` — homepage (bio, projects, experience, education)
- `knot-a-surface.html` — M.Sc. thesis project page
- `slam.html` — Visual SLAM project page
- `pelvic-fractures.html` — Pelvic fractures project page
- `style.css` — shared styles
- `assets/images/` — teaser figures
- `assets/cv/` — drop your CV PDF here as `Tzlil_Ovadia_CV.pdf` (linked from homepage)
- `assets/papers/` — drop your paper PDFs here:
    - `Knot_a_Surface.pdf`
    - `SLAM_final_project_report.pdf`
    - `Pelvic_Fractures.pdf`

## Local preview
```
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy to GitHub Pages
1. Create a repo `tzlilovadia.github.io`
2. Push these files to the root.
3. Settings → Pages → main / root → Save.
4. Live at `https://tzlilovadia.github.io`

## Edit checklist (things to update before publishing)
- Email: `index.html` and all project pages — currently `tzlil.ovadia@mail.huji.ac.il`
- LinkedIn URL: `index.html` — currently `linkedin.com/in/tzlil-ovadia`
- GitHub URL: `index.html` — currently `github.com/TzlilOvadia`
- SLAM GitHub repo: `slam.html` — currently `github.com/TzlilOvadia/SLAM2`
- Add CV PDF to `assets/cv/Tzlil_Ovadia_CV.pdf`
- Add paper PDFs to `assets/papers/`
