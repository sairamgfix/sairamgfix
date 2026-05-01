# Sai Ram Mehantha Gubbala — Portfolio

A personal portfolio site for **Sai Ram Mehantha Gubbala**, Senior Data Analyst with 7+ years of experience in data analytics, AI/ML, and enterprise data engineering.

🌐 **Live site:** `https://<your-username>.github.io/`

---

## About

This is a single-page, static portfolio built with hand-written HTML, CSS, and a touch of vanilla JavaScript. No frameworks, no build step — just open `index.html` and it runs.

The design is editorial in spirit: a warm cream paper background, refined serif display type (Fraunces), a clean sans body (DM Sans), and a single warm accent (deep terracotta). Subtle reveal animations on scroll, sticky navigation, and a mobile-friendly responsive layout.

## Sections

- **Hero** — name, role, and a brief positioning statement
- **About** — professional summary
- **Expertise** — skills grouped by domain (ML/AI, statistics, visualisation, cloud, databases, ETL, languages)
- **Experience** — career timeline
- **Selected Work** — project highlights drawn from real engagements
- **Credentials** — education and certifications
- **Contact** — email, phone, and social links

## Tech Stack

- HTML5
- CSS3 (custom properties, grid, flexbox, animations)
- Vanilla JavaScript (IntersectionObserver for reveals, simple nav state)
- Google Fonts (Fraunces, DM Sans, JetBrains Mono)

## Files

- `index.html` — the entire site (HTML, CSS, JS in one file)
- `profile.jpg` — portrait photo used in the navigation and About section
- `README.md` — this file

## Running Locally

```bash
git clone https://github.com/<your-username>/<your-username>.github.io.git
cd <your-username>.github.io
# Just open index.html in a browser, or serve it:
python3 -m http.server 8000
```

Then visit `http://localhost:8000`.

## Deploying to GitHub Pages

1. Create a new repository named `<your-username>.github.io` (the repo name must match your GitHub username, exactly).
2. Push this code to the `main` branch.
3. In **Settings → Pages**, set the source to `main` / root.
4. Wait a minute, then visit `https://<your-username>.github.io/`.

That's it — GitHub Pages will serve the site automatically.

## Customising

All copy lives directly inside `index.html`. To update:

- **Personal details** — edit the hero, about, and contact sections at the top of `<body>`.
- **Skills** — adjust the `.skill-card` blocks under section 02.
- **Experience** — edit the `.exp-item` blocks under section 03.
- **Projects** — edit the `.proj-card` blocks under section 04.
- **Colors / fonts** — change the CSS custom properties in `:root` at the top of the `<style>` block.

## Contact

- **Email:** [sairamgworkmail@gmail.com](mailto:sairamgworkmail@gmail.com)
- **Phone:** +1 (678) 671-7847

## License

Personal portfolio content — all rights reserved. Feel free to take inspiration from the structure, but please do not copy the personal copy verbatim.
