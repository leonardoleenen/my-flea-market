# Task 002: Basic Layout Structure Setup

## Task Overview

This task establishes the foundational layout structure for the MyFleaMarket application using Next.js App Router, Tailwind CSS, and shadcn/ui components. The goal is to create a working baseline with all styling tools properly configured and validated. Frontend Agent is required to this task

## Objectives

1. Set up Next.js App Router layout structure in the `src` directory
2. Configure and validate Tailwind CSS v4
3. Install and configure shadcn/ui component library
4. Implement a basic theme system using CSS variables
5. Create a simple "Hello World" page to validate the entire setup
6. Ensure all tools work together harmoniously

## Prerequisites

- Task 001 (Project Scaffold) completed successfully
- Next.js project initialized with TypeScript
- Node.js and npm/yarn installed
- Basic understanding of Next.js App Router structure

## Step-by-Step Instructions

### Step 1: Install and Configure shadcn/ui

1. **Initialize shadcn/ui in your project:**

   ```bash
   npx shadcn-ui@latest init
   ```

2. **During initialization, select the following options:**

   - Would you like to use TypeScript? → Yes
   - Which style would you like to use? → Default
   - Which color would you like to use as base color? → Slate
   - Where is your global CSS file? → `src/app/globals.css`
   - Would you like to use CSS variables for colors? → Yes
   - Where is your tailwind.config.js located? → `tailwind.config.ts`
   - Configure the import alias for components? → `@/components`
   - Configure the import alias for utils? → `@/lib/utils`

3. **Verify the installation created:**
   - `components.json` file in the root
   - `src/lib/utils.ts` file
   - Updated `tailwind.config.ts` with necessary plugins
   - Updated `src/app/globals.css` with CSS variables

### Step 2: Create the Layout Structure

1. **Create the root layout file at `src/app/layout.tsx`:**

   ```typescript
   import type { Metadata } from "next";
   import { Inter } from "next/font/google";
   import "./globals.css";

   const inter = Inter({ subsets: ["latin"] });

   export const metadata: Metadata = {
     title: "MyFleaMarket - Buy and Sell Locally",
     description:
       "A modern marketplace for buying and selling items in your local community",
   };

   export default function RootLayout({
     children,
   }: {
     children: React.ReactNode;
   }) {
     return (
       <html lang="en">
         <body className={inter.className}>
           <div className="min-h-screen bg-background">{children}</div>
         </body>
       </html>
     );
   }
   ```

2. **Ensure the globals.css file includes:**

   ```css
   @tailwind base;
   @tailwind components;
   @tailwind utilities;

   @layer base {
     :root {
       --background: 0 0% 100%;
       --foreground: 222.2 84% 4.9%;
       --card: 0 0% 100%;
       --card-foreground: 222.2 84% 4.9%;
       --popover: 0 0% 100%;
       --popover-foreground: 222.2 84% 4.9%;
       --primary: 222.2 47.4% 11.2%;
       --primary-foreground: 210 40% 98%;
       --secondary: 210 40% 96.1%;
       --secondary-foreground: 222.2 47.4% 11.2%;
       --muted: 210 40% 96.1%;
       --muted-foreground: 215.4 16.3% 46.9%;
       --accent: 210 40% 96.1%;
       --accent-foreground: 222.2 47.4% 11.2%;
       --destructive: 0 84.2% 60.2%;
       --destructive-foreground: 210 40% 98%;
       --border: 214.3 31.8% 91.4%;
       --input: 214.3 31.8% 91.4%;
       --ring: 222.2 84% 4.9%;
       --radius: 0.5rem;
     }

     .dark {
       --background: 222.2 84% 4.9%;
       --foreground: 210 40% 98%;
       --card: 222.2 84% 4.9%;
       --card-foreground: 210 40% 98%;
       --popover: 222.2 84% 4.9%;
       --popover-foreground: 210 40% 98%;
       --primary: 210 40% 98%;
       --primary-foreground: 222.2 47.4% 11.2%;
       --secondary: 217.2 32.6% 17.5%;
       --secondary-foreground: 210 40% 98%;
       --muted: 217.2 32.6% 17.5%;
       --muted-foreground: 215 20.2% 65.1%;
       --accent: 217.2 32.6% 17.5%;
       --accent-foreground: 210 40% 98%;
       --destructive: 0 62.8% 30.6%;
       --destructive-foreground: 210 40% 98%;
       --border: 217.2 32.6% 17.5%;
       --input: 217.2 32.6% 17.5%;
       --ring: 212.7 26.8% 83.9%;
     }
   }

   @layer base {
     * {
       @apply border-border;
     }
     body {
       @apply bg-background text-foreground;
     }
   }
   ```

### Step 3: Create a Simple Page

1. **Create the home page at `src/app/page.tsx`:**

   ```typescript
   import { Button } from "@/components/ui/button";

   export default function HomePage() {
     return (
       <main className="flex min-h-screen flex-col items-center justify-center p-24">
         <div className="max-w-2xl mx-auto text-center space-y-8">
           <h1 className="text-4xl font-bold tracking-tight sm:text-6xl">
             Hello World
           </h1>
           <p className="text-lg text-muted-foreground">
             Welcome to MyFleaMarket - Your layout is properly configured!
           </p>
           <div className="flex gap-4 justify-center">
             <Button>Primary Button</Button>
             <Button variant="secondary">Secondary Button</Button>
             <Button variant="outline">Outline Button</Button>
           </div>
         </div>
       </main>
     );
   }
   ```

2. **Install the Button component from shadcn/ui:**
   ```bash
   npx shadcn-ui@latest add button
   ```

### Step 4: Set Up Theme System

1. **Create a theme provider at `src/components/providers/theme-provider.tsx`:**

   ```typescript
   "use client";

   import * as React from "react";
   import { ThemeProvider as NextThemesProvider } from "next-themes";
   import { type ThemeProviderProps } from "next-themes/dist/types";

   export function ThemeProvider({ children, ...props }: ThemeProviderProps) {
     return <NextThemesProvider {...props}>{children}</NextThemesProvider>;
   }
   ```

2. **Install next-themes:**

   ```bash
   npm install next-themes
   ```

3. **Update the root layout to include the theme provider:**

   ```typescript
   import { ThemeProvider } from "@/components/providers/theme-provider";

   export default function RootLayout({
     children,
   }: {
     children: React.ReactNode;
   }) {
     return (
       <html lang="en" suppressHydrationWarning>
         <body className={inter.className}>
           <ThemeProvider
             attribute="class"
             defaultTheme="system"
             enableSystem
             disableTransitionOnChange
           >
             <div className="min-h-screen bg-background">{children}</div>
           </ThemeProvider>
         </body>
       </html>
     );
   }
   ```

### Step 5: Validate the Setup

1. **Start the development server:**

   ```bash
   npm run dev
   ```

2. **Navigate to http://localhost:3000 and verify:**

   - The page loads without errors
   - "Hello World" text is displayed
   - Buttons are properly styled
   - Tailwind utilities are working (check spacing, colors)
   - shadcn/ui components render correctly

3. **Test theme switching by adding a theme toggle component:**

   ```bash
   npx shadcn-ui@latest add dropdown-menu
   ```

   Then create `src/components/theme-toggle.tsx`:

   ```typescript
   "use client";

   import * as React from "react";
   import { Moon, Sun } from "lucide-react";
   import { useTheme } from "next-themes";

   import { Button } from "@/components/ui/button";
   import {
     DropdownMenu,
     DropdownMenuContent,
     DropdownMenuItem,
     DropdownMenuTrigger,
   } from "@/components/ui/dropdown-menu";

   export function ThemeToggle() {
     const { setTheme } = useTheme();

     return (
       <DropdownMenu>
         <DropdownMenuTrigger asChild>
           <Button variant="outline" size="icon">
             <Sun className="h-[1.2rem] w-[1.2rem] rotate-0 scale-100 transition-all dark:-rotate-90 dark:scale-0" />
             <Moon className="absolute h-[1.2rem] w-[1.2rem] rotate-90 scale-0 transition-all dark:rotate-0 dark:scale-100" />
             <span className="sr-only">Toggle theme</span>
           </Button>
         </DropdownMenuTrigger>
         <DropdownMenuContent align="end">
           <DropdownMenuItem onClick={() => setTheme("light")}>
             Light
           </DropdownMenuItem>
           <DropdownMenuItem onClick={() => setTheme("dark")}>
             Dark
           </DropdownMenuItem>
           <DropdownMenuItem onClick={() => setTheme("system")}>
             System
           </DropdownMenuItem>
         </DropdownMenuContent>
       </DropdownMenu>
     );
   }
   ```

## Verification Steps

1. **File Structure Verification:**

   ```
   src/
   ├── app/
   │   ├── layout.tsx
   │   ├── page.tsx
   │   └── globals.css
   ├── components/
   │   ├── ui/
   │   │   └── button.tsx
   │   ├── providers/
   │   │   └── theme-provider.tsx
   │   └── theme-toggle.tsx
   └── lib/
       └── utils.ts
   ```

2. **Functionality Checks:**

   - [ ] Page loads without console errors
   - [ ] Tailwind classes apply correctly
   - [ ] shadcn/ui components render with proper styling
   - [ ] Theme switching works (light/dark/system)
   - [ ] CSS variables are properly defined
   - [ ] Typography scales appropriately
   - [ ] Responsive breakpoints work

3. **Code Quality Checks:**
   - [ ] TypeScript compiles without errors
   - [ ] No ESLint warnings
   - [ ] Components follow functional component pattern
   - [ ] Proper file naming conventions

## Common Issues and Troubleshooting

### Issue 1: CSS not loading properly

**Solution:** Ensure `globals.css` is imported in the root layout and the path is correct.

### Issue 2: shadcn/ui components not styled

**Solution:** Verify that:

- `components.json` exists and has correct paths
- Tailwind config includes the content paths for components
- CSS variables are defined in globals.css

### Issue 3: Theme switching not working

**Solution:** Check that:

- `suppressHydrationWarning` is added to the html tag
- ThemeProvider wraps the entire application
- next-themes is properly installed

### Issue 4: TypeScript errors with shadcn/ui

**Solution:** Ensure:

- tsconfig.json has proper path aliases
- @/components and @/lib aliases are configured
- Types are properly installed

### Issue 5: Tailwind v4 compatibility

**Solution:** If using Tailwind v4:

- Update config syntax to match v4 requirements
- Check for deprecated utilities
- Ensure PostCSS config is compatible

## Definition of Done

- [ ] All required packages are installed (shadcn/ui, next-themes)
- [ ] Layout structure follows Next.js App Router conventions
- [ ] Basic page displays "Hello World" with proper styling
- [ ] Tailwind CSS utilities work correctly
- [ ] shadcn/ui components render with correct styling
- [ ] Theme system allows switching between light/dark/system
- [ ] No console errors or warnings
- [ ] TypeScript compiles successfully
- [ ] All files follow the atomic design structure
- [ ] Code is clean, readable, and follows project conventions
- [ ] Development server runs without issues
- [ ] All verification steps pass

## Notes

- This setup provides the foundation for all future UI development
- The theme system will be extended in future tasks
- Keep the layout simple for now; complexity will be added incrementally
- Focus on establishing patterns that scale well
