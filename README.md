<h1 align="center">Techfest Web</h1>
<p align="center">
  <img src="assets/banner.svg" alt="Techfest Web banner: a static site for event listings, schedules, sponsors, gallery, and other Techfest pages" width="100%">
</p>
<p align="center">
  <img alt="HTML" src="https://img.shields.io/badge/HTML-static-E34F26?style=for-the-badge&logo=html5&logoColor=white">
  <img alt="CSS" src="https://img.shields.io/badge/CSS-theme-1572B6?style=for-the-badge&logo=css3&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-scripts-F7DF1E?style=for-the-badge&logo=javascript&logoColor=black">
  <img alt="16 events" src="https://img.shields.io/badge/events-16-6D28D9?style=for-the-badge">
  <img alt="no build step" src="https://img.shields.io/badge/build-none-64748B?style=for-the-badge">
</p>

A static HTML/CSS/JavaScript site for Techfest. It contains the home page, event listings, event detail and day schedule pages, sponsors, gallery, feed, about, privacy, and terms pages. There is no package manifest or build step in the repository.

[Repository](https://github.com/Lebyy/techfest-web)

## 🗺️ Site flow

<p align="center">
  <img src="assets/flow.svg" alt="Flow: the home page leads to the events listing, event details and day pages, then to gallery, feed, about, privacy, and terms pages." width="100%">
</p>

## 📁 Pages

- `index.html` — home page with event highlights and sponsor logos.
- `events/index.html` — listing page; the events page reports 16 events.
- `events/<slug>/index.html` — individual event pages, including day schedule pages such as `events/day-1.html`.
- `gallery/`, `feed/`, `about-us/`, `sponsors.html`, `privacy-policy/`, and `terms-conditions/` — supporting pages.
- `themes/Techfest/static/assets/` — theme CSS and JavaScript.
- `uploads/` — image and media files.

## ▶️ Serve locally

Serve the repository root as static files:

```sh
python3 -m http.server 8000
```

Then open `http://localhost:8000`. No package installation or build command is required.

## 📝 License

No license file is present in this repository.
