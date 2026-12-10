# trackly-cli-video

Product videos built as React components and rendered to MP4 with Remotion: write scenes in TSX, preview with hot-reload, render with Chrome Headless.

## Tech Stack

- **Remotion 4** -- React-based video engine (compositions, spring animations, interpolate)
- **React 18** -- each scene is a functional component
- **TypeScript 5**
- **TailwindCSS 4** -- enabled via `@remotion/tailwind` webpack override in `remotion.config.ts`, but most styling uses inline `style={}` objects referencing `theme.ts`: match the existing pattern when editing

## Layout

- `src/Root.tsx` registers the compositions (all 30 fps, 1080x1080). The CLI launch video `TracklyLaunch` is 1090 frames; the others (`iOSSwipeTutorial`, `WebSwipeTutorial`, `iOSFeatureUpdate`, `FavoritesPerks`, `StartupExpansion`) have their own scenes in `src/scenes/`.
- `src/TracklyLaunch.tsx` sequences the launch scenes (`Scene1Install` … `Scene8CTA`) with `<Series.Sequence>` frame durations.
- `src/theme.ts` holds the design tokens (colors, fonts, dimensions): the single source of truth.
- `src/components/`: `Terminal.tsx` (TerminalWindow, TypingText, OutputLine) and `FadeIn.tsx` (FadeIn, ScaleIn).
- `public/`: static assets, referenced with `staticFile()`. `remotion.config.ts`: the webpack override that enables Tailwind.

## Key Commands

```bash
npm run dev        # Remotion Studio with hot-reload at localhost:3000
npm run preview    # Remotion preview (lighter than Studio)
npm run build      # Render to out/trackly-launch.mp4
```

Manual render with options:
```bash
npx remotion render src/index.ts TracklyLaunch out/trackly-launch.mp4
```

## Merge Strategy

- Always use `gh pr merge --merge` (merge commits). NEVER `--squash`, NEVER `--rebase`.
- NEVER use `--delete-branch` — fails in Conductor worktrees and blocks the post-merge sync hook.
- GitHub auto-deletes remote branches via repo settings.

## Scene Architecture

1. **Root.tsx** defines the `<Composition>` with total frames (1090), fps (30), and dimensions (1080x1080).
2. **TracklyLaunch.tsx** sequences scenes using `<Series>` / `<Series.Sequence durationInFrames={N}>`. Each scene except the last is wrapped in `SceneTransition` (8-frame fade in/out via `interpolate`).
3. **Each scene** is a self-contained `.tsx` file. Scenes use `useCurrentFrame()` for timing and `spring()` for organic motion. All colors/fonts come from `theme.ts`.
4. **Last scene (Scene8CTA)** is NOT wrapped in `SceneTransition` -- it holds solid so viewers can read the CTA.

### Adding a New Scene

1. Create `src/scenes/SceneNName.tsx` exporting a React.FC
2. Use `useCurrentFrame()` and `spring()` for animations
3. Import `theme` for colors/fonts
4. Add a `<Series.Sequence durationInFrames={N}>` in `TracklyLaunch.tsx`
5. Wrap in `<SceneTransition>` unless it is the final scene
6. Update total `durationInFrames` in `Root.tsx` (sum of all scene frames)

## Frame Arithmetic

- **30 fps** -- 30 frames = 1 second
- Total: 1090 frames = 36.3 seconds
- Scene durations in `TracklyLaunch.tsx` must sum to Root.tsx `durationInFrames` exactly, or the video gets blank frames at the end or cut-off scenes
- `SceneTransition` uses 8 frames for fade-in and 8 frames for fade-out within each scene's budget
- `TypingText` speed is chars-per-N-frames (speed=2 means 1 char every 2 frames). Plan typing duration: `text.length * speed` frames

## Animation Patterns

- **spring()** for all motion (`damping: 12-20`, `stiffness: 60-100`). No linear tweens.
- **interpolate()** for mapping spring progress to CSS values (opacity, translateY, scale)
- **FadeIn** component: directional spring with configurable delay, direction, distance
- **ScaleIn** component: scale from 0.85 to 1.0 with spring
- **OutputLine** component: appears at a specific frame with slide-left + fade

## Gotchas

- **Chrome Headless Shell download**: First `npm run build` downloads Chrome Headless (~200MB). Runs automatically but takes time on first render.
- **Emojis render as black glyphs** on dark backgrounds and become invisible. Use inline SVGs with explicit `fill` colors from theme instead.
- **Static assets**: Use `staticFile("filename.png")` to reference files in `public/`. Direct imports do not work.
- **No CSS keyframes**: All animation goes through Remotion's `spring()` and `interpolate()`. CSS animations will not sync with Remotion's frame-by-frame rendering.
