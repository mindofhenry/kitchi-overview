# Kitchi 🌿
**A mobile-first food waste reduction app — built solo from zero to TestFlight.**

> *"What can I actually make with what I have?"*  
> Kitchi answers that question — and tracks everything in your kitchen so you stop throwing money away.

---

## The Problem

The average American household wastes **$1,500+ in food per year**. Not because people don't care — because they lose track of what they have, forget what's about to expire, and default to takeout when staring at a half-empty fridge.

Existing solutions (meal kits, delivery apps, recipe sites) all assume you start from scratch. Kitchi starts from what you already own.

---

## What Kitchi Does

Kitchi is a pantry-first cooking companion. It gives users a real-time view of their kitchen inventory, predicts expiration dates using USDA shelf life data, surfaces recipes built around what's about to go bad, and tracks the environmental and financial impact of food saved.

**Core flows:**

- **Add items** via receipt photo scan (Claude Haiku OCR), camera-based food recognition, or manual entry
- **Track freshness** with auto-predicted expiration dates drawn from a 612-record USDA FoodKeeper reference database
- **Get recipes** matched to current pantry contents via Spoonacular, with an AI-generated insight layer explaining *why* each recipe fits your inventory
- **Shopping List** that syncs with pantry — items checked off move directly into your food inventory
- **Household sharing** — multiple users share one pantry with role-based access (admin/member), full invite flow, and RLS-enforced data isolation per household
- **Impact tracking** — cumulative CO₂ and dollar savings visualized over time

---

## Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                    iOS (WKWebView / TestFlight)              │
│                                                             │
│   Next.js 16 App Router  ←→  Framer Motion UI              │
│   TypeScript + Tailwind CSS token system                    │
└────────────────────┬────────────────────────────────────────┘
                     │ HTTPS
┌────────────────────▼────────────────────────────────────────┐
│                    Vercel (Edge / Serverless)                │
│                                                             │
│   /api/shelf-life      → Supabase shelf_life_reference      │
│   /api/recipes         → Spoonacular API                    │
│   /api/receipt-scan    → Claude Haiku (structured OCR)      │
│   /api/shopping-lists  → Supabase shopping_list_items       │
│   /api/household/*     → Household + invite management      │
└────────────────────┬────────────────────────────────────────┘
                     │
┌────────────────────▼────────────────────────────────────────┐
│                    Supabase (Postgres + Auth + RLS)          │
│                                                             │
│   pantry_items   shopping_lists   households                │
│   household_members   household_invites                     │
│   shelf_life_reference   impact_events                      │
└─────────────────────────────────────────────────────────────┘
```

---

## Tech Stack

| Layer | Choice | Why |
|---|---|---|
| Framework | Next.js 16 (App Router) | Server components + API routes in one repo; no separate backend needed |
| Platform delivery | WKWebView via TestFlight | Ship to iOS without App Store review cycles during beta |
| Database + Auth | Supabase (Postgres + RLS) | Row-Level Security enforces data isolation at the database layer — no app-level auth bugs can leak data |
| Styling | Tailwind CSS + CSS variable token system | Design token system (`T.*`) makes dark/light mode and theme changes a single-file change |
| Animation | Framer Motion | Declarative spring animations that feel native on iOS |
| Recipe matching | Spoonacular API | Structured recipe database with pantry-based ingredient matching |
| AI parsing | Anthropic Claude Haiku | Cheapest capable model for structured extraction tasks (receipt OCR, food recognition) |
| Email | Resend | Transactional email for household invites; reliable deliverability at low volume |
| Hosting | Vercel | Zero-config Next.js deploys; preview URLs per branch |

---

## Key Technical Decisions

### 1. Single table for pantry + shopping list
Rather than maintaining two separate tables that would need to stay in sync, pantry items and shopping list items live in one `pantry_items` table with a `location` column (`pantry` | `grocery_list`). Checking off a grocery item is a single column update — no data duplication, no sync logic.

### 2. Household-scoped RLS, not user-scoped
All RLS policies join through `household_members` rather than filtering by `user_id` directly. This means a household's food data is shared across all members by default, which matches how real kitchens work. The policy is enforced at the Postgres layer — even a compromised client-side session can't read another household's data.

### 3. Claude Haiku for extraction, Spoonacular for recipes
Early v1 used Claude to generate recipes from scratch. It was expensive, inconsistent, and didn't link to real recipe pages. Replaced with Spoonacular for structured recipe matching + Haiku for a thin insight layer ("why this recipe works with what you have"). Better UX, lower cost, linkable results.

### 4. USDA FoodKeeper as shelf life source
Rather than estimating expiry dates with an LLM (hallucination-prone for food safety data), the app uses a seeded 612-record reference table from USDA FoodKeeper. API routes query it with keyword matching — predictable, auditable, zero inference cost.

### 5. WKWebView over React Native
A native app would add Xcode complexity, App Store review friction, and a separate codebase. WKWebView lets a Next.js app run inside an iOS shell — you get TestFlight distribution, camera access, and a mobile-native feel without the overhead. The right call for a solo beta.

---

## Data Model (simplified)

```sql
-- Core inventory table (pantry + grocery list unified)
pantry_items (
  id, household_id, name, quantity, unit, category,
  location        -- 'pantry' | 'grocery_list'
  predicted_expiry, freshness_confirmed_at, source,
  status          -- 'fresh' | 'expiring_soon' | 'expired'
)

-- Household sharing
households (id, name, created_by)
household_members (household_id, user_id, role)  -- role: 'admin' | 'member'
household_invites (household_id, invite_code, expires_at, used_at)

-- Impact tracking
impact_events (household_id, item_name, category, saved_at, co2_saved_g, value_saved_usd)

-- USDA reference (public read-only, seeded)
shelf_life_reference (food_name, category, days_refrigerator, days_freezer, ...)
```

---

## Current Status

| | |
|---|---|
| **Stage** | Closed beta — distributed via TestFlight |
| **Platform** | iOS (iPhone) |
| **Beta users** | Small cohort; active testing in progress |
| **Public launch** | Not yet — pending beta feedback and final polish |

### What's working end-to-end
- Receipt scanning → pantry population
- Shelf life prediction with USDA data
- Freshness review flow with urgency prompts
- Recipe matching against current inventory
- Household creation, invite, and member management
- Shopping list → pantry checkout flow
- Impact dashboard (CO₂ + $ saved over time)

### What's next
- Household settings UI (member management, rename, transfer admin)
- Spoiling-soon email alerts (Supabase Edge Functions + Resend)
- Recipe favorites / Recipe Book
- Public beta

---

## What I Learned Building This

**On product:** Scope decisions compound. Every "just add this" creates downstream data model, API, and UI debt. The most valuable sessions were the ones spent deciding what *not* to build.

**On architecture:** Data model decisions are load-bearing. The choice between user-scoped and household-scoped RLS had to be right before writing a single API route — retrofitting it later would have required rewriting every query and policy.

**On solo development:** Working with AI coding tools (Claude Code) as a collaborator changes how you think about prompts. Precision in scoping produces precision in output. Vague direction produces vague code. Writing tight specs is a skill.

**On shipping:** TestFlight is a forcing function. Having real users means bugs are real, not theoretical.

---

## Screenshots

> *Coming soon — app is in active TestFlight beta*

| Home | My Food | Recipes |
|---|---|---|
| *(placeholder)* | *(placeholder)* | *(placeholder)* |

| Shopping List | Impact | Household |
|---|---|---|
| *(placeholder)* | *(placeholder)* | *(placeholder)* |

---

## Demo

> 🎥 *Demo video in progress — link will appear here*

---

## About This Repo

This is a **public case study repo** — no source code is included. It documents the product decisions, architecture, and technical approach behind Kitchi for portfolio and discussion purposes.

The working codebase is private. Happy to walk through any part of it in conversation.

---

*Built by Henry — product + engineering, solo, 2025–2026.*  
*Questions or feedback: reach out on [LinkedIn](#) or open an issue here.*
