# Awesome Mac

Awesome Mac is a catalog of a personal macOS setup. It presents desktop applications and command-line tools in a single library, with details, categories, and Homebrew install commands.

The site is a static single-page app. At runtime it loads the catalog from [`public/apps.json`](public/apps.json). A local SQLite database (`dev.db`) and a Prisma seed script collect that catalog from a Mac.

## Features

- Browse desktop apps and CLI tools in separate library tabs
- Open a card to see the summary, details, category, source or install path, and a copyable `brew install` command for CLI tools
- Review sample dotfile locations on the Config page
- Read a Fresh Start guide rendered from Markdown

## Pages

| Path | Description |
| --- | --- |
| `/` | Overview and the app library |
| `/config` | Config Vault with sample previews of `~/.zshrc`, `~/.config`, `~/.gitconfig`, and `~/.ssh/config` |
| `/fresh-start` | Onboarding guide loaded from [`public/fresh-start.md`](public/fresh-start.md) |

## Tech stack

- [React 19](https://react.dev/)
- [Vite 7](https://vite.dev/)
- [TanStack Router](https://tanstack.com/router) with file-based routes in `src/routes`
- [Tailwind CSS 4](https://tailwindcss.com/)
- [Motion](https://motion.dev/) and [GSAP](https://gsap.com/) for animation
- [Prisma](https://www.prisma.io/) with SQLite (`dev.db`)
- [Biome](https://biomejs.dev/) for linting and formatting
- [Vitest](https://vitest.dev/) for tests
- [Bun](https://bun.sh/) as the package manager

## Getting started

Install [Bun](https://bun.sh/), then from the project root:

```bash
bun install
bun run dev
```

The dev server listens on [http://localhost:3000](http://localhost:3000).

The UI reads `public/apps.json`, so a database server is unnecessary for local browsing.

### Production build

```bash
bun run build
bun run preview
```

## Refreshing the catalog

The seed script is meant to run on macOS. It:

- Indexes `.app` bundles in `/Applications` and `~/Applications`, skipping Apple system apps
- Reads installed Homebrew formulae
- Writes records into SQLite (`dev.db`)

Create `.env.local` in the project root:

```bash
DATABASE_URL="file:./dev.db"
```

Then generate the Prisma client, sync the schema, and seed:

```bash
bun run db:generate
bun run db:push
bun run db:seed
```

`prisma/schema.prisma` is the current schema. The checked-in migration is older, so `db:push` is the reliable way to align `dev.db`.

After seeding, export the `App` table to `public/apps.json` so the static app can load the updated catalog. This repository does not include an export script.

Set `SEED_INCLUDE_SAMPLE_CLI=true` to also insert the curated sample CLI tools defined in `prisma/seed.ts`.

Other database scripts:

```bash
bun run db:migrate
bun run db:studio
```

## Scripts

| Command | Description |
| --- | --- |
| `bun run dev` | Start the Vite dev server on port 3000 |
| `bun run build` | Build the production bundle |
| `bun run preview` | Preview the production build |
| `bun run test` | Run Vitest |
| `bun run lint` | Lint with Biome |
| `bun run format` | Format with Biome |
| `bun run check` | Run Biome lint and format checks |
| `bun run db:generate` | Generate the Prisma client |
| `bun run db:push` | Push `prisma/schema.prisma` to SQLite |
| `bun run db:migrate` | Run Prisma migrate |
| `bun run db:studio` | Open Prisma Studio |
| `bun run db:seed` | Seed `dev.db` from the local Mac and Homebrew |

Vitest is configured. The repository currently has no test files, so `bun run test` exits with `No test files found`.

Database scripts load environment variables from `.env.local`.

## Project layout

```text
src/routes/          TanStack Router pages
src/components/      UI, animation, and library cards
src/data/apps.ts     Loads and sorts public/apps.json
prisma/schema.prisma App model and GUI/CLI kinds
prisma/seed.ts       macOS app and Homebrew catalog seed
public/apps.json     Catalog served to the browser
dev.db               SQLite catalog database
```

## Deployment

[`vercel.json`](vercel.json) rewrites every path to `index.html` so client-side routes work on Vercel.
