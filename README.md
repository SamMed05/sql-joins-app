# SQL Joins Visualizer

An interactive guide to SQL joins. Select regions of the Venn diagram to see
which rows a join returns, read the matching SQL, and copy the query.

## Features

- Interactive Venn diagram for exploring join results
- SQL examples and plain-language descriptions
- One-click copying of the selected query
- Pre-rendered WebM animations for inner, left outer, right outer, and full
  outer joins

The visualizer also covers left anti, right anti, and full anti joins. These
join types show the diagram, explanation, and SQL example without an animation.

### Animations

- [x] **INNER JOIN** - Matching records from both tables
- [x] **LEFT JOIN** - All from the left table and matching rows from the right
- [x] **RIGHT JOIN** - All from the right table and matching rows from the left
- [ ] **LEFT ANTI JOIN** - Rows in the left table with no match in the right
- [ ] **RIGHT ANTI JOIN** - Rows in the right table with no match in the left
- [x] **FULL OUTER JOIN** - All records from both tables
- [ ] **FULL ANTI JOIN** - Rows with no match in either table

## Run locally

### Requirements

- Node.js 24.11.0 (see [`.tool-versions`](./.tool-versions))
- pnpm

Install dependencies and start the development server:

```sh
pnpm install
pnpm run dev
```

Open [http://localhost:5173](http://localhost:5173).

## Useful commands

| Command | Description |
| --- | --- |
| `pnpm run dev` | Start the development server |
| `pnpm run lint` | Lint the application source |
| `pnpm run build` | Build the static site |
| `pnpm run preview` | Preview a production build locally |

For a GitHub Pages build, set `NODE_ENV=production` so the app is built with
the `/sql-joins-app` base path. The deployment workflow sets this automatically.

## Animation assets

The pre-rendered videos are committed under [`static/animations/`](./static/animations/),
so you do not need Python or Manim to run the app. Animation source files and
rendering tools are in [`manim_scripts/`](./manim_scripts/). The app plays the
WebM files; the rendering scripts can produce MP4 files.

To render a source scene and copy its MP4 into the static assets directory,
install Manim Community and FFmpeg, then run the helper from the repository
root. For example:

```powershell
.\manim_scripts\render_and_copy.ps1 -File inner_join.py -Scene InnerJoin -Quality l
.\manim_scripts\convert-to-webm.ps1
```

The conversion script creates WebM files from the MP4s. The app uses WebM, so
keep the matching `.webm` asset in `static/animations/` when updating a video.
Available quality values are `l` (low), `m` (medium), and `h` (high).

## Project structure

```text
src/
  lib/components/       Visualizer, Venn diagram, and animation player
  lib/utils/constants.js Join descriptions and SQL examples
  routes/               SvelteKit page and layout
static/animations/      Pre-rendered MP4 and WebM files
manim_scripts/          Manim scene sources and video tools
```

## Adding a join type

1. Add its description and SQL example to `src/lib/utils/constants.js`.
2. Update the Venn diagram's selection mapping in `VennDiagram.svelte`.
3. If an animation is available, add its mapping in `ManimAnimation.svelte`
   and put the matching WebM file in `static/animations/`.
4. Run `pnpm run dev` and verify the diagram, SQL, and optional animation.

## Deployment

The GitHub Actions workflow builds the static site into `build/` and deploys
it to GitHub Pages when changes are pushed to `master`. It can also be started
manually with `workflow_dispatch`.

## Built with

- [SvelteKit](https://svelte.dev/docs/kit) and Svelte
- [Vite](https://vite.dev/)
- [Manim Community](https://www.manim.community/) for the animation sources
- [Highlight.js](https://highlightjs.org/) for SQL syntax highlighting

## Credits and license

The visualizer is inspired by [sql-joins.leopard.in.ua](https://sql-joins.leopard.in.ua/).
Animation code is based on [@jmablog's SQL joins animations](https://github.com/jmablog/manim/tree/main/joins).

This project is distributed under the [MIT License](./LICENSE).
