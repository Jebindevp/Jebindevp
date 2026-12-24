# Jebindevp — Futuristic 3D GitHub Developer Dashboard

A responsive, purple-neon developer dashboard for **Jebin Joseph (@Jebindevp)**.

## Features
- Perspective 3D tilt on the hero panel (desktop pointer devices)
- Animated orbital neural-network-inspired centerpiece
- Ambient canvas particles and neon glow
- Glassmorphism panels and responsive Bootstrap layout
- Live public GitHub profile, repositories, stars and recent public events via GitHub REST API
- Repository stars chart using Chart.js
- Featured projects and contact links
- Reduced-motion accessibility support

## Run locally
No build step is required.

1. Extract the project ZIP.
2. Open `index.html` in a browser, or run a local server:
   ```bash
   python -m http.server 8000
   ```
3. Visit `http://localhost:8000`.

Internet access is required for jQuery, Bootstrap 5, Chart.js and GitHub API data.

## Personal details used
- Name: Jebin Joseph
- GitHub: https://github.com/Jebindevp
- Role: Full-Stack Django Developer | Web Designer | Coding Teacher
- Company: Clovion Tech
- Location: Kanyakumari
- Email: kmt4543@gmail.com

## Live GitHub data
The page reads the public profile, repositories and public events for `Jebindevp`.
GitHub's unauthenticated API has rate limits. If the limit is reached or the network is unavailable, the page displays a fallback message. Do not put a personal access token in public frontend JavaScript.

## Data accuracy
The supplied profile snapshot says 182 contributions in the last year. That value is labelled as a supplied snapshot. GitHub REST public endpoints used here do not provide the complete contribution calendar, so it is not presented as a live-updating count.
The circular learning/building indicators and technology bars are decorative illustrations, not measured performance data.

## Customize
Edit the `USERNAME` constant and profile/project/contact content in `index.html` if the account or details change.
Replace the WhatsApp and LinkedIn placeholder destinations with your actual profile URLs before publishing.
