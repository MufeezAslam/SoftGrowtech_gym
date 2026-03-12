# ⚡ IronForge Gym — Website

A production-ready, fully responsive single-page gym website built with **vanilla HTML5, CSS3, and JavaScript** only. No frameworks, no build tools — open `index.html` in a browser and go.

---

## 📁 File Tree

```
gym-site/
├── index.html               ← Single-page SPA entry point
├── assets/
│   ├── css/
│   │   └── styles.css       ← All styles (CSS vars, Flexbox, Grid, responsive)
│   └── js/
│       └── main.js          ← All JS behavior (nav, carousel, form, dark mode…)
├── README.md                ← This file
└── .gitignore
```

---

## 🚀 Running Locally

**Option A — Open directly (simplest):**
```bash
open index.html
# or double-click the file in Finder / Explorer
```
> Note: Google Fonts won't load without a server. For full experience, use option B.

**Option B — Static dev server (recommended):**
```bash
# Using Node.js (npx, no install needed)
npx serve .

# Or with Python 3
python3 -m http.server 8080

# Or with live-server (auto-reload)
npm install -g live-server && live-server
```
Then open `http://localhost:3000` (or whatever port is shown).

---

## 🌐 Deploying to GitHub Pages

1. Push the repo to GitHub
2. Go to **Settings → Pages → Source → Branch: main / root**
3. Visit `https://yourusername.github.io/gym-site/`

> Tip: Rename `gym-site/` to your repo root and make sure `index.html` is at the root level.

**Other free hosting options:**
- [Netlify](https://netlify.com) — drag & drop the folder, done
- [Vercel](https://vercel.com) — `npx vercel` from the project directory
- [Cloudflare Pages](https://pages.cloudflare.com) — connects to GitHub

---

## 📋 TODOs Before Going Live

### Images
- [ ] Replace SVG trainer placeholders with real photos in `assets/img/`
  - `trainer-marcus.jpg` (400×533 recommended), `trainer-zara.jpg`, `trainer-dmitri.jpg`
  - Update `<img>` tags in `index.html` (commented sections marked with `TODO`)
- [ ] Add a hero background image/video if desired (update `.hero-bg` in CSS)
- [ ] Add an Open Graph image at `assets/img/og-image.jpg` (1200×630) and update `<meta property="og:image">` in `<head>`

### Contact Form Backend
- [ ] **Formspree (easiest):**
  1. Sign up at [formspree.io](https://formspree.io)
  2. Create a form → get your form ID (e.g. `xpwzabcd`)
  3. In `main.js`, uncomment the `fetch` block in `initForm()` and replace `YOUR_FORM_ID`
  4. Remove the `setTimeout` mock
- [ ] **Serverless alternative:** POST to a Netlify Function, Vercel Edge Function, or AWS Lambda
- [ ] Add CAPTCHA (e.g., hCaptcha or Cloudflare Turnstile) for extra spam protection

### Branding & Content
- [ ] Replace `IronForge Gym` name and logo with real brand
- [ ] Update address, phone number, email in the Contact section and Footer
- [ ] Update trainer names, specialties, bios and social links
- [ ] Set real pricing and feature lists in Membership Plans
- [ ] Update weekly class schedule data
- [ ] Add real testimonials (name, quote, plan, photo)

### Analytics & SEO
- [ ] Add Google Analytics or Plausible snippet before `</body>`
- [ ] Update `<meta name="description">` and `<title>` with real copy
- [ ] Add `sitemap.xml` and `robots.txt` for search indexing

---

## ✨ Features Implemented

| Feature | Details |
|---|---|
| Responsive layout | Mobile-first, breakpoints at 768px and 1200px |
| Dark / Light mode | Toggle with `localStorage` persistence |
| Auto-hiding header | Hides on scroll-down, re-appears on scroll-up |
| Scroll spy | Active nav link highlights current section |
| Scroll reveal | IntersectionObserver fade/slide animations |
| Animated counters | Hero stats count up on scroll-into-view |
| Mobile hamburger | Full-screen nav with focus management & Escape key |
| Testimonials carousel | Auto-advance, swipe, keyboard, dots navigation |
| Schedule tabs | Day-by-day class timetable with availability status |
| Membership selector | Persisted in `localStorage`, reflected in UI |
| Contact form | HTML5 + JS validation, honeypot anti-spam, mock submit |
| Accessibility | ARIA labels, keyboard nav, focus styles, `role` attrs |
| Reduced motion | `prefers-reduced-motion` media query disables animations |
| Performance | Lazy-loadable images, minimal dependencies (Google Fonts only) |
