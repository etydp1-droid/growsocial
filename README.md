# GrowSocial landing page

Next.js (App Router), TypeScript, Tailwind CSS.

## Preview

Needs Node.js 20.9 or newer (https://nodejs.org).

    npm install
    npm run dev

Open http://localhost:3000. Stop with Ctrl+C.

## Test

    npm run typecheck
    npm run build
    npm start

## Edit

- Text, features and prices: `lib/content.ts` (hero text is in `components/Hero.tsx`)
- Sections: `components/`
- `/login` and `/signup` are placeholders with no authentication.
