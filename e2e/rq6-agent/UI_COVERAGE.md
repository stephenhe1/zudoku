# UI Coverage (Progress: 66/66)

Legend: [ ] not yet tested - [x] test written and passing - [~] intentionally skipped (reason)

## Landing / Home

- [x] `/` - Landing page renders with "Ship anywhere in the whole universe" hero heading
- [x] `/` - Hero CTA "Get started" links to /api-shipments
- [x] `/` - Hero CTA "Explore Zudoku" external link
- [x] `/` - cosmo.webp hero image rendered (large viewport)
- [x] `/` - SSR page title includes "Cosmo Cargo"
- [x] `/` - SSR meta description present
- [x] `/` - Plugin-injected meta tag (cosmo-cargo-head-test) present
- [x] `/` - Plugin head script sets window.\_\_COSMO_HEAD_TEST flag

## Banner

- [x] Banner shows inter-galactic shipping announcement text
- [x] Banner dismiss button hides the banner

## Header / Navigation

- [x] Logo renders with correct alt text "Cosmo Cargo Inc."
- [x] Logo links to /
- [x] Solutions dropdown opens with expected items (Shipment Tracking, Warp Logistics, API Catalog)
- [x] Products dropdown opens with expected items (Interstellar Express, Quantum Freight, Shipment
      API)
- [x] Top nav Documentation link points to /documentation
- [x] Top nav Shipments link points to /api-shipments
- [x] Top nav API Catalog link points to /catalog
- [x] Login button visible when unauthenticated
- [x] Theme toggle visible
- [x] Theme toggle switches to dark mode (html.dark class applied)
- [x] Theme toggle switches back to light mode

## Search

- [x] Search button visible
- [x] Clicking search opens dialog with text input
- [x] Search dialog accepts text input

## Footer

- [x] Footer copyright text ("Zuplo, Inc. All rights reserved.")
- [x] Footer Product column (Features, Docs links)
- [x] Footer Company column (About, Blog, Careers links)
- [x] Footer Resources column visible
- [x] Footer Legal column (Privacy, Terms, Security links)
- [x] Footer social icons (GitHub, X/Twitter, Discord)
- [x] Footer Zudoku logo

## Documentation Section

- [x] `/documentation` - Loads with sidebar nav, "Cosmo Cargo Inc." heading
- [x] `/documentation` - Sidebar has Space Operations category
- [x] `/documentation` - Sidebar has Shipping Guides category
- [x] `/documentation` - Sidebar filter input ("Filter documentation") visible
- [x] `/documentation` - Sidebar filter narrows items when typing "fleet"
- [x] `/shipping-process` - "Intergalactic Shipping Process" heading, correct title
- [x] `/tracking` - "Real-Time Shipment Tracking" heading
- [x] `/quantum-express` - "Quantum" heading
- [x] `/ship-states` - "Ship States Reference" heading
- [x] `/global` - Page loads with main content
- [x] `/interstellar` - Page loads with main content
- [x] `/intergalactic` - Page loads with main content
- [x] `/cargo-handbook/hazardous` - Page loads
- [x] `/cargo-handbook/cryo` - Page loads
- [x] `/cargo-handbook/living` - Page loads
- [x] `/cargo-handbook/anomalous` - Page loads
- [x] `/fleet/warp-drives` - Page loads
- [x] `/fleet/maintenance` - Page loads
- [x] `/fleet/crew` - Page loads
- [x] `/fleet/refueling` - Page loads
- [x] `/billing/invoices` - "Invoices" heading visible
- [x] `/billing/galactic-credits` - Page loads
- [x] `/billing/refunds` - Page loads
- [x] `/compliance/customs` - Page loads
- [x] `/compliance/quarantine` - Page loads
- [x] `/compliance/treaties` - Page loads
- [x] `/support/contact` - Page loads
- [x] `/support/faq` - Page loads
- [x] `/support/escalations` - Page loads
- [x] Sidebar clicking navigates to correct page (SPA link)

## API Reference (Shipments)

- [x] `/api-shipments` - Page title "Shipment API", sidebar visible
- [x] `/api-shipments` - Sidebar shows Shipment Management link
- [x] `/api-shipments/shipment-management` - Title "Shipment Management - Shipment API"
- [x] `/api-shipments/shipment-management` - Shows HTTP method badges (POST/GET)
- [x] `/api-shipments/shipment-management` - Shows /shipments endpoint path
- [x] `/api-shipments/shipment-management` - Sidebar shows Rates & Billing link
- [x] `/api-shipments/rates-and-billing` - Loads and shows rates-related content
- [x] `/api-shipments/rates-and-billing` - Shows HTTP method badges
- [x] `/api-shipments/tracking-and-notifications` - Loads and shows tracking content
- [x] `/api-shipments/tracking-and-notifications` - Shows HTTP method badges
- [x] Sidebar link click navigates to rates page
- [~] API Playground open/send - Skips if playground not accessible without auth
- [x] SSR renders page title for shipment-management

## API Catalog

- [x] `/catalog` - Title "API Catalog", shows multiple API entries
- [x] `/catalog` - Shows Label, Webhooks, Fleet Ops, Interplanetary, Tracking API entries
- [x] `/catalog/api-label/latest` - Title "Labels & Stamps API", "Latest (3.0.0)" version shown
- [x] `/catalog/api-label/latest` - Shows HTTP method badges for operations
- [x] `/catalog/api-label/latest` - Sidebar has Labels/Stamps/Information links
- [x] `/catalog/api-label/1.0.0` - Page loads
- [x] `/catalog/api-label/2.0.0` - Page loads
- [x] `/catalog/api-webhooks` - Page loads, shows operations
- [x] `/catalog/api-interplanetary` - Page loads
- [x] `/catalog/api-tracking` - Page loads
- [x] `/catalog/api-ai-cargo` - Page loads
- [x] `/catalog/api-fleet-ops` - Title "Fleet Operations API"
- [x] `/catalog/api-fleet-ops/v3` - Page loads, shows version selector
- [x] `/catalog/api-fleet-ops/v2` - Page loads
- [x] `/catalog/api-fleet-ops/v1` - Page loads
- [x] `/catalog/api-cargo-containers` - Page loads
- [x] `/catalog/api-docs` - Page loads

## Auth-Protected Pages

- [x] `/only-members` - Returns HTTP 401 when unauthenticated
- [x] `/vip-lounge` - Returns HTTP 401 when unauthenticated
- [x] Premium Guides sidebar section hidden when unauthenticated (display: 'auth')
- [x] "Only Members" nav link hidden when unauthenticated (display: 'auth')

## HTTP Redirects

- [x] `/api-shipments/create-shipment` → `/api-shipments/shipment-management` (301)
- [x] `/api-shipments/get-rates` → `/api-shipments/rates-and-billing` (301)
- [x] `/api-shipments/track-shipment` → `/api-shipments/tracking-and-notifications` (301)

## 404 / Error States

- [x] `/this-page-does-not-exist-at-all` - Custom NotFound "Lost in Deep Space" heading
- [x] `/this-page-does-not-exist-at-all` - Title contains "404"
- [x] `/this-page-does-not-exist-at-all` - Shows "404" text
- [x] `/this-page-does-not-exist-at-all` - "Return to Base Station" button links to /
- [x] `/this-page-does-not-exist-at-all` - "Browse Star Charts" button links to /documentation

## Status Page Navigation

- [x] API sidebar contains "System Status" link (inserted via navigationRules)

## SPA / Client-Side Navigation

- [x] Clicking Documentation nav link navigates (SPA)
- [x] Documentation → API Reference (click Shipments link)
- [x] API Reference → Catalog (click API Catalog link)
- [x] document.title updates after SPA navigation
- [x] Logo click from documentation returns to home

## Notes

- Playwright config in `/playwright.config.ts` uses baseURL `http://localhost:4321`
- Tests in `e2e/` directory: landing.spec.ts, docs.spec.ts, api-reference.spec.ts, catalog.spec.ts,
  navigation.spec.ts, protected.spec.ts
- Total: 125 tests, all passing (Chromium, headless)
- API Playground test uses test.skip() if Try-it button not visible (requires auth interaction)
- Auth-protected pages (/only-members, /vip-lounge) return HTTP 401 when unauthenticated
- Sidebar URL slugs use hyphen-without-ampersand form (e.g. `rates-billing` in sidebar, but
  `rates-and-billing` from redirect target)
- `/status` is a link in the API sidebar (inserted via navigationRules) but not a standalone
  server-prerendered route
