# Configuration and Setup

This project is a Next.js application using the App Router with Tailwind CSS and FullCalendar.

## Scripts
Defined in `package.json`:

- dev: `next dev --turbopack`
- build: `next build --turbopack`
- start: `next start`

## Dependencies
Key runtime dependencies:
- next: `15.5.2`
- react, react-dom: `19.1.0`
- @fullcalendar/*: `^6.1.19`
- dayjs, react-feather
- Tailwind CSS 4, PostCSS plugin

See `package.json` for the full list.

## Next.js Config
File: `next.config.js`

```js
/** @type {import('next').NextConfig} */
const nextConfig = {
  transpilePackages: ["@fullcalendar/react"],
};

module.exports = nextConfig;
```

This ensures `@fullcalendar/react` is transpiled for compatibility.

## Styling
- Global styles: `src/app/globals.css`
- Tailwind CSS is configured via Tailwind v4/PostCSS setup.

## Running Locally
- Install: `npm install`
- Dev server: `npm run dev`
- Build: `npm run build`
- Start production: `npm run start`

Refer to the repository README for detailed setup steps.