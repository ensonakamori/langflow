# Backend Fundamentals: Python & FastAPI for React Developers

## Introduction

As a React developer, you're used to thinking about **components**, **state**, and **events**. Backend development shares similar concepts, but with different names and responsibilities. This guide will teach you backend fundamentals by drawing parallels to React concepts you already know.

## The Mental Shift

### React Component Lifecycle
```typescript
// React: Component renders → User clicks → State updates → Re-render
function Counter() {
  const [count, setCount] = useState(0);  // State
  return <button onClick={() => setCount(count + 1)}>  // Event
    {count}  // Render
  </button>;
}
```

### Backend Request Lifecycle
```python
# Backend: Request arrives → Process → Query database → Return response
@router.post("/flows")                    # Route (like <Route />)
async def create_flow(
    flow: FlowCreate,                     # Input (like props)
    session: AsyncSession = Depends()    # Dependency (like useContext)
) -> Flow:                                # Return type
    db_flow = Flow(**flow.dict())         # Create instance
    session.add(db_flow)                  # Add to DB
    await session.commit()                # Save
    return db_flow                        # Return data (not JSX!)
```

**Key Difference**: React returns JSX (UI), backend returns data (JSON).

## Python Crash Course for JavaScript Developers

### Syntax Comparison

| JavaScript | Python | Notes |
|-----------|--------|-------|
| `const x = 5;` | `x = 5` | No semicolons! |
| `let items = [];` | `items = []` | Same syntax! |
| `const obj = {};` | `obj = {}` | Dictionary (dict) |
| `if (x > 5) { }` | `if x > 5:` | Indentation matters! |
| `function add(a, b) {}` | `def add(a, b):` | def = define |
| `async function fetch() {}` | `async def fetch():` | Same async/await! |
| `x === y` | `x == y` | Single `==` in Python |
| `x !== y` | `x != y` | |
| `!x` | `not x` | English-like |
| `x && y` | `x and y` | English-like |
| `x \|\| y` | `x or y` | English-like |

### Type Hints (Like TypeScript)

```python
# Python type hints (similar to TypeScript)
def greet(name: str) -> str:
    return f"Hello, {name}"

# TypeScript equivalent
function greet(name: string): string {
    return `Hello, ${name}`;
}
```

```python
# Python
from typing import Optional, List

def get_users(
    limit: int = 10,
    offset: int = 0
) -> List[dict]:
    return []

# TypeScript
function getUsers(
    limit: number = 10,
    offset: number = 0
): object[] {
    return [];
}
```

### Classes

```python
# Python
class User:
    def __init__(self, name: str, email: str):
        self.name = name
        self.email = email

    def greet(self):
        return f"Hi, I'm {self.name}"

# Usage
user = User("Alice", "alice@example.com")
print(user.greet())  # "Hi, I'm Alice"
```

```javascript
// JavaScript
class User {
    constructor(name, email) {
        this.name = name;
        this.email = email;
    }

    greet() {
        return `Hi, I'm ${this.name}`;
    }
}

const user = new User("Alice", "alice@example.com");
console.log(user.greet());  // "Hi, I'm Alice"
```

Very similar!

### Async/Await

```python
# Python
async def fetch_user(user_id: int):
    user = await db.get_user(user_id)  # Wait for database
    return user
```

```javascript
// JavaScript
async function fetchUser(userId) {
    const user = await db.getUser(userId);  // Wait for database
    return user;
}
```

Nearly identical!

## FastAPI: The Backend Framework

### What is FastAPI?

Think of FastAPI as **"Express for Python"** but with:
- Automatic API documentation (Swagger UI)
- Built-in data validation (like Zod/Yup)
- Type safety (like TypeScript)
- Async support (like Node.js async/await)

### FastAPI vs React Router

**React Router**:
```typescript
<Routes>
  <Route path="/users/:id" element={<UserProfile />} />
</Routes>
```

**FastAPI**:
```python
@router.get("/users/{id}")
async def get_user(id: str):
    return {"id": id, "name": "Alice"}
```

Both map URLs to handlers!

## API Routes: Like React Components for Data

File: [src/backend/base/langflow/api/v1/flows.py](../../src/backend/base/langflow/api/v1/flows.py)

### Basic Route Structure

```python
from fastapi import APIRouter, HTTPException
from typing import List

# Create router (like a group of routes)
router = APIRouter(prefix="/flows", tags=["Flows"])

# GET /api/v1/flows - List all flows
@router.get("/", response_model=List[FlowRead])
async def get_flows(
    limit: int = 10,
    offset: int = 0,
    session: AsyncSession = Depends(get_session)
):
    """
    React parallel: This is like a component that fetches data
    """
    query = select(Flow).offset(offset).limit(limit)
    results = await session.exec(query)
    flows = results.all()
    return flows

# POST /api/v1/flows - Create flow
@router.post("/", response_model=FlowRead)
async def create_flow(
    flow: FlowCreate,                       # Request body (validated!)
    session: AsyncSession = Depends(),
    user: User = Depends(get_current_user)
):
    """
    React parallel: This is like an event handler that saves data
    """
    db_flow = Flow(
        name=flow.name,
        data=flow.data,
        user_id=user.id
    )
    session.add(db_flow)
    await session.commit()
    await session.refresh(db_flow)  # Get DB-generated fields
    return db_flow

# GET /api/v1/flows/{flow_id} - Get single flow
@router.get("/{flow_id}", response_model=FlowRead)
async def get_flow(
    flow_id: UUID,
    session: AsyncSession = Depends()
):
    flow = await session.get(Flow, flow_id)
    if not flow:
        raise HTTPException(status_code=404, detail="Flow not found")
    return flow

# PATCH /api/v1/flows/{flow_id} - Update flow
@router.patch("/{flow_id}", response_model=FlowRead)
async def update_flow(
    flow_id: UUID,
    flow_update: FlowUpdate,
    session: AsyncSession = Depends()
):
    flow = await session.get(Flow, flow_id)
    if not flow:
        raise HTTPException(status_code=404, detail="Flow not found")

    # Update fields
    for key, value in flow_update.dict(exclude_unset=True).items():
        setattr(flow, key, value)

    await session.commit()
    await session.refresh(flow)
    return flow

# DELETE /api/v1/flows/{flow_id}
@router.delete("/{flow_id}")
async def delete_flow(
    flow_id: UUID,
    session: AsyncSession = Depends()
):
    flow = await session.get(Flow, flow_id)
    if not flow:
        raise HTTPException(status_code=404, detail="Flow not found")

    await session.delete(flow)
    await session.commit()
    return {"message": "Flow deleted"}
```

### React Parallel

```typescript
// React component that handles user interactions
function FlowManager() {
  const [flows, setFlows] = useState([]);

  // Like @router.get("/")
  const fetchFlows = async () => {
    const data = await api.get("/api/v1/flows");
    setFlows(data);
  };

  // Like @router.post("/")
  const createFlow = async (flowData) => {
    const newFlow = await api.post("/api/v1/flows", flowData);
    setFlows([...flows, newFlow]);
  };

  // Like @router.delete("/{id}")
  const deleteFlow = async (id) => {
    await api.delete(`/api/v1/flows/${id}`);
    setFlows(flows.filter(f => f.id !== id));
  };

  return <div>...</div>;
}
```

**Key Insight**: Backend routes are like event handlers, but they respond to HTTP requests instead of button clicks!

## Data Models: TypeScript Interfaces with Superpowers

File: [src/backend/base/langflow/services/database/models/flow/model.py](../../src/backend/base/langflow/services/database/models/flow/model.py)

### Database Model (SQLModel)

```python
from sqlmodel import SQLModel, Field
from uuid import UUID, uuid4
from datetime import datetime

class Flow(SQLModel, table=True):
    """
    React parallel: This is like a TypeScript interface,
    but it also creates a database table!
    """
    # Primary key
    id: UUID = Field(default_factory=uuid4, primary_key=True)

    # Regular fields
    name: str = Field(index=True)  # Indexed for fast lookups
    description: str | None = None  # Optional field
    data: dict | None = None        # JSON data

    # Relationships
    user_id: UUID = Field(foreign_key="user.id")  # Reference to User table

    # Timestamps
    created_at: datetime = Field(default_factory=datetime.now)
    updated_at: datetime = Field(default_factory=datetime.now)

    # Validation
    @field_validator("name")
    @classmethod
    def validate_name(cls, v):
        if len(v) < 1:
            raise ValueError("Name cannot be empty")
        return v
```

**TypeScript equivalent** (but without DB magic):
```typescript
interface Flow {
  id: string;
  name: string;
  description?: string;
  data?: object;
  user_id: string;
  created_at: Date;
  updated_at: Date;
}
```

### Pydantic Models for Validation

```python
from pydantic import BaseModel, field_validator

class FlowCreate(BaseModel):
    """Request body for creating a flow"""
    name: str
    description: str | None = None
    data: dict | None = None

    @field_validator("name")
    @classmethod
    def name_must_not_be_empty(cls, v):
        if not v or len(v) < 1:
            raise ValueError("Name is required")
        return v

class FlowUpdate(BaseModel):
    """Request body for updating a flow"""
    name: str | None = None
    description: str | None = None
    data: dict | None = None

class FlowRead(BaseModel):
    """Response body"""
    id: UUID
    name: str
    description: str | None
    created_at: datetime
```

**React Parallel with Zod**:
```typescript
import { z } from "zod";

const flowCreateSchema = z.object({
  name: z.string().min(1, "Name is required"),
  description: z.string().optional(),
  data: z.object({}).optional(),
});

type FlowCreate = z.infer<typeof flowCreateSchema>;
```

Both validate data at runtime!

## Dependency Injection: Like useContext on Steroids

### In React

```typescript
// Create context
const UserContext = createContext(null);

// Provide context
<UserContext.Provider value={user}>
  <App />
</UserContext.Provider>

// Consume context
function MyComponent() {
  const user = useContext(UserContext);
  return <div>{user.name}</div>;
}
```

### In FastAPI

```python
from fastapi import Depends

# Dependency function (like context provider)
async def get_current_user(
    token: str = Depends(get_token)
) -> User:
    user = await verify_token(token)
    return user

# Route that uses dependency (like useContext)
@router.get("/profile")
async def get_profile(
    user: User = Depends(get_current_user)  # Injected!
):
    return {"name": user.name}
```

**Key Difference**: Dependencies are injected per-request, not globally.

### Database Session Dependency

```python
async def get_session() -> AsyncSession:
    """Provides database session to routes"""
    async with async_session_maker() as session:
        yield session

@router.get("/flows")
async def get_flows(
    session: AsyncSession = Depends(get_session)  # Auto-injected!
):
    result = await session.exec(select(Flow))
    return result.all()
```

**React Parallel**: Like passing a database connection through context, but FastAPI handles cleanup automatically!

## Services: Custom Hooks for the Backend

Services encapsulate business logic (like custom hooks encapsulate stateful logic).

File: [src/backend/base/langflow/services/](../../src/backend/base/langflow/services/)

### Service Example

```python
# File: src/backend/base/langflow/services/flow/service.py
class FlowService:
    """
    React parallel: This is like a custom hook that manages flows
    """

    async def get_user_flows(
        self,
        session: AsyncSession,
        user_id: UUID,
        limit: int = 10
    ) -> list[Flow]:
        """Get all flows for a user"""
        query = select(Flow).where(Flow.user_id == user_id).limit(limit)
        result = await session.exec(query)
        return result.all()

    async def create_flow(
        self,
        session: AsyncSession,
        flow_data: FlowCreate,
        user_id: UUID
    ) -> Flow:
        """Create a new flow with validation"""
        # Business logic
        if await self._flow_name_exists(session, flow_data.name, user_id):
            raise ValueError("Flow name already exists")

        # Create flow
        flow = Flow(
            name=flow_data.name,
            data=flow_data.data,
            user_id=user_id
        )

        session.add(flow)
        await session.commit()
        await session.refresh(flow)

        # Trigger side effects
        await self._send_notification(user_id, f"Flow {flow.name} created")

        return flow

    async def _flow_name_exists(
        self,
        session: AsyncSession,
        name: str,
        user_id: UUID
    ) -> bool:
        """Helper method"""
        query = select(Flow).where(
            Flow.name == name,
            Flow.user_id == user_id
        )
        result = await session.exec(query)
        return result.first() is not None
```

**React Parallel**:
```typescript
// Custom hook
function useFlows(userId: string) {
  const queryClient = useQueryClient();

  const getUserFlows = async (limit = 10) => {
    const response = await api.get(`/flows?user_id=${userId}&limit=${limit}`);
    return response.data;
  };

  const createFlow = async (flowData: FlowCreate) => {
    // Check if name exists
    const exists = await checkFlowNameExists(flowData.name);
    if (exists) {
      throw new Error("Flow name already exists");
    }

    // Create flow
    const newFlow = await api.post("/flows", flowData);

    // Invalidate cache
    queryClient.invalidateQueries(["flows"]);

    return newFlow;
  };

  return { getUserFlows, createFlow };
}
```

Both encapsulate reusable logic!

## Database Queries: Like Array Methods

### SQL vs JavaScript Array Methods

| SQL | JavaScript | Example |
|-----|-----------|---------|
| `SELECT * FROM flows` | `flows.filter(() => true)` | Get all |
| `SELECT * FROM flows WHERE user_id = ?` | `flows.filter(f => f.user_id === id)` | Filter |
| `SELECT * FROM flows LIMIT 10` | `flows.slice(0, 10)` | Limit |
| `SELECT * FROM flows ORDER BY created_at` | `flows.sort((a,b) => a.created_at - b.created_at)` | Sort |
| `SELECT COUNT(*) FROM flows` | `flows.length` | Count |

### SQLModel Queries (ORM)

```python
from sqlmodel import select

# Get all flows
query = select(Flow)
result = await session.exec(query)
flows = result.all()

# Filter
query = select(Flow).where(Flow.user_id == user_id)
result = await session.exec(query)
flows = result.all()

# Filter with multiple conditions
query = select(Flow).where(
    Flow.user_id == user_id,
    Flow.name.like("%test%")  # SQL LIKE operator
)

# Limit and offset (pagination)
query = select(Flow).offset(10).limit(10)  # Skip 10, take 10

# Order by
query = select(Flow).order_by(Flow.created_at.desc())

# Join (relationships)
query = select(Flow).join(User).where(User.email == "alice@example.com")

# Count
from sqlalchemy import func
query = select(func.count(Flow.id))
result = await session.exec(query)
count = result.one()
```

**React Parallel**: Array methods on steroids, but for database!

## Authentication Flow

### How Authentication Works

```
1. User logs in → 2. Backend verifies credentials
                  ↓
3. Backend creates JWT token ← 4. Frontend stores token
                  ↓
5. Frontend sends token with requests → 6. Backend verifies token
                  ↓
7. Backend returns user data
```

### Backend Auth Implementation

```python
from fastapi import Depends, HTTPException
from fastapi.security import OAuth2PasswordBearer
import jwt

oauth2_scheme = OAuth2PasswordBearer(tokenUrl="token")

# Login endpoint
@router.post("/login")
async def login(
    email: str,
    password: str,
    session: AsyncSession = Depends()
):
    # 1. Find user
    user = await session.exec(
        select(User).where(User.email == email)
    ).first()

    if not user:
        raise HTTPException(status_code=401, detail="Invalid credentials")

    # 2. Verify password
    if not verify_password(password, user.hashed_password):
        raise HTTPException(status_code=401, detail="Invalid credentials")

    # 3. Create JWT token
    token = create_access_token({"sub": user.id})

    return {"access_token": token, "token_type": "bearer"}

# Dependency to get current user
async def get_current_user(
    token: str = Depends(oauth2_scheme),
    session: AsyncSession = Depends()
) -> User:
    try:
        # Decode token
        payload = jwt.decode(token, SECRET_KEY, algorithms=["HS256"])
        user_id = payload.get("sub")

        # Get user from database
        user = await session.get(User, user_id)
        if not user:
            raise HTTPException(status_code=401)
        return user
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401)

# Protected route
@router.get("/profile")
async def get_profile(
    user: User = Depends(get_current_user)  # Only authenticated users!
):
    return {"name": user.name, "email": user.email}
```

### Frontend Auth

```typescript
// Login
const login = async (email: string, password: string) => {
  const response = await api.post("/login", { email, password });
  const { access_token } = response.data;

  // Store token
  localStorage.setItem("access_token", access_token);
};

// Add token to requests
axios.interceptors.request.use((config) => {
  const token = localStorage.getItem("access_token");
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Protected component
function Profile() {
  const { data: user } = useQuery({
    queryKey: ["profile"],
    queryFn: () => api.get("/profile"),  // Token sent automatically
  });

  return <div>{user?.name}</div>;
}
```

## Error Handling

### Backend Errors

```python
from fastapi import HTTPException

@router.get("/flows/{flow_id}")
async def get_flow(flow_id: UUID):
    flow = await session.get(Flow, flow_id)

    if not flow:
        raise HTTPException(
            status_code=404,
            detail="Flow not found"
        )

    return flow
```

### Frontend Handling

```typescript
try {
  const flow = await getFlow(flowId);
} catch (error) {
  if (error.response?.status === 404) {
    showError("Flow not found");
  } else {
    showError("Something went wrong");
  }
}
```

## Background Tasks

**React**: `useEffect` for side effects
**Backend**: Background tasks for async operations

```python
from fastapi import BackgroundTasks

def send_email(email: str, message: str):
    # Slow operation
    time.sleep(5)  # Simulate email sending
    print(f"Email sent to {email}")

@router.post("/flows")
async def create_flow(
    flow: FlowCreate,
    background_tasks: BackgroundTasks
):
    # Create flow immediately
    db_flow = Flow(**flow.dict())
    session.add(db_flow)
    await session.commit()

    # Send email in background (doesn't block response)
    background_tasks.add_task(
        send_email,
        user.email,
        f"Flow {flow.name} created"
    )

    return db_flow  # Returns immediately!
```

## Key Takeaways

1. **Routes = Components for data** - They handle requests instead of rendering UI
2. **Models = Interfaces + Database** - Define data structure AND persistence
3. **Services = Custom hooks** - Encapsulate business logic
4. **Depends = useContext** - Inject dependencies into routes
5. **Async/await works the same** - Python and JavaScript use similar patterns
6. **Validation happens automatically** - Pydantic validates request bodies
7. **Type hints prevent bugs** - Like TypeScript for Python

## Exercises

1. **Explore a model**: Open [flow/model.py](../../src/backend/base/langflow/services/database/models/flow/model.py) and understand the fields and validators.

2. **Trace a request**: Pick an API endpoint in [api/v1/](../../src/backend/base/langflow/api/v1/) and trace the full lifecycle.

3. **Find dependencies**: Search for `Depends()` and see what dependencies are injected.

4. **Understand services**: Explore [services/](../../src/backend/base/langflow/services/) and see how business logic is organized.

5. **Compare with frontend**: Find a feature (e.g., "create flow") and compare the frontend and backend implementation side-by-side.

## Next Steps

Ready to see how frontend and backend work together?

👉 **[04-FULL-STACK-INTEGRATION.md](./04-FULL-STACK-INTEGRATION.md)** - Learn how everything connects

---

## Additional Resources

- [FastAPI Documentation](https://fastapi.tiangolo.com/)
- [SQLModel Documentation](https://sqlmodel.tiangolo.com/)
- [Pydantic Documentation](https://docs.pydantic.dev/)
- [Python for JavaScript Developers](https://www.freecodecamp.org/news/python-for-javascript-developers/)
- [Async Python Tutorial](https://realpython.com/async-io-python/)
