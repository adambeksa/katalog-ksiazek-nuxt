# Mapa repozytorium: katalog-ksiazek-nuxt

Stan na 2026-12-16, HEAD `41a05f3` (gałąź `master`). Źródła: `git log --name-only` (cała historia, 9 commitów), ręczny grep importów w `app/` i `shared/`, odczyt `nuxt.config.ts` i `package.json`.

## 1. TL;DR

Repozytorium to „Biblioteka ABE” w wersji Nuxt 4: katalog książek tylko do odczytu, który pobiera dane z publicznego API Wolnych Lektur (`https://wolnelektury.pl/api/books/` i `/api/books/<slug>/`) i nie ma własnego backendu poza proxy `/wl-xml/` w `nuxt.config.ts`. Kod dzieli się na `shared/product/` (domena i infrastruktura w stylu hexagonalnym) oraz `app/` (Pinia, komponenty Vue, strony). Dane są pobierane po stronie klienta w `onMounted` (`app/components/product/ProductListing/ProductListing.vue:26`, `HomeView.vue:11`, `ProductDetails.vue:26`), więc SSR renderuje tylko szkielety. Najwięcej pracy po migracji szło w wygląd (SCSS, redesign „Siatka”, `c37da2d`) i tłumaczenia. Bolą: śledzony w gicie katalog `.nuxt/`, dwa lockfile'y, brak testów i lintera oraz zależność od kształtu odpowiedzi zewnętrznego API (miniatury 404, `41a05f3`).

```mermaid
flowchart LR
  pages["app/pages"] --> comp["app/components"]
  comp --> stores["app/stores (Pinia)"]
  comp -. "typy IProduct" .-> domain
  stores --> infra["shared/product/infrastructure"]
  stores --> domain["shared/product/domain"]
  infra --> domain
  infra --> wl[("API Wolnych Lektur")]
  infra -. "przeglądarka: /wl-xml/" .-> proxy["routeRules proxy (nuxt.config.ts)"] --> wl
```

## 2. Teren

| Obszar | Pliki (git ls-files) | Commity dotykające | Uwagi |
|---|---|---|---|
| `app/components/` | 39 | 5/9 | Każdy komponent: `Name.vue` + `Name.scss`. Największy wolumen zmian (redesign `c37da2d`: 29 plików). |
| `app/assets/translations/pl.json` | 1 | 5/9 | Najczęściej zmieniany pojedynczy plik. Teksty banera (`7a8cbae`, `bb404d8`). |
| `app/assets/css/` | 6 | 3/9 | `_tokens.scss` współdzielony ze wszystkimi 6 repo (w angular różni się tylko nagłówkiem). |
| `shared/product/` | 11 | 4/9 | Mała, ale głęboka: adaptery DTO, pobieranie licencji z XML (`8d1896a`), fix okładek (`41a05f3`). |
| `app/stores/` | 3 | 1/9 | Tylko commit startowy. Stabilne. |
| `nuxt.config.ts` | 1 | 4/9 | robots (`0667d6c`), proxy `/wl-xml/` (`8d1896a`). |
| `.nuxt/` | 43 | 2/9 | Generowane, a mimo to śledzone (`9ebb105`, `17fbf02`). Pominięte w analizie. |

Aktywność w czasie: start 2026-01-25 (`9ebb105` „initial commit with migration from vue”, 121 plików: dotyka wszystkiego, więc nie mówi nic o sprzężeniach), sprzątanie 2026-01-26 (`17fbf02`), drobne zmiany w lutym, redesign i licencje 2026-10-24, fix miniatur 2026-12-16. Gałąź `origin/redesign/siatka` jest już zawarta w `master` (`git branch -r --contains`).

## 3. Realne powiązania

Metoda: ręczny grep `import ... from` w `app/` i `shared/` (nie dependency-cruiser), więc graf jest przybliżony. Auto-importy Nuxt (`useProductStore` itd. przez `imports.dirs` w `nuxt.config.ts`) nie mają linii `import` i zostały znalezione grepem po nazwie.

- Kierunek warstw zgodny z diagramem: `domain` importuje tylko `domain` (`Product.ts`, `ProductFilterService.ts`); `infrastructure` importuje `domain` i własne DTO; `stores` to jedyne miejsce, które tworzy `ProductApiService` (`app/stores/product/useProductStore.ts:5`); komponenty używają `stores` oraz typów z `#shared/product/domain/interfaces/`. Nie znaleziono importu infrastruktury w komponentach.
- Drobne odstępstwa: `ProductApiService.ts:52` używa `import.meta.client` (infrastruktura w `shared/` zależy od Nuxt); `useProductFilterStore.ts:2-3` importuje `#app` i `vue-i18n` (store zależy od i18n).
- Co-change z historii gita (bez `9ebb105`):
  - komponent `.vue` + jego `.scss` + `pl.json` (redesign `c37da2d`, cleanup `17fbf02`): sprzężenie ręczne;
  - `shared/.../infrastructure/*` + `shared/.../domain/*` + `ProductAttribution.vue` + `nuxt.config.ts` + `pl.json` (`8d1896a`): nowe pole domeny przechodzi przez wszystkie warstwy i wymaga proxy;
  - `ProductListAdapter.ts` + `IProductListDto.interface.ts` + `ProductBox.vue` (`41a05f3`): zmiana kształtu DTO.
  - `.nuxt/*` zmienia się „przez regenerację” (`nuxt prepare`, `postinstall`), nie przez ręczną edycję. Każda instalacja lub `nuxt dev` zmienia śledzone pliki `.nuxt/`.
- Cykle: nie znaleziono (grep). Kod SCSS: `_variables.scss` i `_mixins.scss` wstrzykiwane globalnie przez `vite.css.preprocessorOptions`, graf importów ich nie pokazuje.

## 4. Strefy ryzyka

1. **`.nuxt/` w gicie** – 43 śledzone pliki mimo `.gitignore`; każdy `git add -A` wciąga wygenerowany kod.
2. **Lockfile'y** – `yarn.lock` (dodany w `17fbf02`) i `package-lock.json` (tylko `9ebb105`). Vercel wybiera yarn, gdy jest `yarn.lock` (dokumentacja Vercel „Package managers”), a lokalnie `node_modules/.package-lock.json` wskazuje na npm. Uwaga: `npm install`/`npm ci` przepisuje też `yarn.lock` (zaobserwowane 2026-12-16), więc po instalacji npm sprawdź `git diff yarn.lock` przed commitem. Nadpisanie install command w panelu Vercel: `unknown`.
3. **Kształt API Wolnych Lektur** – `simple_thumb`/`cover_thumb` z listy zwracają 404, lista używa `cover` (`ProductListAdapter.ts`). Brak testów kontraktu.
4. **Licencja z XML** – zależna od proxy `/wl-xml/` i nagłówka `Range` (`ProductApiService.ts:44-66`); błąd kończy się cichym `undefined`.
5. **Brak bramy jakości** – brak testów (`*.spec.*`/`*.test.*`: 0), brak konfiguracji ESLint mimo pakietu `eslint` w `dependencies`, brak CI; push na `master` idzie od razu na produkcję Vercel.
6. **Wspólne tokeny** – `_tokens.scss` ma być identyczny we wszystkich 6 repozytoriach; nic tego nie sprawdza.

## 5. Kogo zapytać (źródła prawdy)

Jeden autor: Adam Beksa (wszystkie 9 commitów, `git log --format=%an`).

| Strefa | Źródło prawdy |
|---|---|
| Decyzje produktowe, deploy, Vercel | Adam Beksa |
| Pola i błędy API | dokumentacja i odpowiedzi `https://wolnelektury.pl/api/` |
| Wygląd, tokeny | `app/assets/css/_tokens.scss` + pozostałe 5 repozytoriów `katalog-ksiazek-*` |
| Zachowanie referencyjne | rodzeństwo `katalog-ksiazek-vue` (źródło migracji, `9ebb105`) |

## 6. Pierwszy dzień

1. `nuxt.config.ts` – moduły, proxy `/wl-xml/`, i18n, auto-importy, globalny SCSS.
2. `shared/product/domain/Product.ts` i `interfaces/IProduct.interface.ts` – model.
3. `shared/product/infrastructure/api-services/ProductApiService.ts` – wszystkie wywołania sieciowe.
4. `shared/product/infrastructure/adapters/ProductListAdapter.ts` i `ProductDetailAdapter.ts` – mapowanie DTO.
5. `app/stores/product/useProductStore.ts` i `useProductFilterStore.ts` – stan i filtrowanie.
6. `app/components/product/ProductListing/ProductListing.vue` – główny ekran listy.
7. `app/assets/translations/pl.json` – wszystkie teksty UI.

## 7. Ograniczenia

- Okno: cała historia (2026-01-25 – 2026-12-16), tylko 9 commitów; statystyka co-change jest słaba.
- Commit migracyjny `9ebb105` dotyka wszystkiego i został pominięty przy co-change.
- Graf importów z ręcznego grepa, przybliżony; auto-importy Nuxt i SCSS dopisane ręcznie.
- Mapa nie mówi nic o zachowaniu w runtime, wydajności ani ustawieniach projektu w panelu Vercel (`unknown`).
- Wyłączone z analizy: `.nuxt/`, `.output/`, `node_modules/`, lockfile'y.
