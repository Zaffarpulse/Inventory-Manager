# Inventory Management System - Design Guidelines

## Design Approach: Enterprise Utility System

**Selected Framework:** Material Design 3 adapted for data-intensive enterprise applications, drawing inspiration from Linear's clean aesthetics and Notion's form usability.

**Design Principles:**
- Data clarity and scanability above all
- Streamlined workflows with minimal clicks
- Professional, trustworthy appearance for business use
- Efficient form completion and data entry
- Clear visual hierarchy between sections

---

## Core Design Elements

### A. Color Palette

**Dark Mode (Primary)**
- Background: 222 14% 10% (deep charcoal)
- Surface: 222 14% 14% (elevated panels)
- Surface Variant: 222 12% 18% (cards, inputs)
- Primary: 217 91% 60% (vibrant blue for CTAs)
- Primary Hover: 217 91% 55%
- Success: 142 71% 45% (stock additions)
- Warning: 38 92% 50% (low stock alerts)
- Danger: 0 84% 60% (item issues)
- Text Primary: 0 0% 98%
- Text Secondary: 0 0% 71%
- Border: 222 10% 25%

**Light Mode**
- Background: 0 0% 100%
- Surface: 0 0% 98%
- Surface Variant: 220 14% 96%
- Primary: 217 91% 50%
- Text Primary: 222 47% 11%
- Text Secondary: 215 14% 34%
- Border: 220 13% 91%

### B. Typography

**Font Stack:** Inter (via Google Fonts CDN) for all text
- Display/Headers: 600 weight, tight letter-spacing (-0.02em)
- Body: 400 weight, relaxed line-height (1.6)
- Labels: 500 weight, 0.875rem
- Table Data: 400 weight, 0.875rem, tabular-nums for numbers

**Scale:**
- H1 (Page Title): text-3xl (1.875rem), font-semibold
- H2 (Section Headers): text-xl (1.25rem), font-semibold
- H3 (Card Headers): text-lg (1.125rem), font-medium
- Body: text-base (1rem)
- Small/Meta: text-sm (0.875rem)

### C. Layout System

**Spacing Primitives:** Use Tailwind units of 2, 4, 6, and 8 exclusively
- Component padding: p-6
- Card spacing: space-y-4
- Form field gaps: gap-4
- Section margins: mb-8
- Page container: max-w-7xl mx-auto px-6

**Grid System:**
- Form layouts: 2-column on desktop (md:grid-cols-2), single on mobile
- Table views: Full-width responsive tables
- Dashboard cards: 3-column grid (lg:grid-cols-3) for summary stats

### D. Component Library

**Navigation**
- Sidebar: Fixed left navigation (w-64) with icon + label menu items
- Active state: Primary color background with rounded corners
- Section separators: Subtle border-t with text-secondary labels

**Forms & Inputs**
- Text inputs: h-11, rounded-lg, border-2 transition on focus
- Focus state: Primary color border, subtle ring
- Dropdowns: Custom-styled select with chevron icon (Heroicons)
- Date pickers: Native input with calendar icon prefix
- File upload: Drag-and-drop zone with preview for Item Pic
- Required fields: Red asterisk, inline validation

**Data Tables**
- Sticky header row with sort indicators
- Alternating row backgrounds for scanability
- Hover state: Subtle surface-variant highlight
- Action buttons: Icon-only in rightmost column
- Pagination: Bottom-aligned with page numbers + arrows
- Search bar: Top-right with magnifying glass icon

**Buttons**
- Primary: Filled with primary color, h-10, px-6, rounded-lg
- Secondary: Outline with border-2, hover fills background
- Icon buttons: Square (w-10 h-10), rounded-lg
- Destructive: Red background for delete actions

**Cards**
- Background: surface-variant
- Border: None (elevation through background contrast)
- Padding: p-6
- Rounded: rounded-xl
- Shadow: Minimal, shadow-sm only

**Modals/Dialogs**
- Backdrop: Blurred background with opacity-90
- Content: max-w-2xl, rounded-xl, shadow-xl
- Header: Borderless, pb-4 with close icon
- Footer: Sticky bottom with action buttons right-aligned

**Status Indicators**
- Stock levels: Green (adequate), yellow (low), red (out)
- Warranty status: Badge with rounded-full, px-3, py-1
- AMC/CMC: Toggle switch with label

**Icons:** Heroicons (outline style) via CDN for all UI icons
- Navigation: 24px icons
- Table actions: 20px icons  
- Form prefixes: 20px icons in text-secondary

### E. Page-Specific Layouts

**Inventory List (Main View)**
- Top bar: "Add Item" primary button + search input + filters
- Stats cards row: Total Items, In Stock, Issued, Low Stock (3-column grid)
- Main table: Full-width with all columns, sortable headers
- Empty state: Centered illustration with "Add your first item" CTA

**Add Inventory Form**
- Two-column layout with logical grouping
- Left column: Item details (Name, Company, Model, Serial)
- Right column: Purchase info (Bill, Date, Warranty, AMC/CMC)
- Full-width: Qty, Item Pic upload, Remarks textarea
- Sticky footer with Cancel + Save buttons

**Add Stock Modal**
- Dropdown: Select from existing inventory items (searchable)
- Auto-populate: Show item details below selection
- Quantity input: Large, centered number input with +/- buttons
- Summary card: Item details + new quantity preview

**Issue Items View**
- Item selection: Dropdown filtered by available stock
- Auto-display: Current stock quantity, item details in card
- Issue details: Department dropdown + Staff name input
- Issue quantity: Number input with max validation
- Confirmation: Summary before final issue

**Google Sheets Sync Indicator**
- Fixed bottom-right: Small badge showing sync status
- States: Syncing (spinner), Synced (checkmark), Error (alert)
- Click to view: Last sync timestamp in tooltip

### F. Animations

Use sparingly:
- Form validation: Shake animation for errors (300ms)
- Table row hover: Smooth background transition (200ms)
- Modal entry: Fade + scale (250ms ease-out)
- Button interactions: Built-in browser states only

---

## Images

**No hero image required** - This is a utility application focused on data management.

**Item Pictures:**
- Displayed as thumbnails (96x96px) in table view
- Click to expand in lightbox modal
- Upload preview: 240x240px in form
- Placeholder: Icon with dashed border for empty state

**Empty States:**
- Use simple line illustrations (not photos) for "No items" states
- Minimalist, single-color illustrations matching primary palette