<div align="center">

# 🎯 LifeCoach

**Transform Your Life with AI-Powered Goal Achievement**

![Version](https://img.shields.io/badge/version-0.1.0-blue?style=for-the-badge)
![Next.js](https://img.shields.io/badge/Next.js-15.5.6-black?style=for-the-badge&logo=next.js)
![React](https://img.shields.io/badge/React-19.1.0-61dafb?style=for-the-badge&logo=react)
![TypeScript](https://img.shields.io/badge/TypeScript-5.0-3178c6?style=for-the-badge&logo=typescript)
![License](https://img.shields.io/badge/license-Proprietary-red?style=for-the-badge)

*A comprehensive life coaching platform built with Next.js 15, React 19, and TypeScript. Empower users to achieve their goals, build lasting habits, and track personal growth with AI-powered insights and personalized guidance.*

[Quick Start](#-quick-start) • [Features](#-features) • [Documentation](#-documentation) • [Tech Stack](#️-tech-stack) • [Contributing](#-contributing)

</div>

---

## 📋 Table of Contents

- [Features](#-features)
- [Quick Start](#-quick-start)
- [Documentation](#-documentation)
- [Tech Stack](#️-tech-stack)
- [Project Structure](#-project-structure)
- [Development](#-development)
- [Deployment](#-deployment)
- [Development Standards](#-development-standards)
- [Contributing](#-contributing)
- [Roadmap](#️-roadmap)
- [Support](#-support)
- [License](#-license)

---

## ✨ Features

<div align="center">

### What Makes LifeCoach Different?

| Feature | LifeCoach | Traditional Apps |
|---------|-----------|------------------|
| **AI-Powered Insights** | ✅ Personalized coaching | ❌ Generic advice |
| **Setup Time** | ⚡ 2 minutes | 🐌 30+ minutes |
| **Performance** | 🚀 Lighthouse 90+ | 📊 Variable |
| **Tech Stack** | 🔥 Next.js 15 + React 19 | 🔧 Legacy frameworks |
| **TypeScript** | ✅ 100% coverage | ⚠️ Partial or none |
| **Modern UI** | 🎨 ShadCN + Tailwind 4 | 🎭 Custom/outdated |

</div>

### Current Features (v0.1.0)

- ✅ **Modern Foundation** - Next.js 15 with App Router and React 19 Server Components
- ✅ **Type-Safe** - Full TypeScript strict mode with typed routes
- ✅ **Beautiful UI** - ShadCN UI components with Tailwind CSS 4
- ✅ **Form Validation** - React Hook Form + Zod for robust validation
- ✅ **Performance** - Optimized fonts, images, and code splitting
- ✅ **Developer Experience** - Hot reload, ESLint, and comprehensive documentation
- ✅ **Production Ready** - Configured for Vercel deployment with NeonDB support
- ✅ **Accessible** - WCAG 2.1 compliance target

### Planned Features

- 🔄 **Goal Management** - SMART goals with milestone tracking
- 🔄 **Habit Tracking** - Daily habits with streak visualization
- 🔄 **AI Coaching** - Personalized insights and recommendations
- 🔄 **Analytics Dashboard** - Progress visualization and reports
- 🔄 **Community** - Accountability partners and group challenges
- 🔄 **Mobile App** - PWA with offline support

See [FEATURES.md](./FEATURES.md) for the complete 10-phase product roadmap.

---

## 🚀 Quick Start

Get LifeCoach running locally in under 5 minutes!

### Prerequisites

- **Node.js** 18.x or later
- **npm** or **yarn** package manager
- **Git** for version control

### Installation

```bash
# 1. Clone the repository
git clone https://github.com/mrmoe28/lifecoach.git
cd lifecoach

# 2. Install dependencies
npm install

# 3. Set up environment variables
cp .env.example .env.local
# Edit .env.local with your configuration

# 4. Run development server
npm run dev
```

### Verify Installation

Open [http://localhost:3000](http://localhost:3000) in your browser.

**Expected result:** You should see the LifeCoach homepage! 🎉

---

## 📚 Documentation

Comprehensive documentation to help you get the most out of LifeCoach:

| Document | Description |
|----------|-------------|
| **[FEATURES.md](./FEATURES.md)** | 📖 Complete feature documentation and 10-phase product roadmap |
| **[CONTEXT.md](./CONTEXT.md)** | 🏗️ Project state, architecture decisions, and development context |
| **[docs/QUICK_REFERENCE.md](./docs/QUICK_REFERENCE.md)** | ⚡ Quick reference guide with code templates and common tasks |
| **[docs/INDEX.md](./docs/INDEX.md)** | 🗺️ Documentation navigation and quick links |
| **[CLAUDE.md](./CLAUDE.md)** | 📝 Development guidelines and coding standards |
| **[.env.example](./.env.example)** | ⚙️ Environment variable template |

---

## 🛠️ Tech Stack

### Core Framework
- **[Next.js 15.5.6](https://nextjs.org)** - React framework with App Router
- **[React 19.1.0](https://react.dev)** - UI library with Server Components
- **[TypeScript 5.0+](https://www.typescriptlang.org)** - Type-safe JavaScript

### Styling & UI
- **[Tailwind CSS 4](https://tailwindcss.com)** - Utility-first CSS framework
- **[ShadCN UI](https://ui.shadcn.com)** - Accessible component library
- **[Lucide React](https://lucide.dev)** - Beautiful icon library
- **[Geist Font](https://vercel.com/font)** - Optimized typography

### Forms & Validation
- **[React Hook Form 7.65.0](https://react-hook-form.com)** - Performant forms
- **[Zod 4.1.12](https://zod.dev)** - TypeScript-first schema validation

### Development Tools
- **[ESLint 9](https://eslint.org)** - Code linting
- **[PostCSS](https://postcss.org)** - CSS processing

### Infrastructure (Ready)
- **[NeonDB](https://neon.tech)** - Serverless Postgres database
- **[Vercel](https://vercel.com)** - Deployment platform
- **[GitHub](https://github.com)** - Version control

---

## 📁 Project Structure

```
lifecoach/
├── src/
│   ├── app/                    # Next.js App Router
│   │   ├── layout.tsx         # Root layout with fonts & metadata
│   │   ├── page.tsx           # Homepage
│   │   ├── globals.css        # Global styles + Tailwind
│   │   └── api/               # API routes (future)
│   ├── components/
│   │   ├── ui/                # ShadCN UI components
│   │   │   ├── button.tsx
│   │   │   ├── form.tsx
│   │   │   ├── input.tsx
│   │   │   └── label.tsx
│   │   ├── features/          # Feature-specific components
│   │   └── layouts/           # Layout components
│   ├── lib/
│   │   └── utils.ts           # Utility functions (cn, etc.)
│   ├── hooks/                 # Custom React hooks
│   ├── types/                 # TypeScript type definitions
│   └── providers/             # Context providers
├── public/                    # Static assets
├── docs/                      # Documentation
│   ├── INDEX.md              # Documentation index
│   └── QUICK_REFERENCE.md    # Developer quick reference
├── .env.example              # Environment template
├── .env.local                # Local environment (gitignored)
├── next.config.ts            # Next.js configuration
├── tailwind.config.ts        # Tailwind configuration
├── tsconfig.json             # TypeScript configuration
├── components.json           # ShadCN UI configuration
└── package.json              # Dependencies
```

---

## 🧑‍💻 Development

### Development Commands

```bash
# Start development server (with hot reload)
npm run dev

# Run ESLint (enforce code quality)
npm run lint

# Build for production (must pass without errors)
npm run build

# Start production server
npm start
```

### Adding UI Components

LifeCoach uses ShadCN UI for consistent, accessible components:

```bash
# Add individual components
npx shadcn@latest add button
npx shadcn@latest add form
npx shadcn@latest add dialog
npx shadcn@latest add card
npx shadcn@latest add table

# Browse all available components
npx shadcn@latest add
```

### Environment Variables

Create a `.env.local` file (gitignored) with your configuration:

```bash
# Database
DATABASE_URL=postgresql://user:password@host:port/database

# App
NEXT_PUBLIC_APP_URL=http://localhost:3000

# Authentication (future)
# NEXTAUTH_SECRET=
# NEXTAUTH_URL=

# API Keys (future)
# NEXT_PUBLIC_API_KEY=
```

**Important:** Variables prefixed with `NEXT_PUBLIC_` are exposed to the browser.

---

## 🚀 Deployment

### Deploy to Vercel (Recommended)

This project is optimized for Vercel deployment:

#### Option 1: Deploy via GitHub

1. **Push to GitHub**
   ```bash
   git add .
   git commit -m "feat: initial commit"
   git push origin main
   ```

2. **Import to Vercel**
   - Visit [vercel.com/new](https://vercel.com/new)
   - Import your GitHub repository
   - Configure environment variables
   - Click **Deploy**

3. **Add NeonDB Integration** (Optional)
   ```bash
   vercel integration add neon
   ```

#### Option 2: Deploy via CLI

```bash
# Install Vercel CLI
npm i -g vercel

# Login to Vercel
vercel login

# Deploy to production
vercel --prod
```

### Deployment Checklist

- ✅ All tests passing (when implemented)
- ✅ ESLint errors fixed (`npm run lint`)
- ✅ TypeScript errors resolved (`npm run build`)
- ✅ Environment variables configured in Vercel
- ✅ Database migrations run (when implemented)
- ✅ Production URL updated in `.env`

See [CONTEXT.md](./CONTEXT.md) for detailed deployment instructions.

---

## 📝 Development Standards

We maintain high code quality standards:

### Code Quality
- ✅ **ESLint Enforced** - Zero warnings policy
- ✅ **TypeScript Strict** - 100% type coverage
- ✅ **Conventional Commits** - Standardized commit messages
- ✅ **No Turbopack in Production** - Maximum compatibility

### Performance Targets
- ⚡ **Lighthouse Score** - 90+ across all categories
- ⚡ **Core Web Vitals** - All passing
- ⚡ **Bundle Size** - Optimized and code-split
- ⚡ **Load Time** - < 2 seconds

### Accessibility
- ♿ **WCAG 2.1 AA** - Compliance target
- ♿ **Keyboard Navigation** - Full support
- ♿ **Screen Readers** - ARIA labels and semantic HTML
- ♿ **High Contrast** - Theme support

### Testing (Coming Soon)
- 🧪 **Unit Tests** - Minimum 80% coverage
- 🧪 **Integration Tests** - Critical user flows
- 🧪 **E2E Tests** - Key user journeys

See [CLAUDE.md](./CLAUDE.md) for complete coding standards and best practices.

---

## 🤝 Contributing

We love contributions! Here's how you can help make LifeCoach better:

### Quick Contribution Guide

1. **Fork** the repository
2. **Create** a feature branch
   ```bash
   git checkout -b feature/amazing-feature
   ```
3. **Commit** your changes
   ```bash
   git commit -m 'feat: add amazing feature'
   ```
4. **Push** to your branch
   ```bash
   git push origin feature/amazing-feature
   ```
5. **Open** a Pull Request

### Commit Message Format

Follow [Conventional Commits](https://www.conventionalcommits.org/) specification:

| Type | Description | Example |
|------|-------------|---------|
| `feat:` | New features | `feat: add goal tracking` |
| `fix:` | Bug fixes | `fix: resolve login issue` |
| `docs:` | Documentation changes | `docs: update README` |
| `style:` | Code formatting | `style: format with prettier` |
| `refactor:` | Code refactoring | `refactor: simplify auth logic` |
| `test:` | Adding tests | `test: add user service tests` |
| `chore:` | Maintenance tasks | `chore: update dependencies` |

### Development Guidelines

- ✅ Follow existing code patterns
- ✅ Write clear, descriptive commit messages
- ✅ Update documentation for new features
- ✅ Run `npm run lint` before committing
- ✅ Ensure `npm run build` succeeds
- ✅ Add yourself to contributors list (coming soon)

---

## 🗺️ Roadmap

### v0.1.0 (Current) ✅
- ✅ Next.js 15 + React 19 foundation
- ✅ TypeScript strict mode
- ✅ ShadCN UI integration
- ✅ Comprehensive documentation

### v0.2.0 (Next) 🔄
- 🔄 Database integration (NeonDB)
- 🔄 Authentication system
- 🔄 User profiles
- 🔄 Basic dashboard

### v0.3.0 (Planned) 📋
- 📋 Goal management system
- 📋 Milestone tracking
- 📋 Progress visualization

### v1.0.0 (MVP Target) 🎯
- 🎯 Full goal management
- 🎯 Habit tracking
- 🎯 Basic AI coaching
- 🎯 Analytics dashboard
- 🎯 Mobile responsive design

See [FEATURES.md](./FEATURES.md) for the complete 10-phase roadmap.

---

## 💡 Support

### Need Help?

- 📖 **Documentation** - Check [docs/QUICK_REFERENCE.md](./docs/QUICK_REFERENCE.md) for common tasks
- 🏗️ **Architecture** - Review [CONTEXT.md](./CONTEXT.md) for technical details
- ✨ **Features** - See [FEATURES.md](./FEATURES.md) for feature documentation
- 🗺️ **Navigation** - Browse [docs/INDEX.md](./docs/INDEX.md) for all documentation

### Useful Resources

- **[Next.js Documentation](https://nextjs.org/docs)** - Learn Next.js features
- **[React Documentation](https://react.dev)** - React 19 guides
- **[ShadCN UI](https://ui.shadcn.com)** - Component library docs
- **[Tailwind CSS](https://tailwindcss.com)** - Styling reference
- **[TypeScript](https://www.typescriptlang.org/docs)** - TypeScript handbook

---

## 📄 License

This project is **private and proprietary**.

---

## 🔗 Links

<div align="center">

**Repository** • [GitHub](https://github.com/mrmoe28/lifecoach)

**Technologies** • [Next.js](https://nextjs.org) • [React](https://react.dev) • [TypeScript](https://typescriptlang.org) • [Tailwind](https://tailwindcss.com) • [ShadCN](https://ui.shadcn.com)

</div>

---

<div align="center">

### Built with ❤️ using Next.js 15 and React 19

**LifeCoach** © 2025 • Empowering Personal Growth

⭐ Star this repo if you find it useful!

</div>
