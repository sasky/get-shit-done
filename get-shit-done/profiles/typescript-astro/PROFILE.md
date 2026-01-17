---
name: typescript-astro
display_name: "TypeScript/Astro"
version: 1.0.0

stack:
  language: TypeScript
  language_version: "5.6"
  framework: Astro
  framework_version: "5.x"
  runtime: node
  runtime_version: "22.x"
  package_manager: npm

analysis:
  formatter:
    tool: prettier
    command: "npx prettier --write"
    verify_command: "npx prettier --check"
    run_after: task
    auto_fix: true
  linter:
    tool: eslint
    command: "npx eslint --max-warnings 0"
    fix_command: "npx eslint --fix"
    run_after: task
    auto_fix: true
    block_on_failure: true
    config: "@typescript-eslint/strict + astro/recommended"
  type_checker:
    tool: typescript
    command: "npx tsc --noEmit"
    strict_options:
      - strict: true
      - noUncheckedIndexedAccess: true
      - exactOptionalPropertyTypes: true
    run_after: task
    block_on_failure: true

testing:
  unit:
    framework: vitest
    command: "npm test"
  e2e:
    framework: playwright
    command: "npx playwright test"

deployment:
  provider: digitalocean
  type: app-platform-static
  local_dev:
    setup: ["npm install"]
    run: "npm run dev"
    port: 4321
  staging:
    branch: develop
    auto_deploy: true
  production:
    branch: main
    auto_deploy: false
---

# TypeScript/Astro Tech Stack Profile

This profile provides a modern Astro 5 development setup with strict TypeScript, ESLint strict mode, Vitest for unit tests, and Playwright for E2E testing.

## Project Structure

```
project-name/
├── src/
│   ├── components/           # Astro/React/Vue components
│   │   ├── ui/              # Reusable UI components
│   │   └── layout/          # Layout components
│   ├── layouts/             # Page layouts
│   │   └── BaseLayout.astro
│   ├── pages/               # File-based routing
│   │   ├── index.astro
│   │   └── api/             # API routes (if using SSR)
│   ├── content/             # Content collections
│   │   └── config.ts
│   ├── lib/                 # Shared utilities
│   │   ├── utils.ts
│   │   └── types.ts
│   ├── styles/              # Global styles
│   │   └── global.css
│   └── env.d.ts             # Environment type declarations
├── public/                  # Static assets
├── tests/
│   ├── unit/               # Vitest unit tests
│   └── e2e/                # Playwright E2E tests
├── astro.config.mjs        # Astro configuration
├── tsconfig.json           # TypeScript configuration
├── eslint.config.js        # ESLint flat config
├── prettier.config.js      # Prettier configuration
├── vitest.config.ts        # Vitest configuration
├── playwright.config.ts    # Playwright configuration
└── package.json
```

## tsconfig.json (Strict Configuration)

```json
{
  "extends": "astro/tsconfigs/strict",
  "compilerOptions": {
    "target": "ES2022",
    "module": "ESNext",
    "moduleResolution": "bundler",
    "resolveJsonModule": true,
    "isolatedModules": true,
    "noEmit": true,
    "jsx": "react-jsx",
    "jsxImportSource": "react",

    "strict": true,
    "noUncheckedIndexedAccess": true,
    "exactOptionalPropertyTypes": true,
    "noImplicitReturns": true,
    "noFallthroughCasesInSwitch": true,
    "noUnusedLocals": true,
    "noUnusedParameters": true,
    "noPropertyAccessFromIndexSignature": true,
    "forceConsistentCasingInFileNames": true,
    "verbatimModuleSyntax": true,

    "baseUrl": ".",
    "paths": {
      "@/*": ["src/*"],
      "@components/*": ["src/components/*"],
      "@layouts/*": ["src/layouts/*"],
      "@lib/*": ["src/lib/*"],
      "@content/*": ["src/content/*"]
    }
  },
  "include": ["src", "tests", "*.config.ts", "*.config.js"],
  "exclude": ["node_modules", "dist"]
}
```

## eslint.config.js (Flat Config - Strict)

```javascript
import eslint from '@eslint/js';
import tseslint from 'typescript-eslint';
import astroParser from 'astro-eslint-parser';
import astroPlugin from 'eslint-plugin-astro';
import jsxA11y from 'eslint-plugin-jsx-a11y';

export default tseslint.config(
  eslint.configs.recommended,
  ...tseslint.configs.strictTypeChecked,
  ...tseslint.configs.stylisticTypeChecked,
  ...astroPlugin.configs['flat/recommended'],
  {
    languageOptions: {
      parserOptions: {
        project: true,
        tsconfigRootDir: import.meta.dirname,
      },
    },
  },
  {
    files: ['**/*.astro'],
    languageOptions: {
      parser: astroParser,
      parserOptions: {
        parser: tseslint.parser,
        extraFileExtensions: ['.astro'],
      },
    },
  },
  {
    plugins: {
      'jsx-a11y': jsxA11y,
    },
    rules: {
      ...jsxA11y.configs.strict.rules,
    },
  },
  {
    rules: {
      // TypeScript strict rules
      '@typescript-eslint/no-explicit-any': 'error',
      '@typescript-eslint/no-unsafe-assignment': 'error',
      '@typescript-eslint/no-unsafe-member-access': 'error',
      '@typescript-eslint/no-unsafe-call': 'error',
      '@typescript-eslint/no-unsafe-return': 'error',
      '@typescript-eslint/no-unsafe-argument': 'error',
      '@typescript-eslint/require-await': 'error',
      '@typescript-eslint/no-floating-promises': 'error',
      '@typescript-eslint/no-misused-promises': 'error',
      '@typescript-eslint/strict-boolean-expressions': 'error',
      '@typescript-eslint/switch-exhaustiveness-check': 'error',
      '@typescript-eslint/consistent-type-imports': [
        'error',
        { prefer: 'type-imports', fixStyle: 'inline-type-imports' },
      ],
      '@typescript-eslint/consistent-type-exports': [
        'error',
        { fixMixedExportsWithInlineTypeSpecifier: true },
      ],
      '@typescript-eslint/no-import-type-side-effects': 'error',
      '@typescript-eslint/naming-convention': [
        'error',
        {
          selector: 'default',
          format: ['camelCase'],
          leadingUnderscore: 'allow',
        },
        {
          selector: 'variable',
          format: ['camelCase', 'UPPER_CASE', 'PascalCase'],
        },
        {
          selector: 'typeLike',
          format: ['PascalCase'],
        },
        {
          selector: 'enumMember',
          format: ['PascalCase'],
        },
      ],

      // General rules
      'no-console': ['error', { allow: ['warn', 'error'] }],
      'no-debugger': 'error',
      eqeqeq: ['error', 'always'],
      'prefer-const': 'error',
      'no-var': 'error',
    },
  },
  {
    files: ['**/*.config.{js,ts,mjs}', 'tests/**/*'],
    rules: {
      '@typescript-eslint/no-unsafe-assignment': 'off',
      '@typescript-eslint/no-unsafe-member-access': 'off',
      '@typescript-eslint/no-unsafe-call': 'off',
    },
  },
  {
    ignores: ['dist/', 'node_modules/', '.astro/'],
  }
);
```

## prettier.config.js

```javascript
/** @type {import("prettier").Config} */
export default {
  semi: true,
  singleQuote: true,
  tabWidth: 2,
  trailingComma: 'es5',
  printWidth: 100,
  plugins: ['prettier-plugin-astro'],
  overrides: [
    {
      files: '*.astro',
      options: {
        parser: 'astro',
      },
    },
  ],
};
```

## Vitest Configuration

### vitest.config.ts

```typescript
import { getViteConfig } from 'astro/config';

export default getViteConfig({
  test: {
    include: ['tests/unit/**/*.{test,spec}.{js,ts}'],
    coverage: {
      provider: 'v8',
      reporter: ['text', 'json', 'html'],
      include: ['src/**/*.{ts,tsx}'],
      exclude: ['src/**/*.d.ts', 'src/env.d.ts'],
      thresholds: {
        lines: 80,
        functions: 80,
        branches: 80,
        statements: 80,
      },
    },
    globals: true,
    environment: 'jsdom',
  },
});
```

### Example Unit Test

```typescript
// tests/unit/utils.test.ts
import { describe, it, expect } from 'vitest';
import { formatDate, slugify } from '@lib/utils';

describe('formatDate', () => {
  it('formats date correctly', () => {
    const date = new Date('2025-01-15');
    expect(formatDate(date)).toBe('January 15, 2025');
  });

  it('handles invalid dates', () => {
    expect(() => formatDate(new Date('invalid'))).toThrow();
  });
});

describe('slugify', () => {
  it('converts string to slug', () => {
    expect(slugify('Hello World')).toBe('hello-world');
  });

  it('removes special characters', () => {
    expect(slugify('Hello! @World#')).toBe('hello-world');
  });
});
```

## Playwright Configuration

### playwright.config.ts

```typescript
import { defineConfig, devices } from '@playwright/test';

export default defineConfig({
  testDir: './tests/e2e',
  fullyParallel: true,
  forbidOnly: !!process.env.CI,
  retries: process.env.CI ? 2 : 0,
  workers: process.env.CI ? 1 : undefined,
  reporter: 'html',
  use: {
    baseURL: 'http://localhost:4321',
    trace: 'on-first-retry',
    screenshot: 'only-on-failure',
  },
  projects: [
    {
      name: 'chromium',
      use: { ...devices['Desktop Chrome'] },
    },
    {
      name: 'firefox',
      use: { ...devices['Desktop Firefox'] },
    },
    {
      name: 'webkit',
      use: { ...devices['Desktop Safari'] },
    },
    {
      name: 'Mobile Chrome',
      use: { ...devices['Pixel 5'] },
    },
  ],
  webServer: {
    command: 'npm run preview',
    url: 'http://localhost:4321',
    reuseExistingServer: !process.env.CI,
  },
});
```

### Example E2E Test

```typescript
// tests/e2e/navigation.spec.ts
import { test, expect } from '@playwright/test';

test.describe('Navigation', () => {
  test('homepage loads correctly', async ({ page }) => {
    await page.goto('/');
    await expect(page).toHaveTitle(/My Site/);
    await expect(page.locator('h1')).toBeVisible();
  });

  test('navigation links work', async ({ page }) => {
    await page.goto('/');
    await page.click('a[href="/about"]');
    await expect(page).toHaveURL('/about');
    await expect(page.locator('h1')).toContainText('About');
  });

  test('mobile menu works', async ({ page }) => {
    await page.setViewportSize({ width: 375, height: 667 });
    await page.goto('/');
    await page.click('[data-testid="mobile-menu-button"]');
    await expect(page.locator('[data-testid="mobile-menu"]')).toBeVisible();
  });
});
```

## Package.json Scripts

```json
{
  "scripts": {
    "dev": "astro dev",
    "build": "astro check && astro build",
    "preview": "astro preview",
    "astro": "astro",
    "lint": "eslint . --max-warnings 0",
    "lint:fix": "eslint . --fix",
    "format": "prettier --write .",
    "format:check": "prettier --check .",
    "typecheck": "tsc --noEmit",
    "test": "vitest run",
    "test:watch": "vitest",
    "test:coverage": "vitest run --coverage",
    "test:e2e": "playwright test",
    "test:e2e:ui": "playwright test --ui",
    "check": "npm run format:check && npm run lint && npm run typecheck && npm run test"
  }
}
```

## DigitalOcean App Platform Deployment

### app.yaml Template (Static Site)

```yaml
name: project-name
region: nyc
static_sites:
  - name: web
    github:
      repo: username/repo-name
      branch: main
      deploy_on_push: false
    source_dir: /
    build_command: npm run build
    output_dir: dist
    environment_slug: node-js
    envs:
      - key: NODE_VERSION
        value: "22"
      - key: PUBLIC_API_URL
        scope: BUILD_TIME
        value: ${APP_URL}
```

### Deployment Steps

1. **Create DigitalOcean App:**
   ```bash
   doctl apps create --spec app.yaml
   ```

2. **Configure environment:**
   ```bash
   doctl apps update APP_ID --spec app.yaml
   ```

3. **Deploy staging:**
   - Push to `develop` branch
   - Auto-deploys if configured

4. **Deploy production:**
   ```bash
   doctl apps create-deployment APP_ID
   ```

## CI/CD Integration

### GitHub Actions Workflow

```yaml
name: CI

on:
  push:
    branches: [main, develop]
  pull_request:
    branches: [main, develop]

jobs:
  check:
    runs-on: ubuntu-latest

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Format check
        run: npm run format:check

      - name: Lint
        run: npm run lint

      - name: Type check
        run: npm run typecheck

      - name: Unit tests
        run: npm run test:coverage

      - name: Build
        run: npm run build

      - name: Upload coverage
        uses: codecov/codecov-action@v4
        with:
          files: coverage/coverage-final.json

  e2e:
    runs-on: ubuntu-latest
    needs: check

    steps:
      - uses: actions/checkout@v4

      - name: Setup Node.js
        uses: actions/setup-node@v4
        with:
          node-version: '22'
          cache: 'npm'

      - name: Install dependencies
        run: npm ci

      - name: Install Playwright browsers
        run: npx playwright install --with-deps

      - name: Build
        run: npm run build

      - name: Run E2E tests
        run: npm run test:e2e

      - name: Upload test results
        uses: actions/upload-artifact@v4
        if: always()
        with:
          name: playwright-report
          path: playwright-report/
          retention-days: 30
```

## Analysis Commands Reference

| Phase | Command | Purpose |
|-------|---------|---------|
| After task | `npx prettier --write {files}` | Auto-fix formatting |
| After task | `npx prettier --check {files}` | Verify formatting |
| After task | `npx eslint --fix {files}` | Auto-fix lint issues |
| After task | `npx eslint --max-warnings 0 {files}` | Lint check (zero tolerance) |
| After task | `npx tsc --noEmit` | Type check |
| Before commit | All of the above | Ensure code quality |
| Unit tests | `npm test` | Run Vitest unit tests |
| E2E tests | `npx playwright test` | Run Playwright E2E tests |

## Astro Integration Notes

### Framework Components

For React/Vue/Svelte components, install the appropriate integration:

```bash
# React
npx astro add react

# Vue
npx astro add vue

# Svelte
npx astro add svelte
```

### Content Collections

Define content schemas in `src/content/config.ts`:

```typescript
import { defineCollection, z } from 'astro:content';

const blogCollection = defineCollection({
  type: 'content',
  schema: z.object({
    title: z.string(),
    description: z.string(),
    pubDate: z.coerce.date(),
    updatedDate: z.coerce.date().optional(),
    heroImage: z.string().optional(),
    draft: z.boolean().default(false),
    tags: z.array(z.string()).default([]),
  }),
});

export const collections = {
  blog: blogCollection,
};
```

### View Transitions

Enable view transitions in layouts:

```astro
---
import { ViewTransitions } from 'astro:transitions';
---
<html>
  <head>
    <ViewTransitions />
  </head>
  <body>
    <slot />
  </body>
</html>
```
