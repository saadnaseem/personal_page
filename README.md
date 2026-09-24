# Saad Naseem — Personal Profile 
visit here:
https://saadnaseem.github.io/personal_page/

Static single-page profile site. No build step.

## Files

- `index.html` — all content/sections
- `styles.css` — design system (dark default, light toggle)
- `script.js` — theme toggle, typewriter, scroll reveals, active nav
- `netlify.toml` — Netlify headers + publish config
- `Naseem_Saad_Resume.pdf` — linked from the hero/contact sections

## Local preview

Any static server works. For example:

```bash
python3 -m http.server 8000
# then open http://localhost:8000
```

## Deploy

### Netlify (recommended, matches the reference template)

1. Push this folder to a GitHub repo.
2. In Netlify: **Add new site → Import from Git** → pick the repo.
3. Leave build command empty; publish directory is `.`.
4. Add a custom domain under **Domain settings** (optional).

Or drag-and-drop the folder at <https://app.netlify.com/drop>.

### Vercel

```bash
npx vercel --prod
```

Accept the defaults — Vercel serves it as a static site.

### GitHub Pages

Push to `main`, then enable Pages: **Settings → Pages → Source: Deploy from branch → main / root**.

## Edit checklist

- Roles cycled in the hero live in `script.js` (`roles` array).
- Featured projects live in the `#projects` section of `index.html` (one `<article class="project">` per card;
  the tech tags are the `.project__tags` list, and the "Built with" strip is `.stack__tags`).
- Publications, experience, awards live directly in `index.html`.
- Section numbers (`.nav__num` in the nav and `.section__num` in each section header) are hand-maintained —
  renumber both if you insert or remove a section.
- Replace `Naseem_Saad_Resume.pdf` when you update the CV.
