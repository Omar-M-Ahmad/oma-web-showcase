# OMA Web Showcase

**Eight worlds. One craft.** A free collection of eight independent, multi-page website concepts by OMA.

## The collection

| Project | Route | Language | Identity |
|---|---|---|---|
| ATELIER | /projects/ecommerce/ | English | Editorial luxury commerce |
| NORTHSTAR | /projects/saas-dashboard/ | English | SaaS analytics workspace |
| FORME ESTATES | /projects/real-estate/ | Arabic · RTL | Architectural real estate |
| OFFSCRIPT® | /projects/creative-agency/ | English | Independent creative studio |
| SŌL & SALT | /projects/restaurant/ | Arabic · RTL | Restaurant and hospitality |
| MONO | /projects/fintech/ | English | Personal finance concept |
| WELLSPRING | /projects/healthcare/ | Arabic · RTL | Healthcare and wellbeing |
| ELSEWHERE | /projects/travel/ | English | Slow travel editorial |

## Page structure

Every project includes four connected pages:
- `index.html` — homepage / primary experience
- `about.html` — brand story and point of view
- `services.html` — products, services, or capabilities
- `contact.html` — contact form interface

That is **32 designed pages across eight distinct identities**. The Arabic projects use RTL document direction and Arabic typography.

## Stack

Semantic HTML5, custom CSS per project, vanilla JavaScript, Tailwind CSS v4 compiled at build time, and Vercel static hosting.

## Local development

1. Install dependencies: `npm install`
2. Build Tailwind: `npm run build`
3. Serve the repository root using a local HTTP server.

Do not open pages directly through `file://`; use a local server so root-relative assets and navigation resolve correctly.

## Interactions and scope

This repository is intentionally a **front-end UI showcase**, not a production business platform:
- Contact forms display a local demo confirmation. They do not send or store submissions.
- Product, booking, waitlist, and inquiry flows are visual demonstrations.
- NORTHSTAR includes a client-side CSV export using illustrative sample metrics.
- Each project offers a downloadable front-end template ZIP.
- MONO is not a bank or financial service. WELLSPRING is not a medical service; never submit real health information.

## Assets and licensing

Photography is loaded from Unsplash and requires an internet connection. Review each image's license and source terms before commercial reuse. Google Fonts are loaded remotely.

## Deployment

Import this repository into Vercel. The included `vercel.json` builds Tailwind CSS and serves the repository root. Production branch: `main`.

Designed and built by **OMA**.
