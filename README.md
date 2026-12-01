# Riegel — Der Riegel vors Netz

Gestalterische Studie: eine immersive Single-Page im Aufbau der Lusion-Seite für Zero Tech, mit eigener fiktiver Marke, eigenen 3D-Modellen und eigenen Texten. Keine Original-Assets.

**Riegel** ist ein Betriebssystem, das nie das Haus verlässt. Sechs Werkzeuge. Kein Vermieter. Der Schlüssel sitzt von innen.

## Stack

Vite, React 18, three.js / React Three Fiber, GSAP ScrollTrigger, Lenis. Schrift: General Sans (Fontshare).

## Lokal

```bash
npm install
npm run dev
```

Build: `npm run build` → `dist/`.

Desktop 60 fps angestrebt; auf Touchgeräten nativer Scroll, weniger Partikel, kein Custom-Cursor. `prefers-reduced-motion` zeigt die Inhalte als Seite ohne Scrub-Choreografie.
