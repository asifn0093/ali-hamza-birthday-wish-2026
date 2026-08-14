# 🎂 Ali Hamza's Birthday Wish

A responsive, editorial-style birthday page built as a personal gift — clean typography, a photo plate, a handwritten-style letter, and a quiet set of toasts. No frameworks, no build step, just HTML, CSS, and a touch of JS.

## ✨ Features

- Fully responsive — looks right from mobile to desktop
- Clean, professional color palette (no gradients, no clutter)
- Framed photo plate with caption, inspired by editorial print design
- Personal letter section with a drop cap
- Scroll-reveal animations (respects `prefers-reduced-motion`)
- Zero dependencies beyond Google Fonts — pure HTML/CSS/vanilla JS

## 📁 Project Structure

```
ali-hamza-birthday-wish/
├── index.html          # Main page markup
├── css/
│   └── style.css        # All styling
├── js/
│   └── script.js         # Scroll-reveal behavior
└── images/
    └── ali-hamza.jpg      # Photo used in the page
```

## 🚀 Running Locally

No build tools needed — it's a static site.

1. Clone the repo:
   ```bash
   git clone https://github.com/<your-username>/ali-hamza-birthday-wish.git
   ```
2. Open `index.html` directly in your browser, **or** serve it locally:
   ```bash
   cd ali-hamza-birthday-wish
   python3 -m http.server 8000
   ```
   Then visit `http://localhost:8000`.

## 🌐 Deploying with GitHub Pages

1. Push this repo to GitHub.
2. Go to **Settings → Pages**.
3. Under "Source," select the `main` branch and `/ (root)` folder.
4. Save — GitHub will give you a live link (e.g. `https://<your-username>.github.io/ali-hamza-birthday-wish/`) to share directly.

## 🛠️ Built With

- HTML5
- CSS3 (custom properties, Grid, Flexbox)
- Vanilla JavaScript (Intersection Observer API)
- [Fraunces](https://fonts.google.com/specimen/Fraunces), [Inter](https://fonts.google.com/specimen/Inter), and [IBM Plex Mono](https://fonts.google.com/specimen/IBM+Plex+Mono) from Google Fonts

## 📄 License

Personal project — free to fork and adapt for your own birthday wishes.

---

Made with care, for Ali Hamza. 🎉
