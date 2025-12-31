# 🏗️ Architecture Patterns & Templates

Common architectural patterns and decision templates for your startup.

## Architecture Decision Records (ADRs)

Use ADRs to document important architectural decisions.

### ADR Template

```markdown
# ADR [number]: [title]

**Date:** [YYYY-MM-DD]
**Status:** [Proposed | Accepted | Deprecated | Superseded by ADR-XXX]
**Deciders:** [List of people involved in the decision]

## Context and Problem Statement

[Describe the context and problem statement, e.g., in 2-3 sentences. 
You may want to articulate the problem in form of a question.]

## Decision Drivers

* [driver 1, e.g., a force, facing concern, ...]
* [driver 2, e.g., a force, facing concern, ...]
* ...

## Considered Options

* [option 1]
* [option 2]
* [option 3]
* ...

## Decision Outcome

Chosen option: "[option 1]", because [justification. e.g., only option that meets k.o. criterion decision driver | resolves force | ... | comes out best (see below)].

### Positive Consequences

* [e.g., improvement of quality attribute, follows architectural principle, ...]
* ...

### Negative Consequences

* [e.g., compromising quality attribute, violates architectural principle, ...]
* ...

## Pros and Cons of the Options

### [option 1]

[example | description | pointer to more information | ...]

* Good, because [argument a]
* Good, because [argument b]
* Bad, because [argument c]
* ...

### [option 2]

[example | description | pointer to more information | ...]

* Good, because [argument a]
* Good, because [argument b]
* Bad, because [argument c]
* ...

## Links

* [Link to related ADRs]
* [Link to relevant documentation]
```

## Common Architecture Patterns

### 1. Monolithic Architecture

**When to use:**
- Small to medium applications
- Simple, well-defined domains
- Small team
- Rapid prototyping

**Structure:**
```
app/
├── controllers/     # Request handlers
├── services/        # Business logic
├── models/          # Data models
├── repositories/    # Data access layer
├── middleware/      # Request/response processing
└── utils/           # Shared utilities
```

**Pros:**
- Simple to develop and deploy
- Easy to test
- Better performance (no network overhead)

**Cons:**
- Can become complex as it grows
- Scaling requires scaling entire app
- Technology lock-in

---

### 2. Microservices Architecture

**When to use:**
- Complex, large-scale applications
- Multiple teams working independently
- Need to scale different parts independently
- Polyglot technology requirements

**Structure:**
```
services/
├── user-service/
│   ├── api/
│   ├── domain/
│   └── infrastructure/
├── payment-service/
│   ├── api/
│   ├── domain/
│   └── infrastructure/
├── notification-service/
│   ├── api/
│   ├── domain/
│   └── infrastructure/
└── api-gateway/
```

**Pros:**
- Independent deployment and scaling
- Technology flexibility
- Fault isolation
- Better team organization

**Cons:**
- Increased complexity
- Distributed system challenges
- More infrastructure overhead
- Difficult to test end-to-end

---

### 3. Serverless Architecture

**When to use:**
- Event-driven workloads
- Unpredictable traffic patterns
- Want to minimize operational overhead
- Cost optimization for low/variable traffic

**Structure:**
```
functions/
├── auth/
│   └── handler.js
├── users/
│   ├── create.js
│   ├── update.js
│   └── delete.js
├── payments/
│   └── process.js
└── shared/
    └── utils.js
```

**Pros:**
- No server management
- Automatic scaling
- Pay per execution
- Fast deployment

**Cons:**
- Cold start latency
- Vendor lock-in
- Debugging complexity
- Limited execution time

---

### 4. Event-Driven Architecture

**When to use:**
- Loosely coupled systems
- Asynchronous processing
- Complex business workflows
- High scalability requirements

**Structure:**
```
├── producers/          # Event publishers
├── consumers/          # Event handlers
├── events/            # Event definitions
└── event-bus/         # Message broker
```

**Pros:**
- Loose coupling
- Scalability
- Flexibility
- Real-time processing

**Cons:**
- Complexity
- Eventual consistency
- Debugging difficulties
- Message ordering challenges

---

## Layered Architecture (Clean Architecture)

### Directory Structure

```
src/
├── domain/              # Business logic (pure)
│   ├── entities/        # Core business objects
│   ├── repositories/    # Abstract data access
│   └── use-cases/       # Business operations
│
├── application/         # Application services
│   ├── services/        # Application logic
│   ├── dto/            # Data transfer objects
│   └── interfaces/     # Port definitions
│
├── infrastructure/      # External concerns
│   ├── database/       # Database implementation
│   ├── cache/          # Caching
│   ├── messaging/      # Message queues
│   └── external-apis/  # Third-party integrations
│
└── presentation/        # User interface
    ├── api/            # REST/GraphQL endpoints
    ├── web/            # Web UI
    └── cli/            # Command-line interface
```

### Dependency Rule

```
Presentation → Application → Domain
       ↓            ↓            ↑
Infrastructure ─────────────────┘

- Domain depends on nothing
- Application depends on Domain
- Infrastructure depends on Application & Domain
- Presentation depends on Application
```

## Database Patterns

### 1. Repository Pattern

```typescript
// Repository interface (in domain layer)
interface UserRepository {
  findById(id: string): Promise<User | null>;
  findByEmail(email: string): Promise<User | null>;
  save(user: User): Promise<User>;
  delete(id: string): Promise<void>;
}

// Implementation (in infrastructure layer)
class PostgresUserRepository implements UserRepository {
  async findById(id: string): Promise<User | null> {
    // Database-specific implementation
  }
  // ... other methods
}
```

### 2. Unit of Work Pattern

```typescript
interface UnitOfWork {
  users: UserRepository;
  orders: OrderRepository;
  commit(): Promise<void>;
  rollback(): Promise<void>;
}
```

### 3. CQRS (Command Query Responsibility Segregation)

```
Write Model (Commands)        Read Model (Queries)
      ↓                              ↓
  Write DB                       Read DB
      ↓                              ↑
   Events ──────────────────────────┘
```

## API Design Patterns

### RESTful API Structure

```
GET     /api/v1/users              # List users
GET     /api/v1/users/:id          # Get user
POST    /api/v1/users              # Create user
PUT     /api/v1/users/:id          # Update user (full)
PATCH   /api/v1/users/:id          # Update user (partial)
DELETE  /api/v1/users/:id          # Delete user

# Nested resources
GET     /api/v1/users/:id/orders   # Get user's orders
POST    /api/v1/users/:id/orders   # Create order for user
```

### GraphQL Schema Structure

```graphql
type Query {
  user(id: ID!): User
  users(limit: Int, offset: Int): [User!]!
}

type Mutation {
  createUser(input: CreateUserInput!): User!
  updateUser(id: ID!, input: UpdateUserInput!): User!
  deleteUser(id: ID!): Boolean!
}

type Subscription {
  userCreated: User!
  userUpdated: User!
}
```

## Frontend Patterns

### Component Structure (React/Vue)

```
components/
├── common/              # Reusable components
│   ├── Button/
│   │   ├── Button.tsx
│   │   ├── Button.test.tsx
│   │   ├── Button.stories.tsx
│   │   └── Button.module.css
│   └── Input/
│
├── features/            # Feature-specific components
│   ├── auth/
│   ├── dashboard/
│   └── profile/
│
├── layouts/             # Layout components
│   ├── MainLayout/
│   └── AuthLayout/
│
└── pages/              # Page components
    ├── HomePage/
    ├── LoginPage/
    └── DashboardPage/
```

### State Management

```typescript
// Redux Toolkit structure
store/
├── slices/
│   ├── auth.slice.ts
│   ├── user.slice.ts
│   └── ui.slice.ts
├── api/
│   └── apiSlice.ts
└── index.ts

// Zustand structure
stores/
├── useAuthStore.ts
├── useUserStore.ts
└── useUIStore.ts
```

## Security Patterns

### Authentication Flow (JWT)

```
1. User Login
   ↓
2. Verify Credentials
   ↓
3. Generate JWT (access + refresh tokens)
   ↓
4. Return tokens to client
   ↓
5. Client stores tokens (httpOnly cookies)
   ↓
6. Client sends access token with requests
   ↓
7. Server validates token
   ↓
8. When access token expires, refresh with refresh token
```

### Rate Limiting

```typescript
// Fixed window
interface RateLimitConfig {
  windowMs: number;      // Time window in ms
  maxRequests: number;   // Max requests per window
}

// Sliding window
interface SlidingWindowConfig {
  windowMs: number;
  maxRequests: number;
  precision: number;     // Number of sub-windows
}

// Token bucket
interface TokenBucketConfig {
  capacity: number;      // Bucket capacity
  refillRate: number;    // Tokens per second
}
```

## Caching Strategies

### 1. Cache-Aside (Lazy Loading)
```
1. Check cache
2. If miss, fetch from database
3. Store in cache
4. Return data
```

### 2. Write-Through
```
1. Write to cache
2. Cache writes to database
3. Confirm to application
```

### 3. Write-Behind (Write-Back)
```
1. Write to cache
2. Immediately confirm to application
3. Asynchronously write to database
```

## Monitoring & Observability

### Three Pillars

1. **Metrics** - Numerical data over time
   - Request rate, error rate, latency
   - System metrics (CPU, memory, disk)
   - Business metrics

2. **Logs** - Discrete events
   - Structured logging (JSON)
   - Log levels (DEBUG, INFO, WARN, ERROR)
   - Correlation IDs

3. **Traces** - Request flow through system
   - Distributed tracing
   - Span information
   - Performance bottlenecks

---

## Example ADRs for Common Decisions

### 001: Choice of Database

**Context:** Need to choose a primary database for user data.

**Options:**
1. PostgreSQL (Relational)
2. MongoDB (Document)
3. DynamoDB (Key-Value)

**Decision:** PostgreSQL

**Reasoning:**
- ACID compliance needed for financial data
- Complex queries and relationships
- Mature ecosystem and tooling

---

### 002: Monolith vs Microservices

**Context:** Initial architecture for MVP.

**Decision:** Start with monolith

**Reasoning:**
- Small team (2-3 developers)
- Uncertain requirements
- Faster iteration
- Can split later if needed

---

## Resources

- [The Twelve-Factor App](https://12factor.net/)
- [Microservices Patterns](https://microservices.io/)
- [Clean Architecture by Robert C. Martin](https://blog.cleancoder.com/uncle-bob/2012/08/13/the-clean-architecture.html)
- [Domain-Driven Design](https://martinfowler.com/tags/domain%20driven%20design.html)

---

**Pro Tip:** Start simple, evolve based on actual needs. Premature optimization is the root of all evil!
