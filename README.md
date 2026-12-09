# DigitalVerto — Agency Homepage

A responsive, motion-rich landing page for **DigitalVerto**, a creative, digital marketing, and technology agency serving Andhra Pradesh (Vijayawada, Guntur, Hyderabad) and global clients.

---

## Tech Stack

- **HTML5**: Semantic single-page structure (`home.html`)
- **Tailwind CSS (CDN)**: Utility layout, responsive grid, colors, and typography configured inline (`dv-iris`, `dv-aubergine`, `dv-white`, `dv-canvas`)
- **Custom CSS**: `css/style.css` (`dv-home-` prefix) for scroll choreography, opposing entrance transitions, CSS-variable-driven animations, grayscale-to-color hover states, and `prefers-reduced-motion` accessibility
- **Vanilla JavaScript**: Scroll-linked progress & zoom (`requestAnimationFrame` lerping), `IntersectionObserver` replayable reveals, stat count-up counters, dynamic Google Reviews carousel, and FAQ accordion
- **Typography**: [Montserrat](https://fonts.google.com/specimen/Montserrat) via Google Fonts

---

## Project Structure

```text
digitalverto-homepage/
├── home.html          # Main homepage markup & inline interactive scripts
├── css/
│   └── style.css      # Custom animations, scroll rules, masks & accessibility
├── images/            # Hero, collage, work, service, showreel & client logo assets
└── README.md
```

---

## Implemented Sections

1. **Hero & 5-Card Collage (`#dvHomeHero`)**
   - Full-viewport (`100svh`) layered wordmark (`DIGITAL VERTO`) over a gently breathing mountain backdrop (`hero-mountain.png`) and a frosted-glass intro card.
   - Scroll-linked 5-card collage where the center portrait smoothly expands and zooms out, followed by the full-width `Start something bold` CTA bar.
2. **The Verto Principle (`#dvHomeStatement`)**
   - Two-column layout with a sticky left portrait (`verto-principle.png`) and animated count-up stat cards (`150+`, `12M+`, `99.4%`).
3. **Selected Work (`#dvHomeWork`)**
   - Asymmetric 2×2 case study showcase (*One Stop Tax Filers*, *CinemaBandi*, *AP Political Campaign 2024*, *Sid Sriram Live Concert in Vijayawada*) with grayscale-to-color hover transitions.
4. **Services (`#dvHomeServices`)**
   - 8 alternating horizontal service cards (`01` Digital Marketing through `08` Lead Generation & Growth), `Why select DigitalVerto` 4-pillar trust strip, and bottom CTA banner (`#dvHomeServicesCta`).
5. **Showreel Banner (`#dvHomeShowreel`)**
   - Aqua-teal transformation header paired with a dark-bezel cinema frame (`slowmotion.png`) featuring studio HUD badges and motion drift.
6. **Our Clients (`#dvHomeClients`)**
   - Agency overview and a 5-column responsive grid displaying 10 full-color client logos.
7. **Clients Say — Google Reviews (`#dvHomeReviews`)**
   - Dynamic Google-style review cards rendered from `DV_GOOGLE_REVIEWS` with arrow navigation, pagination dots, touch swipe support, and direct Google Reviews links.
8. **FAQ (`#dvHomeFaq`)**
   - Sticky left heading and an accessible single-open accordion (`5` questions).
9. **Ready to Connect (`#dvHomeConnect`)**
   - Full-bleed `100svh` banner highlighting Andhra Pradesh roots (Vijayawada, Guntur, Hyderabad), global delivery (`Globally Delivered Services — Branding, Marketing & Web Engineering Worldwide`), proof metrics, and a frosted-glass `Get Strategy Plan` card.

---

## Getting Started

1. Clone or download the repository.
2. Open `home.html` directly in your browser, or serve the `digitalverto-homepage` directory with a local static server (e.g., VS Code **Live Server** or `npx serve .`).

---

## Customization Notes

- **Brand Theme**: Edit the Tailwind `colors` and `fontFamily` tokens inside the `<script>` config in `home.html`.
- **Reviews Data & Google Link**: Update `DV_GOOGLE_REVIEWS` and `GOOGLE_REVIEWS_URL` in the Section 7 script block of `home.html`, along with the rating link in `#dvHomeReviews`.
- **Connect Banner Background & CTA**: Replace `images/hero-mountain.png` and `href="#dvHomeServices"` inside `#dvHomeConnect` in `home.html` with your custom background image and contact/booking URL.
- **Production Build**: `home.html` currently loads Tailwind CSS via `https://cdn.tailwindcss.com` for rapid development; compile Tailwind CSS via the Tailwind CLI before deploying to production.
