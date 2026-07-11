# Culinerd — Animated Website Redesign

A fully animated, modern homepage redesign for [culinerd.co](https://culinerd.co),
built as a single self-contained `index.html` (no build step, no dependencies).

## Design source

The visual design and motion spec live in Figma:
[Culinerd.co Redesign — Animated Homepage](https://www.figma.com/design/ygAVanDR4K8rBPWGrPloKu)

## What's animated

- **Announcement bar** — infinite marquee (28s linear loop, pauses on hover)
- **Nav** — sticky with backdrop blur, shrinks past 40px of scroll, orange
  underline slide-in on link hover
- **Hero headline** — per-word staggered clip reveal (90ms stagger), animated
  highlight sweep on "scientist"
- **Hero visual** — floating product card (6s loop), orbit-floating spec chips,
  mouse-move parallax with 3D tilt
- **CTAs** — magnetic hover, arrow slide, shadow lift
- **Sections** — IntersectionObserver fade-and-rise reveals, staggered 120ms per card
- **Product cards** — image zoom on hover, pulsing badges, add-to-cart morph
  with live cart counter
- **Stats strip** — numbers count up from 0 when scrolled into view (1.2s ease-out)
- **Accessibility** — `prefers-reduced-motion` disables all transforms and
  animations; only `transform`/`opacity` are animated for 60fps

## Data

Products, prices, images, and collection links are the real Culinerd Shopify
catalog (Shopify CDN images, live `culinerd.co` product/collection URLs),
including the six products added as part of this redesign: folding instant-read
thermometer, glass cold brew maker, gooseneck pour-over kettle, 5-blade herb
scissors, silicone baking mat set, and magnetic measuring spoon set.

## Run it

Open `index.html` in a browser, or serve the folder:

```bash
npx http-server culinerd-website
```
