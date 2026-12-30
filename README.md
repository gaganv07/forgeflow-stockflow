# StockFlow by ForgeFlow

StockFlow is an inventory-management MVP for small manufacturing businesses.

## Features
- Inventory overview with product count, stock units, low-stock count and estimated stock value.
- Product catalogue with add, edit, search, category filtering and deletion.
- Stock-in and stock-out movements with quantity validation and insufficient-stock protection.
- Supplier directory and category value report.
- CSV export.
- Responsive layout for desktop, tablet and mobile.
- Demo data persists in the current browser using localStorage.

## Run
This is a zero-build static application. Open `index.html` in a browser, or deploy the repository to Vercel.

## Important limitations
This is a frontend MVP. Data is stored only in the current browser and is not shared between users or devices. It does not include server-side authentication, a shared database, tenant isolation, backups, or audit-grade transaction guarantees. Do not use it as the system of record for real inventory until a secured backend and database have been implemented and tested.

Sample workspace: ABC Manufacturing (fictional).
