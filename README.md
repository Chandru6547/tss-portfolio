# TechSign Solutions Website (`tss-website`)

Marketing website for **TechSign Solutions**, a platform that brings skill assessment, hands-on cloud labs, communication training and placement workflows together. It is a single-page React app built with Create React App, plus an "Invite us for CRT training" page for colleges.

## Tech Stack

- React 19 / React DOM 19
- Create React App (`react-scripts` 5.0.1)
- `lucide-react` (icons), `web-vitals`
- Plain CSS (one stylesheet per component)
- Jest + React Testing Library (`@testing-library/*`)

## Features / Pages

**Home (`/`)** – sections rendered in order by `src/App.jsx`:

| Section | Component | Anchor |
|---|---|---|
| Navbar (links, Sign in dropdown, mobile menu, CRT CTA) | `Navbar` | – |
| Hero (headline, feature highlights, CTAs) | `Hero` | – |
| Clients | `Clients` | – |
| Features (tabbed: Assessments, Cloud Workspaces, Placement) | `Features` | `#features` |
| Developer experience | `DevExperience` | `#product` |
| Testimonials | `Testimonials` | `#testimonials` |
| Footer / contact | `Footer` | `#contact` |

**Invite training (`/invite-training`)** – `InviteTraining` form for colleges. On submit it builds a `mailto:` link (no backend) that opens the user's email client with the details pre-filled.

Routing is minimal: `App.jsx` checks `window.location.pathname` (no router library). For `/invite-training` to work when deployed, the host must serve `index.html` for that path (SPA fallback).

## Folder Structure

```
├── public/                 Static files (index.html, manifest.json, robots.txt, icons, tss-logo.png)
├── src/
│   ├── assests/            Images (logo, hero/illustration PNGs) – note the spelling of the folder
│   ├── components/         One .jsx + .css pair per section
│   ├── App.jsx             Page composition and path check
│   ├── App.test.js         Tests (homepage heading, mobile menu toggle)
│   ├── index.js / index.css  Entry point and global styles
│   ├── reportWebVitals.js, setupTests.js
│   └── App.css
└── package.json
```

## Prerequisites

- Node.js and npm (a version supported by `react-scripts` 5 / React 19, e.g. a current LTS)

## Setup

```bash
npm install
npm start
```

The dev server runs at <http://localhost:3000>.

## Available Scripts

| Command | Description |
|---|---|
| `npm start` | Start the dev server with hot reload |
| `npm test` | Run tests in watch mode (`npm test -- --watchAll=false` for a single run) |
| `npm run build` | Create an optimized production build in `build/` |
| `npm run eject` | Eject from CRA (irreversible) |

## Configuration

- No environment variables or `.env` files are used.
- Browser targets are set in `browserslist` in `package.json`; ESLint uses `react-app` and `react-app/jest`.
- Page title, description and theme color (`#0f2942`) are in `public/index.html`; PWA metadata is in `public/manifest.json`.

## Build and Deployment

```bash
npm run build
```

Deploy the contents of `build/` to any static host (Netlify, Vercel, GitHub Pages, S3, Nginx, etc.). Configure the host to fall back to `index.html` so `/invite-training` resolves. The app assumes it is served from the domain root (links such as `/` and `/invite-training` are absolute).

## Customization Notes

- **Copy and data**: content is defined in constants within each component, e.g. `TABS` in `Features.jsx`, `FEATURE_MODULES` in `Hero.jsx`, `CLIENTS` in `Clients.jsx`, `DEV_PILLARS` in `DevExperience.jsx`, `TESTIMONIALS` in `Testimonials.jsx`.
- **Nav links**: `navLinks` in `Navbar.jsx`. Sign in dropdown items and CTA links currently point to placeholder anchors (`#student-login`, `#institution-login`, `#admin-login`, `#request-demo`, `#interactive-tour`) that have no matching sections yet.
- **Contact emails**: `CONTACT_EMAIL` in `InviteTraining.jsx` (`campusconnect@teamtechsign.in`) and the `mailto:` address in `Footer.jsx`.
- **Styling**: edit the `.css` file next to each component; global styles are in `src/index.css`.
- **Branding/images**: replace files in `src/assests/` and `public/`.
- **New pages**: since there is no router, add a path check in `App.jsx` (and in `Navbar.jsx` for anchor links) or introduce a router.
