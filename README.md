<div align="center">

<img src="assets/logo-256.png" width="120" alt="PolyAVP logo">

# PolyAVP Website

**Many skills. One partner.**

Technical and marketing services from one team, under one roof.

[Live site](https://www.polyavp.com) · [Instagram](https://www.instagram.com/polyavp/) · [LinkedIn](https://www.linkedin.com/company/polyavp/) · [Email](mailto:contact.polyavp@gmail.com)

![HTML5](https://img.shields.io/badge/HTML5-0B2A42?logo=html5&logoColor=white)
![CSS3](https://img.shields.io/badge/CSS3-0B2A42?logo=css&logoColor=white)
![JavaScript](https://img.shields.io/badge/JavaScript-0B2A42?logo=javascript&logoColor=white)
![No build step](https://img.shields.io/badge/build_step-none-19D3C5)

</div>

![PolyAVP home page](docs/preview-hero.png)

## About

The single-page website for PolyAVP. It is plain HTML, CSS and JavaScript in one file, with no framework and nothing to install.

| Section | What it shows |
|---|---|
| **01 Introduction** | Why PolyAVP is different, and what the name means |
| **02 Services** | Technical and Marketing cards that expand for detail |
| **03 Work & Reviews** | Client projects with a review and a result, filtered by Technical or Marketing |
| **04 Everything under one roof** | All 13 services as rooms in an interactive house, followed by the contact button |

| Work & Reviews | Everything under one roof |
|---|---|
| ![Client review card](docs/preview-reviews.png) | ![Interactive house of services](docs/preview-roof.png) |

## Run it locally

Open `index.html` in a browser, or serve the folder:

```bash
python -m http.server 8080
```

Then visit <http://localhost:8080>.

> **Page looks still?** The site turns its animations off when the device is set to reduce motion. On Windows, check **Settings > Accessibility > Visual effects > Animation effects**.

## Project structure

```text
index.html     The whole site: markup, styles and script
assets/        Logo and icons
docs/          Screenshots used in this README
```

## Update the content

All content is in `index.html`.

| To change | Look for |
|---|---|
| Client projects and reviews | `var CASES` |
| Service cards | `var COPY` |
| Rooms in the house | `<section id="flow">` |
| Colours | `:root` at the top of the styles |

Each client in `CASES` looks like this:

```js
{ tag: 'Technical',              // 'Technical', 'Marketing' or 'Technical + Marketing'
  client: 'Client name', ini: 'C',
  quote: 'What the client said.',
  who: 'Reviewer or company name', role: 'Position or type of business',
  title: 'Project title',
  desc: 'What we built or ran.',
  result: '3&times; faster', resultNote: 'One line explaining the result.',
  rating: 4.5,                   // optional, only if the client gave one
  svcs: ['Web Development'],
  url: 'https://example.com/', urlText: 'example.com' }   // optional
```

Publish only reviews, ratings and results that the client has given or approved.

## Branches and publishing

| Branch | Purpose |
|---|---|
| `main` | Production |
| `dev_prakash` | Development |
| `dev_aaditya` | Development |

1. Work on a development branch and check the page on a desktop and a phone.
2. Merge into `main` once it is ready. Never force-push `main`.
3. Open [polyavp.com](https://www.polyavp.com) and confirm the change is live. The site is hosted on AWS, separately from GitHub.

---

<div align="center">

© 2026 PolyAVP · India

</div>
