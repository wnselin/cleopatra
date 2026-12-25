# Cleopatra Clinic - Landing Page

[English](README.md) | [Русский](README.ru.md) | [Español](README.es.md)

![GitHub Pages](https://img.shields.io/github/deployments/wnselin/cleopatra/github-pages?label=GitHub%20Pages)
![License](https://img.shields.io/github/license/wnselin/cleopatra)
![Release](https://img.shields.io/github/v/release/wnselin/cleopatra)

A clean, fast, dependency-free landing page for the "Cleopatra" beauty and health clinic (Stary Oskol and Oryol, Russia). Pure HTML and CSS, no build step, no JavaScript frameworks.

**Live site:** https://wnselin.github.io/cleopatra/

## Features

- Custom vector logo: a lotus combined with a pulse line, drawn as SVG
- Layered medical-style background: soft gradient plus a subtle cross pattern, with an animated pulse line in the hero section
- Hand-drawn inline SVG icons in a consistent stroke style (no emoji)
- Editorial services list instead of a grid of identical cards
- SEO ready: meta description, canonical URL, Open Graph and Twitter cards with a generated preview image, JSON-LD structured data (`MedicalClinic`), `robots.txt` and `sitemap.xml`
- Styled `404.html` page (picked up automatically by GitHub Pages)
- Favicon set: SVG, ICO, PNG fallback and Apple touch icon
- Responsive layout, sticky header, `prefers-reduced-motion` support
- Contact details are placeholders - fill in real data before production use

## Project Structure

```
cleopatra/
├── index.html              # Main landing page
├── 404.html                # Custom not-found page
├── style.css               # All styles
├── robots.txt              # Crawler rules
├── sitemap.xml             # Sitemap for search engines
├── assets/
│   ├── logo-mark.svg       # Logo emblem (lotus + pulse)
│   ├── logo.svg            # Full logo with wordmark
│   ├── favicon.svg         # Vector favicon
│   ├── favicon.ico         # Legacy favicon (16/32/48)
│   ├── favicon-32.png      # PNG favicon fallback
│   ├── apple-touch-icon.png
│   ├── og-image.png        # Social preview image (1200x630)
│   └── bg-pattern.svg      # Background cross pattern
└── .github/workflows/
    └── deploy.yml          # GitHub Pages deployment
```

## Run Locally

No build tools required. Either open `index.html` directly in a browser, or serve the folder:

```bash
python3 -m http.server 8080
# then open http://localhost:8080
```

## Deployment

Every push to `main` triggers the GitHub Actions workflow that publishes the site to GitHub Pages. To enable it on a fork: repository Settings -> Pages -> Source: "GitHub Actions".

## Before Production

1. Replace phone placeholders (`tel:#`, `+7 (XXX) XXX-XX-XX`) with real numbers.
2. Replace placeholder addresses ("ул. Улица") with real ones.
3. Set the real Telegram link.
4. Update the canonical URL, Open Graph URLs, `robots.txt` and `sitemap.xml` if you use a custom domain.
5. Update the JSON-LD block in `index.html` accordingly.

## License

[MIT](LICENSE) - Copyright (c) 2026 wnselin