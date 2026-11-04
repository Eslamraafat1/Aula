<div align="center">

# Aula

### One-page site for a creative digital agency, with GSAP motion and a dark / light mode

A Bootstrap 5 agency landing page with an outlined-type hero, a services slider, a filterable portfolio grid, scrolling ticker bands, FAQs, testimonials and a team section.

[![HTML5](https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white)](https://developer.mozilla.org/docs/Web/HTML)
[![CSS3](https://img.shields.io/badge/CSS3-1572B6?logo=css3&logoColor=white)](https://developer.mozilla.org/docs/Web/CSS)
[![JavaScript](https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=black)](https://developer.mozilla.org/docs/Web/JavaScript)
[![Bootstrap](https://img.shields.io/badge/Bootstrap-5-7952B3?logo=bootstrap&logoColor=white)](https://getbootstrap.com)
[![GSAP](https://img.shields.io/badge/GSAP-3.12.0-88CE02?logo=greensock&logoColor=black)](https://gsap.com)
[![jQuery](https://img.shields.io/badge/jQuery-3.7.0-0769AD?logo=jquery&logoColor=white)](https://jquery.com)
[![Swiper](https://img.shields.io/badge/Swiper-6332F6?logo=swiper&logoColor=white)](https://swiperjs.com)
<br>
[![Live on Netlify](https://img.shields.io/badge/Live_on-Netlify-00C7B7?logo=netlify&logoColor=white)](https://magical-frangipane-890c3f.netlify.app/)

**[Live demo](https://magical-frangipane-890c3f.netlify.app/)** ·
**[Portfolio](https://new-portfolio-ashy-xi.vercel.app/)** ·
**[LinkedIn](https://www.linkedin.com/in/eslamraafat-dev/)** ·
**[Email](mailto:eslamraafat736@gmail.com)**

<br>

<img src="docs/screenshots/desktop.jpg" alt="Aula hero on desktop: outlined Creative Innovative Best Solutions headline on a blue background with a Get a quote button" width="100%">

</div>

<table>
  <tr>
    <td width="33%"><img src="docs/screenshots/mobile.jpg" alt="Aula hero on an iPhone 13 viewport"></td>
    <td width="67%" valign="top"><img src="docs/screenshots/desktop-portfolio.jpg" alt="Recent Work section with portfolio filter buttons"></td>
  </tr>
  <tr>
    <td align="center"><sub>Mobile (iPhone 13)</sub></td>
    <td align="center"><sub>Recent Work with portfolio filters</sub></td>
  </tr>
</table>

---

## Overview

Aula is a one-page website for a small creative / digital agency team. The team section lists **Eslam Raafat (Front-End Developer)** alongside a back-end developer and a finance manager.

It is **built on a licensed HTML template**, "Neuron – Creative Digital Agency HTML Bootstrap 5 Template" (see the header of `assets/css/style.css`), rebranded as Aula and trimmed to a single home page. This is **not a client website**. Much of the copy is still template content: the phone numbers, FAQ answers (lorem ipsum), testimonials, client logos and the numbers in the stats counters are placeholders, not real figures.

## Features

- **Hero:** outlined and filled display type, a "Get a quote" pill button, opening hours and a video button that opens a YouTube video in a Magnific Popup lightbox.
- **Dark / light mode** toggle in the header (`main.js` switches a `dark-mode` class on `<body>`).
- **Page loader** with animated bars and a **custom cursor follower**.
- **Services slider** (Swiper) with prev / next arrows.
- **Scrolling ticker bands** ("Digital Marketing · UX/UI Design · Social Media").
- **Recent Work:** a portfolio grid with category filters (Brand Identity, UI / UX, Photography, Digital Marketing, Social Media, Business strategy) powered by Isotope.
- **Why Us** counters, a **logo slider**, **FAQs** in a Bootstrap accordion, a **testimonials** slider and a **team** section.
- **Dropdown navigation** and an off-canvas mobile menu.
- **Motion:** GSAP 3.12 with ScrollTrigger and ScrollToPlugin, a rotating circular "Get started" text badge (Lettering.js), smooth scrolling and lazy-loaded images.

## Tech stack

| Layer | Tools |
| --- | --- |
| Markup | HTML5 (single page) |
| Styling | Bootstrap 5, template stylesheet (`style.css`), Animate.css, Uicons |
| Scripting | jQuery 3.7.0, Bootstrap bundle, custom scripts (`main.js`, `swiper-slider-config.js`, `custom.js`) |
| Animation | GSAP 3.12.0 (ScrollTrigger, ScrollToPlugin), Lettering.js |
| Plugins | Swiper, Slick, Isotope, Magnific Popup, Perfect Scrollbar, Smooth Scrollbar, jQuery Lazyload |
| Hosting | Netlify |

## Project structure

```text
.
├── index.html                    # the one-page site
├── assets/
│   ├── css/
│   │   ├── style.css             # main template stylesheet
│   │   ├── vendors/              # Bootstrap, normalize, Uicons
│   │   └── plugins/              # Swiper, Slick, Magnific Popup, Animate.css, Perfect Scrollbar
│   └── js/
│       ├── main.js               # loader, theme toggle, menus, sliders, filters
│       ├── swiper-slider-config.js
│       ├── custom.js
│       ├── vendors/              # jQuery, Bootstrap, GSAP 3.12.0, Swiper, Isotope, etc.
│       └── src/                  # library source files that came with the template
└── docs/screenshots/             # images used in this README
```

> [!NOTE]
> The `assets/imgs/` folder (logo, photos, icons) is not committed to this repository, so a local copy will show missing images. The [live demo](https://magical-frangipane-890c3f.netlify.app/) has the full set.

## Getting started

```bash
git clone https://github.com/Eslamraafat1/Aula.git
cd Aula
npx serve .        # or just open index.html
```

## Deployment

Hosted on **Netlify**: [magical-frangipane-890c3f.netlify.app](https://magical-frangipane-890c3f.netlify.app/).

## Author

**Eslam Raafat**, Front-End Developer (React · Next.js · TypeScript)

- **Portfolio:** [new-portfolio-ashy-xi.vercel.app](https://new-portfolio-ashy-xi.vercel.app/)
- **LinkedIn:** [linkedin.com/in/eslamraafat-dev](https://www.linkedin.com/in/eslamraafat-dev/)
- **GitHub:** [@Eslamraafat1](https://github.com/Eslamraafat1)
- **Email:** [eslamraafat736@gmail.com](mailto:eslamraafat736@gmail.com)
