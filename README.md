<!-- cinematic-vfx-2026:begin -->
<p align="center"><img src="./readme-vfx/cinematic-2026.svg" width="100%" alt="Project-specific animated artwork" /></p>

<div align="center">

### A portfolio that looks back

[**Open the interactive experience**](https://divyabharathi2006.github.io/Prof-16-folie/)

Move your pointer, switch between photo and doll, and explore the selected work.

</div>

<!-- cinematic-vfx-2026:end -->

# Divyabharathi V · Interactive portfolio

[**Open the live portfolio ↗**](https://divyabharathi2006.github.io/Prof-16-folie/) · [Source](index.html) · [Deployment history](https://github.com/divyabharathi2006/Prof-16-folie/actions/workflows/static.yml)

![GitHub Pages](https://github.com/divyabharathi2006/Prof-16-folie/actions/workflows/static.yml/badge.svg?branch=main)

Move your pointer from one side of the portrait to the other and watch the eyes follow. Select **Show doll** to see the same gesture turn an illustrated character’s head and guide both hands toward the pointer.

This portfolio brings together my work in Python, network security and web development. The entire site runs in the browser from a single HTML file.

## Try the interactions

| Feature | How to use it |
| --- | --- |
| Photo | Move the mouse or touch the screen. The portrait in the contact section responds too. |
| Doll | Select **Show doll**, then move toward a corner to see the arms reach. Select **Show photo** to switch back. |
| Selected work | Swipe horizontally or use the arrow buttons. Each card opens a GitHub repository. |
| Reduced motion | Enable reduced motion in your device settings to keep the gaze still and reduce scrolling effects. |

The portraits respond to pointer coordinates. They require no camera access or face detection.

## Selected work

| Project | Focus |
| --- | --- |
| [CyberSentinel X](https://github.com/divyabharathi2006/CyberSentinel-AI-SOC) | Collect security events and review alerts with Python and FastAPI. |
| [ThreatScope](https://github.com/divyabharathi2006/ThreatScope-Security-Operations-Lab) | Investigate suspicious domains and URLs in a browser-based lab. |
| [Cloud Rdx](https://github.com/divyabharathi2006/Cloud-Storage-System) | Manage files and user access on a self-hosted Flask server. |
| [Cryptzero](https://github.com/divyabharathi2006/Cryptzero) | Inspect files for signs of encryption. |
| [TravelerGuard AI](https://github.com/divyabharathi2006/Traveler-Guard) | Provide mobile access to travel safety and emergency assistance. |
| [College Attendance](https://github.com/divyabharathi2006/College-Sysytem) | Track attendance and anticipate shortfalls. |

## Run locally

Open `index.html` directly in a modern browser, or serve a local copy with Python 3.

```bash
git clone https://github.com/divyabharathi2006/Prof-16-folie.git
cd Prof-16-folie
python -m http.server 8000 --bind 127.0.0.1
```

Visit [localhost:8000](http://127.0.0.1:8000/). Press **Ctrl+C** to stop the server. No build step or package installation is required. Caveat and DM Sans load from Google Fonts when available.

## How the portraits work

- **Photo** — Canvas redraws two small regions of the embedded WebP portrait. The displacement fades near the eyelids, leaving the rest of the photo still.
- **Doll** — Inline SVG groups control the head, pupils and hands. The arm calculation uses the shoulder and wrist positions to place each elbow.
- **Motion** — Pointer events supply the target. `requestAnimationFrame` eases the portraits toward it and stops scheduling frames once they settle.

## Edit and publish

All page content, styles and scripts live in [index.html](index.html). Search for `const rail` to edit the project list or `id="contact"` to update the contact links. If you replace the photo, recalibrate the eye regions in `const patches` and the gaze center in `update()`. The current coordinates match a 1536 × 1536 portrait.

Every push to `main` triggers the [Pages workflow](.github/workflows/static.yml). The first job packages the site. Once it finishes, the second job publishes the package to GitHub Pages.

---

**Divyabharathi V** · [GitHub](https://github.com/divyabharathi2006) · [LinkedIn](https://www.linkedin.com/in/divyabharathi1604/) · [Email](mailto:d30008740@gmail.com)  
Managed by **RDx (dine.rdx)**
