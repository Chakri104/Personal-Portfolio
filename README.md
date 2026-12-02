# Chakradhar S | Interactive 3D Portfolio

An interactive portfolio for a data engineer, built around a live 3D data pipeline. Raw events flow through each stop of my career (Flipkart, PayPal, my MSc at Northampton, Deloitte) and end at a dashboard of decisions. Drag to rotate the scene and click a station to highlight it.

**Live site:** https://chakri104.github.io/Personal-Portfolio/

![Portfolio preview](assets/preview.png)

## Features

- **3D career pipeline** built with Three.js. Each station's height reflects time in the role, and particles stream along the pipeline in real time.
- **Linked timeline**: the station buttons, the 3D scene and the experience section stay in sync.
- **Results band** with headline figures from production work.
- **3D tilt skill cards** grouped across the data stack.
- **Light and dark themes** that follow the system setting.
- **Responsive** from 360px phones to wide desktops, and respects `prefers-reduced-motion`.
- **No build step**: a single `index.html` with Three.js loaded from a CDN.

## Tech

HTML, CSS, JavaScript and [Three.js r128](https://threejs.org/). Fonts are Sofia Sans Condensed and Instrument Sans from Google Fonts.

## Run locally

```bash
git clone https://github.com/Chakri104/Personal-Portfolio.git
cd Personal-Portfolio
open index.html          # or: python3 -m http.server 8000
```

## Structure

```
index.html          the whole site: markup, styles and the 3D scene
assets/preview.png  screenshot used in this README
```

## Contact

- LinkedIn: [linkedin.com/in/sunkarachakradhar](https://linkedin.com/in/sunkarachakradhar)
- Email: chakradhars2002@gmail.com
