# Repository Guidelines

Biblioteka ABE, Nuxt 4 edition: a read-only book catalog over the public Wolne Lektury API, built with Vue 3, Pinia, `@nuxtjs/i18n` (Polish only) and SCSS. One of six sibling `katalog-ksiazek-*` implementations. Read @context/map/repo-map.md and @context/foundation/README.md on demand.

## Hard Rules

- `.nuxt/` is tracked in git by mistake (43 files) although @.gitignore lists it. Stage source files by path; never `git add -A` or `git add .`, and never commit `.nuxt/`, `.output/` or `node_modules/`.
- Vercel deploys every push to `master` to production (`katalog-ksiazek-nuxt.vercel.app`, `biblioteka-nuxt.adambeksa.pl`). There is no CI gate, so run the checks below before pushing.
- Vercel installs with yarn because `yarn.lock` takes precedence over `package-lock.json`. When dependencies change, update `yarn.lock`. `npm install`/`npm ci` also rewrites `yarn.lock`, so check `git diff yarn.lock` before committing. Do not add a third lockfile.
- Product list images: `simple_thumb` and `cover_thumb` from `/api/books/` return 404. Build the list image from `cover` prefixed with `https://wolnelektury.pl/media/`, as in @shared/product/infrastructure/adapters/ProductListAdapter.ts.
- Book XML (license) has no CORS headers. In the browser fetch it through `/wl-xml/` (proxy in @nuxt.config.ts `routeRules`); see `getLicenseData` in @shared/product/infrastructure/api-services/ProductApiService.ts.
- Keep the `robots: noindex, nofollow` meta in @nuxt.config.ts. It is intentional.
- Keep @app/assets/css/_tokens.scss identical in all six `katalog-ksiazek-*` repos (angular's copy differs only in its header comment). Change tokens in all six or not at all.

## Project Structure

- `shared/product/domain/`: `Product` entity, interfaces, `ProductFilterService`. Imports nothing outside `domain/`.
- `shared/product/infrastructure/`: axios API service, DTOs, DTO-to-`Product` adapters.
- `app/stores/product/`: Pinia stores, auto-imported (`imports.dirs`). The only layer that calls `ProductApiService`.
- `app/components/<area>/<Name>/`: `Name.vue` plus co-located `Name.scss`, pulled in with `@import` inside `<style scoped>`. Components read data via stores only.
- `app/pages/`: thin route files that render one component each.

## Commands

Scripts are in @package.json. No test runner, lint config or CI exists.

- `npm run dev`: dev server on port 3000.
- `npx nuxi typecheck`: type-check (`vue-tsc` is installed).
- `npm run build`: production build; the last check before pushing.

## Conventions

- User-facing text goes through `t('...')` with keys in @app/assets/translations/pl.json. No hard-coded Polish strings in templates.
- Import shared code via `#shared/...` from `app/`; relative imports inside `shared/`.
- `_variables.scss` and `_mixins.scss` are injected globally by `vite.css.preprocessorOptions`; do not `@use` them in component SCSS.

## Commits

One-line, lowercase, Conventional prefix (`feat:`, `fix:`), no AI co-author trailer. See `git log --oneline`.
