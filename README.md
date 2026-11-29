# Personal Website (Next.js)

This project is now migrated to **Next.js (App Router)** so you can deploy cleanly to GitHub + Vercel.

## Stack

- Next.js 16
- React 19
- Vercel Analytics
- CSS variables + global stylesheet
- Data-driven content model with nested items

## Requirements

- Node.js `20.9.0` or newer

## Run locally

```bash
npm install
npm run dev
```

After adding new dependencies like Vercel Analytics, run `npm install` again.

Open:

- `http://localhost:3000`

Build and run production locally:

```bash
npm run build
npm run start
```

## Content editing

Edit your website content in:

- `src/site-data.js`

Any item can contain nested `children` recursively.

For `profile.actions`, you can optionally set a custom icon:

```js
{ label: "GitHub", url: "https://github.com/NIC619", icon: "/icons/github.svg" }
```

If `icon` is omitted, the site auto-loads the favicon from the link domain. `mailto:` uses `/icons/email.svg`.

## Branding and social assets

- Favicon and app icons are defined in:
  - `app/icon.svg`
  - `app/favicon.svg`
  - `app/apple-icon.js`
- Open Graph image is generated in:
  - `app/opengraph-image.js`
- SEO/social metadata is configured in:
  - `app/layout.js`

## Project structure

- `app/layout.js`: app layout + metadata
- `app/page.js`: page UI + recursive rendering
- `app/opengraph-image.js`: social preview image
- `app/apple-icon.js`: Apple touch icon
- `app/globals.css`: design tokens + all styles
- `src/site-data.js`: editable profile/sections data
- `public/pfp.png`: profile image asset

## Deploy to GitHub + Vercel

1. Push this repo to GitHub.
2. In Vercel, click **Add New Project** and import the GitHub repo.
3. Framework preset should auto-detect as **Next.js**.
4. Click **Deploy**.

For future updates, push to your default branch and Vercel will auto-redeploy.
