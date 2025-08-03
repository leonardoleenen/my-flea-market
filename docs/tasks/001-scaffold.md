# Task 001: Project Scaffold

## Overview

This task involves setting up the initial Next.js application with TypeScript, Tailwind CSS, ESLint, and Prettier. This forms the foundation for the MyFleaMarket project. To implement this task frontend agent must be needed

## Objectives

- Create a Next.js 14+ application with App Router
- Configure TypeScript for type safety
- Set up Tailwind CSS for styling
- Configure ESLint for code quality
- Set up Prettier for consistent formatting
- Ensure all tools work together seamlessly

## Prerequisites

- Node.js 18.17 or later
- Yarn package manager installed
- Git initialized in the project directory

## Step-by-Step Instructions

### 1. Initialize Next.js Application

```bash
yarn create next-app . --typescript --tailwind --app --src-dir --import-alias "@/*"
```

When prompted:

- Would you like to use ESLint? → Yes
- Would you like to use `src/` directory? → Yes
- Would you like to use App Router? → Yes
- Would you like to customize the default import alias? → No

### 2. Install Additional Dependencies

```bash
# Development dependencies for ESLint and Prettier
yarn add -D prettier eslint-config-prettier eslint-plugin-prettier @typescript-eslint/parser @typescript-eslint/eslint-plugin eslint-plugin-react-hooks eslint-plugin-jsx-a11y

# Additional type definitions
yarn add -D @types/node
```

### 3. Configure ESLint

Create `.eslintrc.json`:

```json
{
  "extends": [
    "next/core-web-vitals",
    "plugin:@typescript-eslint/recommended",
    "plugin:react-hooks/recommended",
    "plugin:jsx-a11y/recommended",
    "prettier"
  ],
  "parser": "@typescript-eslint/parser",
  "parserOptions": {
    "ecmaVersion": "latest",
    "sourceType": "module",
    "project": "./tsconfig.json"
  },
  "plugins": ["@typescript-eslint", "react-hooks", "jsx-a11y"],
  "rules": {
    "@typescript-eslint/no-unused-vars": "error",
    "@typescript-eslint/no-explicit-any": "warn",
    "@typescript-eslint/explicit-function-return-type": "off",
    "@typescript-eslint/explicit-module-boundary-types": "off",
    "react-hooks/rules-of-hooks": "error",
    "react-hooks/exhaustive-deps": "warn",
    "no-console": ["warn", { "allow": ["warn", "error"] }]
  },
  "ignorePatterns": ["node_modules/", ".next/", "out/", "public/"]
}
```

### 4. Configure Prettier

Create `.prettierrc.json`:

```json
{
  "semi": false,
  "trailingComma": "es5",
  "singleQuote": true,
  "printWidth": 100,
  "tabWidth": 2,
  "useTabs": false,
  "bracketSpacing": true,
  "arrowParens": "always",
  "endOfLine": "lf"
}
```

Create `.prettierignore`:

```
node_modules
.next
out
public
*.md
*.mdx
.env*
```

### 5. Update TypeScript Configuration

Update `tsconfig.json`:

```json
{
  "compilerOptions": {
    "lib": ["dom", "dom.iterable", "esnext"],
    "allowJs": true,
    "skipLibCheck": true,
    "strict": true,
    "noEmit": true,
    "esModuleInterop": true,
    "module": "esnext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "jsx": "preserve",
    "incremental": true,
    "plugins": [
      {
        "name": "next"
      }
    ],
    "paths": {
      "@/*": ["./src/*"]
    },
    "forceConsistentCasingInFileNames": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true
  },
  "include": ["next-env.d.ts", "**/*.ts", "**/*.tsx", ".next/types/**/*.ts"],
  "exclude": ["node_modules"]
}
```

### 6. Configure Tailwind CSS

Update `tailwind.config.ts`:

```typescript
import type { Config } from "tailwindcss";

const config: Config = {
  content: [
    "./src/pages/**/*.{js,ts,jsx,tsx,mdx}",
    "./src/components/**/*.{js,ts,jsx,tsx,mdx}",
    "./src/app/**/*.{js,ts,jsx,tsx,mdx}",
  ],
  theme: {
    extend: {
      colors: {
        primary: {
          50: "#eff6ff",
          100: "#dbeafe",
          200: "#bfdbfe",
          300: "#93c5fd",
          400: "#60a5fa",
          500: "#3b82f6",
          600: "#2563eb",
          700: "#1d4ed8",
          800: "#1e40af",
          900: "#1e3a8a",
          950: "#172554",
        },
      },
      fontFamily: {
        sans: ["Inter", "system-ui", "sans-serif"],
      },
    },
  },
  plugins: [],
};
export default config;
```

### 7. Update Package.json Scripts

Add these scripts to `package.json`:

```json
{
  "scripts": {
    "dev": "next dev",
    "build": "next build",
    "start": "next start",
    "lint": "next lint",
    "lint:fix": "next lint --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "type-check": "tsc --noEmit",
    "validate": "yarn type-check && yarn lint && yarn format:check"
  }
}
```

### 8. Create Initial Folder Structure

```
myfleamarket/
├── src/
│   ├── app/
│   │   ├── layout.tsx
│   │   ├── page.tsx
│   │   └── globals.css
│   ├── components/
│   │   ├── atoms/
│   │   ├── molecules/
│   │   ├── organisms/
│   │   ├── templates/
│   │   └── pages/
│   ├── lib/
│   │   └── utils/
│   ├── hooks/
│   └── types/
├── public/
├── docs/
│   └── tasks/
└── [config files]
```

### 9. Set up Cursor Settings (Optional)

Create `.cursor/settings.json`:

```json
{
  "editor.formatOnSave": true,
  "editor.defaultFormatter": "esbenp.prettier-vscode",
  "editor.codeActionsOnSave": {
    "source.fixAll.eslint": true
  },
  "typescript.tsdk": "node_modules/typescript/lib",
  "typescript.enablePromptUseWorkspaceTsdk": true,
  "eslint.validate": [
    "javascript",
    "javascriptreact",
    "typescript",
    "typescriptreact"
  ]
}
```

## Verification Steps

1. **Check TypeScript compilation:**

   ```bash
   yarn type-check
   ```

   - Should complete without errors

2. **Run ESLint:**

   ```bash
   yarn lint
   ```

   - Should complete without errors (warnings are acceptable)

3. **Check Prettier formatting:**

   ```bash
   yarn format:check
   ```

   - Should complete without errors

4. **Run all validations:**
   ```bash
   yarn validate
   ```
   - All checks should pass

## Common Issues and Solutions

### Issue: ESLint and Prettier conflicts

**Solution:** Ensure `eslint-config-prettier` is the last item in the extends array in `.eslintrc.json`

### Issue: TypeScript errors in .tsx files

**Solution:** Ensure `jsx` is set to `preserve` in `tsconfig.json`

### Issue: Tailwind styles not applying

**Solution:** Verify the content paths in `tailwind.config.ts` match your file structure and include the `src` directory

### Issue: Import alias not working

**Solution:** Ensure the paths in `tsconfig.json` correctly point to `./src/*`

### Issue: Yarn commands not found

**Solution:** Ensure yarn is installed globally: `npm install -g yarn`

## Definition of Done

- [ ] Next.js app initializes without errors
- [ ] TypeScript compilation passes
- [ ] ESLint runs without errors
- [ ] Prettier formats code consistently
- [ ] All yarn scripts work correctly
- [ ] Folder structure follows atomic design principles in src directory
- [ ] Cursor integration works (if using Cursor)
- [ ] Import alias `@/*` correctly resolves to src directory

## Next Steps

Once this task is complete, proceed to:

- Set up environment variables structure
- Configure CommerceTools client
- Create base layout components
