# Swedaj Deshmukh — Portfolio Website

Personal portfolio website for **Swedaj Deshmukh**, Software Development Engineer II at S&P Global. Built as a lightweight, zero-build single-page site using semantic HTML, modern CSS, and vanilla JavaScript.

**Live Site:** [swedajd.github.io](https://swedajd.github.io/)

## Highlights

- **Single-file architecture** — no bundler, framework, or build step required
- **Light / Dark theme toggle** with CSS custom properties (in-memory toggle)
- **Responsive design** tailored for desktop, tablet, and mobile viewports
- **Scroll-reveal animations** powered by `IntersectionObserver`
- **Accessible by default** — keyboard focus states and `prefers-reduced-motion` support
- **Clean typography** using Space Grotesk, Inter, and JetBrains Mono

## Sections

- **Hero** — Introduction, role summary, CTAs, and quick facts panel
- **About** — Background, key impact metrics, and education
- **Projects** — Featured project showcase including [Private Document Chat (RAG)](https://private-doc-chat.onrender.com/)
- **Skills** — Organized across 9 categories (Languages, Backend, Frontend, Databases & Data, Generative AI, Algorithms & Data Structures, Cloud & DevOps, AI-Assisted Development, Security & Engineering)
- **Experience** — Career timeline at S&P Global and awards/recognition
- **Contact** — Email, phone, LinkedIn, GitHub, and downloadable PDF resume

## Repository Structure

```text
.
├── index.html                    # Main portfolio page (HTML, CSS, JS)
├── Swedaj_Deshmukh_Resume.pdf    # Downloadable resume linked from header
└── README.md
```

## Running Locally

No installation or dependencies needed:

```bash
git clone https://github.com/swedajD/<your-repo-name>.git
cd <your-repo-name>
```

Open `index.html` directly in your browser (or serve it with any static server such as VS Code Live Server).

## Updating Content

1. Edit `index.html` to update copy, projects, skills, or experience.
2. Replace `Swedaj_Deshmukh_Resume.pdf` (keeping the exact filename) whenever your resume changes.
3. Commit and push to `main`:

```bash
git add index.html Swedaj_Deshmukh_Resume.pdf
git commit -m "Update portfolio"
git push
```

## Deployment

Hosted as a static site (e.g. **GitHub Pages**, **Netlify**, or **Vercel**). Pushing changes to the `main` branch automatically triggers a redeploy.

## Contact

- **Email:** dswedaj@gmail.com
- **LinkedIn:** [linkedin.com/in/swedaj-deshmukh](https://www.linkedin.com/in/swedaj-deshmukh)
- **GitHub:** [github.com/swedajD](https://github.com/swedajD)

## License

© 2026 Swedaj Deshmukh. Feel free to take inspiration for your own portfolio, please replace personal content and links before publishing.
