# Raman Sharma — Personal Portfolio / Resume Site

A one-page, interactive portfolio for **Raman Sharma**, Engineering Manager · Delivery Manager · Technical Architect (Data, Cloud & AI), with 9+ years of experience.

Template #100 of the website-template series: *Personal portfolio / resume site*.

## Features

- **Recruiter quick card**: 3D-tilt card with experience, team size, location and one-click copy for phone, email and website.
- **Animated data-network background**, client marquee and a scroll-progress bar.
- **Interactive medallion architecture** (Sources → Bronze → Silver → Gold). Click a layer to see how it works.
- **Call, WhatsApp and email** buttons, plus a floating WhatsApp button.
- **3 themes**: Midnight (dark), Clean (light) and Sunset (warm). Visitors switch them from the navbar, and their choice is remembered.
- **Typing hero** that cycles through the roles.
- **Animated stat counters** that start when scrolled into view.
- **Skills explorer** with tabs: Leadership, Architecture, Cloud & Data, Delivery, Analytics.
- **Career timeline**: click a role to expand or collapse it. Durations are calculated automatically.
- **Project cards** you can filter (All, Data, Governance, AI, Cloud).
- **Download resume (PDF)**: opens a print-ready version of the page. Choose *Save as PDF*.
- **Contact form** that opens the visitor's email app with the message filled in.
- Reveal-on-scroll animations, active nav highlighting, back-to-top button.
- Fully responsive, with a mobile menu.
- Respects the visitor's *reduced motion* setting.
- Single file: no build step and no dependencies besides Google Fonts.

## Run locally

Open `index.html` in a browser.

## Deploy free on GitHub Pages

1. Push this folder to a GitHub repository, for example `raman-portfolio`.
2. In the repo, go to **Settings → Pages → Build and deployment**.
3. Set **Source** to *Deploy from a branch*, choose `main` and `/ (root)`, then click **Save**.
4. After about a minute, the site is live at `https://<username>.github.io/raman-portfolio/`.

To use a custom domain, such as a subdomain of ramancodinghub.com, add it under **Settings → Pages → Custom domain**.

## Reuse as a template

All the content lives in the `CONTENT` block at the top of the `<script>`: `ROLES`, `SKILLS`, `EXPERIENCE` and `PROJECTS`. The About, Education and Contact text is plain HTML.

To change a colour scheme, edit the CSS variables under `/* THEMES */`.

See `PROMPT.md` for the prompt that builds this site for anyone.
