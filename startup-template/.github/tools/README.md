# 🛠️ Development Tools & Scripts

Essential tools and configurations for your startup project.

## Quick Start Scripts

### Setup Scripts

**`setup.sh`** - Initial project setup
```bash
#!/bin/bash
# Run this script to set up your development environment

echo "🚀 Setting up your startup project..."

# Install dependencies
if [ -f "package.json" ]; then
    echo "📦 Installing npm dependencies..."
    npm install
fi

if [ -f "requirements.txt" ]; then
    echo "🐍 Installing Python dependencies..."
    pip install -r requirements.txt
fi

# Copy environment template
if [ -f ".env.example" ]; then
    echo "⚙️ Creating .env file..."
    cp .env.example .env
    echo "⚠️ Don't forget to update .env with your credentials!"
fi

# Set up git hooks
if [ -d ".git" ]; then
    echo "🎣 Setting up git hooks..."
    # Add your git hooks setup here
fi

echo "✅ Setup complete! Happy coding!"
```

### Development Scripts

**`dev.sh`** - Start development server
```bash
#!/bin/bash
# Start your development environment

echo "🔧 Starting development server..."
# Add your dev server command here
# npm run dev
# python manage.py runserver
# etc.
```

**`test.sh`** - Run all tests
```bash
#!/bin/bash
# Run your test suite

echo "🧪 Running tests..."
# Add your test commands here
# npm test
# pytest
# etc.
```

**`lint.sh`** - Run linters and formatters
```bash
#!/bin/bash
# Lint and format code

echo "🎨 Running linters..."
# Add your linting commands
# npm run lint
# black .
# eslint .
# etc.
```

## Recommended Tools by Technology

### JavaScript/TypeScript
```json
{
  "devDependencies": {
    "eslint": "^8.x",
    "prettier": "^3.x",
    "husky": "^8.x",
    "lint-staged": "^15.x",
    "typescript": "^5.x",
    "@typescript-eslint/eslint-plugin": "^6.x",
    "@typescript-eslint/parser": "^6.x"
  }
}
```

### Python
```txt
# Development Tools
black>=23.0.0
pylint>=3.0.0
mypy>=1.0.0
pytest>=7.0.0
pytest-cov>=4.0.0
pre-commit>=3.0.0
```

### Go
```bash
# Install Go tools
go install github.com/golangci/golangci-lint/cmd/golangci-lint@latest
go install golang.org/x/tools/cmd/goimports@latest
go install github.com/securego/gosec/v2/cmd/gosec@latest
```

### Rust
```toml
[dev-dependencies]
cargo-watch = "8.4"
cargo-audit = "0.18"
clippy = "0.0.302"
rustfmt = "1.6"
```

## Code Quality Tools

### Pre-commit Hooks
```yaml
# .pre-commit-config.yaml
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.5.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer
      - id: check-yaml
      - id: check-added-large-files
      - id: check-merge-conflict
      - id: detect-private-key

  - repo: https://github.com/psf/black
    rev: 23.12.1
    hooks:
      - id: black

  - repo: https://github.com/pre-commit/mirrors-eslint
    rev: v8.56.0
    hooks:
      - id: eslint
```

### EditorConfig
```ini
# .editorconfig
root = true

[*]
charset = utf-8
end_of_line = lf
insert_final_newline = true
trim_trailing_whitespace = true
indent_style = space
indent_size = 2

[*.{py,rb}]
indent_size = 4

[*.md]
trim_trailing_whitespace = false

[Makefile]
indent_style = tab
```

## Containerization

### Docker
```dockerfile
# Dockerfile.dev
FROM node:18-alpine

WORKDIR /app

COPY package*.json ./
RUN npm install

COPY . .

EXPOSE 3000

CMD ["npm", "run", "dev"]
```

### Docker Compose
```yaml
# docker-compose.dev.yml
version: '3.8'

services:
  app:
    build:
      context: .
      dockerfile: Dockerfile.dev
    volumes:
      - .:/app
      - /app/node_modules
    ports:
      - "3000:3000"
    environment:
      - NODE_ENV=development
    
  db:
    image: postgres:15-alpine
    environment:
      POSTGRES_DB: myapp_dev
      POSTGRES_USER: dev
      POSTGRES_PASSWORD: dev_password
    ports:
      - "5432:5432"
    volumes:
      - postgres_data:/var/lib/postgresql/data

  redis:
    image: redis:7-alpine
    ports:
      - "6379:6379"

volumes:
  postgres_data:
```

## Development Environment

### VS Code Extensions
```json
{
  "recommendations": [
    "dbaeumer.vscode-eslint",
    "esbenp.prettier-vscode",
    "ms-python.python",
    "ms-python.vscode-pylance",
    "golang.go",
    "rust-lang.rust-analyzer",
    "eamodio.gitlens",
    "github.copilot",
    "ms-azuretools.vscode-docker",
    "streetsidesoftware.code-spell-checker"
  ]
}
```

### Environment Variables Template
```bash
# .env.example

# Application
NODE_ENV=development
PORT=3000
APP_URL=http://localhost:3000

# Database
DATABASE_URL=postgresql://user:password@localhost:5432/dbname

# Redis
REDIS_URL=redis://localhost:6379

# Authentication
JWT_SECRET=your-secret-key-here
JWT_EXPIRES_IN=7d

# External Services
API_KEY=your-api-key
STRIPE_SECRET_KEY=sk_test_xxx

# Email
SMTP_HOST=smtp.example.com
SMTP_PORT=587
SMTP_USER=user@example.com
SMTP_PASS=password

# Monitoring
SENTRY_DSN=https://xxx@sentry.io/xxx

# Feature Flags
FEATURE_NEW_UI=true
FEATURE_BETA=false
```

## Useful Commands

### Package Management
```bash
# Check for outdated packages
npm outdated
pip list --outdated
go list -u -m all

# Update packages
npm update
pip install --upgrade -r requirements.txt
go get -u ./...

# Security audit
npm audit
pip-audit
cargo audit
```

### Database
```bash
# Migrations
npm run migrate
python manage.py migrate
diesel migration run

# Seed database
npm run seed
python manage.py loaddata fixtures.json

# Database backup
pg_dump dbname > backup.sql
```

### Performance Profiling
```bash
# Node.js
node --inspect index.js

# Python
python -m cProfile -o profile.stats app.py

# Go
go test -cpuprofile=cpu.prof -memprofile=mem.prof
```

## Monitoring & Debugging

### Log Aggregation
- **Development**: Console logs with timestamps
- **Production**: Structured logging (JSON)
- **Tools**: Winston, Pino, Logrus, slog

### Performance Monitoring
- Application metrics (response time, throughput)
- System metrics (CPU, memory, disk)
- Custom business metrics

### Debugging Tools
- Browser DevTools
- VS Code Debugger
- Remote debugging for containers
- Network inspection (Wireshark, Charles)

## Automation

### Makefile
```makefile
.PHONY: help install dev test lint format clean

help:
	@echo "Available commands:"
	@echo "  make install  - Install dependencies"
	@echo "  make dev      - Start development server"
	@echo "  make test     - Run tests"
	@echo "  make lint     - Run linters"
	@echo "  make format   - Format code"
	@echo "  make clean    - Clean build artifacts"

install:
	npm install

dev:
	npm run dev

test:
	npm test

lint:
	npm run lint

format:
	npm run format

clean:
	rm -rf node_modules dist build
```

---

**Pro Tip:** Customize these tools and scripts based on your tech stack and team preferences!
