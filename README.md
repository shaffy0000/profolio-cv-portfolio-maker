# ProFolio — Profession-Based CV & Portfolio Website Maker

**Make a CV, a personal website, visiting cards and an email signature that fit your profession. Pick your field, pick a design, publish.**

> 🔒 **Source code is private.** This repository is a showcase of the project.

![ProFolio landing page](screenshots/01-landing.jpg)

---

## Overview

Most CV builders give a doctor, a lawyer and a software developer the same form. **ProFolio** starts from the profession instead. A doctor gets registration and licensure, postgraduate training, clinic locations and timings. A psychologist gets therapeutic approaches, supervised hours and a "what to expect" section. A developer gets a grouped tech stack, repositories and case studies.

The person fills **one profession-specific form**. From that data ProFolio renders both a **CV** and a **personal website**, each with its own section order and visibility. It ships with **56 professions in 13 profession groups** and **92 templates**, and every template is designed for its field rather than being a recolour of another. No sign-up is needed, and all data stays in the browser.

A [Voxley Media](https://voxleymedia.com) product.

## Key features

- **Profession-aware content model.** Each profession group (Healthcare, Mental Health, Education, Academia & Research, Software & Data, IT/Networks & Security, Engineering & Architecture, Design & Creative, Media, Legal, Business & Finance, Hospitality, Students) defines its own fields, section order, labels, call-to-action and sample content. The groups are based on written per-profession research.
- **92 website and CV templates.** Each template is isolated in its own iframe and styled only through CSS variables, so any of them can be recoloured and re-typeset live in the **Design** tab (fonts, palettes, theme tokens).
- **Visual editor.** Click any text on the template to edit it in place, or use the form. Switch between Website and CV, and preview at desktop, tablet and mobile sizes.
- **Exports**
  - Website → static `.zip` (with sitemap, `robots.txt` and a share image), a single HTML file, or guided **Netlify Drop** publishing.
  - CV → text-based, **ATS-readable PDF**, an ATS-friendly Word `.doc`, or HTML.
- **Free tools tab:** WhatsApp appointment form, SEO helper, fit-to-1–2-pages, job-ad match, cover letter, QR codes and desk signs, printable **visiting cards** (8 per A4 with cut marks), **email signature** for Gmail/Outlook, saved versions and JSON backup.
- **Optional AI writing help** (any OpenAI-compatible API, called only from the server):
  - "Quick start with AI": an interview built for each profession, answered in English, Urdu or Roman Urdu, fills the profession's own sections.
  - Write or improve the summary and achievement points, write a cover letter, and rewrite the summary for a job ad.
  - An **About section in Urdu** rendered in Nastaliq, right-to-left.
  - **Import an existing CV** (PDF, DOCX or TXT, read in the browser) and **voice input** (browser dictation or a recorded voice note).
  - Every suggestion is previewed and used only after "Use this". The server enforces hourly and daily limits and a per-browser limit, and the API key never reaches the browser.
- **Privacy first.** Everything is stored in `localStorage`. There are no accounts and no database.
- **Quality tooling.** Scripts render-test every template against every profession, audit every template in headless Chrome (1280/820/390 px and A4) for overflow, overlap, contrast, tiny text and CV length, check app responsiveness from 360 to 1440 px, and run a "crash test" that clicks every button and tries every upload.

## Tech stack

![React](https://img.shields.io/badge/React_19-20232A?logo=react&logoColor=61DAFB)
![Vite](https://img.shields.io/badge/Vite_8-646CFF?logo=vite&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS_4-06B6D4?logo=tailwindcss&logoColor=white)
![React Router](https://img.shields.io/badge/React_Router_7-CA4245?logo=reactrouter&logoColor=white)
![PDF.js](https://img.shields.io/badge/PDF.js-EC1C24?logo=adobeacrobatreader&logoColor=white)
![Netlify](https://img.shields.io/badge/Netlify_Drop-00C7B7?logo=netlify&logoColor=white)
![Vercel](https://img.shields.io/badge/Vercel-000000?logo=vercel&logoColor=white)

- **App:** React 19, Vite 8, Tailwind CSS v4, React Router 7
- **Rendering:** iframe-isolated templates with CSS-variable theming, static HTML rendering for export and print
- **Files:** pdf.js and Mammoth for CV import (PDF/DOCX), JSZip + FileSaver for client-side ZIP/HTML/DOC exports, qrcode-generator for QR codes
- **AI (optional):** server-side endpoint (Vite middleware locally, serverless function in production) against any OpenAI-compatible model
- **Tooling:** Oxlint, custom headless-Chrome audit and crash-test scripts

## Screenshots

| | |
|---|---|
| **Pick your profession** | **Templates made for the field** |
| ![Start](screenshots/03-start.png) | ![Templates](screenshots/04-templates.png) |
| **Editor: click-to-edit, Content / Design / Tools** | **Mobile** |
| ![Editor](screenshots/05-editor.png) | ![Mobile](screenshots/06-mobile.png) |

**A few generated designs:** photographer, chef, architect and doctor websites, all rendered from sample data:

![Template gallery](screenshots/07-template-gallery.jpg)

<details>
<summary><b>Full landing page</b></summary>

![Full landing page](screenshots/02-landing-sections.jpg)

</details>

## How it works

```
src/
  core/
    sections.js        section catalog: content blocks, form fields, entry mappers
    professions/*.js   one file per profession group (fields, order, labels, CTA, sample data)
    templates.js       template registry, auto-discovers templates/{site,cv}/**
    theme.js           fonts, palettes, theme tokens -> CSS variables
    render.jsx         base CSS, static HTML for export/print, ATS plain-text CV
  templates/
    site/<group>/*.jsx website templates
    cv/<group>/*.jsx   CV templates
  app/                 editor UI: store, pages, panels, exporters, tools/, ai/
server/
  ai.js                fixed AI tasks and prompts, rate limits (server only)
```

1. **Profession → view model.** The chosen profession defines which sections exist and in what order. `buildView` turns the user's data into a template-ready view.
2. **One dataset, two outputs.** The same data renders the website and the CV, each with its own visibility rules.
3. **Templates are plug-ins.** Dropping a new `.jsx` into `templates/` registers it automatically. The check scripts then verify it against every profession.

## Status

✅ **Working product.** The core editor, all professions and templates, exports and the tools are in place. AI features switch on when a server-side API key is configured.

---

<sub>Screenshots were taken from a local production build. Names and photos in the previews are sample content.</sub>
