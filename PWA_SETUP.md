## PWA Setup Guide (Next.js App Router + Serwist)

This is the step-by-step PWA checklist based on the working setup in this project:
- `src/app/manifest.ts` (generates `/manifest.webmanifest`)
- `src/app/sw.ts` (service worker source)
- `src/app/ServiceWorkerRegister.jsx` (registers `/sw.js` in production)
- `next.config.mjs` (builds `public/sw.js` from `sw.ts` in production only)

---

## 0) Prerequisites

- Next.js **App Router** project (has `src/app/`)
- You can run:

```bash
npm run dev
npm run build
npm run start
```

---

## 1) Install dependencies

Install Serwist (Next integration):

```bash
npm i @serwist/next
```

Optional: generate PNG icons from SVG (same approach as this repo):

```bash
npm i sharp
```

---

## 2) Add icons to `public/`

Minimum recommended icons:
- `public/icon-192.png`
- `public/icon-512.png`

Optional (like this repo):
- keep SVG sources too: `public/icon-192.svg`, `public/icon-512.svg`
- generate PNGs before build using `sharp`

### Optional: icon generation script (SVG → PNG)

Create `scripts/generate-pwa-icons.mjs`:

```js
import fs from "node:fs/promises";
import path from "node:path";
import sharp from "sharp";

const root = process.cwd();
const publicDir = path.join(root, "public");

const srcSvg192 = path.join(publicDir, "icon-192.svg");
const srcSvg512 = path.join(publicDir, "icon-512.svg");

async function fileExists(p) {
  try {
    await fs.access(p);
    return true;
  } catch {
    return false;
  }
}

async function ensurePng({ inputSvg, outputPng, size }) {
  if (!(await fileExists(inputSvg))) return;
  await sharp(inputSvg, { density: 300 })
    .resize(size, size, { fit: "cover" })
    .png({ compressionLevel: 9, adaptiveFiltering: true })
    .toFile(outputPng);
}

await fs.mkdir(publicDir, { recursive: true });

await ensurePng({
  inputSvg: srcSvg192,
  outputPng: path.join(publicDir, "icon-192.png"),
  size: 192,
});

await ensurePng({
  inputSvg: srcSvg512,
  outputPng: path.join(publicDir, "icon-512.png"),
  size: 512,
});
```

Then in `package.json`:

```json
{
  "scripts": {
    "prebuild": "node ./scripts/generate-pwa-icons.mjs",
    "build": "next build"
  }
}
```

---

## 3) Create the Web App Manifest (`/manifest.webmanifest`)

In App Router, create `src/app/manifest.ts`. Next will serve it at:
- `/manifest.webmanifest`

Example:

```ts
import type { MetadataRoute } from "next";

export default function manifest(): MetadataRoute.Manifest {
  return {
    name: "Your App Name",
    short_name: "App",
    description: "Short description",
    scope: "/",
    start_url: "/",
    display: "standalone",
    background_color: "#ffffff",
    theme_color: "#000000",
    icons: [
      { src: "/icon-192.png", sizes: "192x192", type: "image/png", purpose: "any" },
      { src: "/icon-512.png", sizes: "512x512", type: "image/png", purpose: "any" },
    ],
  };
}
```

---

## 4) Link manifest + theme color in `layout`

In `src/app/layout.(js|ts|tsx)`:

- Set `metadata.manifest = "/manifest.webmanifest"`
- Set `viewport.themeColor`

Example:

```js
export const metadata = {
  title: "Your App",
  description: "Your description",
  manifest: "/manifest.webmanifest",
};

export const viewport = {
  themeColor: "#000000",
};
```

---

## 5) Create the Service Worker source (`src/app/sw.ts`)

This setup uses Serwist caching strategies:
- **NetworkFirst** for navigations (pages)
- **StaleWhileRevalidate** for scripts/styles
- **CacheFirst** for images/fonts

Example:

```ts
import { CacheFirst, NetworkFirst, Serwist, StaleWhileRevalidate } from "serwist";

declare const self: {
  __SW_MANIFEST: Array<string | { url: string; revision?: string }>;
};

const serwist = new Serwist({
  precacheEntries: self.__SW_MANIFEST,
  skipWaiting: true,
  clientsClaim: true,
  runtimeCaching: [
    {
      matcher({ request, sameOrigin }) {
        return sameOrigin && request.mode === "navigate";
      },
      handler: new NetworkFirst({ cacheName: "pages" }),
    },
    {
      matcher({ request, sameOrigin }) {
        return sameOrigin && (request.destination === "script" || request.destination === "style");
      },
      handler: new StaleWhileRevalidate({ cacheName: "assets" }),
    },
    {
      matcher({ request, sameOrigin }) {
        return sameOrigin && request.destination === "image";
      },
      handler: new CacheFirst({ cacheName: "images" }),
    },
    {
      matcher({ request, sameOrigin }) {
        return sameOrigin && request.destination === "font";
      },
      handler: new CacheFirst({ cacheName: "fonts" }),
    },
  ],
});

serwist.addEventListeners();
```

---

## 6) Configure `next.config.mjs` to build `/sw.js` (production only)

Key rules (important):
- **Disable in development** to prevent Fast Refresh loops
- Compile `src/app/sw.ts` → output to `public/sw.js` (served from `/sw.js`)
- Exclude manifest from being intercepted

Template:

```js
import withSerwistInit from "@serwist/next";

const withSerwist = withSerwistInit({
  disable: process.env.NODE_ENV !== "production",
  swSrc: "src/app/sw.ts",
  swDest: "public/sw.js",
  exclude: [/\.webmanifest$/],
});

/** @type {import("next").NextConfig} */
const nextConfig = {
  reactStrictMode: true,
};

export default withSerwist(nextConfig);
```

---

## 7) Register the Service Worker (production only)

Create `src/app/ServiceWorkerRegister.jsx`:

Rules:
- Only register SW in **production**
- In dev: optionally unregister any existing SWs (prevents confusing caching/HMR bugs)

```jsx
"use client";

import { useEffect } from "react";

export default function ServiceWorkerRegister() {
  useEffect(() => {
    if (!("serviceWorker" in navigator)) return;

    // Dev: avoid SW + HMR conflicts
    if (process.env.NODE_ENV !== "production") {
      navigator.serviceWorker
        .getRegistrations()
        .then((regs) => regs.forEach((r) => r.unregister()))
        .catch(() => {});
      return;
    }

    const onLoad = async () => {
      try {
        await navigator.serviceWorker.register("/sw.js", { scope: "/" });
      } catch {
        // ignore
      }
    };

    window.addEventListener("load", onLoad);
    return () => window.removeEventListener("load", onLoad);
  }, []);

  return null;
}
```

Render it once in your root layout (top-level):

```jsx
import ServiceWorkerRegister from "./ServiceWorkerRegister";

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        <ServiceWorkerRegister />
        {children}
      </body>
    </html>
  );
}
```

---

## 8) Build + run production to verify PWA

PWA features should be verified in production mode:

```bash
npm run build
npm run start
```

Then verify:

- Open `http://localhost:3000/manifest.webmanifest`
  - should return valid JSON manifest
- Open `http://localhost:3000/sw.js`
  - should return a built JS service worker
- Browser DevTools → **Application**
  - **Manifest** tab shows name/icons
  - **Service Workers** shows active SW
  - **Cache Storage** contains caches like `pages`, `assets`, `images`, `fonts`

---

## 9) Troubleshooting

- **Fast Refresh loop / HMR issues**
  - Ensure SW is disabled in dev (`next.config.mjs`) and not registered in dev (`ServiceWorkerRegister.jsx`)

- **Install button not showing**
  - Check: HTTPS (or localhost), valid manifest, valid icons, SW active

- **Changes not updating / stale cache**
  - In DevTools → Application → Service Workers: click **Update** and reload
  - Consider clearing site data during debugging

