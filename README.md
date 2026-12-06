# Cofondateur Maghreb (`algeria-co-founder-`)

**Cofondateur Maghreb** is a web application built to connect startup founders and co-founders across Algeria and the Maghreb region.

## Overview

This repository hosts the compiled production bundle (`dist/`) for the **Cofondateur Maghreb** single-page application (Vite + modern JavaScript/CSS bundle using `Plus Jakarta Sans` typography).

## Project Structure

```text
algeria-co-founder-/
├── dist/
│   ├── index.html               # Application entry point ("Cofondateur Maghreb")
│   └── assets/
│       ├── index-*.js           # Compiled application bundle
│       └── index-*.css          # Compiled stylesheet
└── README.md
```

## Previewing Locally

Because this repository contains the pre-built static output in `dist/`, you can serve it directly with any static file server:

```bash
git clone https://github.com/one-DHia/algeria-co-founder-.git
cd algeria-co-founder-
npx serve dist
```

Or deploy the `dist/` directory directly to **Netlify**, **Vercel**, or **GitHub Pages**.
