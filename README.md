# IBEE Rack Viewer

A browser-based prototype for arranging data-centre racks and planning the equipment inside them. It has a 3D cage overview and a 2D view of each 42U rack.

## Try it locally

```bash
npm ci
npm run dev
```

Open the local URL printed by Vite and go to `/ops/rack-visualizer`. The 3D view needs a browser with WebGL support.

To check the TypeScript or create a production build:

```bash
npm run typecheck
npm run build
npm start
```

## What to try

- Change the cage dimensions, row count and racks per row. The layout checks whether the racks fit inside the available space.
- Select a rack to open its equipment view.
- Add servers, switches, storage or reserved slots. Placement checks prevent new items from overlapping occupied rack units.
- Rename racks, edit equipment labels and remove items.
- Add connections to switches and inspect rack occupancy and estimated power use.

## Current limits

This version uses sample racks and equipment from `app/features/rack-visualizer/api/mock-data.ts`. It does not read live inventory or power measurements. Power figures are estimates based on the sample equipment definitions.

Changes are held in memory and reset when the page is reloaded. There is no database connection or sign-in flow in this version.

## Code guide

The feature lives in `app/features/rack-visualizer/`:

- `components/RackVisualizerWorkspace.tsx` connects the layout controls, 3D scene and selected rack.
- `components/CageScene.tsx` renders the cage and racks.
- `components/Rack2DDiagram.tsx` draws the rack units and equipment controls.
- `utils/cage-layout.ts` calculates rack positions and checks cage dimensions.
- `utils/slot-planning.ts` tracks occupied units and checks equipment placement.
- `state/rack-visualizer-store.ts` stores the current selections, equipment and connections.

The route loader is in `app/routes/ops.rack-visualizer.tsx`.

## Libraries and assets

Built with React, Remix, TypeScript, React Three Fiber, Drei, Zustand and Tailwind CSS. The equipment illustrations in `Rack2DDiagram.tsx` currently load SVGs from [PATCHBOX Rack Planner](https://rack-planner.patchbox.com/); those illustrations are third-party assets, not original artwork from this project.
