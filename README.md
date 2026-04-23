# Zuma SKU Search

Cross-entity SKU search standalone — cari 1 SKU sekaligus di 4 entity (DDD/LJBB/MBB/UBB) lintas Warehouse, Retail, dan Consignment.

## URL
- Production: https://database-zuma.github.io/zuma-skusearch-dashboard/

## Stack
- Vanilla HTML + CSS + JS (single-file, ~35KB)
- Backend: shared API `srv1346756.hstgr.cloud`
- Deploy: GitHub Pages (auto from `main`)

## Features
- Autocomplete (min 3 karakter) dari semua data stok
- Search by SKU / Kode / Kode Kecil / Nama Barang (min 2 karakter)
- 4 tabel per hasil SKU:
  1. Ringkasan stok per entity (Warehouse/Retail/Consign/Total)
  2. Warehouse detail (per WH + entity)
  3. Retail detail (toko + area + entity)
  4. Consignment detail (outlet + area + entity)
- KPI ringkasan: SKU ditemukan, Total WH/Retail/Consign, Grand Total

## API endpoints used
- `/api/stock` — warehouse + retail stock per entity
- `/api/stock/consignment` — consignment stock
- `/api/store-areas` — store → area mapping (buat kolom Area)

## Source
Dipisahkan dari `stock-inventory-dashboard/dashboard_inventory.html` (fungsi `searchSKUGlobal`, `renderSkuSearchResults`, autocomplete).
