# Task 003: Custom Theme System Implementation

## Task Overview

Using frontend agent, Implement a custom theme system for the MyFleaMarket application that replaces the default shadcn/ui theme with a warm, vintage-inspired color palette. The theme features cream and brown tones, custom fonts, and warm shadows to create a cozy, marketplace aesthetic.

## Objectives

1. Configure Tailwind CSS v4 to use custom theme colors and fonts
2. Implement CSS variables for light and dark theme support
3. Set up theme provider component for theme switching
4. Update shadcn/ui components to use the custom theme
5. Ensure seamless integration with existing components

## Prerequisites

- Task 001 (Project Scaffolding) must be completed
- Task 002 (Layout Implementation) must be completed
- Next.js project with Tailwind CSS v4 and shadcn/ui installed
- Node.js and npm/yarn configured

## Theme Specifications

### Color Palette

- **Light Theme:**

  - Background: Cream (rgb(250, 247, 245))
  - Foreground: Dark (rgb(26, 26, 26))
  - Primary: Red tones (rgb(155, 44, 44))
  - Secondary: Amber/Yellow tones (rgb(253, 242, 214))
  - Muted: Light brown (rgb(240, 235, 232))
  - Accent: Light yellow (rgb(254, 243, 199))

- **Dark Theme:**
  - Background: Dark brown (rgb(28, 25, 23))
  - Foreground: Light (rgb(245, 245, 244))
  - Primary: Bright red (rgb(185, 28, 28))
  - Secondary: Deep amber (rgb(146, 64, 14))
  - Muted: Medium brown (rgb(41, 37, 36))
  - Accent: Amber (rgb(180, 83, 9))

### Typography

- Sans-serif: Poppins
- Serif: Libre Baskerville
- Monospace: IBM Plex Mono

### Shadows

Custom warm-toned shadows with hsl(0 63% 18%) base color

## Step-by-Step Implementation

### Step 1: Install Required Fonts

1. Add Google Fonts to your Next.js project. Update `src/app/layout.tsx`:

```typescript
import { Poppins, Libre_Baskerville, IBM_Plex_Mono } from "next/font/google";

const poppins = Poppins({
  subsets: ["latin"],
  weight: ["300", "400", "500", "600", "700"],
  variable: "--font-poppins",
});

const libreBaskerville = Libre_Baskerville({
  subsets: ["latin"],
  weight: ["400", "700"],
  variable: "--font-libre-baskerville",
});

const ibmPlexMono = IBM_Plex_Mono({
  subsets: ["latin"],
  weight: ["400", "500", "600"],
  variable: "--font-ibm-plex-mono",
});
```

2. Add font variables to the body element:

```typescript
<body className={`${poppins.variable} ${libreBaskerville.variable} ${ibmPlexMono.variable}`}>
```

### Step 2: Create/Update globals.css

1. Create or update `src/app/globals.css` with the theme CSS variables from `/docs/theme-recomendation.css`:

```css
@tailwind base;
@tailwind components;
@tailwind utilities;

@layer base {
  :root {
    --background: rgb(250, 247, 245);
    --foreground: rgb(26, 26, 26);
    /* ... copy all variables from theme-recomendation.css ... */
  }

  .dark {
    --background: rgb(28, 25, 23);
    --foreground: rgb(245, 245, 244);
    /* ... copy all dark theme variables ... */
  }
}

@layer base {
  * {
    @apply border-border;
  }
  body {
    @apply bg-background text-foreground;
    font-feature-settings: "rlig" 1, "calt" 1;
  }
}
```

### Step 3: Configure Tailwind CSS v4

1. Update `tailwind.config.ts` to use the custom theme:

```typescript
import type { Config } from "tailwindcss";

const config: Config = {
  darkMode: ["class"],
  content: [
    "./src/pages/**/*.{js,ts,jsx,tsx,mdx}",
    "./src/components/**/*.{js,ts,jsx,tsx,mdx}",
    "./src/app/**/*.{js,ts,jsx,tsx,mdx}",
  ],
  theme: {
    extend: {
      colors: {
        border: "var(--border)",
        input: "var(--input)",
        ring: "var(--ring)",
        background: "var(--background)",
        foreground: "var(--foreground)",
        primary: {
          DEFAULT: "var(--primary)",
          foreground: "var(--primary-foreground)",
        },
        secondary: {
          DEFAULT: "var(--secondary)",
          foreground: "var(--secondary-foreground)",
        },
        destructive: {
          DEFAULT: "var(--destructive)",
          foreground: "var(--destructive-foreground)",
        },
        muted: {
          DEFAULT: "var(--muted)",
          foreground: "var(--muted-foreground)",
        },
        accent: {
          DEFAULT: "var(--accent)",
          foreground: "var(--accent-foreground)",
        },
        popover: {
          DEFAULT: "var(--popover)",
          foreground: "var(--popover-foreground)",
        },
        card: {
          DEFAULT: "var(--card)",
          foreground: "var(--card-foreground)",
        },
        sidebar: {
          DEFAULT: "var(--sidebar)",
          foreground: "var(--sidebar-foreground)",
          primary: "var(--sidebar-primary)",
          "primary-foreground": "var(--sidebar-primary-foreground)",
          accent: "var(--sidebar-accent)",
          "accent-foreground": "var(--sidebar-accent-foreground)",
          border: "var(--sidebar-border)",
          ring: "var(--sidebar-ring)",
        },
        chart: {
          "1": "var(--chart-1)",
          "2": "var(--chart-2)",
          "3": "var(--chart-3)",
          "4": "var(--chart-4)",
          "5": "var(--chart-5)",
        },
      },
      fontFamily: {
        sans: ["var(--font-poppins)", "sans-serif"],
        serif: ["var(--font-libre-baskerville)", "serif"],
        mono: ["var(--font-ibm-plex-mono)", "monospace"],
      },
      borderRadius: {
        lg: "var(--radius)",
        md: "calc(var(--radius) - 2px)",
        sm: "calc(var(--radius) - 4px)",
      },
      boxShadow: {
        "2xs": "var(--shadow-2xs)",
        xs: "var(--shadow-xs)",
        sm: "var(--shadow-sm)",
        DEFAULT: "var(--shadow)",
        md: "var(--shadow-md)",
        lg: "var(--shadow-lg)",
        xl: "var(--shadow-xl)",
        "2xl": "var(--shadow-2xl)",
      },
    },
  },
  plugins: [require("tailwindcss-animate")],
};

export default config;
```

### Step 4: Create Theme Provider Component

1. Create `src/components/theme-provider.tsx`:

```tsx
"use client";

import * as React from "react";
import { ThemeProvider as NextThemesProvider } from "next-themes";
import { type ThemeProviderProps } from "next-themes/dist/types";

export function ThemeProvider({ children, ...props }: ThemeProviderProps) {
  return <NextThemesProvider {...props}>{children}</NextThemesProvider>;
}
```

2. Install next-themes if not already installed:

```bash
npm install next-themes
```

### Step 5: Update Root Layout

1. Update `src/app/layout.tsx` to wrap the application with ThemeProvider:

```tsx
import { ThemeProvider } from "@/components/theme-provider";

export default function RootLayout({
  children,
}: {
  children: React.ReactNode;
}) {
  return (
    <html lang="en" suppressHydrationWarning>
      <body
        className={`${poppins.variable} ${libreBaskerville.variable} ${ibmPlexMono.variable} font-sans`}
      >
        <ThemeProvider
          attribute="class"
          defaultTheme="system"
          enableSystem
          disableTransitionOnChange
        >
          {children}
        </ThemeProvider>
      </body>
    </html>
  );
}
```

### Step 6: Create Theme Toggle Component (Optional)

1. Create `src/components/theme-toggle.tsx`:

```tsx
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

### Step 7: Update Component Styles

1. Review and update any custom component styles to use the new theme variables
2. Ensure all shadcn/ui components are using the theme colors correctly
3. Test components in both light and dark modes

## Verification Steps

1. **Font Loading:**

   - Verify Poppins loads for body text
   - Verify Libre Baskerville loads for serif elements
   - Verify IBM Plex Mono loads for code blocks

2. **Color Application:**

   - Check background colors match the cream/brown palette
   - Verify primary buttons use red tones
   - Confirm secondary elements use amber/yellow tones
   - Test all color variations in both light and dark modes

3. **Theme Switching:**

   - Test theme toggle functionality
   - Verify smooth transitions between themes
   - Check localStorage persistence of theme preference

4. **Component Consistency:**

   - All shadcn/ui components should use custom theme
   - Shadows should have warm tones
   - Border colors should match theme

5. **Accessibility:**
   - Verify color contrast ratios meet WCAG standards
   - Test with screen readers
   - Ensure keyboard navigation works properly

## Common Issues and Troubleshooting

### Issue 1: Fonts Not Loading

**Solution:** Ensure font imports are correctly placed in layout.tsx and variable names match CSS

### Issue 2: Theme Not Applying

**Solution:**

- Check that ThemeProvider wraps the entire application
- Verify globals.css is imported in layout.tsx
- Ensure Tailwind config extends theme colors correctly

### Issue 3: Dark Mode Not Working

**Solution:**

- Verify `darkMode: ["class"]` in tailwind.config.ts
- Check that theme provider has `attribute="class"`
- Ensure dark class variables are properly defined

### Issue 4: CSS Variables Not Recognized

**Solution:**

- Verify CSS variables are in `:root` and `.dark` selectors
- Check that Tailwind config references variables correctly
- Ensure globals.css is loaded before component styles

### Issue 5: Component Colors Incorrect

**Solution:**

- Update component files to use theme color utilities
- Remove any hardcoded color values
- Use semantic color names (primary, secondary, etc.)

## Definition of Done

- [ ] All required fonts (Poppins, Libre Baskerville, IBM Plex Mono) are installed and loading correctly
- [ ] CSS variables from theme-recomendation.css are implemented in globals.css
- [ ] Tailwind configuration uses custom theme colors and fonts
- [ ] Theme provider component is created and wraps the application
- [ ] Light and dark themes switch correctly
- [ ] All existing components use the new theme colors
- [ ] Custom shadows with warm tones are applied
- [ ] Theme preference persists across page reloads
- [ ] No hardcoded colors remain in component files
- [ ] All theme colors meet WCAG accessibility standards
- [ ] Documentation is updated to reflect theme changes
- [ ] Theme has been tested across different browsers
- [ ] Performance impact of custom fonts is acceptable

## Next Steps

After completing this task, the next logical steps would be:

- Implement specific page layouts using the custom theme
- Create custom themed components for the marketplace
- Add theme-aware animations and transitions
- Implement theme customization options for users

## Resources

- [Tailwind CSS v4 Documentation](https://tailwindcss.com/docs)
- [shadcn/ui Theming Guide](https://ui.shadcn.com/docs/theming)
- [next-themes Documentation](https://github.com/pacocoursey/next-themes)
- [CSS Custom Properties Guide](https://developer.mozilla.org/en-US/docs/Web/CSS/Using_CSS_custom_properties)
