# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Commands

- `npm run dev` - Start development server (Next.js on localhost:3000)
- `npm run build` - Production build
- `npm run lint` - Run ESLint
- `npx shadcn add <component>` - Add shadcn/ui components

## Architecture

This is a Next.js 16 SaaS app using the App Router with React 19, TypeScript, and Tailwind CSS v4.

**Backend/Auth:** Supabase (`@supabase/ssr` + `@supabase/supabase-js`) for authentication and database.

**UI:** shadcn/ui (radix-nova style) with Radix UI primitives, Lucide icons, and the `cn()` utility from `lib/utils.ts` for merging Tailwind classes (`clsx` + `tailwind-merge`).

**Styling:** Tailwind CSS v4 with CSS-based config (no `tailwind.config.ts`). Theme variables are defined in `app/globals.css` using CSS custom properties with oklch colors. Dark mode uses the `.dark` class strategy.

**Path aliases:** `@/*` maps to the project root (e.g., `@/components/ui/button`, `@/lib/utils`).

**Fonts:** Geist Sans and Geist Mono loaded via `next/font/google` in `app/layout.tsx`.

## Key Conventions

- All components use RSC (React Server Components) by default; add `"use client"` only when needed
- UI primitives live in `components/ui/` (managed by shadcn, avoid manual edits)
- Shared utilities go in `lib/`
