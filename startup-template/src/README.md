# Source Code

This directory contains your application source code.

## Recommended Structure

### For Web Applications

```
src/
├── components/          # Reusable UI components
│   ├── common/          # Common components (Button, Input, etc.)
│   ├── features/        # Feature-specific components
│   └── layouts/         # Layout components
│
├── pages/              # Page components
│   ├── Home/
│   ├── Auth/
│   └── Dashboard/
│
├── services/           # Business logic and API calls
│   ├── api/            # API client
│   ├── auth/           # Authentication service
│   └── storage/        # Local storage service
│
├── hooks/              # Custom React hooks
│   ├── useAuth.ts
│   ├── useApi.ts
│   └── useLocalStorage.ts
│
├── store/              # State management
│   ├── slices/         # Redux slices or stores
│   └── index.ts
│
├── utils/              # Utility functions
│   ├── date.ts
│   ├── validation.ts
│   └── formatting.ts
│
├── types/              # TypeScript type definitions
│   ├── api.ts
│   ├── models.ts
│   └── index.ts
│
├── constants/          # App constants
│   ├── config.ts
│   └── routes.ts
│
├── styles/             # Global styles
│   ├── globals.css
│   └── variables.css
│
├── App.tsx            # Main app component
└── main.tsx           # Entry point
```

### For Backend Applications

```
src/
├── controllers/        # Request handlers
│   ├── auth.controller.ts
│   ├── user.controller.ts
│   └── index.ts
│
├── services/          # Business logic
│   ├── auth.service.ts
│   ├── user.service.ts
│   └── email.service.ts
│
├── models/            # Data models
│   ├── user.model.ts
│   ├── post.model.ts
│   └── index.ts
│
├── repositories/      # Data access layer
│   ├── user.repository.ts
│   └── index.ts
│
├── middleware/        # Express middleware
│   ├── auth.middleware.ts
│   ├── error.middleware.ts
│   └── validation.middleware.ts
│
├── routes/           # API routes
│   ├── auth.routes.ts
│   ├── user.routes.ts
│   └── index.ts
│
├── utils/            # Utility functions
│   ├── logger.ts
│   ├── validation.ts
│   └── crypto.ts
│
├── config/           # Configuration
│   ├── database.ts
│   ├── redis.ts
│   └── index.ts
│
├── types/            # TypeScript types
│   └── index.ts
│
├── app.ts           # Express app setup
└── server.ts        # Entry point
```

## Getting Started

1. Copy this template to your project
2. Choose the structure that fits your needs
3. Start building your application!

---

**Happy coding!** 🚀
