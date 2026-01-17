# Code Quality Patterns

Quality code is: readable, testable, maintainable, and performs well. This reference defines patterns that achieve these qualities.

<overview>

## Why Quality Patterns Matter for AI-Assisted Development

Quality patterns make code:
- **Easier to test** — Pure functions need no mocks
- **Easier to reason about** — Self-contained logic
- **Safer to modify** — Changes have predictable effects
- **Better for git blame** — Changes map to behavior changes

Claude can implement, test, and modify high-quality code more reliably.

</overview>

<pure_functions>

## Pure Functions as Foundation

A pure function:
1. Returns the same output for the same input (deterministic)
2. Has no side effects (doesn't modify external state)
3. Doesn't depend on external mutable state

**Example — Impure vs Pure:**

```typescript
// IMPURE — hard to test, unpredictable
let discount = 0.1;

function calculatePrice(basePrice: number): number {
  console.log('Calculating...');  // Side effect: I/O
  discount += 0.01;               // Side effect: mutation
  return basePrice * (1 - discount);  // Depends on external state
}

// PURE — easy to test, predictable
function calculatePrice(basePrice: number, discount: number): number {
  return basePrice * (1 - discount);
}
```

**Benefits:**
- Testable without mocks (just assert input → output)
- Cacheable (same input = same output)
- Parallelizable (no shared state)
- Composable (combine small functions into larger ones)

**Pattern: Push impurity to the edges**

```
                    ┌──────────────────┐
User Input ───────▶ │   IMPURE EDGE    │ (validation, parsing, I/O)
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │   PURE CORE      │ (business logic, transformations)
                    └────────┬─────────┘
                             │
                    ┌────────▼─────────┐
                    │   IMPURE EDGE    │ (database, API calls, I/O)
                    └────────┬─────────┘
                             │
                             ▼
                          Output
```

**Transformation example:**

```typescript
// IMPURE - hard to test, hard to reason about
async function processOrder(orderId: string) {
  const order = await db.orders.find(orderId);      // I/O
  const user = await db.users.find(order.userId);   // I/O
  const discount = calculateDiscount(user.tier);    // Pure (embedded)
  const total = order.items.reduce((sum, item) =>   // Pure (embedded)
    sum + item.price, 0);
  const finalTotal = total * (1 - discount);        // Pure (embedded)
  await db.orders.update(orderId, { total: finalTotal });  // I/O
  await sendEmail(user.email, `Total: ${finalTotal}`);     // I/O
  return finalTotal;
}

// BETTER - separated concerns
// Pure functions (testable without mocks)
function calculateDiscount(tier: string): number {
  const discounts: Record<string, number> = {
    bronze: 0,
    silver: 0.1,
    gold: 0.2
  };
  return discounts[tier] ?? 0;
}

function calculateTotal(items: Array<{ price: number }>): number {
  return items.reduce((sum, item) => sum + item.price, 0);
}

function applyDiscount(total: number, discount: number): number {
  return total * (1 - discount);
}

// Thin impure orchestrator (just wiring)
async function processOrder(orderId: string) {
  // I/O: fetch data
  const order = await db.orders.find(orderId);
  const user = await db.users.find(order.userId);

  // Pure: business logic
  const discount = calculateDiscount(user.tier);
  const subtotal = calculateTotal(order.items);
  const finalTotal = applyDiscount(subtotal, discount);

  // I/O: persist and notify
  await db.orders.update(orderId, { total: finalTotal });
  await sendEmail(user.email, `Total: ${finalTotal}`);

  return finalTotal;
}
```

**Testing the separated version:**

```typescript
// Unit tests — no mocks needed!
describe('calculateDiscount', () => {
  it('returns 0 for bronze tier', () => {
    expect(calculateDiscount('bronze')).toBe(0);
  });
  it('returns 0.2 for gold tier', () => {
    expect(calculateDiscount('gold')).toBe(0.2);
  });
  it('returns 0 for unknown tier', () => {
    expect(calculateDiscount('unknown')).toBe(0);
  });
});

describe('calculateTotal', () => {
  it('sums item prices', () => {
    const items = [{ price: 10 }, { price: 20 }, { price: 30 }];
    expect(calculateTotal(items)).toBe(60);
  });
  it('returns 0 for empty array', () => {
    expect(calculateTotal([])).toBe(0);
  });
});
```

</pure_functions>

<immutability>

## Immutable Data Patterns

Never mutate data. Create new values instead.

**Why immutability matters:**
- Bugs from unexpected mutation are eliminated
- State changes are explicit and traceable
- Enables safe concurrent operations
- React/Vue/frameworks can detect changes reliably
- Easier to debug (previous state preserved)

**Array operations:**

```typescript
// ❌ BAD — mutates original
items.push(newItem);
items[0] = updatedItem;
items.splice(index, 1);
items.sort();

// ✅ GOOD — creates new arrays
const withNew = [...items, newItem];
const withUpdated = items.map((item, i) => i === 0 ? updatedItem : item);
const withRemoved = items.filter((_, i) => i !== index);
const sorted = [...items].sort();  // Copy then sort
```

**Object operations:**

```typescript
// ❌ BAD — mutates original
user.name = 'New Name';
user.settings.theme = 'dark';
delete user.oldField;

// ✅ GOOD — creates new objects
const renamed = { ...user, name: 'New Name' };
const withTheme = {
  ...user,
  settings: { ...user.settings, theme: 'dark' }
};
const { oldField, ...withoutOld } = user;
```

**Nested updates:**

```typescript
// ❌ BAD — deep mutation
state.users[0].posts[2].likes += 1;

// ✅ GOOD — immutable deep update
const newState = {
  ...state,
  users: state.users.map((user, i) =>
    i !== 0 ? user : {
      ...user,
      posts: user.posts.map((post, j) =>
        j !== 2 ? post : {
          ...post,
          likes: post.likes + 1
        }
      )
    }
  )
};

// ✅ BETTER — use immer for complex updates
import { produce } from 'immer';

const newState = produce(state, draft => {
  draft.users[0].posts[2].likes += 1;
});
```

**Function arguments:**

```typescript
// ❌ BAD — mutates argument
function addItem(items: Item[], item: Item) {
  items.push(item);  // Caller's array is mutated!
  return items;
}

// ✅ GOOD — returns new array
function addItem(items: Item[], item: Item): Item[] {
  return [...items, item];
}
```

</immutability>

<error_handling>

## Error Handling as Values

Return errors as values instead of throwing exceptions for expected failures.

**Pattern: Result type**

```typescript
type Result<T, E = string> =
  | { success: true; data: T }
  | { success: false; error: E };

function parseEmail(input: string): Result<string> {
  if (!input.includes('@')) {
    return { success: false, error: 'Email must contain @' };
  }
  if (input.includes(' ')) {
    return { success: false, error: 'Email cannot contain spaces' };
  }
  return { success: true, data: input.toLowerCase() };
}

// Usage — caller MUST handle both cases
const result = parseEmail(userInput);
if (!result.success) {
  showError(result.error);
  return;
}
// TypeScript knows result.data is string here
sendEmail(result.data);
```

**When to throw vs return:**

| Situation | Approach | Example |
|-----------|----------|---------|
| Programmer error | Throw | Null passed to non-null param |
| System failure | Throw | Database connection lost |
| Validation failure | Return | Invalid email format |
| Business rule | Return | User already exists |
| Not found | Return | User with ID not found |

**Benefits of Result type:**
- Compiler enforces error handling
- No hidden control flow
- Errors are values you can transform, combine, log
- Explicit about what can fail

**Pattern: Collect all errors**

```typescript
type ValidationResult<T> = {
  success: boolean;
  data?: T;
  errors: string[];
};

function validateUser(input: unknown): ValidationResult<User> {
  const errors: string[] = [];

  if (!input || typeof input !== 'object') {
    return { success: false, errors: ['Input must be an object'] };
  }

  const obj = input as Record<string, unknown>;

  if (!obj.email || typeof obj.email !== 'string') {
    errors.push('Email is required');
  } else if (!obj.email.includes('@')) {
    errors.push('Email must be valid');
  }

  if (!obj.name || typeof obj.name !== 'string') {
    errors.push('Name is required');
  } else if (obj.name.length < 2) {
    errors.push('Name must be at least 2 characters');
  }

  if (errors.length > 0) {
    return { success: false, errors };
  }

  return {
    success: true,
    data: { email: obj.email as string, name: obj.name as string },
    errors: []
  };
}
```

</error_handling>

<separation_of_concerns>

## Separation of Concerns

Each module/function should have one responsibility.

**Layers in a typical application:**

```
┌─────────────────────────────────────┐
│  Presentation (UI, API handlers)    │  → Receives input, sends output
├─────────────────────────────────────┤
│  Application (Use cases, workflows) │  → Orchestrates business logic
├─────────────────────────────────────┤
│  Domain (Business logic, entities)  │  → Core rules, pure functions
├─────────────────────────────────────┤
│  Infrastructure (DB, external APIs) │  → I/O, persistence
└─────────────────────────────────────┘
```

**Example — Mixed concerns (bad):**

```typescript
// ❌ API handler doing everything
app.post('/users', async (req, res) => {
  // Validation (should be separate)
  if (!req.body.email?.includes('@')) {
    return res.status(400).json({ error: 'Invalid email' });
  }

  // Business logic (should be separate)
  const existingUser = await db.users.findByEmail(req.body.email);
  if (existingUser) {
    return res.status(409).json({ error: 'User exists' });
  }

  // More business logic
  const hashedPassword = await bcrypt.hash(req.body.password, 10);

  // Persistence (mixed with response)
  const user = await db.users.create({
    email: req.body.email,
    password: hashedPassword,
  });

  // Side effect (should be separate)
  await sendWelcomeEmail(user.email);

  res.status(201).json({ id: user.id });
});
```

**Example — Separated concerns (good):**

```typescript
// src/domain/user/validate.ts — Pure validation
export function validateCreateUserInput(input: unknown): Result<CreateUserInput> {
  // Pure validation logic
}

// src/domain/user/service.ts — Business logic
export class UserService {
  constructor(
    private userRepo: UserRepository,
    private emailService: EmailService,
  ) {}

  async createUser(input: CreateUserInput): Promise<Result<User>> {
    const existing = await this.userRepo.findByEmail(input.email);
    if (existing) {
      return { success: false, error: 'User already exists' };
    }

    const hashedPassword = await hashPassword(input.password);
    const user = await this.userRepo.create({
      email: input.email,
      password: hashedPassword,
    });

    await this.emailService.sendWelcome(user.email);

    return { success: true, data: user };
  }
}

// src/api/users.ts — Thin handler
app.post('/users', async (req, res) => {
  const validation = validateCreateUserInput(req.body);
  if (!validation.success) {
    return res.status(400).json({ error: validation.error });
  }

  const result = await userService.createUser(validation.data);
  if (!result.success) {
    return res.status(409).json({ error: result.error });
  }

  res.status(201).json({ id: result.data.id });
});
```

</separation_of_concerns>

<refactoring_triggers>

## When to Refactor

Refactor when you see these patterns:

**1. Duplication (DRY violation)**

Same logic in 2+ places → Extract to shared function

```typescript
// ❌ Duplicated
function validateCreateUser(data) {
  if (!data.email?.includes('@')) throw new Error('Invalid email');
  // ...
}
function validateUpdateUser(data) {
  if (!data.email?.includes('@')) throw new Error('Invalid email');
  // ...
}

// ✅ Extracted
function validateEmail(email: string): Result<string> {
  if (!email?.includes('@')) {
    return { success: false, error: 'Invalid email' };
  }
  return { success: true, data: email };
}
```

**2. Long functions (>50 lines)**

Multiple responsibilities → Split into focused functions

```typescript
// ❌ Long function doing many things
async function processCheckout(cartId: string) {
  // 80 lines of cart validation, pricing, payment, inventory, email...
}

// ✅ Split into focused functions
async function processCheckout(cartId: string) {
  const cart = await validateCart(cartId);
  const pricing = calculatePricing(cart);
  const payment = await processPayment(pricing);
  await updateInventory(cart.items);
  await sendConfirmation(cart.userId, payment);
  return payment;
}
```

**3. Deep nesting (>3 levels)**

```typescript
// ❌ Deep nesting
if (user) {
  if (user.isActive) {
    if (user.hasPermission('admin')) {
      if (resource.isAvailable) {
        doThing();
      }
    }
  }
}

// ✅ Early returns
if (!user) return;
if (!user.isActive) return;
if (!user.hasPermission('admin')) return;
if (!resource.isAvailable) return;
doThing();
```

**4. Magic values**

```typescript
// ❌ Magic numbers/strings
if (user.type === 3) { ... }
if (status === 'xyz-123') { ... }
setTimeout(fn, 86400000);

// ✅ Named constants
const USER_TYPE_ADMIN = 3;
const STATUS_APPROVED = 'xyz-123';
const ONE_DAY_MS = 24 * 60 * 60 * 1000;

if (user.type === USER_TYPE_ADMIN) { ... }
if (status === STATUS_APPROVED) { ... }
setTimeout(fn, ONE_DAY_MS);
```

**5. Feature envy**

Function mostly uses data from another module → Move it there

```typescript
// ❌ Feature envy — orderUtils knows too much about Order
// src/utils/orderUtils.ts
function calculateOrderTotal(order: Order) {
  return order.items.reduce((sum, item) =>
    sum + item.price * item.quantity * (1 - order.discount), 0);
}

// ✅ Move to Order
// src/domain/order.ts
class Order {
  calculateTotal(): number {
    return this.items.reduce((sum, item) =>
      sum + item.price * item.quantity * (1 - this.discount), 0);
  }
}
```

**6. Primitive obsession**

Using primitives where a type would be clearer

```typescript
// ❌ Primitive obsession
function createUser(email: string, name: string, age: number) { ... }
createUser('not-an-email', '', -5);  // Compiles but wrong

// ✅ Types with validation
type Email = string & { __brand: 'Email' };
type Name = string & { __brand: 'Name' };
type Age = number & { __brand: 'Age' };

function parseEmail(s: string): Result<Email> { ... }
function parseName(s: string): Result<Name> { ... }
function parseAge(n: number): Result<Age> { ... }

function createUser(email: Email, name: Name, age: Age) { ... }
// Can only call with validated types
```

</refactoring_triggers>

<code_smells>

## Code Smells to Watch For

| Smell | Symptom | Fix |
|-------|---------|-----|
| Long function | >50 lines | Extract smaller functions |
| Long parameter list | >4 params | Use object parameter |
| Global state | Module-level `let` | Pass as argument |
| Deep nesting | >3 levels | Early returns, extract functions |
| Comments explaining "what" | `// Add 1 to counter` | Better naming |
| Dead code | Unreachable/unused | Delete it |
| Duplicate code | Copy-paste | Extract shared function |
| Mixed abstraction levels | High + low level mixed | Separate layers |
| Boolean blindness | `doThing(true, false)` | Use named options |
| Stringly typed | Magic strings | Use enums/constants |

</code_smells>

<naming_conventions>

## Naming Conventions

Good names eliminate the need for comments.

**Functions:** Verb + Noun (what it does)
- `validateEmail`, `calculateTotal`, `sendNotification`
- Not: `email`, `total`, `notification`

**Booleans:** is/has/can/should prefix
- `isValid`, `hasPermission`, `canEdit`, `shouldRetry`
- Not: `valid`, `permission`, `edit`, `retry`

**Collections:** Plural nouns
- `users`, `orderItems`, `validationErrors`
- Not: `userList`, `orderItemArray`

**Handlers:** on/handle prefix
- `onSubmit`, `handleClick`, `onUserCreated`

**Transforms:** to/from/as prefix
- `toJSON`, `fromDTO`, `asViewModel`

**Predicates:** is/has/can prefix, return boolean
- `isExpired(date)`, `hasAccess(user, resource)`

</naming_conventions>
