# nativapp

[![React Native](https://img.shields.io/badge/React_Native-0.81-blue.svg?logo=react)](https://reactnative.dev/)
[![Expo](https://img.shields.io/badge/Expo_SDK-54-black.svg?logo=expo)](https://expo.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.9-blue.svg?logo=typescript)](https://www.typescriptlang.org/)

The mobile client of **Volontariapp**, built with React Native 0.81, React 19.1 and Expo SDK 54. Volunteers discover, join and follow volunteering events; organizers create and run them.

## Overview

- **Features** (screens under `src/screens/`): login, registration and onboarding; home feed; event swipe and explore (map); event detail, live event and check-in; event creation and management hub; posts (creation, my posts); profiles (own and public), badges, ranks and leaderboard; settings; an admin area (dashboard, users, events, system).
- **Server state**: TanStack React Query 5 (`src/shared/lib/query-client.ts`, hooks under `src/api/`), Axios for HTTP calls to `api-gateway`.
- **Real time**: Socket.IO client connected to `ws-service` through the gateway (`/api/v1/socket.io`, `src/services/socket.service.ts`).
- **Navigation**: the Expo Router entry (`app/_layout.tsx`) mounts a hand-written navigator tree in `src/navigation/` (root, auth and main stacks, bottom tabs, admin navigator), built on React Navigation.
- **Design system**: in-house components under `src/components/` (typography, buttons, inputs, forms, layout, feedback, map, media...) with the theme in `src/shared/themes/`.
- **Forms**: React Hook Form with Zod schemas. Shared types come from `@volontariapp/contracts` and `@volontariapp/shared`.

## Documentation

- [iOS setup guide](./docs/SETUP_IOS.md): building the Dev Client on a physical iPhone and getting past the Developer Mode restrictions of iOS 16+.
- [Android setup guide](./docs/SETUP_ANDROID.md): configuring `ANDROID_HOME`, preparing an emulator and generating the APK.
- [Architecture and guidelines](./docs/ARCHITECTURE.md): read before contributing. Covers React Query, React Hook Form + Zod, strict TypeScript rules, theming and Protobuf interoperability.

## Getting started

Prerequisites: Node.js >= 24.14.0, Yarn 4 (Corepack), and the platform tooling described in the setup guides (Xcode or Android Studio). The app uses a custom Dev Client (`expo-dev-client`), not Expo Go.

### 1. Install

```bash
yarn install
```

### 2. Configure the environment

The app needs the URL of the backend API. `setup:env` detects your local IP address and writes `API_GATEWAY_URL=http://<your-ip>:3000` into `.env.development`.

```bash
yarn setup:env
```

`app.config.js` exposes `API_GATEWAY_URL`, `CF_ACCESS_CLIENT_ID` and `CF_ACCESS_CLIENT_SECRET` to the app. With `APP_ENV=production`, these values are read from `.env`. Per-environment defaults live in `config/*.config.json`.

### 3. Start the Metro bundler

```bash
yarn start:local
```

Once the bundler is running, scan the QR code shown in your terminal with your phone's camera to open the custom Dev Client.

### Scripts

| Script | Command |
| :--- | :--- |
| `yarn start:local` / `start:dev` / `start:test` / `start:prod` | `expo start` with `APP_ENV` set to `local`, `development`, `test` or `production` |
| `yarn ios` / `yarn android` | Native build and run (`expo run:ios`, `expo run:android`) |
| `yarn web` | Web target (`expo start --web`) |
| `yarn lint` | ESLint on `src/` |
| `yarn ts:check` | Type check (`tsc --noEmit`) |
| `yarn jest` | Unit tests (jest-expo, Testing Library) |
| `yarn prebuild` | `expo prebuild` |
| `yarn build:ios` / `yarn build:android` | EAS builds |
| `yarn doctor` | React Doctor checks |

## Project structure

```
app/                Expo Router entry (_layout.tsx, index.tsx)
src/
  api/              API client, endpoints and React Query hooks per domain
  components/       design system and feature components
  context/          auth, socket, notification, theme and debug providers
  hooks/            location, live sharing and other shared hooks
  navigation/       navigators and stacks
  screens/          admin, auth, event, main, onboarding, post, debug
  services/         socket, token, event bus, routing, Nominatim
  shared/           config, query client, themes, types, utilities
config/             per-environment configuration
docs/               setup and architecture guides
scripts/            setup-env.js
```

## Quality and tooling

- CI (`.github/workflows/ci.yml`) runs the shared `nativapp-ci` workflow from `ci-tools`: install, lint, unit tests, type check and `expo prebuild`. A separate workflow runs React Doctor.
- Run `yarn doctor` before committing.
- GitNexus can build a local code graph (`.gitnexus/`, ignored by Git): `npx gitnexus analyze`, `npx gitnexus impact <symbol>` before changing a shared hook or component, `npx gitnexus serve` to browse it.

## Related repositories

- [api-gateway](https://github.com/Volontariapp/api-gateway): REST API used by the app
- [ws-service](https://github.com/Volontariapp/ws-service): WebSocket notifications
- [npm-packages](https://github.com/Volontariapp/npm-packages): shared `@volontariapp/*` packages
- [Volontariapp organization](https://github.com/Volontariapp)

## License

This project is licensed under the [MIT License](LICENSE).
