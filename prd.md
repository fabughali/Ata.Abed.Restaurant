# Ata Abed Restaurant — Product Requirements Document (PRD)

## 1. Overview

Ata Abed Restaurant (مطعم عطـا عبد) is a bilingual restaurant platform for mobile, tablet, and web. The current public release focuses on brand presence: splash, visual landing gallery, and a food blog experience, with foundation ready for ordering, kitchen, cashier, delivery, inventory, operator, and owner flows.

## 2. Target Users

| Role | Description |
|------|-------------|
| Guest | Browses landing and blog without account |
| Customer | Places orders, tracks delivery, earns rewards (planned) |
| Kitchen | Views incoming orders, updates preparation status (planned) |
| Cashier | Manages POS and payments (planned) |
| Delivery | Accepts and delivers orders (planned) |
| Inventory | Manages stock levels (planned) |
| Staff | Attendance and shifts (planned) |
| Operator | Day-to-day management, reports, finance (planned) |
| Owner | Financial oversight and profit splits (planned) |
| Admin | System-wide configuration (planned) |
| Support | Customer support tickets (planned) |
| Marketing | Campaign management (planned) |

## 3. Current Release Scope

### 3.1 Splash
- Brand logo, English and Arabic names
- Theme toggle
- Precaches landing images
- Auto-navigates to landing after load + 3 seconds

### 3.2 Landing (Home)
- Vertical PageView gallery
- Images: falafel, snacks, drinks, containers, salads
- Full width, preserved aspect ratio
- Side page indicators and scroll hint
- App bar title + drawer

### 3.3 Blog
- Horizontal PageView
- Images: burger, fatteh, hummus
- Auto-scroll every 5 seconds
- Manual swipe and chevron navigation
- Dot indicators only
- App bar title + drawer

### 3.4 Navigation & Localization
- Drawer destinations: Home, Blog
- Language switcher: Arabic (default) / English
- All UI strings via ARB / AppLocalizations
- No bottom navigation bar

## 4. Order Types (Planned)

- Dine-in
- Takeaway
- Delivery
- Plated Delivery (returnable plate deposit)

## 5. Financial Model (JOD) — Planned

| Constant | Value |
|----------|-------|
| Currency | JOD |
| Owner monthly minimum | 300 JOD |
| Operator fixed salary | 450 JOD |
| Surplus split | 50% operator / 50% owner |
| Default plate deposit | 10 JOD |
| Plate return reminder | 60 minutes |

## 6. Revenue Tracking Rules

- Food sales → profit calculation
- Tips → isolated tip ledger (not profit)
- Plate deposits → temporary liability (not profit)

## 7. Tech Stack

- Flutter (web, mobile, tablet)
- Riverpod (state management)
- GoRouter (navigation)
- Material 3 (design system)
- Google Fonts (Playfair Display, Noto Sans Arabic)
- Localization: Arabic default (RTL) + English
- Supabase planned for backend

## 8. Brand Tokens

| Token | Hex |
|-------|-----|
| Falafel Gold | `#C98A42` |
| Olive Green | `#6E6A35` |
| Cream | `#F9F6F0` |
| Espresso | `#2B211A` |

## 9. Acceptance Notes (Current)

- Splash has no app bar
- Landing and Blog show app bar with menu → drawer
- Drawer header must not overflow bilingual brand text
- Blog shows dots only (no numeric page counter)
- Language switch updates UI and text direction
