# Page Selector: Animated Checkbox Component

A React + TypeScript implementation of a "select pages" panel with custom multi-stage checkbox animations.

## What it does

- A list of pages, each with a custom checkbox, plus an **"All pages"** master toggle that stays in sync with the individual selections
- **Staged animations**: instead of a plain on/off toggle, each checkbox steps through a sequence of visual states (outline → tick fading in → blue tick → filled blue background), and deselecting plays a separate reverse sequence
- Selecting "All pages" animates every checkbox in parallel
- A **Done** button with hover and active states that returns the selected pages

## How it works

Each checkbox's visual state is held in a `Record<pageNumber, stage>` map. Selecting or deselecting walks the stage array with timed `setTimeout` steps (120 ms per stage), and the selection state is committed only once the animation finishes, so the UI never shows a half-applied selection. Tailwind classes are derived from the current stage, which keeps the animation logic declarative.

## Tech stack

React 19 · TypeScript · Vite · Tailwind CSS v4 · lucide-react

## Run locally

```bash
git clone https://github.com/sahil00yada/Ellty.git
cd Ellty
npm install
npm run dev
```

Open http://localhost:5173.
