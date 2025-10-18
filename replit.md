# Inventory Management System

A professional inventory management system built with React, Express, and Google Sheets integration.

## Overview

This application provides comprehensive inventory tracking with three main modules:

1. **Inventory Management** - Add and view inventory items with detailed information
2. **Stock Management** - Track stock additions to inventory items
3. **Issue Tracking** - Record items issued to departments and staff

All data is automatically synced to Google Sheets for backup and external access.

## Tech Stack

### Frontend
- React 18 with TypeScript
- Wouter for routing
- TanStack Query for data fetching
- React Hook Form with Zod validation
- Shadcn UI components
- Tailwind CSS for styling
- Lucide React icons

### Backend
- Express.js
- In-memory storage (MemStorage)
- Google Sheets API integration
- TypeScript

## Project Structure

```
client/
├── src/
│   ├── components/
│   │   ├── ui/ (Shadcn components)
│   │   ├── app-sidebar.tsx (Navigation sidebar)
│   │   ├── theme-provider.tsx (Dark/light mode)
│   │   ├── theme-toggle.tsx (Theme switcher)
│   │   ├── sync-indicator.tsx (Google Sheets sync status)
│   │   ├── stats-cards.tsx (Dashboard statistics)
│   │   ├── empty-state.tsx (Empty states)
│   │   ├── inventory-table.tsx (Inventory list table)
│   │   └── add-stock-dialog.tsx (Stock addition modal)
│   ├── pages/
│   │   ├── inventory-list.tsx (Main inventory view)
│   │   ├── add-inventory.tsx (Add new items)
│   │   └── issue-items.tsx (Issue items to departments)
│   └── App.tsx (Main app with sidebar layout)
server/
├── routes.ts (API endpoints)
├── storage.ts (In-memory storage implementation)
└── sheets.ts (Google Sheets integration)
shared/
└── schema.ts (Shared TypeScript types and Zod schemas)
```

## Features

### Inventory Items
Each item includes:
- Item Name, Quantity, Company, Model, Serial Number
- Bill Number, Date of Purchase, Warranty Date
- AMC/CMC status, Item Picture, Remarks

### Stock Management
- Add stock quantities to existing items
- View current vs available stock
- Stock history tracking

### Issue Management
- Issue items to departments
- Track staff members receiving items
- Automatic stock deduction
- Issue history

### Google Sheets Integration
- Real-time sync of all inventory data
- Separate sheets for inventory, stock entries, and issues
- Automatic updates on data changes

## Data Model

### Inventory Items
- id, itemName, qty, company, model, serialNo
- billNo, dateOfPurchase, warrantyUpto, amcCmc
- itemPic (base64), remarks, createdAt

### Stock Entries
- id, itemId (ref), quantityAdded, addedAt

### Issue Records
- id, itemId (ref), department, staffName
- quantityIssued, issuedAt

## Design System

The application follows Material Design 3 principles adapted for enterprise use:

- **Colors**: Blue primary (217 91% 50/60%), professional grays
- **Typography**: Inter font family throughout
- **Spacing**: Consistent 4px-based spacing scale
- **Components**: Clean, data-focused layouts with subtle shadows
- **Dark Mode**: Full support with optimized colors

## API Endpoints

### Inventory
- GET `/api/inventory` - List all items with stock details
- POST `/api/inventory` - Create new item
- POST `/api/sync` - Trigger Google Sheets sync

### Stock
- POST `/api/stock` - Add stock to item

### Issues
- POST `/api/issues` - Issue item to department

## Development

The app uses in-memory storage for fast prototyping. All CRUD operations go through the storage interface in `server/storage.ts`.

### Workflow
1. Start application: `npm run dev`
2. Frontend runs on Vite dev server
3. Backend Express server handles API requests
4. Google Sheets sync happens automatically on data changes

## User Preferences

- Clean, professional enterprise design
- Data-first approach with clear scanability
- Minimal clicks for common operations
- Comprehensive validation and error handling
- Real-time sync status visibility
