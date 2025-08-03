# CLAUDE.md - MyFleaMarket Project Guide

## 1. High-Level Overview

- see @docs/ROADMAP.md file
- when user start claude code, greetings to user and say "Hey, I'm ready", provide a current status based on @docs/ROADMAP.md file and suggest what is next step
- Do not perform any task. Just wait for user instructions

### Project Purpose

MyFleaMarket is a personal marketplace demo platform that enables users to create their own digital garage sale. Built with AI-assisted development using Claude Code agents and CommerceTools as the backend engine, it provides a simplified alternative to complex platforms like eBay or Amazon for personal item sales.

### Core Technologies

- **Frontend**: Next.js 14+ with App Router, TypeScript, Tailwind CSS, Sahdcn
- **Backend**: CommerceTools (headless commerce platform)
- **State Management**: React Context API / Zustand
- **Styling**: Tailwind CSS with atomic design principles
- **Code Quality**: ESLint, Prettier, TypeScript strict mode
- **Package Manager**: Yarn
- **AI Agents**: Claude Code with specialized subagents
- **MCP Servers**: Context7 for documentation

### Architectural Overview

```
Frontend (Next.js)
API Routes / Server Components
CommerceTools SDK
CommerceTools Backend (Products, Orders, Customers, Payments)
```

## 2. Coding Standards and Conventions

### Code Style

- **Indentation**: 2 spaces (enforced by Prettier)
- **Line Length**: 100 characters maximum
- **Quotes**: Single quotes for strings
- **Semicolons**: No semicolons (Prettier config)
- **Naming Conventions**:
  - Components: PascalCase (e.g., `ProductCard.tsx`)
  - Functions/Variables: camelCase (e.g., `getUserData`)
  - Constants: UPPER_SNAKE_CASE (e.g., `API_ENDPOINTS`)
  - Types/Interfaces: PascalCase with 'I' or 'T' prefix (e.g., `IProduct`, `TUserRole`)
  - Files: kebab-case for non-components (e.g., `use-cart-hook.ts`)

### Best Practices

- Follow atomic design pattern for components (atoms / molecules / organisms / templates / pages)
- Use TypeScript strict mode - no `any` types
- Implement error boundaries for robust error handling
- Write self-documenting code with meaningful variable names
- Keep components small and focused on single responsibility
- Use custom hooks for reusable logic
- Implement proper loading and error states
- Follow React Server Components best practices

## 3. Essential Commands and Scripts

### Development Commands

```bash
# Start development server
yarn dev

# Build for production
yarn build

# Start production server
yarn start

# Create production build and start
yarn build && yarn start
```

### Code Quality Commands

```bash
# Run ESLint
yarn lint

# Fix ESLint issues automatically
yarn lint:fix

# Format code with Prettier
yarn format

# Check formatting without fixing
yarn format:check

# Type checking
yarn type-check

# Run all validations (type-check + lint + format:check)
yarn validate
```

### CommerceTools Commands

```bash
# Generate GraphQL types from CommerceTools schema
yarn codegen

# Sync product types with CommerceTools
yarn ct:sync-types

# Import sample data
yarn ct:import-data
```

## 4. Feature-Specific Context

### Major Features

#### User Management

- **Files**: `src/ecomm/auth/`, `src/lib/commercetools/customer.ts`
- **Context**: CommerceTools customer management, JWT authentication
- **Key Components**: LoginForm, UserProfile, AuthProvider

#### Product Listings

- **Files**: `src/ecomm/products/`, `src/lib/commercetools/products.ts`
- **Context**: Product catalog, search, filtering, sorting
- **Key Components**: ProductGrid, ProductCard, ProductFilters

#### Shopping Cart

- **Files**: `src/ecomm/cart/`, `src/hooks/use-cart.ts`
- **Context**: Cart state management, CommerceTools cart API
- **Key Components**: CartDrawer, CartItem, CartSummary

#### Checkout Flow

- **Files**: `src/ecomm/checkout/`, `src/app/checkout/`
- **Context**: Multi-step checkout, payment integration
- **Key Components**: CheckoutSteps, PaymentForm, OrderConfirmation

### Feature Documentation Structure

```
docs/
   ecomm/
      AUTH.md          # Authentication flow details
      PRODUCTS.md      # Product management guide
      CART.md          # Cart functionality
      CHECKOUT.md      # Checkout process
```

## 5. Development Guidelines

### Getting Started

1. Clone repository and install dependencies:

   ```bash
   git clone [repo-url]
   cd myfleamarket
   yarn install
   ```

2. Set up environment variables:

   ```bash
   cp .env.example .env.local
   # Configure CommerceTools credentials
   ```

3. Generate GraphQL types:

   ```bash
   yarn codegen
   ```

4. Start development server:
   ```bash
   yarn dev
   ```

### Working with Claude Code Agents

#### Available Agents

- **frontend**: Implements UI components and pages following atomic design
- **commercetools-expert**: Handles CommerceTools API integration and backend logic
- **ecommerce-architect**: Provides marketplace architecture guidance
- **designer**: Offers design guidelines based on Honeycomb pattern

#### Agent Usage Examples

```bash
# When implementing a new page
# Use: ecommerce-architect and frontend agent

# When working with CommerceTools API
# Use: commercetools-expert agent

# When designing checkout flow
# Use: ecommerce-architect agent
```

### Common Development Tasks

#### Creating New Components

1. Follow atomic design hierarchy
2. Check existing components for patterns
3. Use TypeScript interfaces for props
4. Implement responsive design with Tailwind
5. Add to component index file

#### Adding API Routes

1. Create route in `src/app/api/`
2. Use CommerceTools SDK for backend calls
3. Implement proper error handling
4. Add TypeScript types for request/response
5. Document endpoint in API schema

#### Working with CommerceTools

1. Use GraphQL for product queries
2. REST API for mutations
3. Always handle pagination
4. Implement proper error states
5. Cache responses when appropriate

### Project Structure

```
src/
   app/                 # Next.js app router pages
   components/          # Atomic design components
      atoms/          # Basic building blocks
      molecules/      # Simple component groups
      organisms/      # Complex components
      templates/      # Page templates
      pages/          # Full page components
   ecomm/           # Feature-based modules
   ooks/              # Custom React hooks
   lib/                # Utilities and integrations
      commercetools/  # CommerceTools client
      utils/          # Helper functions
   types/              # TypeScript type definitions
   styles/             # Global styles
```

## 6. Iterative Refinement Notes

This document serves as the primary context for Claude Code agents working on MyFleaMarket. Key areas for continuous updates:

### Current Focus Areas

- [ ] Complete Next.js scaffold with TypeScript setup
- [ ] Implement CommerceTools integration layer
- [ ] Design component library following atomic principles
- [ ] Set up authentication flow
- [ ] Build product listing features

### Technical Debt Tracking

- Maintain list of refactoring opportunities
- Document performance optimization needs
- Track security updates required

### Learning Resources

- CommerceTools documentation: Use `mcp__commercetools__commercetools-documentation`
- GraphQL schemas: Use `mcp__commercetools__commercetools-graphql-schemata`
- Library docs: Use `mcp__context7__get-library-docs` for Next.js, React, etc.

### Performance Considerations

- Implement proper image optimization
- Use React Server Components where possible
- Lazy load heavy components
- Optimize CommerceTools queries

### Security Guidelines

- Never expose API credentials in client code
- Implement proper CORS policies
- Sanitize user inputs
- Use CommerceTools security features

### Deployment Checklist

- Environment variables configured
- Build passes all checks
- Tests passing with coverage
- Performance metrics acceptable
- Security scan completed

---

**Last Updated**: July 2025
**Version**: 1.0.0
**Maintained By**: AI Agents & Development Team
