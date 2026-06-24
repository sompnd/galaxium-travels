---
name: "typescript-patterns"
description: "TypeScript and Node.js coding patterns for Node.js 20+ including project structure, Lambda handler patterns with Powertools, React conventions, testing with Jest/Vitest and Playwright, structured JSON logging, and secure coding practices. Activate when generating, reviewing, or refactoring TypeScript or JavaScript code."
---

# TypeScript Patterns

> **Skill -- loaded on demand when Kiro determines it is relevant to the task.**
> This skill provides TypeScript coding patterns, project structure conventions, Lambda handler patterns, React conventions, testing patterns, logging standards, and secure coding practices.

---

## Language Requirements

- **Minimum runtime:** Node.js 20+
- **Language:** TypeScript preferred over JavaScript for all new code
- **Strict mode:** Enable `strict: true` in `tsconfig.json`
- **Style:** ESLint with Prettier for formatting
- **Package manager:** npm with `package-lock.json`. Use `npm ci --ignore-scripts` in CI.

---

## Project Structure

### React / Frontend Project

```
my-app/
  package.json
  package-lock.json
  tsconfig.json
  eslint.config.mjs
  src/
    App.tsx
    main.tsx
    components/                        # Reusable UI components
    pages/                             # Page-level components
    hooks/                             # Custom React hooks
    services/                          # API client, business logic
    types/                             # Shared type definitions
  tests/
    setup.ts
```

### Lambda Project

```
my-lambda/
  package.json
  tsconfig.json
  src/
    handler.ts                         # Lambda entry point
    services/                          # Business logic
    models/                            # Type definitions
  tests/
    handler.test.ts
```

### Naming Conventions

- Files: `kebab-case.ts` for modules, `PascalCase.tsx` for React components
- Types/Interfaces: `PascalCase` (e.g., `OrderRequest`, not `IOrderRequest`)
- Functions/variables: `camelCase`
- Constants: `UPPER_SNAKE_CASE` for true constants
- Directories: `kebab-case`

---

## Lambda Handler Pattern

```typescript
import { Logger } from '@aws-lambda-powertools/logger';
import { Tracer } from '@aws-lambda-powertools/tracer';
import { APIGatewayProxyEvent, APIGatewayProxyResult } from 'aws-lambda';

const logger = new Logger({ serviceName: 'booking-service' });
const tracer = new Tracer({ serviceName: 'booking-service' });

export const handler = async (
  event: APIGatewayProxyEvent
): Promise<APIGatewayProxyResult> => {
  try {
    logger.info('Request received', { path: event.path });
    const result = await processRequest(event);
    return { statusCode: 200, body: JSON.stringify(result) };
  } catch (error) {
    logger.error('Request failed', error as Error);
    return { statusCode: 500, body: JSON.stringify({ error: 'Internal server error' }) };
  }
};
```

---

## TypeScript Best Practices

### Use `unknown` Over `any`

```typescript
// Wrong
function parse(input: any): string { return input.name; }

// Correct
function parse(input: unknown): string {
  if (typeof input === 'object' && input !== null && 'name' in input) {
    return String((input as { name: unknown }).name);
  }
  throw new Error('Invalid input');
}
```

### Discriminated Unions for State

```typescript
type HoldState =
  | { status: 'HELD'; reservedUntil: string }
  | { status: 'CONFIRMED'; bookingReference: string }
  | { status: 'EXPIRED'; expiredAt: string }
  | { status: 'RELEASED'; releasedAt: string };
```

### Use `readonly` for Immutable Data

```typescript
type Config = {
  readonly baseUrl: string;
  readonly timeoutMs: number;
};
```

---

## React Conventions

- Functional components only (no class components)
- Named exports for components and pages
- Custom hooks in `hooks/` directory
- Types co-located in `types/` directory
- Use context for lightweight state (no Redux unless complexity warrants it)
- Use `data-testid` attributes for E2E test targeting

---

## Testing

### Frameworks

- **Unit:** Jest or Vitest
- **E2E / UI:** Playwright

### Unit Test Pattern

```typescript
import { OrderService } from '../src/services/order-service';

describe('OrderService', () => {
  let service: OrderService;

  beforeEach(() => {
    service = new OrderService(mockRepository);
  });

  it('should create order with valid input', async () => {
    const result = await service.createOrder({ itemId: 'item-1', quantity: 2 });
    expect(result.id).toBeDefined();
    expect(result.quantity).toBe(2);
  });

  it('should throw when quantity is zero', async () => {
    await expect(service.createOrder({ itemId: 'item-1', quantity: 0 }))
      .rejects.toThrow('Quantity must be positive');
  });
});
```

---

## Secure Coding

- Validate all input at the boundary (use Zod or similar)
- Always use parameterized queries (never string concatenation for SQL)
- Never hardcode secrets -- use environment variables or AWS Secrets Manager
- Handle all async errors (unhandled rejections crash Node.js)
- Never expose stack traces in API responses
- Use typed error classes for domain errors

---

## Common Anti-Patterns to Flag

- Using `any` instead of `unknown` or proper types
- Missing `await` on async function calls
- `console.log` instead of structured logging
- Using `var` instead of `const`/`let`
- Non-null assertions (`!`) without justification
- String concatenation for SQL, URLs, or HTML
- `npm install` instead of `npm ci --ignore-scripts` in CI
- Secrets or API keys in source code
- Mutable module-level state shared across Lambda invocations
- `require()` instead of `import` in TypeScript files
- Missing `strict: true` in tsconfig
