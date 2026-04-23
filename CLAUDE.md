# Zuma SKU Search — Agent Context

Standalone cross-entity SKU search (spawned from `stock-inventory-dashboard`).

## Architecture

```
Browser (GitHub Pages)
  └─ index.html (single-file HTML+CSS+JS, no external libs)
       └─ fetchAPI() → https://srv1346756.hstgr.cloud
```

Shared backend dengan semua Zuma dashboard lain. Same API key.

## Key constants

- `API_BASE` = `https://srv1346756.hstgr.cloud`
- `API_KEY` = `97d25067-a2ca-44ba-ac5b-61539b627271`
- Deploy: `https://database-zuma.github.io/zuma-skusearch-dashboard/`

## API endpoints used

- `/api/stock` → `allData[entity].warehouse` + `allData[entity].retail`
- `/api/stock/consignment` → `consignmentStockData.data`
- `/api/store-areas` → `storeAreaMap` (untuk kolom Area di retail/consignment detail)

## Feature scope

**Included** (dari master dashboard):
- `searchSKUGlobal()` — 4-entity cross-search logic
- `renderSkuSearchResults()` — 4-table grid per hasil
- Autocomplete (showSkuAutocomplete, selectSuggestion)
- `getAreaFromStore()` — area lookup fallback

**Excluded (dibuang biar standalone lebih ringan):**
- "Selected SKUs chips" / `_selectedGlobalSkus` — multi-SKU collection feature
- Live-as-you-type dual-mode. Sekarang autocomplete tetap on-type, Enter = full search.

## Safe edit rules

- Vanilla JS only
- Test in browser before commit
- Kalau tambah fitur baru, cek master dashboard dulu apakah udah ada versi yang mirip
