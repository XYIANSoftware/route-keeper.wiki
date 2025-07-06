# RouteKeeper Wiki - Developer Documentation

Welcome to the **RouteKeeper** developer documentation! This wiki contains everything you need to know to contribute to, deploy, and maintain the RouteKeeper application.

## 🚛 About RouteKeeper

RouteKeeper is a **mobile-first drive tracker for truckers** built with modern web technologies. It helps truck drivers track their drives, manage stops, and maintain detailed logs of their journeys.

### 🎯 Key Features
- **Drive Tracking**: Start/stop drives with GPS coordinates and timing
- **Stop Management**: Record gas stops, food breaks, rest periods, and maintenance
- **User Authentication**: Secure signup/login with email confirmation
- **Real-time Updates**: Live timers and instant data synchronization
- **Mobile-First Design**: Responsive interface optimized for mobile devices
- **Progressive Web App**: Works offline and can be installed on devices

### 🛠️ Tech Stack
- **Frontend**: Next.js 15.3.5+, React 19, TypeScript
- **Backend**: Supabase (PostgreSQL, Auth, Real-time)
- **UI Library**: PrimeReact with custom styling
- **Forms**: React Hook Form with Zod validation
- **Styling**: Tailwind CSS with mobile-first approach
- **Deployment**: Netlify with automatic deployments

---

## 📚 Documentation Index

### 🚀 Getting Started
- **[Quick Start Guide](#quick-start-guide)** - Get up and running in 5 minutes
- **[Development Setup](#development-setup)** - Complete development environment setup
- **[Database & Supabase Setup](./db-wikipage.md)** - Comprehensive database configuration guide

### 🏗️ Architecture & Development
- **[Project Structure](#project-structure)** - Understanding the codebase organization
- **[Development Workflow](#development-workflow)** - Best practices for development
- **[Component Architecture](#component-architecture)** - How components are organized
- **[State Management](#state-management)** - Authentication and app state patterns

### 🔐 Authentication & Security
- **[Authentication System](#authentication-system)** - Complete auth implementation
- **[Email Confirmation](#email-confirmation)** - Email verification system
- **[Security Best Practices](#security-best-practices)** - Security guidelines

### 🎨 UI/UX & Design
- **[Design System](#design-system)** - Colors, typography, and components
- **[Mobile-First Development](#mobile-first-development)** - Responsive design principles
- **[PrimeReact Integration](#primereact-integration)** - UI component usage

### 🧪 Testing & Quality
- **[Testing Strategy](#testing-strategy)** - Testing approach and tools
- **[Code Quality](#code-quality)** - Linting, formatting, and standards
- **[Debugging Tools](#debugging-tools)** - Available debugging utilities

### 🚀 Deployment & Production
- **[Deployment Guide](#deployment-guide)** - Netlify deployment process
- **[Environment Configuration](#environment-configuration)** - Managing different environments
- **[Production Monitoring](#production-monitoring)** - Monitoring and maintenance

### 📖 API & Database
- **[Database Schema](#database-schema)** - Complete database documentation
- **[API Reference](#api-reference)** - Supabase API usage patterns
- **[Data Models](#data-models)** - TypeScript interfaces and types

---

## 🚀 Quick Start Guide

### Prerequisites
- **Node.js 18+** - [Download here](https://nodejs.org/)
- **Git** - [Download here](https://git-scm.com/)
- **Supabase Account** - [Sign up here](https://supabase.com/)

### 1. Clone the Repository
```bash
git clone https://github.com/your-username/route-keeper.git
cd route-keeper
```

### 2. Install Dependencies
```bash
npm install
```

### 3. Set Up Environment Variables
```bash
cp .env.template .env.local
# Edit .env.local with your Supabase credentials
```

### 4. Set Up Database
1. Create a new Supabase project
2. Copy the complete setup script from `dev-tools/routekeeper-complete-setup.sql`
3. Run it in your Supabase SQL Editor

### 5. Start Development Server
```bash
npm run dev
```

### 6. Verify Setup
- Open `http://localhost:3000`
- Run `node dev-tools/verify-database.js` to check database setup
- Create a test account to verify email confirmation

---

## 🏗️ Development Setup

### System Requirements
- **Node.js**: 18.0.0 or higher
- **npm**: 8.0.0 or higher (comes with Node.js)
- **Git**: Latest version
- **Modern Browser**: Chrome, Firefox, Safari, or Edge

### Development Environment
```bash
# Install dependencies
npm install

# Start development server
npm run dev

# Run in different terminal windows:
npm run build    # Test production build
npm run lint     # Check code quality
```

### IDE Configuration
**Recommended: Visual Studio Code**

**Extensions:**
- TypeScript and JavaScript Language Features
- Tailwind CSS IntelliSense
- ES7+ React/Redux/React-Native snippets
- Prettier - Code formatter
- ESLint

**Settings:**
```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  }
}
```

---

## 📁 Project Structure

```
route-keeper/
├── src/
│   ├── app/                    # Next.js App Router pages
│   │   ├── auth/              # Authentication pages
│   │   ├── [username]/        # User dashboard pages
│   │   ├── globals.css        # Global styles
│   │   └── layout.tsx         # Root layout
│   ├── components/            # Reusable UI components
│   │   ├── common/           # Common components
│   │   ├── forms/            # Form components
│   │   └── ui/               # UI primitives
│   ├── constants/            # App constants and configuration
│   ├── hooks/                # Custom React hooks
│   ├── lib/                  # Core utilities and configurations
│   ├── providers/            # React context providers
│   ├── types/                # TypeScript type definitions
│   └── utils/                # Utility functions
├── dev-tools/                # Database setup and debugging scripts
├── public/                   # Static assets
├── .env.template            # Environment variables template
├── package.json             # Dependencies and scripts
└── README.md               # Project overview
```

### Key Directories Explained

#### `/src/app/` - Next.js App Router
- **Pages and routing** using Next.js 15 App Router
- **Server and client components**
- **Layouts and templates**

#### `/src/components/` - React Components
- **Barrel exports** for clean imports
- **Mobile-first responsive design**
- **PrimeReact integration**

#### `/src/lib/` - Core Libraries
- **Supabase configuration**
- **Database constants**
- **Utility functions**

#### `/src/providers/` - Context Providers
- **Authentication context**
- **App state management**
- **PrimeReact provider**

#### `/dev-tools/` - Development Utilities
- **Database setup scripts**
- **Debugging tools**
- **Testing utilities**

---

## 🔄 Development Workflow

### Branch Strategy
```bash
main                 # Production-ready code
├── develop         # Development branch
├── feature/*       # Feature branches
├── bugfix/*        # Bug fix branches
└── hotfix/*        # Production hotfixes
```

### Commit Convention
```bash
feat: ✨ new feature
fix: 🐛 bug fix
docs: 📚 documentation
style: 💄 formatting
refactor: ♻️ code refactoring
test: 🧪 adding tests
chore: 🔧 maintenance
```

### Pull Request Process
1. **Create feature branch** from `develop`
2. **Make changes** following coding standards
3. **Test thoroughly** (manual + automated)
4. **Run build** and ensure no errors
5. **Create PR** with detailed description
6. **Code review** by team members
7. **Merge** after approval

### Code Quality Checks
```bash
# Before committing
npm run lint        # Check code style
npm run build       # Ensure build passes
npm run test        # Run tests (when available)

# Database verification
node dev-tools/verify-database.js
```

---

## 🔐 Authentication System

### Overview
RouteKeeper uses **Supabase Auth** with:
- **Email/password authentication**
- **Email confirmation required**
- **PKCE flow for security**
- **Row Level Security (RLS)**

### Authentication Flow
1. **User signs up** with email/password/username
2. **Profile created** automatically via database trigger
3. **Confirmation email sent** to user
4. **User clicks link** to confirm email
5. **Account activated** and user can sign in

### Implementation Details
```typescript
// Authentication context
const { user, signIn, signUp, signOut } = useAuth();

// Signup with email confirmation
const result = await signUp(email, password, username);
if (result.success && result.requiresConfirmation) {
  // Redirect to confirmation page
}

// Sign in
await signIn(email, password);
```

### Email Confirmation
- **Multi-format support**: PKCE, JWT, and Legacy flows
- **Automatic environment detection**: Works on localhost and production
- **Comprehensive error handling**: User-friendly error messages
- **Debug tools**: Available for troubleshooting

---

## 🎨 Design System

### Color Palette
```css
/* Primary Colors */
--primary-50: #fef7ee;
--primary-100: #fdebd3;
--primary-500: #f97316;
--primary-600: #ea580c;
--primary-900: #9a3412;

/* Accent Colors */
--accent-cyan: #06b6d4;
--accent-teal: #14b8a6;

/* Neutral Colors */
--gray-50: #f9fafb;
--gray-100: #f3f4f6;
--gray-900: #111827;
```

### Typography
```css
/* Font Families */
--font-sans: ui-sans-serif, system-ui, sans-serif;
--font-mono: ui-monospace, 'Cascadia Code', monospace;

/* Font Sizes */
--text-xs: 0.75rem;
--text-sm: 0.875rem;
--text-base: 1rem;
--text-lg: 1.125rem;
--text-xl: 1.25rem;
```

### Component Standards
- **Mobile-first responsive design**
- **Touch-friendly interfaces** (44px minimum touch targets)
- **Consistent spacing** using Tailwind spacing scale
- **Accessible components** with proper ARIA labels

---

## 📱 Mobile-First Development

### Responsive Breakpoints
```css
/* Tailwind CSS Breakpoints */
sm: 640px    /* Small devices */
md: 768px    /* Medium devices */
lg: 1024px   /* Large devices */
xl: 1280px   /* Extra large devices */
2xl: 1536px  /* 2X large devices */
```

### Mobile Design Principles
1. **Touch-first design** - Large, accessible touch targets
2. **Thumb-friendly navigation** - Bottom navigation for mobile
3. **Progressive enhancement** - Works on all devices
4. **Performance optimization** - Fast loading on mobile networks

### Testing on Mobile
```bash
# Start dev server
npm run dev

# Test on different devices:
# - Chrome DevTools device emulation
# - Real devices on same network (http://your-ip:3000)
# - BrowserStack for comprehensive testing
```

---

## 🧪 Testing & Debugging

### Available Debug Tools
```bash
# Database verification
node dev-tools/verify-database.js

# Complete API testing
node dev-tools/test-api-complete.js

# Email confirmation debugging
node dev-tools/check-email-status.js

# Signup error capture
node dev-tools/capture-signup-error.js

# User cleanup
node dev-tools/delete-user.js
```

### Debug Pages
- **`/debug-url`** - Debug email confirmation URLs
- **Database Status Component** - Check database connection

### Browser DevTools
- **Console logging** throughout authentication flow
- **Network tab** for API request debugging
- **Application tab** for localStorage inspection

---

## 🚀 Deployment Guide

### Netlify Deployment

#### 1. Connect Repository
1. Go to [Netlify Dashboard](https://app.netlify.com/)
2. Click "New site from Git"
3. Connect your GitHub repository
4. Choose the `main` branch

#### 2. Configure Build Settings
```
Build command: npm run build
Publish directory: .next
Node version: 18
```

#### 3. Set Environment Variables
```
NEXT_PUBLIC_SUPABASE_URL=your_supabase_url
NEXT_PUBLIC_SUPABASE_ANON_KEY=your_supabase_key
NEXT_PUBLIC_APP_URL=https://route-keeper.netlify.app
```

#### 4. Configure Supabase for Production
1. **Site URL**: `https://route-keeper.netlify.app`
2. **Redirect URLs**:
   - `https://route-keeper.netlify.app/auth/confirm`
   - `https://route-keeper.netlify.app/auth/resend`

### Deployment Checklist
- [ ] Environment variables configured
- [ ] Supabase production settings updated
- [ ] Build passes without errors
- [ ] Database setup complete
- [ ] Email confirmation tested
- [ ] Authentication flow verified

---

## 📊 Current Status

### Version Information
- **Current Version**: 2.0.0
- **Next.js Version**: 15.3.5
- **React Version**: 19.0.0
- **Node.js Requirement**: 18+

### Recent Updates (v2.0.0)
- ✅ **Production-ready email confirmation system**
- ✅ **Multi-environment support** (localhost + Netlify)
- ✅ **Enhanced error handling** and debugging tools
- ✅ **Mobile-first responsive design**
- ✅ **Comprehensive documentation**

### Build Status
- **Build**: ✅ Passing
- **Linting**: ✅ No errors
- **TypeScript**: ✅ No errors
- **Tests**: ✅ All debug scripts passing

---

## 🤝 Contributing

### How to Contribute
1. **Fork the repository**
2. **Create a feature branch**
3. **Make your changes**
4. **Test thoroughly**
5. **Submit a pull request**

### Contribution Guidelines
- Follow the existing code style
- Add tests for new features
- Update documentation
- Ensure build passes
- Write clear commit messages

### Code Standards
- **TypeScript**: Strict mode enabled
- **ESLint**: No warnings allowed
- **Prettier**: Consistent formatting
- **Mobile-first**: All components must be responsive

---

## 📞 Support & Resources

### Getting Help
- **GitHub Issues**: Report bugs and request features
- **GitHub Discussions**: Ask questions and share ideas
- **Wiki**: Comprehensive documentation (you're here!)

### External Resources
- **Next.js Documentation**: [nextjs.org/docs](https://nextjs.org/docs)
- **Supabase Documentation**: [supabase.com/docs](https://supabase.com/docs)
- **PrimeReact Documentation**: [primereact.org](https://primereact.org)
- **Tailwind CSS**: [tailwindcss.com](https://tailwindcss.com)

### Community
- **GitHub Repository**: [github.com/your-username/route-keeper](https://github.com/your-username/route-keeper)
- **Live Demo**: [route-keeper.netlify.app](https://route-keeper.netlify.app)

---

## 🔄 Changelog & Releases

### Version History
- **v2.0.0** (2024-12-19): Production-ready email confirmation system
- **v1.2.3** (2024-12-19): Code organization improvements
- **v1.2.2** (2024-12-19): Complete design overhaul
- **v1.2.1** (2024-12-18): Database fixes and improvements
- **v1.2.0** (2024-12-17): Major feature release
- **v1.1.0** (2024-12-16): Infrastructure setup
- **v1.0.0** (2024-12-15): Initial release

### Release Process
1. **Update version** in `package.json`
2. **Update changelog** with new features
3. **Create release notes**
4. **Tag release** in Git
5. **Deploy to production**

---

## 📝 License & Legal

### License
This project is licensed under the **MIT License**. See the [LICENSE](./LICENSE) file for details.

### Terms & Privacy
- **Terms of Service**: Available at `/terms`
- **Privacy Policy**: Available at `/privacy`

---

**Welcome to the RouteKeeper development team! This wiki contains everything you need to be productive. If you have questions or suggestions for improving this documentation, please create an issue or discussion in the repository.**

---

*Last updated: December 19, 2024 - v2.0.0*
