# Copilot Instructions for Dependency-Track Front-End

## Project Overview
- This is a Vue.js Single Page Application (SPA) for Dependency-Track, focused on software supply chain risk management.
- Major frameworks: Vue.js, Bootstrap Vue, CoreUI.
- The app communicates with a Dependency-Track API server; API base URL is set in `public/static/config.json` for deployments, or `.env.development` for local dev.

## Key Architecture & Patterns
- **Entry Point:** `src/main.js` initializes Vue, plugins, router, i18n, and global styles.
- **Routing:** Managed in `src/router/index.js`.
- **State & Globals:** Shared logic and variables are in `src/shared/` and `src/mixins/`.
- **Internationalization:** All translations are in `src/i18n/locales/`. Language is auto-detected or set via profile dropdown.
- **Forms:** Custom form components are in `src/forms/`.
- **Views & Containers:** Main UI screens are in `src/views/` and layout components in `src/containers/`.
- **Directives & Plugins:** Custom Vue directives in `src/directives/`, plugins in `src/plugins/`.

## Developer Workflows
- **Install dependencies:** `npm install`
- **Start dev server:** `npm run serve` (hot reload at localhost:8080)
- **Build for production:** `npm run build`
- **Lint:** `npm run lint`
- **Generate SBOM:** `npm run bom`
- **Configure API server for dev:** Edit `.env.development` and set `VUE_APP_SERVER_URL`.
- **Configure API server for prod:** Edit `public/static/config.json` and set `API_BASE_URL`.

## Conventions & Integration Points
- **Component Naming:** Use PascalCase for Vue components.
- **API Calls:** Use shared utilities in `src/shared/` for API communication.
- **Permissions:** Custom permission logic in `src/directives/VuePermission.js` and `src/shared/permissions.js`.
- **Global Event Bus:** Use `src/shared/eventbus.js` for cross-component communication.
- **SCSS Structure:** Global and vendor styles in `src/assets/scss/`.
- **Docker Deployment:** See `docker/` for NGINX-based container setup.

## Internationalization
- Add/modify translations in `src/i18n/locales/{lang}.json`.
- Use [i18n Ally](https://marketplace.visualstudio.com/items?itemName=lokalise.i18n-ally) for translation management.

## Example Patterns
- **API base URL config:**
  ```json
  // public/static/config.json
  {
    "API_BASE_URL": "https://drack-server.example.com"
  }
  ```
- **Vue Router setup:** See `src/router/index.js` for route definitions.
- **Event bus usage:** Import and use `eventbus.js` for emitting/listening to global events.

---

If any section is unclear or missing, please provide feedback to improve these instructions.
