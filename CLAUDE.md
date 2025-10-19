# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

LifeCoach is a Next.js 15 application using React 19, built with the App Router architecture and TypeScript in strict mode. The project follows 2025 best practices with Server Components as the default pattern.

## Commands

### Development
```bash
npm run dev          # Start development server at localhost:3000
npm run build        # Production build (no Turbopack)
npm start            # Start production server
npm run lint         # Run ESLint
```

### Adding UI Components
```bash
npx shadcn@latest add [component-name]    # Add ShadCN components
```

## Architecture

### Next.js 15 App Router Structure
- **Server Components by Default**: All components in `src/app/` and `src/components/` are Server Components unless marked with `'use client'`
- **Typed Routes Enabled**: `next.config.ts` has `typedRoutes: true`, providing type-safe navigation with autocomplete
- **Path Aliases**: `@/*` maps to `src/*` for imports

### Component Organization
```
src/components/
├── ui/              # ShadCN components (DO NOT modify manually - regenerate via CLI)
├── features/        # Feature-specific components
└── layouts/         # Layout components
```

### ShadCN UI Integration
- **Style**: "new-york" variant
- **Base Color**: "neutral"
- **Icon Library**: lucide-react
- **RSC Enabled**: Components support React Server Components
- **Aliases**: Pre-configured for `@/components`, `@/lib/utils`, `@/hooks`

### TypeScript Configuration
- **Strict Mode**: Enabled
- **Path Mapping**: `@/*` → `./src/*`
- **Target**: ES2017
- Build errors are NOT ignored - all type errors must be fixed

### Next.js Configuration (next.config.ts)
- **TypeScript Errors**: NOT ignored (`ignoreBuildErrors: false`)
- **ESLint Errors**: NOT ignored (`ignoreDuringBuilds: false`)
- **Typed Routes**: Enabled for type-safe `Link` and `useRouter`
- **No Turbopack in Production**: Build scripts do not use `--turbopack` flag for maximum compatibility

### Form Handling Pattern
Forms use React Hook Form + Zod for validation:
- `react-hook-form` (v7.65.0)
- `@hookform/resolvers` for Zod integration
- `zod` (v4.1.12) for schema validation
- ShadCN Form components provide accessible form UI

### Styling
- **Tailwind CSS 4**: Configured with PostCSS
- **CSS Variables**: Enabled for theming
- **Global Styles**: `src/app/globals.css`
- **Utility Function**: `cn()` in `src/lib/utils.ts` for className merging

## Environment Variables

Template in `.env.example`:
- `DATABASE_URL` - Database connection string (ready for NeonDB)
- `NEXT_PUBLIC_APP_URL` - Application URL
- Authentication and API key placeholders

## Key Patterns

### Server vs Client Components
- Use Server Components for data fetching, static content, and SEO
- Only add `'use client'` when you need:
  - Browser APIs (localStorage, window)
  - Event handlers (onClick, onChange)
  - React hooks (useState, useEffect)
  - Third-party libraries requiring client runtime

### Font Loading
- Uses `next/font/google` with Geist and Geist Mono fonts
- Font variables are applied to root layout via CSS variables

### Metadata
Export `metadata` object from page components for SEO:
```typescript
export const metadata: Metadata = {
  title: "Page Title",
  description: "Page description",
}
```

## Deployment

- **Platform**: Vercel (configured)
- **Repository**: https://github.com/mrmoe28/lifecoach.git
- **Database**: Ready for NeonDB integration via Vercel integration

## Important Notes

- **No Turbopack in Production**: The project deliberately avoids Turbopack in production builds for maximum compatibility
- **Strict Type Checking**: All TypeScript and ESLint errors must be resolved before builds succeed
- **ShadCN Component Updates**: Do not manually edit files in `src/components/ui/` - regenerate via CLI
- **CONTEXT.md**: Contains project status, architecture decisions, and development history - update when making significant changes
