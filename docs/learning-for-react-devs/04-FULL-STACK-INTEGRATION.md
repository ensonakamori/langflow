# Full-Stack Integration: Connecting Frontend and Backend

## Introduction

You've learned about the frontend (React) and backend (FastAPI) separately. Now it's time to see how they work together to create a seamless user experience. This guide covers:

- Request-response cycles in detail
- Real-time communication with WebSockets
- File uploads and downloads
- Error handling across boundaries
- Caching strategies
- Authentication flow end-to-end

## The Request-Response Cycle

### Complete Flow: Creating a Flow

Let's trace **every step** when a user creates a new flow:

#### Step 1: User Interaction (Frontend)

File: [src/frontend/src/pages/MainPage/pages/homePage/index.tsx](../../src/frontend/src/pages/MainPage/pages/homePage/)

```typescript
function HomePage() {
  const { mutate: createFlow } = useCreateFlow();

  const handleCreateClick = () => {
    createFlow(
      { name: "My New Flow" },
      {
        onSuccess: (newFlow) => {
          toast.success("Flow created!");
          navigate(`/flow/${newFlow.id}`);
        },
        onError: (error) => {
          toast.error(error.message);
        }
      }
    );
  };

  return <button onClick={handleCreateClick}>Create Flow</button>;
}
```

#### Step 2: TanStack Query Mutation

File: [src/frontend/src/controllers/API/queries/flows/](../../src/frontend/src/controllers/API/queries/flows/)

```typescript
export const useCreateFlow = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: async (data: FlowCreate) => {
      // Call API service
      const response = await api.post("/api/v1/flows", data);
      return response.data;
    },
    onSuccess: (newFlow) => {
      // Update cache optimistically
      queryClient.setQueryData(["flows"], (old: Flow[]) => {
        return [...(old || []), newFlow];
      });
    },
  });
};
```

#### Step 3: HTTP Request

The axios instance adds authentication:

```typescript
// Request interceptor
api.interceptors.request.use((config) => {
  const token = localStorage.getItem("access_token");
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});
```

**Network request**:
```http
POST /api/v1/flows HTTP/1.1
Host: localhost:7860
Content-Type: application/json
Authorization: Bearer eyJhbGci...

{
  "name": "My New Flow",
  "data": {}
}
```

#### Step 4: Backend Route Receives Request

File: [src/backend/base/langflow/api/v1/flows.py](../../src/backend/base/langflow/api/v1/flows.py)

```python
@router.post("/", response_model=FlowRead)
async def create_flow(
    flow: FlowCreate,                       # ← Validates request body
    session: AsyncSession = Depends(get_session),
    user: User = Depends(get_current_user)  # ← Verifies JWT token
):
    """
    1. FastAPI validates flow data against FlowCreate schema
    2. Dependency injection provides session and user
    3. If validation fails → 422 error returned automatically
    4. If auth fails → 401 error returned automatically
    """

    # Call service layer
    new_flow = await flow_service.create_flow(
        session=session,
        flow=flow,
        user_id=user.id
    )

    return new_flow  # ← Serialized to JSON automatically
```

#### Step 5: Service Layer (Business Logic)

```python
class FlowService:
    async def create_flow(
        self,
        session: AsyncSession,
        flow: FlowCreate,
        user_id: UUID
    ) -> Flow:
        # Business logic: Check for duplicate names
        existing = await session.exec(
            select(Flow).where(
                Flow.name == flow.name,
                Flow.user_id == user_id
            )
        ).first()

        if existing:
            # Add number suffix
            flow.name = f"{flow.name} (1)"

        # Create database record
        db_flow = Flow(
            name=flow.name,
            data=flow.data or {},
            user_id=user_id,
            created_at=datetime.now()
        )

        # Save to database
        session.add(db_flow)
        await session.commit()
        await session.refresh(db_flow)  # Get DB-generated fields

        return db_flow
```

#### Step 6: Database Operation

```sql
-- SQLAlchemy generates this SQL
INSERT INTO flow (id, name, data, user_id, created_at)
VALUES (
  '550e8400-e29b-41d4-a716-446655440000',
  'My New Flow',
  '{}',
  'user-uuid-here',
  '2025-01-15 10:30:00'
)
RETURNING *;
```

#### Step 7: Response Journey Back

```python
# db_flow is returned from service →
# FastAPI serializes to JSON using FlowRead schema →
# Response sent to frontend
```

**HTTP response**:
```http
HTTP/1.1 201 Created
Content-Type: application/json

{
  "id": "550e8400-e29b-41d4-a716-446655440000",
  "name": "My New Flow",
  "data": {},
  "user_id": "user-uuid",
  "created_at": "2025-01-15T10:30:00Z"
}
```

#### Step 8: Frontend Receives Response

```typescript
// TanStack Query receives response
onSuccess: (newFlow) => {
  // Update cache
  queryClient.setQueryData(["flows"], (old) => [...old, newFlow]);

  // Show success message
  toast.success("Flow created!");

  // Navigate to editor
  navigate(`/flow/${newFlow.id}`);
}
```

#### Step 9: UI Update

React re-renders with the new flow in the list!

### Sequence Diagram

```
User         Frontend        API Client      Backend      Database
 |              |                |              |             |
 |-- Click ---->|                |              |             |
 |              |--- Mutation -->|              |             |
 |              |                |--- POST ---->|             |
 |              |                |              |-- INSERT -->|
 |              |                |              |<-- Row -----|
 |              |                |<-- JSON -----|             |
 |              |<-- Response ---|              |             |
 |<-- Toast ----|                |              |             |
 |<-- Navigate -|                |              |             |
```

## Real-Time Communication: WebSockets

For features like flow execution, Langflow uses WebSockets for real-time updates.

### Frontend WebSocket Client

```typescript
function FlowExecution({ flowId }) {
  const [progress, setProgress] = useState(0);
  const [result, setResult] = useState(null);

  useEffect(() => {
    // Create WebSocket connection
    const ws = new WebSocket(`ws://localhost:7860/api/v1/chat/${flowId}`);

    ws.onmessage = (event) => {
      const data = JSON.parse(event.data);

      if (data.type === "progress") {
        setProgress(data.value);
      } else if (data.type === "result") {
        setResult(data.value);
      }
    };

    ws.onerror = (error) => {
      console.error("WebSocket error:", error);
    };

    ws.onclose = () => {
      console.log("WebSocket closed");
    };

    // Cleanup on unmount
    return () => ws.close();
  }, [flowId]);

  return (
    <div>
      <ProgressBar value={progress} />
      {result && <Result data={result} />}
    </div>
  );
}
```

### Backend WebSocket Handler

```python
from fastapi import WebSocket

@router.websocket("/chat/{flow_id}")
async def websocket_chat(
    websocket: WebSocket,
    flow_id: UUID,
    session: AsyncSession = Depends()
):
    # Accept connection
    await websocket.accept()

    try:
        # Get flow from database
        flow = await session.get(Flow, flow_id)

        # Execute flow with progress updates
        async for update in execute_flow(flow):
            if update["type"] == "progress":
                await websocket.send_json({
                    "type": "progress",
                    "value": update["value"]
                })
            elif update["type"] == "result":
                await websocket.send_json({
                    "type": "result",
                    "value": update["data"]
                })

    except Exception as e:
        await websocket.send_json({
            "type": "error",
            "message": str(e)
        })
    finally:
        await websocket.close()
```

### When to Use WebSockets vs HTTP

| Use HTTP (REST) | Use WebSocket |
|----------------|---------------|
| One-time data fetch | Real-time updates |
| CRUD operations | Chat applications |
| Form submissions | Live notifications |
| File downloads | Streaming data |
| Authentication | Collaborative editing |

## File Uploads and Downloads

### Frontend: File Upload

```typescript
function FileUpload() {
  const [file, setFile] = useState<File | null>(null);

  const handleUpload = async () => {
    if (!file) return;

    // Create FormData (not JSON!)
    const formData = new FormData();
    formData.append("file", file);
    formData.append("metadata", JSON.stringify({ name: file.name }));

    try {
      const response = await api.post("/api/v1/files/upload", formData, {
        headers: {
          "Content-Type": "multipart/form-data"
        },
        onUploadProgress: (progressEvent) => {
          const percentCompleted = Math.round(
            (progressEvent.loaded * 100) / progressEvent.total
          );
          setProgress(percentCompleted);
        }
      });

      toast.success("File uploaded!");
    } catch (error) {
      toast.error("Upload failed");
    }
  };

  return (
    <div>
      <input
        type="file"
        onChange={(e) => setFile(e.target.files?.[0] || null)}
      />
      <button onClick={handleUpload}>Upload</button>
    </div>
  );
}
```

### Backend: File Upload Handler

File: [src/backend/base/langflow/api/v1/files.py](../../src/backend/base/langflow/api/v1/files.py)

```python
from fastapi import UploadFile, File

@router.post("/upload")
async def upload_file(
    file: UploadFile = File(...),
    user: User = Depends(get_current_user)
):
    # Read file content
    content = await file.read()

    # Save to storage (local file system, S3, etc.)
    file_path = await storage_service.save_file(
        file_name=file.filename,
        content=content,
        user_id=user.id
    )

    # Create database record
    db_file = FileModel(
        name=file.filename,
        path=file_path,
        size=len(content),
        user_id=user.id
    )
    session.add(db_file)
    await session.commit()

    return {"id": db_file.id, "name": db_file.name}
```

### Frontend: File Download

```typescript
function FileDownload({ fileId }) {
  const handleDownload = async () => {
    try {
      // Request file as blob
      const response = await api.get(`/api/v1/files/${fileId}/download`, {
        responseType: "blob"  // Important!
      });

      // Create download link
      const url = window.URL.createObjectURL(new Blob([response.data]));
      const link = document.createElement("a");
      link.href = url;
      link.setAttribute("download", "filename.pdf");
      document.body.appendChild(link);
      link.click();
      link.remove();
    } catch (error) {
      toast.error("Download failed");
    }
  };

  return <button onClick={handleDownload}>Download</button>;
}
```

### Backend: File Download Handler

```python
from fastapi.responses import FileResponse

@router.get("/{file_id}/download")
async def download_file(
    file_id: UUID,
    session: AsyncSession = Depends()
):
    # Get file record
    file = await session.get(FileModel, file_id)
    if not file:
        raise HTTPException(status_code=404)

    # Return file
    return FileResponse(
        path=file.path,
        filename=file.name,
        media_type="application/octet-stream"
    )
```

## Error Handling Across Boundaries

### Frontend Error Handling Strategy

```typescript
// Global error handler in API client
api.interceptors.response.use(
  (response) => response,
  (error) => {
    const status = error.response?.status;
    const message = error.response?.data?.detail || "An error occurred";

    switch (status) {
      case 400:
        toast.error(`Validation error: ${message}`);
        break;
      case 401:
        // Unauthorized - redirect to login
        toast.error("Session expired. Please login again.");
        window.location.href = "/login";
        break;
      case 403:
        toast.error("You don't have permission to do that");
        break;
      case 404:
        toast.error("Resource not found");
        break;
      case 500:
        toast.error("Server error. Please try again later.");
        break;
      default:
        toast.error(message);
    }

    return Promise.reject(error);
  }
);
```

### Backend Error Responses

```python
from fastapi import HTTPException, status

# Validation error (400)
if not flow.name:
    raise HTTPException(
        status_code=status.HTTP_400_BAD_REQUEST,
        detail="Flow name is required"
    )

# Unauthorized (401)
if not token:
    raise HTTPException(
        status_code=status.HTTP_401_UNAUTHORIZED,
        detail="Not authenticated",
        headers={"WWW-Authenticate": "Bearer"}
    )

# Forbidden (403)
if flow.user_id != current_user.id:
    raise HTTPException(
        status_code=status.HTTP_403_FORBIDDEN,
        detail="You don't own this flow"
    )

# Not found (404)
if not flow:
    raise HTTPException(
        status_code=status.HTTP_404_NOT_FOUND,
        detail="Flow not found"
    )

# Custom application error
class FlowNameConflictError(Exception):
    pass

@router.post("/flows")
async def create_flow(...):
    try:
        flow = await service.create_flow(...)
    except FlowNameConflictError:
        raise HTTPException(
            status_code=status.HTTP_409_CONFLICT,
            detail="Flow name already exists"
        )
```

## Caching Strategy

### Frontend Caching with TanStack Query

```typescript
// Cache configuration
const queryClient = new QueryClient({
  defaultOptions: {
    queries: {
      staleTime: 5 * 60 * 1000,      // 5 minutes
      cacheTime: 10 * 60 * 1000,     // 10 minutes
      refetchOnWindowFocus: true,     // Refetch on tab focus
      refetchOnReconnect: true,       // Refetch on network reconnect
      retry: 3,                       // Retry failed requests
    },
  },
});

// Per-query configuration
const { data: flows } = useQuery({
  queryKey: ["flows", userId],
  queryFn: () => getFlows(userId),
  staleTime: 1 * 60 * 1000,          // This data stales quickly
  refetchInterval: 30 * 1000,         // Poll every 30 seconds
});
```

### Backend Caching

```python
from functools import lru_cache
from fastapi_cache import FastAPICache
from fastapi_cache.decorator import cache

# In-memory cache for expensive computations
@lru_cache(maxsize=100)
def get_component_schema(component_name: str) -> dict:
    # Expensive operation
    return load_component_schema(component_name)

# Redis cache for API responses
@router.get("/flows")
@cache(expire=60)  # Cache for 60 seconds
async def get_flows():
    # This result is cached in Redis
    return await session.exec(select(Flow)).all()
```

### Cache Invalidation

```typescript
// After mutation, invalidate related queries
const { mutate } = useMutation({
  mutationFn: createFlow,
  onSuccess: () => {
    // Invalidate all flow queries
    queryClient.invalidateQueries({ queryKey: ["flows"] });

    // Or update cache directly (optimistic update)
    queryClient.setQueryData(["flows"], (old: Flow[]) => {
      return [...old, newFlow];
    });
  }
});
```

## Authentication Flow End-to-End

### Complete Auth Flow

```
1. User submits login form
   ↓
2. Frontend sends POST /api/v1/login
   ↓
3. Backend verifies credentials
   ↓
4. Backend creates JWT token
   ↓
5. Frontend stores token in localStorage
   ↓
6. Frontend adds token to all requests (Authorization header)
   ↓
7. Backend validates token on each request
   ↓
8. Backend returns user data or 401 if invalid
```

### Frontend Auth Flow

File: [src/frontend/src/stores/authStore.ts](../../src/frontend/src/stores/authStore.ts)

```typescript
// Auth store
export const useAuthStore = create<AuthStore>((set) => ({
  isAuthenticated: false,
  user: null,
  accessToken: null,

  login: async (email: string, password: string) => {
    const response = await api.post("/api/v1/login", {
      email,
      password
    });

    const { access_token, user } = response.data;

    // Store token
    localStorage.setItem("access_token", access_token);

    // Update store
    set({
      isAuthenticated: true,
      user,
      accessToken: access_token
    });
  },

  logout: () => {
    localStorage.removeItem("access_token");
    set({
      isAuthenticated: false,
      user: null,
      accessToken: null
    });
  },

  checkAuth: async () => {
    const token = localStorage.getItem("access_token");
    if (!token) return;

    try {
      // Verify token by fetching user profile
      const response = await api.get("/api/v1/users/me");
      set({
        isAuthenticated: true,
        user: response.data,
        accessToken: token
      });
    } catch (error) {
      // Token invalid - logout
      localStorage.removeItem("access_token");
      set({
        isAuthenticated: false,
        user: null,
        accessToken: null
      });
    }
  }
}));
```

### Backend Auth Flow

File: [src/backend/base/langflow/api/v1/login.py](../../src/backend/base/langflow/api/v1/login.py)

```python
from datetime import datetime, timedelta
import jwt
from passlib.hash import bcrypt

SECRET_KEY = "your-secret-key"
ALGORITHM = "HS256"
ACCESS_TOKEN_EXPIRE_MINUTES = 30

def create_access_token(data: dict) -> str:
    to_encode = data.copy()
    expire = datetime.utcnow() + timedelta(minutes=ACCESS_TOKEN_EXPIRE_MINUTES)
    to_encode.update({"exp": expire})
    encoded_jwt = jwt.encode(to_encode, SECRET_KEY, algorithm=ALGORITHM)
    return encoded_jwt

def verify_password(plain_password: str, hashed_password: str) -> bool:
    return bcrypt.verify(plain_password, hashed_password)

@router.post("/login")
async def login(
    email: str,
    password: str,
    session: AsyncSession = Depends()
):
    # Find user
    user = await session.exec(
        select(User).where(User.email == email)
    ).first()

    if not user or not verify_password(password, user.hashed_password):
        raise HTTPException(
            status_code=401,
            detail="Incorrect email or password"
        )

    # Create token
    access_token = create_access_token({"sub": str(user.id)})

    return {
        "access_token": access_token,
        "token_type": "bearer",
        "user": user
    }

# Dependency to get current user
async def get_current_user(
    token: str = Depends(oauth2_scheme),
    session: AsyncSession = Depends()
) -> User:
    try:
        payload = jwt.decode(token, SECRET_KEY, algorithms=[ALGORITHM])
        user_id = payload.get("sub")
        user = await session.get(User, UUID(user_id))
        if not user:
            raise HTTPException(status_code=401)
        return user
    except jwt.ExpiredSignatureError:
        raise HTTPException(status_code=401, detail="Token expired")
    except jwt.InvalidTokenError:
        raise HTTPException(status_code=401, detail="Invalid token")
```

## Optimistic Updates

Show immediate feedback to users before the server responds:

```typescript
const { mutate: deleteFlow } = useMutation({
  mutationFn: (flowId: string) => api.delete(`/flows/${flowId}`),

  // Optimistic update
  onMutate: async (flowId) => {
    // Cancel outgoing refetches
    await queryClient.cancelQueries({ queryKey: ["flows"] });

    // Snapshot current value
    const previousFlows = queryClient.getQueryData(["flows"]);

    // Optimistically remove from UI
    queryClient.setQueryData(["flows"], (old: Flow[]) =>
      old.filter((f) => f.id !== flowId)
    );

    // Return snapshot for rollback
    return { previousFlows };
  },

  // Rollback on error
  onError: (err, flowId, context) => {
    queryClient.setQueryData(["flows"], context.previousFlows);
    toast.error("Failed to delete flow");
  },

  // Refetch on success
  onSettled: () => {
    queryClient.invalidateQueries({ queryKey: ["flows"] });
  },
});
```

## Key Takeaways

1. **Request-response is asynchronous** - Always handle loading and error states
2. **Authentication is added via interceptors** - Don't manually add tokens to every request
3. **Use WebSockets for real-time** - HTTP for request/response, WebSocket for streaming
4. **Cache aggressively** - Reduce server load and improve UX
5. **Handle errors globally** - Use interceptors for common error scenarios
6. **Optimistic updates improve UX** - Update UI immediately, rollback on error
7. **Type safety across boundaries** - TypeScript frontend + Python backend = fewer bugs

## Exercises

1. **Trace auth flow**: Open the dev tools Network tab, login, and watch the token being sent with each request.

2. **Implement optimistic update**: Pick a mutation and add optimistic update logic.

3. **Add error handling**: Find an API call without error handling and add proper error messages.

4. **Explore caching**: Use React Query DevTools to see cached queries and their states.

5. **WebSocket debugging**: Connect to a WebSocket endpoint and log all messages.

## Next Steps

Ready to think like a full-stack architect?

👉 **[05-THINKING-IN-SYSTEMS.md](./05-THINKING-IN-SYSTEMS.md)** - Learn to design scalable applications

---

## Additional Resources

- [TanStack Query: Optimistic Updates](https://tanstack.com/query/latest/docs/react/guides/optimistic-updates)
- [FastAPI WebSockets](https://fastapi.tiangolo.com/advanced/websockets/)
- [JWT Authentication Best Practices](https://auth0.com/blog/a-look-at-the-latest-draft-for-jwt-bcp/)
- [Caching Strategies](https://web.dev/cache-api-quick-guide/)
