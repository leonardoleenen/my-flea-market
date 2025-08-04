# Frontend Technical Specification

## 1. Technology Stack Overview

### Core Framework
- **Next.js 14+**: React framework with App Router
  - Server Components by default
  - Streaming SSR
  - Parallel routing
  - Error boundaries
  - Loading UI
  - Route handlers

### Language
- **TypeScript 5.x**: Strict mode enabled
  - Strict null checks
  - No implicit any
  - Strict function types
  - No unused locals/parameters

### Package Manager
- **Yarn 1.x**: Package management
  - Lock file for dependency consistency
  - Workspace support if needed

## 2. Styling Architecture

### CSS Framework
- **Tailwind CSS 3.x**: Utility-first CSS
  - Custom design tokens
  - Component classes via @apply
  - Responsive design utilities
  - Dark mode support

### Component Library
- **shadcn/ui**: Headless component library
  - Radix UI primitives
  - Fully customizable
  - Accessible by default
  - Copy/paste components

### CSS Architecture
- **CSS Modules**: Component-scoped styles when needed
- **PostCSS**: CSS processing
  - Autoprefixer
  - Tailwind CSS plugin
  - CSS nesting

## 3. State Management

### Client State
- **Zustand 4.x**: Lightweight state management
  - Cart state
  - UI state (modals, drawers)
  - User preferences

### Server State
- **TanStack Query 5.x**: Server state management
  - Data fetching
  - Caching
  - Background refetching
  - Optimistic updates

### Form State
- **React Hook Form 7.x**: Form management
  - Validation with Zod
  - Field arrays
  - Controlled/uncontrolled components

## 4. Routing & Navigation

### Routing
- **Next.js App Router**: File-based routing
  - Nested layouts
  - Route groups
  - Dynamic routes
  - Catch-all routes
  - Parallel routes

### Navigation
- **next/navigation**: Client-side navigation
  - useRouter hook
  - usePathname hook
  - useSearchParams hook

## 5. Data Fetching

### GraphQL Client
- **GraphQL Request 6.x**: Minimal GraphQL client
  - Works with React Server Components
  - Type-safe with codegen
  - Simple API

### REST Client
- **Axios 1.x**: HTTP client
  - Interceptors for auth
  - Request/response transformation
  - Error handling

### GraphQL Codegen
- **@graphql-codegen/cli**: Type generation
  - TypeScript types
  - React hooks
  - Schema introspection

## 6. UI Components Structure

### Atomic Design Pattern
```
src/components/
├── atoms/           # Basic elements
│   ├── Button/
│   ├── Input/
│   ├── Badge/
│   └── Icon/
├── molecules/       # Simple combinations
│   ├── SearchBar/
│   ├── ProductCard/
│   └── PriceDisplay/
├── organisms/       # Complex components
│   ├── Header/
│   ├── ProductGrid/
│   └── CheckoutForm/
├── templates/       # Page templates
│   ├── DefaultLayout/
│   └── CheckoutLayout/
└── pages/          # Full page components
    ├── HomePage/
    └── ProductPage/
```

### Component Standards
- One component per file
- Colocated styles and tests
- TypeScript interfaces for props
- Storybook documentation

## 7. Development Tools

### Code Quality
- **ESLint 8.x**: Linting
  - Next.js config
  - TypeScript rules
  - Prettier integration
  - Import sorting

- **Prettier 3.x**: Code formatting
  - 2 space indentation
  - Single quotes
  - No semicolons
  - 100 char line width

### Type Checking
- **TypeScript**: Compile-time checks
  - Strict mode
  - Path aliases
  - Module resolution

### Git Hooks
- **Husky 8.x**: Git hooks
- **lint-staged**: Pre-commit linting
  - Run ESLint
  - Run Prettier
  - Run type-check

### Testing
- **Jest 29.x**: Unit testing
- **React Testing Library 14.x**: Component testing
- **Playwright**: E2E testing (future)

## 8. Performance Optimization

### Image Optimization
- **next/image**: Optimized images
  - Lazy loading
  - Responsive images
  - WebP/AVIF support
  - Blur placeholders

### Bundle Optimization
- **Bundle Analyzer**: Webpack bundle analysis
- **Tree Shaking**: Remove unused code
- **Code Splitting**: Dynamic imports
- **Compression**: Gzip/Brotli

### Runtime Performance
- **React.memo**: Component memoization
- **useMemo/useCallback**: Hook optimization
- **Virtual Scrolling**: Large lists (react-window)
- **Debouncing**: Input optimization

## 9. SEO & Meta

### SEO Tools
- **next/head**: Meta tag management
- **Metadata API**: App router metadata
- **Sitemap**: Dynamic generation
- **Robots.txt**: Search engine rules

### Structured Data
- **JSON-LD**: Product schema
- **Open Graph**: Social sharing
- **Twitter Cards**: Twitter optimization

## 10. Accessibility

### Standards
- **WCAG 2.1 AA**: Compliance target
- **Semantic HTML**: Proper element usage
- **ARIA**: When necessary
- **Keyboard Navigation**: Full support

### Tools
- **axe-core**: Accessibility testing
- **eslint-plugin-jsx-a11y**: Linting

## 11. Internationalization (Future)

### i18n Library
- **next-intl**: Internationalization
  - Server component support
  - Type-safe translations
  - Locale routing


## 12. Build & Deployment

### Build Tools
- **Next.js CLI**: Build commands
- **Turbopack**: Development bundler (when stable)
- **SWC**: TypeScript/JSX compilation

### Environment Management
- **.env.local**: Local development
- **.env.production**: Production values
- **Runtime config**: Dynamic values


## 13. Security Considerations

### Best Practices
- **Content Security Policy**: Header configuration
- **HTTPS Only**: Enforced
- **Sanitization**: User input cleaning
- **Authentication**: JWT with httpOnly cookies
- **CORS**: Proper configuration

### Dependencies
- **npm audit**: Regular checks
- **Dependabot**: Automated updates


## 14. Code Standards

### Naming Conventions
- **Components**: PascalCase
- **Files**: kebab-case (non-components)
- **Functions**: camelCase
- **Constants**: UPPER_SNAKE_CASE
- **Types/Interfaces**: PascalCase with prefix (IProduct, TUser)

### Import Order
1. React/Next.js imports
2. Third-party libraries
3. Absolute imports (@/)
4. Relative imports
5. Type imports

### Styling
- **React Modules**: Use always react modules for components

### Component Structure
```typescript
import { FC } from 'react'
import { cn } from '@/lib/utils'

interface ComponentProps {
  // Props definition
}

export const Component: FC<ComponentProps> = ({ prop }) => {
  // Hooks
  // State
  // Effects
  // Handlers
  // Render
}
```

## 17. Performance Budgets

### Metrics
- **FCP**: < 1.8s
- **LCP**: < 2.5s
- **TTI**: < 3.8s
- **CLS**: < 0.1
- **Bundle Size**: < 200KB (first load JS)



## 18.Commit Convention
- **feat**: New feature
- **fix**: Bug fix
- **docs**: Documentation
- **style**: Formatting
- **refactor**: Code restructuring
- **test**: Tests
- **chore**: Maintenance

