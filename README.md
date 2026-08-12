# Magna Pastries — Website Concept

A sales-demo website built for Magna Pastries (Bole, Addis Ababa). Next.js 16 (App Router) + TypeScript + Tailwind CSS v4 + Framer Motion.

## Run it

```bash
npm install
npm run dev
```

Open http://localhost:3000

For a production build:
```bash
npm run build
npm run start
```

## Deploy

Push to a GitHub repo and import it in Vercel — no config needed.

## What still needs real business info

Everything below lives in **`lib/config.ts`** — one file, edit and redeploy:

- **Phone number** — two public directories disagreed during research; confirm the real one with the owner before publishing.
- **Exact address** — not verified.
- **Opening hours** — public listings disagreed; confirm before publishing.
- **Google Maps link, Instagram, Telegram, WhatsApp** — all empty, add once confirmed.
- **Google rating / review count** — the 4.7 / 300+ shown is a placeholder found during research; re-pull the live figure before launch.

Product names, descriptions and prices in **`data/products.ts`** are structurally representative demo content, not Magna's real menu — swap them once the owner shares one.

## Real photography

Every product/gallery image is currently a deliberate gradient placeholder (see `components/Plate.tsx`), each labeled in small caps in the corner so it's obvious in the demo. To swap in a real photo, replace the `<Plate ... />` call with a standard Next.js `<Image src="..." alt="..." fill className="object-cover" />` — the surrounding layout (aspect ratio, rounding, hover zoom) doesn't need to change.

## What's real vs. demo-only

- The custom cake request form validates and shows a success state, but doesn't send anywhere yet — wire it to email, WhatsApp Business API, or a lightweight backend before launch.
- No testimonials, awards, founding story, or customer counts were invented anywhere — those sections are marked as placeholders waiting on the owner.
