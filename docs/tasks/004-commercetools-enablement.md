# Task 004: CommerceTools Platform Enablement

## Task Overview

This task focuses on setting up CommerceTools integration for the MyFleaMarket Next.js application. The goal is to establish a robust connection to the CommerceTools platform using the TypeScript SDK and GraphQL API, enabling type-safe access to commerce functionality including products, categories, carts, orders, and customers. To implement this task you need to use frontend and commercetools-expert

## Objectives

1. Install and configure the CommerceTools TypeScript SDK
2. Set up GraphQL integration with type generation using graphql-codegen
3. Create a reusable API client with proper authentication
4. Implement type-safe GraphQL query execution
5. Configure environment variables for secure credential management
6. Create helper utilities for common CommerceTools operations
7. Ensure proper error handling and logging

## Prerequisites

- **Task 001 (Project Scaffolding)** must be completed - Next.js project with TypeScript
- **Task 002 (Layout Implementation)** must be completed - Basic application structure
- **Task 003 (Theme System)** must be completed - UI foundation ready
- Node.js 18.17 or later
- Yarn package manager
- Access to a CommerceTools project with API credentials

## Required NPM Packages

### Core Dependencies

```json
{
  "dependencies": {
    "@commercetools/ts-client": "latest",
    "@commercetools/platform-sdk": "latest",
    "graphql": "^16.8.1",
    "node-fetch": "^2.7.0",
    "dotenv": "^16.4.5"
  },
  "devDependencies": {
    "@0no-co/graphqlsp": "latest",
    "@graphql-codegen/cli": "latest",
    "@graphql-codegen/client-preset": "latest",
    "@graphql-codegen/schema-ast": "latest",
    "@types/node": "^20.11.24",
    "@parcel/watcher": "latest"
  }
}
```

## Step-by-Step Instructions

### Step 1: Install CommerceTools Dependencies

Install all required packages for CommerceTools integration:

```bash
# Core CommerceTools packages
yarn add @commercetools/ts-client @commercetools/platform-sdk graphql node-fetch dotenv

# Development dependencies for GraphQL type generation
yarn add -D @0no-co/graphqlsp @graphql-codegen/cli @graphql-codegen/client-preset @graphql-codegen/schema-ast @types/node @parcel/watcher
```

### Step 2: Configure TypeScript for GraphQL

Update `tsconfig.json` to support GraphQL type generation:

```json
{
  "compilerOptions": {
    // ... existing options ...
    "plugins": [
      {
        "name": "next"
      },
      {
        "name": "@0no-co/graphqlsp",
        "schema": "src/lib/commercetools/generated/commercetools.graphql"
      }
    ]
  }
}
```

### Step 3: Create GraphQL Code Generation Configuration

Create `codegen.ts` in the project root:

```typescript
import type { CodegenConfig } from "@graphql-codegen/cli";

const ctSchemaUrl =
  "https://raw.githubusercontent.com/commercetools/commercetools-api-reference/refs/heads/main/api-specs/graphql/schema.sdl";

const config: CodegenConfig = {
  overwrite: true,
  schema: {
    [ctSchemaUrl]: {
      method: "GET",
      handleAsSDL: true,
      assumeValidSDL: true,
    },
  },
  documents: ["src/**/*.ts", "src/**/*.tsx"],
  ignoreNoDocuments: true,
  generates: {
    "./src/lib/commercetools/generated/": {
      preset: "client",
      presetConfig: {
        skipTypename: true,
        useTypeImports: true,
        fragmentMasking: false,
        arrayInputCoercion: false,
      },
    },
    "./src/lib/commercetools/generated/commercetools.graphql": {
      plugins: ["schema-ast"],
      config: {
        includeDirectives: true,
      },
    },
  },
};

export default config;
```

### Step 4: Update Package.json Scripts

Add code generation scripts to `package.json`:

```json
{
  "scripts": {
    // ... existing scripts ...
    "codegen": "graphql-codegen --config codegen.ts",
    "codegen:watch": "graphql-codegen --config codegen.ts --watch"
  }
}
```

### Step 5: Create CommerceTools REST API Client

Create `src/lib/commercetools/client.ts`:

```typescript
import fetch from "node-fetch";
import { createApiBuilderFromCtpClient } from "@commercetools/platform-sdk";
import { ClientBuilder } from "@commercetools/ts-client";
import type {
  AuthMiddlewareOptions,
  HttpMiddlewareOptions,
  Client,
} from "@commercetools/ts-client";

// Validate environment variables
const requiredEnvVars = [
  "CTP_PROJECT_KEY",
  "CTP_CLIENT_ID",
  "CTP_CLIENT_SECRET",
  "CTP_AUTH_URL",
  "CTP_API_URL",
  "CTP_SCOPES",
];

requiredEnvVars.forEach((varName) => {
  if (!process.env[varName]) {
    throw new Error(`Missing required environment variable: ${varName}`);
  }
});

const projectKey = process.env.CTP_PROJECT_KEY!;
const clientId = process.env.CTP_CLIENT_ID!;
const clientSecret = process.env.CTP_CLIENT_SECRET!;
const authUrl = process.env.CTP_AUTH_URL!;
const apiUrl = process.env.CTP_API_URL!;
const scopes = process.env.CTP_SCOPES!.split(",");

// Auth Middleware Options
const authMiddlewareOptions: AuthMiddlewareOptions = {
  host: authUrl,
  projectKey,
  credentials: { clientId, clientSecret },
  scopes,
  httpClient: fetch,
};

// HTTP Middleware Options
const httpMiddlewareOptions: HttpMiddlewareOptions = {
  host: apiUrl,
  includeResponseHeaders: true,
  maskSensitiveHeaderData: true,
  includeOriginalRequest: false,
  includeRequestInErrorResponse: false,
  enableRetry: true,
  retryConfig: {
    maxRetries: 3,
    retryDelay: 200,
    backoff: false,
    retryCodes: [500, 502, 503, 504],
  },
  httpClient: fetch,
};

// Create correlation ID middleware
function createCorrelationIdMiddleware() {
  return (next: any) => (request: any) => {
    return next({
      ...request,
      headers: {
        ...request.headers,
        "X-Correlation-ID": crypto.randomUUID(),
      },
    });
  };
}

// Build the client
const ctpClient: Client = new ClientBuilder()
  .withProjectKey(projectKey)
  .withClientCredentialsFlow(authMiddlewareOptions)
  .withHttpMiddleware(httpMiddlewareOptions)
  .withMiddleware(createCorrelationIdMiddleware())
  .build();

// Create API root for REST API calls
export const apiRoot = createApiBuilderFromCtpClient(ctpClient).withProjectKey({
  projectKey,
});

// Export the raw client for GraphQL usage
export { ctpClient, projectKey };
```

### Step 6: Create GraphQL Client

Create `src/lib/commercetools/graphql-client.ts`:

```typescript
import type { TypedDocumentNode } from "@graphql-typed-document-node/core";
import { print } from "graphql";
import { ctpClient, projectKey } from "./client";
import type { ClientRequest } from "@commercetools/ts-client";

const graphqlEndpoint = `/${projectKey}/graphql`;

export async function executeGraphQL<TResult, TVariables>(
  document: TypedDocumentNode<TResult, TVariables>,
  ...[variables]: TVariables extends Record<string, never> ? [] : [TVariables]
): Promise<TResult> {
  const query = print(document);
  const body = JSON.stringify({
    query,
    variables: variables ?? undefined,
  });

  const request: ClientRequest = {
    uri: graphqlEndpoint,
    method: "POST",
    headers: {
      "Content-Type": "application/json",
      Accept: "application/json",
    },
    body,
  };

  try {
    const response = await ctpClient.execute(request);

    if (response.error) {
      console.error("CommerceTools API Error:", {
        statusCode: response.error.statusCode,
        code: response.error.code,
        message: response.error.message,
      });
      throw new Error(
        `CommerceTools API Error: ${response.error.statusCode} - ${response.error.message}`
      );
    }

    const result = response.body as {
      data?: TResult;
      errors?: Array<{
        message: string;
        path?: string[];
        extensions?: Record<string, any>;
      }>;
    };

    if (result.errors && result.errors.length > 0) {
      console.error("GraphQL Errors:", JSON.stringify(result.errors, null, 2));
      throw new Error(
        `GraphQL Errors: ${result.errors.map((e) => e.message).join(", ")}`
      );
    }

    if (!result.data) {
      throw new Error("No data returned from GraphQL query");
    }

    return result.data;
  } catch (error) {
    console.error("Error executing GraphQL query:", error);
    throw error;
  }
}
```

### Step 7: Create Example GraphQL Queries

Create `src/lib/commercetools/queries/project-info.ts`:

```typescript
import { graphql } from "../generated";
import { executeGraphQL } from "../graphql-client";

const GetProjectSettingsQuery = graphql(`
  query GetProjectSettings {
    project {
      key
      name
      countries
      currencies
      languages
      createdAt
      version
      carts {
        countryTaxRateFallbackEnabled
        deleteDaysAfterLastModification
      }
      messages {
        enabled
        deleteDaysAfterCreation
      }
      shippingRateInputType {
        type
      }
    }
  }
`);

export async function getProjectSettings() {
  try {
    // @ts-expect-error Remove after running yarn codegen
    const result = await executeGraphQL(GetProjectSettingsQuery);
    return result.project;
  } catch (error) {
    console.error("Failed to fetch project settings:", error);
    throw error;
  }
}
```

Create `src/lib/commercetools/queries/products.ts`:

```typescript
import { graphql } from "../generated";
import { executeGraphQL } from "../graphql-client";

const GetProductsQuery = graphql(`
  query GetProducts($limit: Int = 20, $offset: Int = 0, $locale: Locale!) {
    products(limit: $limit, offset: $offset) {
      total
      offset
      count
      results {
        id
        key
        version
        createdAt
        lastModifiedAt
        masterData {
          current {
            name(locale: $locale)
            slug(locale: $locale)
            description(locale: $locale)
            categories {
              id
              key
            }
            masterVariant {
              id
              sku
              prices {
                value {
                  currencyCode
                  centAmount
                }
                country
              }
              images {
                url
                label
                dimensions {
                  w
                  h
                }
              }
              attributesRaw {
                name
                value
              }
            }
          }
          published
        }
      }
    }
  }
`);

export async function getProducts(
  locale: string = "en",
  limit: number = 20,
  offset: number = 0
) {
  try {
    // @ts-expect-error Remove after running yarn codegen
    const result = await executeGraphQL(GetProductsQuery, {
      limit,
      offset,
      locale,
    });
    return result.products;
  } catch (error) {
    console.error("Failed to fetch products:", error);
    throw error;
  }
}
```

### Step 8: Create Utility Functions

Create `src/lib/commercetools/utils/price.ts`:

```typescript
export function formatPrice(centAmount: number, currencyCode: string): string {
  const amount = centAmount / 100;
  return new Intl.NumberFormat("en-US", {
    style: "currency",
    currency: currencyCode,
  }).format(amount);
}

export function calculateDiscountPercentage(
  originalPrice: number,
  discountedPrice: number
): number {
  if (originalPrice <= 0) return 0;
  return Math.round(((originalPrice - discountedPrice) / originalPrice) * 100);
}
```

Create `src/lib/commercetools/utils/locale.ts`:

```typescript
export function parseLocale(locale: string): {
  language: string;
  country?: string;
} {
  const parts = locale.split(/[-_]/);
  return {
    language: parts[0],
    country: parts[1]?.toUpperCase(),
  };
}

export function formatLocaleForCT(locale: string): string {
  const { language, country } = parseLocale(locale);
  return country ? `${language}-${country}` : language;
}
```

### Step 9: Create Type Definitions

Create `src/lib/commercetools/types/index.ts`:

```typescript
export interface CTError {
  code: string;
  message: string;
  statusCode?: number;
}

export interface PaginatedResult<T> {
  results: T[];
  total: number;
  offset: number;
  count: number;
}

export interface LocalizedString {
  [locale: string]: string;
}

export interface Money {
  currencyCode: string;
  centAmount: number;
  fractionDigits?: number;
}

export interface Price {
  id: string;
  value: Money;
  country?: string;
  customerGroup?: {
    id: string;
    typeId: "customer-group";
  };
  validFrom?: string;
  validUntil?: string;
}
```

### Step 10: Configure Development Ignore Files

Create `.cursorignore` in the project root:

```
src/lib/commercetools/generated/
```

Add to `.gitignore`:

```
# CommerceTools generated files
src/lib/commercetools/generated/

# Environment files
.env
.env.local
.env.*.local
```

### Step 11: Update Environment Variables

Create `.env.example`:

```bash
# CommerceTools Configuration
CTP_PROJECT_KEY=your-project-key
CTP_CLIENT_ID=your-client-id
CTP_CLIENT_SECRET=your-client-secret
CTP_AUTH_URL=https://auth.europe-west1.gcp.commercetools.com
CTP_API_URL=https://api.europe-west1.gcp.commercetools.com
CTP_SCOPES=manage_project:your-project-key

# Optional: CommerceTools Frontend specific
CTP_STORE_KEY=
CTP_DEFAULT_LOCALE=en-US
CTP_DEFAULT_CURRENCY=USD
```

## Verification Steps

### 1. Environment Setup Verification

```bash
# Check all dependencies are installed
yarn list @commercetools/ts-client @commercetools/platform-sdk

# Verify environment variables
node -e "console.log('Project Key:', process.env.CTP_PROJECT_KEY ? '✓' : '✗')"
```

### 2. Code Generation Verification

```bash
# Run initial code generation
yarn codegen

# Verify generated files exist
ls -la src/lib/commercetools/generated/
```

### 3. API Connection Test

Create `src/lib/commercetools/test-connection.ts`:

```typescript
import { getProjectSettings } from "./queries/project-info";

async function testConnection() {
  try {
    console.log("Testing CommerceTools connection...");
    const project = await getProjectSettings();
    console.log("✓ Successfully connected to CommerceTools");
    console.log("Project:", {
      key: project.key,
      name: project.name,
      currencies: project.currencies,
      languages: project.languages,
    });
  } catch (error) {
    console.error("✗ Failed to connect to CommerceTools:", error);
    process.exit(1);
  }
}

// Run if executed directly
if (require.main === module) {
  testConnection();
}
```

Run the test:

```bash
yarn tsx src/lib/commercetools/test-connection.ts
```

### 4. Type Safety Verification

- GraphQL queries should have full TypeScript support
- Autocomplete should work for CommerceTools API methods
- Type errors should appear for incorrect usage

### 5. Error Handling Verification

Test error scenarios:

- Invalid credentials
- Network timeout
- GraphQL query errors
- Rate limiting

## Common Issues and Troubleshooting

### Issue 1: Missing Environment Variables

**Error:** `Missing required environment variable: CTP_PROJECT_KEY`

**Solution:**

1. Copy `.env.example` to `.env`
2. Fill in all required values from CommerceTools Merchant Center
3. Restart the development server

### Issue 2: GraphQL Type Errors

**Error:** TypeScript errors in GraphQL queries

**Solution:**

1. Add `// @ts-expect-error` above the query temporarily
2. Run `yarn codegen`
3. Remove the `@ts-expect-error` comment

### Issue 3: Authentication Failures

**Error:** `401 Unauthorized`

**Solution:**

1. Verify API client credentials in Merchant Center
2. Check scopes include required permissions
3. Ensure auth URL matches your region

### Issue 4: Network Timeouts

**Error:** `ETIMEDOUT` or `ECONNREFUSED`

**Solution:**

1. Check network connectivity
2. Verify API URLs are correct for your region
3. Check if behind corporate proxy

### Issue 5: Code Generation Fails

**Error:** `Failed to load schema from URL`

**Solution:**

1. Ensure internet connection is stable
2. Try using a local schema file instead
3. Check if GraphQL schema URL is accessible

## Definition of Done

- [ ] All CommerceTools packages installed in package.json
- [ ] TypeScript configured for GraphQL support
- [ ] Code generation configuration created and working
- [ ] REST API client created and tested
- [ ] GraphQL client created with proper error handling
- [ ] At least 2 example GraphQL queries implemented
- [ ] Utility functions for common operations created
- [ ] Type definitions for common structures defined
- [ ] Environment variables documented in .env.example
- [ ] Generated files excluded from version control
- [ ] Connection test passing successfully
- [ ] Error handling implemented and tested
- [ ] Documentation complete with troubleshooting guide
- [ ] Code follows project conventions and passes linting

## Resources

- [CommerceTools TypeScript SDK Documentation](https://docs.commercetools.com/sdk/typescript-sdk)
- [CommerceTools GraphQL API Documentation](https://docs.commercetools.com/api/graphql)
- [GraphQL Code Generator Documentation](https://the-guild.dev/graphql/codegen)
- [CommerceTools API Reference](https://docs.commercetools.com/api)
- [CommerceTools Best Practices](https://docs.commercetools.com/sdk/best-practices)
