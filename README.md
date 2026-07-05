# Maaz Sher Muhammad — Portfolio

A premium, dark-glassmorphism portfolio built with vanilla HTML5, CSS3 and JavaScript (no framework required).

## File structure
```
portfolio/
├── index.html
├── css/
│   ├── style.css        # design tokens, layout, components, animations
│   └── responsive.css   # tablet / mobile breakpoints
├── js/
│   └── script.js        # loader, typing effect, counters, cursor glow, tilt, form
└── assets/
    ├── images/
    └── icons/
```

## Before you publish — things to swap in
1. **Resume PDF** — `index.html` links to `assets/Maaz_Sher_Muhammad_CV.pdf` (Download CV / Download Resume buttons). Add your actual CV file at that path — I didn't have the underlying PDF file to copy in, only the text/image you pasted.
2. **Social links** — GitHub, LinkedIn, Facebook, Instagram currently point to placeholder root URLs (`https://github.com/`, etc.) in three places: hero, contact section, and footer. Replace with your real profile URLs.
3. **Project links** — Each of the 6 project cards has a "GitHub" and "Live Demo" button pointing to `#`. Point these at your real repos/demos as they go live.
4. **Certificates section** — 4 placeholder cards ("Add Certificate Title"). Replace with real certificate names/issuers once you have them.
5. **Testimonials section** — 3 placeholder quotes clearly marked as placeholders. Swap for real feedback from instructors/teammates when you have it — I didn't fabricate real people's names or quotes.
6. **Hero visual** — currently an SVG illustration (per the brief's fallback instruction, since no photo file was available on disk to embed). Swap in a real photo inside `.hero-photo-ring` if you'd like.
7. **Achievement counters** — Projects (6), Technologies (10+), Courses (30+), Hours (500+) are reasonable placeholder estimates — adjust the `data-count` attributes in `index.html` to your real numbers.
8. **Contact form** — front-end only right now (shows a status message on submit but doesn't send anywhere). Wire it to a backend or a service like Formspree/EmailJS to actually receive messages.
9. **Google Map** — embedded for Nowshera, KPK. Fine as-is, or replace with a specific address.

## Note on the brief
The color palette you gave (`#0F172A`, `#111827`, `#1E293B` navy shades) reads as a **dark** theme even though the brief said "light Theme" — I went with dark since that's what the palette and "neon accent" / glassmorphism direction clearly point to. Let me know if you actually wanted a light background and I'll flip it.

## Tech used
- Font Awesome 6 (icons, via CDN)
- AOS (scroll animations, via CDN)
- GSAP (card tilt effect, via CDN)
- Poppins + Inter (Google Fonts)
- Vanilla JS: typing effect, animated counters, particle canvas, cursor glow, mobile menu, ripple buttons, mouse parallax
