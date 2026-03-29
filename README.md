# personal-website

Personal landing page for [arclenz.dev](https://arclenz.dev).

![Astro](https://img.shields.io/badge/Astro-6.1-BC52EE?style=flat-square&logo=astro&logoColor=white)
![Tailwind CSS](https://img.shields.io/badge/Tailwind_CSS-4.2-06B6D4?style=flat-square&logo=tailwindcss&logoColor=white)
![TypeScript](https://img.shields.io/badge/TypeScript-3178C6?style=flat-square&logo=typescript&logoColor=white)

## Setup

```bash
npm install
```

## Development

```bash
npm run dev
```

Starts a local dev server at `http://localhost:4321`.

## Build

```bash
npm run build
```

Generates a static site in `dist/`.

## Preview

```bash
npm run preview
```

Serves the built site locally for a final check before deployment.

## Structure

```
src/
├── components/    # Page sections (Hero, About, Principles, Stack, Contact, Footer)
├── layouts/       # Base HTML layout
├── pages/         # Routes (index.astro)
└── styles/        # Global CSS + Tailwind theme
public/
├── avatar.png     # Profile image
└── favicon.svg    # Favicon
```
