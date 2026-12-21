# Framer Component

Four React effects for adding motion to a page: cursor image trails, light rays, particles, and a starfield. Copy the TSX component you need into an existing project. This repository is a component collection, not a standalone app or a published Framer site.

![Four actual React components running in Chromium. Red markers identify 1 cursor image trail, 2 light rays, 3 particles and 4 the moving starfield.](docs/components.webp)

*Capture from an isolated local React fixture running the repository’s unchanged components. The image trail uses three original sample illustrations. The labels and numbers were added for this guide.*

## What each effect does

1. **[Cursor image trail](CursorImageTrail.tsx)**: Move a mouse across the region and the component cycles through the supplied `images`, leaving animated cards behind the pointer. `frequency` controls how close together cards appear, `visibleFor` is their display time in seconds, and `width`, `height`, and `radius` style the cards. It responds to mouse movement; don’t make essential content depend on it on touch screens.
2. **[Light rays](LightRayComponent.tsx)**: An OGL canvas casts animated rays from the side or corner selected by `raysOrigin`. Use `raysColor` for a specific hex color or leave it out to use the theme-dependent color. `lightSpread` changes how wide the beam fans, and `followMouse` opts into pointer response.
3. **[Particles](Particles.tsx)**: An OGL canvas draws drifting dots. Set `particleCount`, `particleBaseSize`, and `particleColors` to control density, size, and palette. `moveParticlesOnHover` is optional; use `disableRotation` to keep the field from rotating.
4. **[Travel in space](spaceComponent.tsx)**: A 2D canvas animates stars moving outward from the center. Adjust `star.count`, `star.speed`, and `backgroundColor` for the surrounding design. Pass `paused` when you need to stop the starfield.

## Use them in a React project

Use a React and TypeScript project that renders client components. Install the dependencies for the effects you copy:

```sh
npm install framer-motion ogl next-themes
```

`CursorImageTrail` uses Framer Motion; `LightRays` and `Particles` use OGL and read theme values from `next-themes`. `TravelInSpace` only needs React and the browser’s 2D canvas API. If you already have a root `ThemeProvider`, reuse it.

```tsx
"use client";

import { ThemeProvider } from "next-themes";
import CursorImageTrail from "./CursorImageTrail";
import LightRays from "./LightRayComponent";
import Particles from "./Particles";
import TravelInSpace from "./spaceComponent";

export function MotionExamples() {
  return (
    <ThemeProvider>
      <section className="relative min-h-96 overflow-hidden">
        <CursorImageTrail
          images={["/art/first.webp", "/art/second.webp"]}
          frequency={35}
          visibleFor={1}
          width={140}
          height={100}
          radius={12}
        />
      </section>
      <section className="h-64 overflow-hidden">
        <LightRays raysOrigin="top-left" raysColor="#a9aeff" />
      </section>
      <section className="h-64 overflow-hidden">
        <Particles particleCount={120} particleColors={["#cfc4ff", "#92ffc2"]} />
      </section>
      <section className="h-64 overflow-hidden">
        <TravelInSpace
          backgroundColor="#080e21"
          star={{ count: 200, speed: 1.2 }}
        />
      </section>
    </ThemeProvider>
  );
}
```

Replace the two image URLs with assets you can use. The example assumes Tailwind-style utility classes and theme tokens such as `bg-background` and `bg-primary/50`. If your app uses plain CSS, supply equivalent size, positioning, and color styles. In particular, give the canvas wrappers a real height: a child sized to 100% has nothing to fill if the parent collapses.

The two OGL effects need browser WebGL. Keep text and controls outside the effects so the page still works if WebGL isn’t available. Consider rendering a static background instead for people who prefer reduced motion; automatic reduced-motion support is not claimed for this collection.

## License

See [LICENSE](LICENSE).
