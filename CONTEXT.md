# LifeCoach - Project Context

## Current Project State

### Tech Stack
- **Framework**: Next.js 15.5.3 (App Router)
- **React**: 19.1.1
- **TypeScript**: 5.9.2
- **Styling**: Tailwind CSS 4.1.13
- **UI Components**: ShadCN UI (Neutral theme)
- **Deployment**: Ready for Vercel
- **Database**: Ready for NeonDB integration

### Project Structure
```
lifecoach/
├── src/
│   ├── app/                    # App Router (Next.js 13+)
│   │   ├── layout.tsx         # Root layout
│   │   ├── page.tsx           # Homepage
│   │   ├── favicon.ico        # Favicon
│   │   └── globals.css        # Global styles
│   ├── components/
│   │   ├── ui/                # ShadCN components
│   │   │   ├── button.tsx
│   │   │   ├── form.tsx
│   │   │   ├── input.tsx
│   │   │   └── label.tsx
│   │   ├── features/          # Feature-specific components
│   │   └── layouts/           # Layout components
│   ├── lib/
│   │   └── utils.ts           # Utility functions
│   ├── hooks/                 # Custom React hooks
│   ├── types/                 # TypeScript definitions
│   ├── providers/             # Context providers
│   └── styles/                # Additional styles
├── public/                    # Static assets
├── .env.local                 # Local environment variables
├── .env.example               # Environment template
├── next.config.ts             # Next.js configuration
├── tailwind.config.ts         # Tailwind configuration
└── components.json            # ShadCN configuration
```

## Configuration Highlights

### Next.js Config (next.config.ts)
- TypeScript build errors: **NOT ignored** (strict mode)
- ESLint build errors: **NOT ignored** (strict mode)
- Typed Routes: **Enabled** for type-safe navigation
- Turbopack: Configured for development (not production)
- SVG support via @svgr/webpack

### Environment Variables
- `NEXT_PUBLIC_APP_URL`: Application URL (default: http://localhost:3000)
- Ready for database connection string
- Ready for authentication secrets
- Ready for API keys

## Current Status

### ✅ Completed
1. Project initialization with Next.js 15
2. TypeScript and ESLint setup
3. ShadCN UI integration with essential components
4. Proper Next.js Pro project structure
5. Environment files configuration
6. Git repository initialization
7. Next.js config optimized for production

### 🔄 Ready for Next Steps
1. Connect to GitHub repository
2. Deploy to Vercel
3. Integrate NeonDB database
4. Add authentication (NextAuth/Clerk)
5. Build core features

## Architecture Decisions

### Why Server Components by Default?
Following Next.js 15 best practices, all components are Server Components unless they need client-side interactivity. This provides:
- Better performance
- Smaller client bundles
- SEO optimization
- Reduced hydration

### Why ShadCN UI?
- Accessible components out of the box
- Full customization control
- TypeScript native
- Integrates perfectly with Tailwind
- No runtime overhead (copy-paste approach)

### Why Typed Routes?
Enabled `typedRoutes: true` in next.config.ts for:
- Type-safe navigation
- Autocomplete for routes
- Catch routing errors at build time

## Development Workflow

### Getting Started
```bash
# Install dependencies (already done)
npm install

# Run development server
npm run dev

# Run linting
npm run lint

# Build for production
npm run build
```

### Adding New Components
```bash
# Add ShadCN components as needed
npx shadcn@latest add [component-name]
```

## Known Issues
None currently.

## Next Steps
1. Connect to GitHub repository: https://github.com/mrmoe28/lifecoach.git
2. Test production build
3. Deploy to Vercel
4. Set up database (NeonDB)
5. Begin feature development

## Documentation

### Available Documentation Files
- **README.md**: Quick start guide and basic information
- **CONTEXT.md** (this file): Project state, architecture, and development context
- **FEATURES.md**: Comprehensive feature documentation and roadmap
- **CLAUDE.md**: Claude Code guidelines and development standards
- **.env.example**: Environment variable template

## Notes
- Project follows Next.js Pro 2025 standards
- All ESLint rules enforced
- TypeScript strict mode enabled
- No Turbopack in production builds for maximum compatibility
- See FEATURES.md for detailed feature documentation and roadmap
