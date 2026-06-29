# Knoetix — Headless Storefront

A custom headless e-commerce storefront built from scratch — no theme, no page builder. Hand-coded front-end wired into Shopify, with a real-time collaborative whiteboard and an animated WebGL background.

**Live brand:** [knoetix.shop](https://knoetix.shop)

## What it does

A single-page storefront with three modes:

- **Storefront** — Custom product gallery with image zoom and thumbnail switching, connected to Shopify via the Buy Button SDK for live products, pricing, and checkout.
- **Real-time whiteboard** — A global collaborative drawing canvas. Multiple users draw together live, with strokes synced across everyone in real time and persisted locally.
- **Animated background** — A WebGL/Three.js animated grid that runs behind the whole experience.

## How it's built

- **Vanilla JS, HTML & CSS** — no framework, full control over every element.
- **Tailwind (CDN)** for styling, with a custom glass/cyber aesthetic.
- **Shopify Buy Button SDK** — headless integration pulling live product data into a fully custom UI.
- **MQTT (Paho)** — powers the real-time whiteboard sync over a pub/sub channel, with batched stroke streaming and peer history sync so new users load the existing board.
- **Three.js** — animated grid background.
- **Canvas API** — the drawing engine, using normalized coordinates so the board renders consistently across screen sizes.

## Engineering details

- Strokes are normalized to 0–1 coordinates before broadcast, then denormalized on each client — so drawings line up regardless of device or window size.
- Stroke data is batched and flushed on an interval to keep the MQTT stream efficient rather than firing per-pixel.
- New users request board history from peers on connect and merge it, deduplicating by stroke ID + timestamp.
- iOS Safari fixes: capped device-pixel-ratio to prevent memory crashes, disabled native pinch-zoom on canvases, and isolated the commerce layer from the WebGL layer to avoid transform conflicts.

## Note

This is a portfolio/demo version. The live Shopify Storefront token has been removed — add your own in the `initShopify` config to connect a store.

---

Built by [leon429](https://github.com/leon429) — self-taught developer & founder of Knoetix.
