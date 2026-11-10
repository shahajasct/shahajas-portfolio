# Shahajas CT — Angular Portfolio

A responsive, minimalist portfolio built with Angular 16 and SCSS.

## Requirements
- Node.js 18
- npm 9 or 10

## Run locally
```bash
npm install
npm start
```
Open http://localhost:4200

## Production build
```bash
npm run build
```
The production output is generated in `dist/shahajas-portfolio`.

## Before publishing
1. Add your real GitHub and LinkedIn profile URLs in `src/app/app.component.html` (the profiles row in the contact section).
2. Review your phone number, location, experience dates and project descriptions.
3. Add a downloadable CV link if you want one (place the PDF in `src/assets` and link it from the hero section).
4. Replace any project details that should not be public.

## Deploy to Vercel
- Push this project to GitHub.
- Import the repository in Vercel.
- Framework preset: Angular (or Other).
- Build command: `npm run build`
- Output directory: `dist/shahajas-portfolio`
- Install command: `npm install`

For a static Angular SPA, add a `vercel.json` rewrite so direct navigation falls back to `index.html` if you later add routes.
