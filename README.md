# RPA Monitor

A live dashboard for a simulated fleet of automation projects. It loads 50,000 rows, then receives 5 to 50 row updates every 200 ms.

Built in one day for a frontend competition that banned data-grid and virtualization libraries, so the grid is written from scratch.

## Features

- Virtualized grid with multi-column sorting, filters and search
- Pause and resume, with updates buffered while paused
- Live totals, status alerts and charts
- CSV snapshot export in a Web Worker, so the page stays responsive
- Theme and layout remembered between visits

## How it stays fast

- **State lives outside React.** `src/state/StateEngine.ts` holds the rows, filters, sorting and pause buffer, and updates totals incrementally.
- **Only visible rows exist in the DOM.** `src/components/VirtualizedGrid.tsx` keeps a small pool of row elements and changes their contents directly as you scroll.
- **Summary updates are batched** with `requestAnimationFrame`.

The data is simulated: `public/dataStream.js` reads `public/automation_projects.csv` and generates the updates.

Built with React, TypeScript, Vite and Chart.js.

## Run it

```sh
npm install
npm run dev
```
