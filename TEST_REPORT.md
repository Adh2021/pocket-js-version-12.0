# PocketJS Clean Rewrite v2 — Fix Report

## Fixed
- Coding toolbar is always visible.
- Toolbar remains full width on mobile.
- Editor reserves space so code is not hidden beneath it.
- HTML tag and attribute autocomplete now supports empty prefixes and continued typing.
- CSS property and value autocomplete now supports empty prefixes and continued typing.
- JavaScript keyword, snippet, and member autocomplete remains enabled.
- Service-worker cache version changed so the repaired build replaces the old one.

## Automated checks
- app.bundle.js syntax: PASS
- service-worker.js syntax: PASS
- coding toolbar visibility: PASS
- HTML completion source: PASS
- CSS completion source: PASS
- JavaScript completion source: PASS
- ZIP integrity: PASS

## Physical iPhone check still required
- Exact relationship between the toolbar and the real iOS software keyboard.
