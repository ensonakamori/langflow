# Architecture Overview: Understanding the Big Picture

## Introduction

Coming from React, you're used to thinking in terms of **components**, **props**, and **state**. In full-stack development, you need to expand your mental model to include **servers**, **databases**, **APIs**, and **services**. This guide will help you understand how Langflow is architected and how all the pieces fit together.

## The Mental Model Shift

### React: Single Runtime

```
Browser (JavaScript Runtime)
├── Components (render UI)
├── State (in-memory data)
└── Event Handlers (user interactions)
```

Everything runs in one place (the browser), and when you refresh, state is lost.

### Full-Stack: Multiple Runtimes

```
Browser (Frontend - React)
├── UI Components
├── Client State (temporary)
└── API Calls
    ↓ HTTP/WebSocket
Server (Backend - Python)
├── API Routes (receive requests)
├── Services (business logic)
├── Database (persistent state)
└── Background Jobs
```

Data flows between different runtimes, and state persists across sessions.

## Langflow's Architecture: The 30,000-Foot View

### High-Level Diagram

```
┌─────────────────────────────────────────────────────────────┐
│                        USER BROWSER                          │
│  ┌─────────────────────────────────────────────────────┐    │
│  │   React Application (http://localhost:3000)         │    │
│  │   ├── Pages (screens/views)                         │    │
│  │   ├── Components (reusable UI)                      │    │
│  │   ├── Stores (Zustand - client state)               │    │
│  │   └── Controllers (API communication)               │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │ HTTP Requests
                       │ (REST API, JSON)
                       ↓
┌─────────────────────────────────────────────────────────────┐
│                    BACKEND SERVER                            │
│  ┌─────────────────────────────────────────────────────┐    │
│  │   FastAPI Application (http://localhost:7860)       │    │
│  │   ├── API Routes (/api/v1/...)                      │    │
│  │   ├── Services (business logic)                     │    │
│  │   ├── Database (SQLAlchemy ORM)                     │    │
│  │   └── Background Tasks                              │    │
│  └─────────────────────────────────────────────────────┘    │
└──────────────────────┬──────────────────────────────────────┘
                       │
                       ↓
┌─────────────────────────────────────────────────────────────┐
│                    DATABASE (SQLite/PostgreSQL)              │
│  ├── flows (user workflows)                                 │
│  ├── users (authentication)                                 │
│  ├── folders (organization)                                 │
│  └── ... (other tables)                                     │
└─────────────────────────────────────────────────────────────┘
```

## Frontend Architecture

### Directory Structure

```
src/frontend/src/
├── pages/              # Route-level components (like screens)
│   ├── FlowPage/       # Main flow editor
│   ├── MainPage/       # Dashboard with flows list
│   ├── SettingsPage/   # Application settings
│   └── LoginPage/      # Authentication
│
├── components/         # Reusable UI components
│   ├── common/         # Buttons, inputs, modals
│   ├── tables/         # Data tables
│   └── ...
│
├── stores/             # Zustand state management
│   ├── flowStore.ts    # Flow editor state
│   ├── authStore.ts    # Authentication state
│   └── ...
│
├── controllers/        # API communication layer
│   ├── API/            # HTTP client functions
│   └── ...
│
├── types/              # TypeScript definitions
│   ├── api/            # API response types
│   ├── flow/           # Flow-related types
│   └── ...
│
├── hooks/              # Custom React hooks
│   ├── useFlows.ts     # Flow-related operations
│   └── ...
│
└── routes.tsx          # React Router configuration
```

**React Parallel**: This is similar to how you might organize a large React app, but notice the separation of concerns:
- `controllers` - Like a custom API layer (think axios instance + methods)
- `stores` - Global state (like Redux slices, but simpler)
- `pages` - Route-level components (what renders for each URL)

### Key Files to Explore

1. **[routes.tsx](../../src/frontend/src/routes.tsx)** - Application routing
   - Defines all routes in the app
   - Uses nested routing (like React Router v6)
   - Implements route guards (authentication)

2. **[stores/flowStore.ts](../../src/frontend/src/stores/flowStore.ts)** - Main state management
   - Uses Zustand (simpler than Redux, more powerful than Context)
   - Stores current flow, nodes, edges
   - Similar to a React context, but with better performance

3. **[pages/FlowPage/](../../src/frontend/src/pages/FlowPage/)** - The main canvas editor
   - Uses React Flow for the visual canvas
   - Manages complex state (nodes, edges, zoom, pan)
   - Example of a complex, feature-rich page component

## Backend Architecture

### Directory Structure

```
src/backend/base/langflow/
├── api/                    # API endpoints (like Express routes)
│   ├── v1/                 # API version 1
│   │   ├── flows.py        # Flow CRUD operations
│   │   ├── chat.py         # Chat/execution endpoints
│   │   ├── login.py        # Authentication
│   │   └── ...
│   └── router.py           # Main router configuration
│
├── services/               # Business logic (reusable functions)
│   ├── database/           # Database service
│   ├── auth/               # Authentication service
│   ├── cache/              # Caching service
│   ├── storage/            # File storage
│   └── ...
│
├── schema/                 # Database models (ORM)
│   ├── flow.py             # Flow table definition
│   ├── user.py             # User table definition
│   └── ...
│
├── components/             # Backend components (not React!)
│   ├── embeddings/         # Text embedding components
│   ├── llms/               # LLM integration components
│   ├── tools/              # Various tool components
│   └── ...
│
├── processing/             # Flow execution engine
│   ├── process.py          # Main processing logic
│   └── ...
│
└── utils/                  # Helper functions
    ├── validation.py
    └── ...
```

**React Parallel**:
- `api/` → React Router routes (but returns data, not JSX)
- `services/` → Custom hooks (but on the server)
- `schema/` → TypeScript interfaces (but with database persistence)
- `components/` → NOT like React components! These are backend data processing units

### Key Files to Explore

1. **[api/v1/flows.py](../../src/backend/base/langflow/api/v1/flows.py)** - Flow API endpoints
   - Defines REST endpoints (GET, POST, PUT, DELETE)
   - Uses FastAPI decorators (like React Router loaders)
   - Returns JSON responses

2. **[services/database/](../../src/backend/base/langflow/services/database/)** - Database service
   - Manages database connections
   - Provides query methods
   - Similar to a custom hook that manages async data

3. **[api/v1/__init__.py](../../src/backend/base/langflow/api/v1/__init__.py)** - Router registration
   - Shows all available API endpoints
   - Like combining all your route files

## How Data Flows: A Real Example

Let's trace what happens when a user **creates a new flow**:

### 1. User Interaction (Frontend)

```typescript
// File: src/frontend/src/pages/MainPage/pages/homePage/index.tsx
// User clicks "New Flow" button
<button onClick={handleCreateFlow}>New Flow</button>

// Event handler
const handleCreateFlow = async () => {
  // Call API through controller
  const newFlow = await createFlow({ name: "My Flow" });
  // Update local state
  setFlows([...flows, newFlow]);
}
```

**React Parallel**: This is exactly like what you do in React, except the API call goes to a server instead of updating local state directly.

### 2. API Call (Frontend → Backend)

```typescript
// File: src/frontend/src/controllers/API/api.tsx
export const createFlow = async (data: FlowCreate) => {
  // HTTP POST request to backend
  const response = await axios.post('/api/v1/flows', data);
  return response.data;
}
```

**Network Traffic**:
```http
POST http://localhost:7860/api/v1/flows
Content-Type: application/json

{
  "name": "My Flow",
  "data": { ... }
}
```

### 3. API Route (Backend)

```python
# File: src/backend/base/langflow/api/v1/flows.py
from fastapi import APIRouter, Depends

router = APIRouter(prefix="/flows", tags=["Flows"])

@router.post("/", response_model=FlowRead)
async def create_flow(
    flow: FlowCreate,                    # Request body (like props)
    session: AsyncSession = Depends(),   # Dependency injection
    user: User = Depends(get_current_user)  # Get current user
):
    # Call service to create flow
    new_flow = await flow_service.create_flow(
        session=session,
        flow=flow,
        user_id=user.id
    )
    return new_flow  # Returns JSON
```

**React Parallel**: Think of this like a React component:
- `@router.post` → route definition (like `<Route path="/flows" />`)
- `flow: FlowCreate` → props (but validated automatically)
- `Depends()` → like `useContext()` for dependency injection
- Return value → data (not JSX)

### 4. Service Layer (Business Logic)

```python
# File: src/backend/base/langflow/services/flow/service.py
class FlowService:
    async def create_flow(
        self,
        session: AsyncSession,
        flow: FlowCreate,
        user_id: UUID
    ) -> Flow:
        # Business logic
        # 1. Validate flow data
        validate_flow(flow)

        # 2. Create database record
        db_flow = Flow(
            name=flow.name,
            data=flow.data,
            user_id=user_id,
            created_at=datetime.now()
        )

        # 3. Save to database
        session.add(db_flow)
        await session.commit()
        await session.refresh(db_flow)

        return db_flow
```

**React Parallel**: This is like a custom hook that encapsulates complex logic:
```typescript
function useCreateFlow() {
  // Similar structure, but on the server
  // and persists to database instead of state
}
```

### 5. Database (ORM)

```python
# File: src/backend/base/langflow/services/database/models/flow/model.py
from sqlmodel import Field, SQLModel
from uuid import UUID, uuid4

class Flow(SQLModel, table=True):
    """Database model for flows"""
    id: UUID = Field(default_factory=uuid4, primary_key=True)
    name: str = Field(index=True)
    data: dict = Field(default_factory=dict)
    user_id: UUID = Field(foreign_key="user.id")
    created_at: datetime = Field(default_factory=datetime.now)
    updated_at: datetime = Field(default_factory=datetime.now)
```

**React Parallel**: This is like a TypeScript interface, but it:
- Creates a database table
- Defines relationships (foreign keys)
- Handles serialization/deserialization
- Provides type safety

### 6. Response Journey Back

```
Database → Service → API Route → HTTP Response → Frontend Controller → UI Update
```

## Key Architectural Patterns

### 1. Separation of Concerns

**Frontend**:
- **Pages**: Route-level components (what the user sees)
- **Components**: Reusable UI elements
- **Stores**: Client-side state management
- **Controllers**: API communication

**Backend**:
- **API Routes**: HTTP endpoint definitions
- **Services**: Business logic
- **Models**: Data structure and persistence
- **Utils**: Helper functions

**Why?**: Each layer has a single responsibility. Changes to the database don't affect the API contract, and UI changes don't require backend changes.

### 2. Dependency Injection

In FastAPI, you use `Depends()` to inject dependencies:

```python
async def get_flow(
    flow_id: UUID,
    session: AsyncSession = Depends(get_session),  # Injected!
    user: User = Depends(get_current_user)         # Injected!
):
    # session and user are provided automatically
```

**React Parallel**: This is like `useContext()`, but more powerful:
```typescript
function MyComponent() {
  const session = useContext(SessionContext);  // Similar concept
  const user = useContext(UserContext);
}
```

### 3. Async/Await Everywhere

Both frontend and backend use async/await:

**Frontend**:
```typescript
const data = await fetchFlows();  // Network call
```

**Backend**:
```python
flow = await session.exec(query)  # Database call
```

**Why?**: Both network and database operations are I/O-bound and benefit from async.

### 4. Type Safety

**Frontend** (TypeScript):
```typescript
interface Flow {
  id: string;
  name: string;
  data: object;
}

const flow: Flow = await createFlow({ ... });
```

**Backend** (Python + Pydantic):
```python
class FlowCreate(BaseModel):
    name: str
    data: dict

def create_flow(flow: FlowCreate) -> Flow:  # Type-checked!
```

Both use static typing to catch errors at development time!

## API Structure

Langflow uses versioned APIs for backward compatibility:

```
/api/
├── v1/                     # Version 1 (current)
│   ├── /flows              # Flow management
│   │   ├── GET /           # List all flows
│   │   ├── POST /          # Create flow
│   │   ├── GET /{id}       # Get single flow
│   │   ├── PATCH /{id}     # Update flow
│   │   └── DELETE /{id}    # Delete flow
│   │
│   ├── /chat               # Flow execution
│   │   └── POST /{id}      # Run flow
│   │
│   ├── /users              # User management
│   ├── /folders            # Folder organization
│   └── /login              # Authentication
│
└── v2/                     # Future versions
```

**React Parallel**: This is like organizing your routes:
```typescript
<Routes>
  <Route path="/flows">
    <Route index element={<FlowsList />} />
    <Route path=":id" element={<FlowDetail />} />
  </Route>
</Routes>
```

### RESTful Conventions

| HTTP Method | Purpose | Example |
|------------|---------|---------|
| GET | Retrieve data | `GET /api/v1/flows` → List flows |
| POST | Create new resource | `POST /api/v1/flows` → Create flow |
| PATCH/PUT | Update resource | `PATCH /api/v1/flows/{id}` → Update flow |
| DELETE | Delete resource | `DELETE /api/v1/flows/{id}` → Delete flow |

## State Management: Client vs Server

### Client State (Zustand)

**Purpose**: UI state that doesn't need to persist
- Current tab selection
- Modal open/closed
- Form input values (before submit)
- UI preferences (sidebar collapsed)

**Example** ([stores/flowStore.ts](../../src/frontend/src/stores/flowStore.ts)):
```typescript
export const useFlowStore = create<FlowStore>((set) => ({
  nodes: [],
  edges: [],
  setNodes: (nodes) => set({ nodes }),
  setEdges: (edges) => set({ edges }),
}));
```

### Server State (TanStack Query)

**Purpose**: Data from the server that needs to be cached and synchronized
- User's flows
- User profile
- Global variables
- API keys

**Example**:
```typescript
const { data: flows, isLoading } = useQuery({
  queryKey: ['flows'],
  queryFn: () => fetchFlows(),
  staleTime: 5 * 60 * 1000,  // Cache for 5 minutes
});
```

**When to use which?**
- **Client State**: Temporary, UI-only, doesn't need to persist
- **Server State**: Comes from API, needs to be synced, should be cached

## Communication Patterns

### 1. REST API (Most Common)

**Request/Response cycle**:
```
Frontend                          Backend
   |                                |
   |--- POST /api/v1/flows -------->|
   |    { name: "My Flow" }         |
   |                                |
   |                          [Process Request]
   |                          [Save to Database]
   |                                |
   |<-- 201 Created ----------------|
   |    { id: "...", name: "..." }  |
   |                                |
```

### 2. WebSocket (Real-time)

For real-time features like flow execution:
```
Frontend                          Backend
   |                                |
   |--- WebSocket Connect --------->|
   |<-- Connected ------------------|
   |                                |
   |--- Execute Flow -------------->|
   |                                |
   |<-- Progress: 10% --------------|
   |<-- Progress: 50% --------------|
   |<-- Progress: 100% -------------|
   |<-- Result ----------------------|
```

### 3. Streaming (For LLMs)

When running AI flows, responses stream in chunks:
```typescript
const stream = await executeFlow(flowId);
for await (const chunk of stream) {
  console.log(chunk);  // Partial response
}
```

## Development vs Production

### Development Mode

**Frontend** (Vite Dev Server):
- Runs on `http://localhost:3000`
- Hot Module Replacement (HMR)
- Source maps for debugging
- Proxies API calls to backend

**Backend** (FastAPI with reload):
- Runs on `http://localhost:7860`
- Auto-reloads on code changes
- Detailed error messages
- SQLite database (file-based)

### Production Mode

**Frontend** (Static Build):
- Built with `vite build`
- Optimized, minified JavaScript
- Served by backend at `http://localhost:7860`
- Assets have cache-busting hashes

**Backend** (Production Server):
- Run with production ASGI server (Uvicorn)
- PostgreSQL database
- Error logging
- Environment-based configuration

## Environment Configuration

Both frontend and backend use environment variables:

**Frontend** ([.env](../../.env.example)):
```bash
VITE_API_URL=http://localhost:7860
VITE_ENABLE_FEATURE_X=true
```

**Backend**:
```bash
DATABASE_URL=postgresql://...
SECRET_KEY=your-secret-key
LOG_LEVEL=INFO
```

**React Parallel**: Like `process.env.REACT_APP_*` in Create React App, but with `VITE_` prefix.

## Error Handling

### Frontend

```typescript
try {
  const flow = await createFlow(data);
  showSuccessMessage("Flow created!");
} catch (error) {
  if (error.response?.status === 401) {
    // Unauthorized - redirect to login
    navigate('/login');
  } else {
    showErrorMessage(error.message);
  }
}
```

### Backend

```python
from fastapi import HTTPException

@router.get("/flows/{flow_id}")
async def get_flow(flow_id: UUID):
    flow = await flow_service.get(flow_id)
    if not flow:
        raise HTTPException(
            status_code=404,
            detail="Flow not found"
        )
    return flow
```

Errors propagate from backend → frontend, where they're caught and displayed to users.

## Key Takeaways

1. **Full-stack apps have multiple layers**: UI → API → Service → Database
2. **Each layer has a clear responsibility**: Separation of concerns is key
3. **State exists in multiple places**: Client state (UI) vs Server state (database)
4. **APIs are contracts**: Frontend and backend agree on data shape
5. **Type safety spans both sides**: TypeScript + Python types prevent bugs
6. **Async is everywhere**: Network and database calls are async
7. **Think in data flow**: Trace how data moves through the system

## Exercises

1. **Trace a request**: Pick a feature (e.g., "delete flow") and trace the code path from button click to database deletion.

2. **Find the API contract**: Look at a frontend controller and its corresponding backend route. Compare the TypeScript types and Python models.

3. **Understand state ownership**: Find examples of client state (Zustand) and server state (TanStack Query). Why is each stored where it is?

4. **Explore error handling**: Find how a 404 error is raised in the backend and handled in the frontend.

## Next Steps

Now that you understand the overall architecture, let's dive deeper:

👉 **[02-FRONTEND-DEEP-DIVE.md](./02-FRONTEND-DEEP-DIVE.md)** - Explore frontend patterns and best practices

---

## Additional Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/) - Backend framework
- [React Router v6](https://reactrouter.com/) - Frontend routing
- [Zustand](https://zustand-demo.pmnd.rs/) - State management
- [TanStack Query](https://tanstack.com/query/latest) - Server state management
- [SQLModel](https://sqlmodel.tiangolo.com/) - Database ORM
