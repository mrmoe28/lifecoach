# LifeCoach - Quick Reference Guide

## 🚀 Quick Start

### Development Commands
```bash
npm run dev          # Start development server (localhost:3000)
npm run build        # Production build
npm start            # Start production server
npm run lint         # Run ESLint
```

### Add UI Components
```bash
npx shadcn@latest add button
npx shadcn@latest add form
npx shadcn@latest add input
npx shadcn@latest add card
npx shadcn@latest add dialog
```

---

## 📁 Project Structure Quick Map

```
src/
├── app/                    # Next.js App Router
│   ├── layout.tsx         # Root layout (fonts, metadata)
│   ├── page.tsx           # Homepage
│   ├── globals.css        # Global styles + Tailwind
│   └── api/               # API routes (create as needed)
├── components/
│   ├── ui/                # ShadCN components (auto-generated)
│   ├── features/          # Feature-specific components
│   └── layouts/           # Layout components
├── lib/
│   └── utils.ts           # Utility functions (cn, etc.)
├── hooks/                 # Custom React hooks
├── types/                 # TypeScript type definitions
└── providers/             # Context providers
```

---

## 🎨 Component Templates

### Server Component (Default)
```typescript
// app/dashboard/page.tsx
import { Metadata } from 'next'

export const metadata: Metadata = {
  title: 'Dashboard',
  description: 'User dashboard',
}

export default async function DashboardPage() {
  // Server-side data fetching
  const data = await fetch('...')

  return (
    <div className="container mx-auto p-6">
      <h1 className="text-3xl font-bold">Dashboard</h1>
    </div>
  )
}
```

### Client Component
```typescript
// components/features/counter.tsx
'use client'

import { useState } from 'react'
import { Button } from '@/components/ui/button'

export function Counter() {
  const [count, setCount] = useState(0)

  return (
    <Button onClick={() => setCount(count + 1)}>
      Count: {count}
    </Button>
  )
}
```

### Form with Validation
```typescript
'use client'

import { zodResolver } from '@hookform/resolvers/zod'
import { useForm } from 'react-hook-form'
import { z } from 'zod'
import { Button } from '@/components/ui/button'
import { Form, FormControl, FormField, FormItem, FormLabel, FormMessage } from '@/components/ui/form'
import { Input } from '@/components/ui/input'

const schema = z.object({
  email: z.string().email(),
  password: z.string().min(8),
})

export function LoginForm() {
  const form = useForm<z.infer<typeof schema>>({
    resolver: zodResolver(schema),
    defaultValues: { email: '', password: '' },
  })

  function onSubmit(values: z.infer<typeof schema>) {
    console.log(values)
  }

  return (
    <Form {...form}>
      <form onSubmit={form.handleSubmit(onSubmit)} className="space-y-4">
        <FormField
          control={form.control}
          name="email"
          render={({ field }) => (
            <FormItem>
              <FormLabel>Email</FormLabel>
              <FormControl>
                <Input {...field} type="email" />
              </FormControl>
              <FormMessage />
            </FormItem>
          )}
        />
        <Button type="submit">Submit</Button>
      </form>
    </Form>
  )
}
```

---

## 🎯 Common Tasks

### Add a New Page
```bash
# Create a new page file
touch src/app/about/page.tsx

# Pages are auto-routed:
# app/about/page.tsx → /about
# app/blog/[slug]/page.tsx → /blog/:slug
```

### Add API Route
```typescript
// app/api/users/route.ts
import { NextRequest, NextResponse } from 'next/server'

export async function GET(request: NextRequest) {
  return NextResponse.json({ message: 'Hello' })
}

export async function POST(request: NextRequest) {
  const body = await request.json()
  return NextResponse.json({ received: body })
}
```

### Add Loading State
```typescript
// app/dashboard/loading.tsx
export default function Loading() {
  return <div>Loading...</div>
}
```

### Add Error Boundary
```typescript
// app/dashboard/error.tsx
'use client'

export default function Error({
  error,
  reset,
}: {
  error: Error & { digest?: string }
  reset: () => void
}) {
  return (
    <div>
      <h2>Something went wrong!</h2>
      <button onClick={() => reset()}>Try again</button>
    </div>
  )
}
```

---

## 🔧 Environment Variables

```bash
# .env.local (gitignored)
DATABASE_URL=postgresql://...
NEXT_PUBLIC_APP_URL=http://localhost:3000
NEXTAUTH_SECRET=your-secret-here
NEXTAUTH_URL=http://localhost:3000
```

**Important:**
- Variables starting with `NEXT_PUBLIC_` are exposed to the browser
- Other variables are server-side only
- Never commit `.env.local` to git
- Update `.env.example` with new variables (without values)

---

## 🎨 Tailwind CSS Cheat Sheet

### Layout
```tsx
<div className="container mx-auto px-4">        // Centered container
<div className="grid grid-cols-3 gap-4">        // Grid layout
<div className="flex items-center justify-between"> // Flexbox
```

### Spacing
```tsx
p-4      // padding: 1rem
m-4      // margin: 1rem
px-4     // padding-left/right: 1rem
py-4     // padding-top/bottom: 1rem
space-y-4 // gap between children
```

### Typography
```tsx
text-sm text-base text-lg text-xl text-2xl text-3xl
font-normal font-medium font-semibold font-bold
text-gray-900 dark:text-gray-100
```

### Responsive
```tsx
sm:text-lg md:text-xl lg:text-2xl xl:text-3xl
// sm: 640px, md: 768px, lg: 1024px, xl: 1280px
```

---

## 🧪 Testing (Coming Soon)

```bash
# Unit tests
npm run test

# E2E tests
npm run test:e2e

# Test coverage
npm run test:coverage
```

---

## 📦 Useful Imports

```typescript
// Next.js
import Image from 'next/image'
import Link from 'next/link'
import { redirect } from 'next/navigation'
import { notFound } from 'next/navigation'

// React
import { useState, useEffect } from 'react'

// ShadCN Components
import { Button } from '@/components/ui/button'
import { Input } from '@/components/ui/input'
import { Form } from '@/components/ui/form'

// Forms
import { useForm } from 'react-hook-form'
import { zodResolver } from '@hookform/resolvers/zod'
import { z } from 'zod'

// Utils
import { cn } from '@/lib/utils'
```

---

## 🐛 Common Issues & Solutions

### Issue: "Module not found"
**Solution:** Check import paths use `@/` alias
```typescript
// ✅ Correct
import { Button } from '@/components/ui/button'

// ❌ Wrong
import { Button } from '../components/ui/button'
```

### Issue: Hydration mismatch
**Solution:** Use `useEffect` for client-only code
```typescript
'use client'
import { useEffect, useState } from 'react'

export function ClientOnly() {
  const [mounted, setMounted] = useState(false)

  useEffect(() => {
    setMounted(true)
  }, [])

  if (!mounted) return null

  return <div>{/* client-only content */}</div>
}
```

### Issue: "Cannot use useState in Server Component"
**Solution:** Add `'use client'` directive at top of file
```typescript
'use client'

import { useState } from 'react'
// ... rest of component
```

---

## 🔗 Useful Links

- **Next.js Docs**: https://nextjs.org/docs
- **React Docs**: https://react.dev
- **ShadCN UI**: https://ui.shadcn.com
- **Tailwind CSS**: https://tailwindcss.com
- **TypeScript**: https://www.typescriptlang.org
- **Zod**: https://zod.dev

---

## 📋 Git Workflow

```bash
# Create feature branch
git checkout -b feature/add-dashboard

# Make changes, then:
git add .
git commit -m "feat: add user dashboard"

# Push to GitHub
git push origin feature/add-dashboard

# Create PR on GitHub
# After approval, merge to main
```

### Commit Message Format
```
feat: add new feature
fix: bug fix
docs: documentation changes
style: formatting changes
refactor: code refactoring
test: add tests
chore: maintenance tasks
```

---

## 🚀 Deployment Checklist

- [ ] All tests passing
- [ ] ESLint errors fixed
- [ ] TypeScript errors resolved
- [ ] Build successful (`npm run build`)
- [ ] Environment variables configured in Vercel
- [ ] Database migrations run
- [ ] Production URL updated in `.env`

---

*Quick Reference v1.0.0 - Updated October 19, 2025*
