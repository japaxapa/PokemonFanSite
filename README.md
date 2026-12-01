# Pokémon Fan Site

> **Project status: personal frontend learning project in progress.**  
> A Pokémon-themed web application built to practice designing a frontend from scratch and integrating it with the public PokéAPI. The repository contains a Pokémon browsing experience, but the home page and some planned interactions are still unfinished.

## Overview

Pokémon Fan Site is a personal project focused on building a custom interface around data from the [PokéAPI](https://pokeapi.co/). The goal, as described in the application's About page, is to strengthen frontend development skills through API integration and to create a foundation for game-related Pokémon tracking tools.

The current implementation provides a Pokémon browsing page with card and list views, pagination, generation selection, and individual Pokémon detail routes.

## Technology stack

- **Next.js 16** — App Router
- **React 19**
- **TypeScript 5**
- **Tailwind CSS 4** — styling
- **TanStack Query v5** — API data fetching and caching
- **PokéAPI** — external Pokémon data source
- **next-themes** — light, dark, and system theme selection
- **Radix UI** — accessible UI primitives
- **Lucide React** — icons
- **ESLint 9** — linting
- **pnpm** — package manager (lockfile included)

## Features implemented

### Pokémon browsing

- A dedicated `/pokemon` route for browsing Pokémon.
- Card and list display modes.
- Pokémon cards display the name, Pokédex number, sprite, and type badges.
- Pagination controls with selectable page sizes (50, 100, or 200 Pokémon).
- A list view with generation selection (Generations I–IX and all Pokémon).
- Dynamic Pokémon detail routes using `/pokemon/[pokemonId]`.
- Detail pages display the Pokémon's name, number, sprite, and types.

### PokéAPI integration

- Retrieves Pokémon resources from the PokéAPI.
- Fetches individual Pokémon records for the card view.
- Fetches an individual Pokémon record on its dynamic detail route.
- Uses TanStack Query with query keys that include pagination values or Pokémon identifiers, allowing results to be cached separately.
- Defines TypeScript models for Pokémon and related PokéAPI response structures.

### Interface and theming

- Shared navigation with Home, About, and Pokémon links.
- Light, dark, and system theme selection through `next-themes`.
- Reusable UI components based on Radix UI primitives.
- Responsive grid classes for the Pokémon card collection.

## Current limitations and unfinished work

The following items are important when evaluating the current state of the project:

- The root route (`/`) currently renders an empty page.
- The Pokémon card view contains a search input, but the inspected component does not yet connect it to search behavior.
- The About page describes future plans for custom game-related tracking functionality; those tools are not present in the inspected implementation.
- The navigation includes a placeholder logo and profile/avatar UI. Authentication is explicitly marked as a TODO and is not implemented.
- The Pokémon detail page currently displays only basic identifying information (name, number, sprite, and types).
- The list view displays Pokémon numbers and names; it does not currently link each row to the detail route.
- No automated test framework or test scripts were identified in `package.json`.
- The project was inspected from source; a successful build, runtime behavior, and live API integration have not been independently verified.

## Getting started

### Prerequisites

- Node.js
- pnpm

### Install dependencies

```bash
pnpm install
```

### Run the development server

```bash
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000) in your browser.

### Available scripts

| Command | Description |
| --- | --- |
| `pnpm dev` | Starts the Next.js development server using Webpack. |
| `pnpm build` | Builds the application using Webpack. |
| `pnpm start` | Starts the production server. |
| `pnpm lint` | Runs ESLint. |
| `pnpm lint:fix` | Runs ESLint and applies automatic fixes. |

No API key is required for the public PokéAPI endpoints used in the inspected source.

## Project structure

- `src/app/` — Next.js App Router pages and layouts.
- `src/app/pokemon/` — Pokémon browsing page, layout, and dynamic detail route.
- `src/app/about/` — project description.
- `src/components/nav/` — navigation components.
- `src/components/pokepage/` — Pokémon cards, list, detail view, type tags, and browsing controls.
- `src/components/theme/` — theme provider and theme selector.
- `src/components/ui/` — reusable UI primitives.
- `src/queries/usePokemon.ts` — PokéAPI requests and TanStack Query hooks/options.
- `src/models/` — TypeScript models for PokéAPI response data.
- `src/constants/pokemon.ts` — Pokémon-related constants, type colors, and generation boundaries.
- `src/app/globals.css` — global styles and theme tokens.

## Learning outcomes demonstrated

- Structuring a frontend application with the Next.js App Router.
- Building reusable React components with TypeScript.
- Integrating a public REST API.
- Managing asynchronous server data and client-side caching with TanStack Query.
- Implementing pagination and generation-based data selection.
- Creating dynamic routes based on URL parameters.
- Modeling API response data with TypeScript.
- Building a theme switcher with system preference support.
- Organizing UI primitives, feature components, queries, models, and constants into separate folders.

## Project context

This is a personal learning project, not a production Pokédex. Its stated purpose is to practice frontend development, create an original design, and explore ways to integrate PokéAPI data into a Pokémon-themed tool. The current codebase is a work in progress; the implemented features above are separated from the broader ideas described in the About page.
