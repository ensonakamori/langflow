# Welcome to Langflow: A Full-Stack Journey for React Developers

## Introduction

Welcome! If you're a React developer looking to expand your skills into full-stack development and learn to think in terms of complete application architecture, you're in the right place. This learning series will guide you through **Langflow** - a production-grade, full-stack AI workflow platform that will teach you how professional applications are built from the ground up.

## Why Langflow is Perfect for Learning

As a React developer, you already understand:
- Component composition and props
- State management
- Hooks and lifecycle
- Event handling
- Rendering patterns

Langflow will help you understand:
- **How backends are structured** (not just "it's an API")
- **Application architecture** beyond individual components
- **Data flow** across network boundaries
- **Service-oriented architecture**
- **Database design and ORM patterns**
- **Authentication and authorization**
- **Real-time communication**
- **Build and deployment pipelines**

## What is Langflow?

[**Langflow**](../../README.md) is a powerful platform for building and deploying AI-powered agents and workflows. Think of it as a visual programming environment (like Figma for AI workflows) where users can:

1. **Visually build** AI workflows by dragging and dropping components
2. **Connect components** to create data pipelines (like connecting React components, but for data processing)
3. **Test flows** in an interactive playground
4. **Deploy as APIs** that other applications can consume
5. **Manage resources** like files, knowledge bases, and API keys

### The Stack

**Frontend** ([src/frontend/](../../src/frontend/)):
- React 18.3 with TypeScript
- Vite (modern build tool, like Create React App but faster)
- TailwindCSS for styling
- Zustand for state management (simpler than Redux)
- TanStack Query for server state (data fetching)
- React Router for navigation
- React Flow for the visual canvas

**Backend** ([src/backend/](../../src/backend/)):
- Python 3.10-3.13
- FastAPI (modern async Python web framework)
- SQLAlchemy (ORM for database)
- Alembic (database migrations)
- Pydantic for data validation
- Component-based architecture

## Architecture Overview: The Big Picture

In React, you think about:
```
Component → State → Props → Render → User Interaction → State Update
```

In a full-stack application, you think about:
```
User Interface (React)
    ↕ HTTP/WebSocket
API Layer (FastAPI Routes)
    ↕
Business Logic (Services)
    ↕
Data Layer (Database)
```

### How Langflow is Organized

```
langflow/
├── src/
│   ├── frontend/          # React application
│   │   ├── src/
│   │   │   ├── pages/     # Route-level components (like screens in mobile)
│   │   │   ├── components/# Reusable UI components (what you know!)
│   │   │   ├── stores/    # Zustand state management
│   │   │   ├── controllers/# API communication layer
│   │   │   ├── types/     # TypeScript definitions
│   │   │   └── hooks/     # Custom React hooks
│   │   └── package.json
│   │
│   └── backend/
│       ├── base/langflow/ # Core application code
│       │   ├── api/       # REST API endpoints (like routes in Express)
│       │   ├── services/  # Business logic (the "brain" of the app)
│       │   ├── components/# Reusable backend components (different from React!)
│       │   ├── schema/    # Database models (your data structure)
│       │   └── utils/     # Helper functions
│       └── tests/         # Backend tests
│
├── docs/                  # Documentation (you're here!)
└── scripts/               # Build and utility scripts
```

## Learning Path

This guide is structured to gradually build your understanding:

### 1. [Architecture Overview](./01-ARCHITECTURE-OVERVIEW.md)
Learn how frontend and backend work together, understand the request-response cycle, and see how data flows through the entire application.

### 2. [Frontend Deep Dive](./02-FRONTEND-DEEP-DIVE.md)
Explore Langflow's React architecture with comparisons to patterns you already know. Learn advanced patterns like:
- State management with Zustand (vs Redux/Context)
- Server state with TanStack Query
- Advanced routing patterns
- Form handling and validation

### 3. [Backend Fundamentals](./03-BACKEND-FUNDAMENTALS.md)
Understand backend concepts by drawing parallels to React:
- FastAPI routes are like React Router routes
- Services are like custom hooks (but on the server)
- Database models are like TypeScript interfaces (but with persistence)
- Middleware is like Higher-Order Components

### 4. [Full-Stack Integration](./04-FULL-STACK-INTEGRATION.md)
See how frontend and backend communicate:
- RESTful API design
- Authentication flow
- WebSocket for real-time updates
- Error handling across boundaries
- File uploads and downloads

### 5. [Thinking in Systems](./05-THINKING-IN-SYSTEMS.md)
Level up your architectural thinking:
- When to use client state vs server state
- Caching strategies
- Optimistic updates
- Managing side effects
- Scalability considerations

## Key Concepts: React vs Full-Stack

| React Concept | Full-Stack Equivalent | What Changes |
|--------------|----------------------|--------------|
| Component | API Endpoint | Instead of rendering UI, you return data |
| Props | Request Parameters | Data sent in URL, query string, or body |
| State | Database | Persists across sessions, shared between users |
| Hooks | Services | Reusable business logic, but on the server |
| Context | Authentication/Session | Shared state across requests |
| useEffect | Background Jobs | Side effects that happen asynchronously |
| Validation | Schema Validation | Happens on both frontend AND backend |

## How to Use This Guide

Each document includes:

1. **Concept explanations** with React parallels
2. **Code examples** from the actual Langflow codebase
3. **Hyperlinks** to relevant source files so you can explore
4. **Exercises** to deepen your understanding
5. **Best practices** used in production applications

### Recommended Approach

1. **Read sequentially** - Each guide builds on the previous one
2. **Click the links** - Explore the actual source code
3. **Run the app** - See it in action (see [Development Setup](#development-setup))
4. **Experiment** - Make small changes and observe the effects
5. **Take notes** - Document your "aha!" moments

## Development Setup

Before diving into the guides, set up your development environment:

### Prerequisites
- **Node.js 22.12 LTS** and npm 10.9
- **Python 3.10-3.13**
- **uv** (Python package manager)
- **git** and **make**

### Quick Start

```bash
# 1. Install dependencies
make init

# 2. In terminal 1 - Start backend (Python/FastAPI)
make backend

# 3. In terminal 2 - Start frontend (React/Vite)
make frontend

# 4. Open http://localhost:3000 in your browser
```

The backend runs on `http://localhost:7860` (API)
The frontend runs on `http://localhost:3000` (UI in dev mode)

For complete setup instructions, see [DEVELOPMENT.md](../../DEVELOPMENT.md).

## Understanding Hot Reload

Coming from React, you're used to hot reload. In full-stack development:

**Frontend** (React + Vite):
- Changes to `.tsx` files → Instant reload ⚡
- Changes to components → Preserves state when possible

**Backend** (Python + FastAPI):
- Changes to `.py` files → Server restarts (~2-3 seconds)
- Database changes → May require manual restart
- Use `LFX_DEV=1 make backend` for component development

## Pro Tips for Learning

1. **Use the Browser DevTools**
   - Network tab: See API calls in action
   - Console: Check for errors
   - React DevTools: Inspect component hierarchy

2. **Use the Backend Logs**
   - Watch the terminal running `make backend`
   - See requests coming in real-time
   - Understand the request-response cycle

3. **Use Git History**
   ```bash
   # See how a file evolved
   git log -p src/frontend/src/pages/FlowPage/index.tsx

   # Find when a feature was added
   git log --grep="feature name"
   ```

4. **Search the Codebase**
   ```bash
   # Find all API endpoints
   grep -r "@router" src/backend/base/langflow/api/

   # Find component usage
   grep -r "useStore" src/frontend/src/
   ```

## Common Questions

### "Isn't the backend just a REST API?"

While it exposes a REST API, a backend is much more:
- Business logic (validation, calculations, orchestration)
- Data persistence and relationships
- Background jobs and scheduled tasks
- Security and authentication
- File handling and external integrations
- Caching and performance optimization

### "Why not just use Firebase or Supabase?"

Backend-as-a-Service (BaaS) solutions are great for simple apps, but:
- Complex business logic needs a custom backend
- Some workflows require server-side processing
- Data privacy may require self-hosting
- Custom integrations with third-party services
- Fine-grained control over performance and costs

### "Do I need to learn Python?"

You don't need to be a Python expert, but understanding:
- Basic syntax (it's easier than JavaScript in many ways)
- How functions and classes work
- Async/await patterns (similar to JavaScript)
- Type hints (like TypeScript)

Python code is often more readable than JavaScript, so you'll pick it up quickly!

## Next Steps

Ready to dive in? Start with:

👉 **[01-ARCHITECTURE-OVERVIEW.md](./01-ARCHITECTURE-OVERVIEW.md)** - Understand how everything fits together

---

## Additional Resources

- [Official Langflow Documentation](https://docs.langflow.org)
- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [React Flow Documentation](https://reactflow.dev/)
- [Zustand Documentation](https://zustand-demo.pmnd.rs/)
- [TanStack Query Documentation](https://tanstack.com/query/latest)

## Need Help?

- Check the [Issues](https://github.com/langflow-ai/langflow/issues) on GitHub
- Join the [Discord Community](https://discord.gg/EqksyE2EX9)
- Read the [Contributing Guide](../../CONTRIBUTING.md)

Happy learning! 🚀
