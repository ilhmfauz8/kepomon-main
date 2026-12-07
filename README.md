# Kepomon

A Pokémon frontend built with **Next.js and React**, using Apollo Client to query a GraphQL API. The project includes a catalog, individual Pokémon pages, and a personal collection.

## Features to explore

- Pokémon listing and detail pages with abilities, moves, stats, and types.
- A collection view with a release confirmation dialog.
- Reusable UI components and custom hooks, including infinite-scroll support.
- Application state organized through React context, actions, and a reducer.
- Component tests using Jest and React Testing Library.

## Stack

Next.js 11 · React 17 · Apollo Client · GraphQL · Emotion · Jest · React Testing Library

## Run locally

Use Yarn Classic and a Node.js version compatible with this project's historical dependency versions. The application also needs access to its external GraphQL service, configured in `graphql/constants.js`.

```bash
yarn install --frozen-lockfile
yarn dev
```

Open `http://localhost:3000`.

## Checks and build

```bash
yarn test:ci
yarn lint
yarn build
```

To serve a completed production build, run `yarn start`.

## Project structure

| Location | Purpose |
| --- | --- |
| `pages/` | Catalog, collection, and dynamic Pokémon routes |
| `components/` | Shared UI and Pokémon components, with component tests |
| `graphql/` | Apollo Client, endpoint configuration, and queries |
| `hooks/` | Shared behavior such as scrolling and image handling |
| `state/` | Context, actions, and reducer |
| `styles/` | Shared styling |

This project represents earlier frontend work. Its dependencies, external API availability, build, and test results were not revalidated during the documentation refresh.
