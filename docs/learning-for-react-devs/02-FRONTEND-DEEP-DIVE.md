# Frontend Deep Dive: Advanced React Patterns in Langflow

## Introduction

You already know React, but Langflow's frontend showcases **production-grade patterns** that go beyond basic tutorials. This guide will teach you:

- Advanced state management with **Zustand**
- Server state management with **TanStack Query**
- Type-safe API layer design
- Complex routing patterns
- Performance optimization techniques
- Real-world component architecture

Let's explore how professional React applications are built!

## Technology Stack

### Core Technologies

- **React 18.3** - Latest React with concurrent features
- **TypeScript** - Type safety throughout
- **Vite** - Lightning-fast build tool (next-gen Create React App)
- **React Router v6** - Declarative routing
- **TailwindCSS** - Utility-first CSS
- **Radix UI** - Accessible component primitives

### State Management

- **Zustand** - Lightweight, flexible state management
- **TanStack Query** - Server state and caching
- **React Hook Form** - Performant form handling

### UI Libraries

- **React Flow** - Node-based UI for the canvas
- **Shadcn/ui** - Beautiful, accessible components
- **Lucide React** - Icon library
- **Framer Motion** - Animations

## Project Structure Deep Dive

```
src/frontend/src/
├── App.tsx                    # Root component
├── index.tsx                  # Entry point
├── routes.tsx                 # Route configuration
│
├── pages/                     # Route-level components
│   ├── FlowPage/              # Main flow editor (complex!)
│   │   ├── index.tsx          # Page component
│   │   ├── components/        # Page-specific components
│   │   └── hooks/             # Page-specific hooks
│   │
│   ├── MainPage/              # Dashboard
│   │   ├── pages/             # Sub-pages
│   │   │   ├── homePage/      # Flows list
│   │   │   ├── filesPage/     # File management
│   │   │   └── knowledgePage/ # Knowledge bases
│   │   └── components/        # Dashboard components
│   │
│   ├── SettingsPage/          # Settings
│   ├── LoginPage/             # Authentication
│   └── ...
│
├── components/                # Reusable components
│   ├── common/                # Generic UI components
│   ├── tables/                # Data table components
│   ├── authorization/         # Auth-related components
│   └── ...
│
├── stores/                    # Zustand stores (global state)
│   ├── flowStore.ts           # Flow editor state
│   ├── authStore.ts           # Authentication
│   ├── flowsManagerStore.ts   # Flows management
│   └── ...
│
├── controllers/               # API layer
│   ├── API/
│   │   ├── api.tsx            # Axios instance & interceptors
│   │   ├── queries/           # TanStack Query hooks
│   │   │   ├── flows/         # Flow-related queries
│   │   │   ├── auth/          # Auth queries
│   │   │   └── ...
│   │   └── services/          # API service functions
│   │
├── types/                     # TypeScript definitions
│   ├── api/                   # API response types
│   ├── flow/                  # Flow-related types
│   └── ...
│
├── hooks/                     # Custom hooks
│   ├── useFlows.ts
│   └── ...
│
└── utils/                     # Helper functions
    ├── reactflowUtils.ts      # React Flow utilities
    └── ...
```

## State Management: Zustand vs TanStack Query

### Understanding the Difference

In React, you might be tempted to put everything in state. But in production apps, we split state into two categories:

#### 1. Client State (Zustand)

**What**: UI state that exists only in the browser
**Examples**: Modal open/closed, selected tab, form inputs, canvas zoom level

**Why Zustand over Context/Redux**:
- Less boilerplate than Redux
- Better performance than Context (no unnecessary re-renders)
- Simple API, easy to learn
- Works great with TypeScript

#### 2. Server State (TanStack Query)

**What**: Data from the server that needs caching and synchronization
**Examples**: User's flows, user profile, settings

**Why not just useState + useEffect**:
- Automatic caching (no redundant API calls)
- Background refetching (data stays fresh)
- Loading and error states built-in
- Optimistic updates
- Request deduplication

### Zustand Example: Flow Editor State

File: [src/frontend/src/stores/flowStore.ts](../../src/frontend/src/stores/flowStore.ts)

```typescript
import { create } from "zustand";
import { Node, Edge } from "@xyflow/react";

// Define store type
interface FlowStoreType {
  // State
  nodes: Node[];
  edges: Edge[];
  isBuilding: boolean;

  // Actions
  setNodes: (nodes: Node[]) => void;
  setEdges: (edges: Edge[]) => void;
  addNode: (node: Node) => void;
  deleteNode: (nodeId: string) => void;
}

// Create store
const useFlowStore = create<FlowStoreType>((set, get) => ({
  // Initial state
  nodes: [],
  edges: [],
  isBuilding: false,

  // Actions
  setNodes: (nodes) => set({ nodes }),
  setEdges: (edges) => set({ edges }),

  addNode: (node) => set((state) => ({
    nodes: [...state.nodes, node]
  })),

  deleteNode: (nodeId) => set((state) => ({
    nodes: state.nodes.filter(n => n.id !== nodeId),
    edges: state.edges.filter(e =>
      e.source !== nodeId && e.target !== nodeId
    )
  })),
}));

export default useFlowStore;
```

**Usage in components**:

```typescript
function FlowCanvas() {
  // Subscribe to specific state slices (performance optimization!)
  const nodes = useFlowStore((state) => state.nodes);
  const setNodes = useFlowStore((state) => state.setNodes);

  // Component only re-renders when nodes change, not when edges change
  return <ReactFlow nodes={nodes} onNodesChange={setNodes} />;
}
```

**React Parallel**:
```typescript
// Old way: Context (re-renders everything)
const { nodes, edges, ... } = useContext(FlowContext);

// New way: Zustand (subscribe to specific slices)
const nodes = useFlowStore(state => state.nodes);
```

### TanStack Query Example: Fetching Flows

File: [src/frontend/src/controllers/API/queries/flows/use-get-flows.ts](../../src/frontend/src/controllers/API/queries/flows/)

```typescript
import { useQuery } from "@tanstack/react-query";
import { api } from "../../api";

// API service function
export const getFlows = async () => {
  const response = await api.get("/api/v1/flows");
  return response.data;
};

// React Query hook
export const useGetFlows = () => {
  return useQuery({
    queryKey: ["flows"],              // Cache key
    queryFn: getFlows,                // Fetch function
    staleTime: 5 * 60 * 1000,         // Cache for 5 minutes
    refetchOnWindowFocus: true,       // Refetch on tab focus
  });
};
```

**Usage in components**:

```typescript
function FlowsList() {
  const { data: flows, isLoading, error, refetch } = useGetFlows();

  if (isLoading) return <Spinner />;
  if (error) return <ErrorMessage error={error} />;

  return (
    <div>
      <button onClick={() => refetch()}>Refresh</button>
      {flows.map(flow => (
        <FlowCard key={flow.id} flow={flow} />
      ))}
    </div>
  );
}
```

**What TanStack Query does automatically**:
1. Caches the response under the key `["flows"]`
2. Shows `isLoading=true` during fetch
3. Returns cached data instantly on subsequent renders
4. Refetches in background when data is stale
5. Handles errors gracefully
6. Deduplicates simultaneous requests

## API Layer Architecture

### The API Client

File: [src/frontend/src/controllers/API/api.tsx](../../src/frontend/src/controllers/API/api.tsx)

```typescript
import axios, { AxiosInstance } from "axios";

// Create axios instance with base configuration
const api: AxiosInstance = axios.create({
  baseURL: "http://localhost:7860",
  headers: {
    "Content-Type": "application/json",
  },
});

// Request interceptor (add auth token)
api.interceptors.request.use((config) => {
  const token = localStorage.getItem("access_token");
  if (token) {
    config.headers.Authorization = `Bearer ${token}`;
  }
  return config;
});

// Response interceptor (handle errors globally)
api.interceptors.response.use(
  (response) => response,
  async (error) => {
    if (error.response?.status === 401) {
      // Token expired - try to refresh
      await refreshAccessToken();
      // Retry original request
      return api.request(error.config);
    }
    return Promise.reject(error);
  }
);

export { api };
```

**React Parallel**: Think of interceptors like middleware in Redux:
- Request interceptor → Add common headers before every request
- Response interceptor → Handle errors in one place

### Service Layer Pattern

Instead of calling `axios` directly in components, create service functions:

```typescript
// ❌ Bad: API calls in components
function FlowCard({ flowId }) {
  const [flow, setFlow] = useState(null);

  useEffect(() => {
    axios.get(`/api/v1/flows/${flowId}`)
      .then(res => setFlow(res.data));
  }, [flowId]);

  return <div>{flow?.name}</div>;
}

// ✅ Good: Service layer + TanStack Query
// File: src/controllers/API/queries/flows/use-get-flow.ts
export const getFlow = async (flowId: string) => {
  const response = await api.get(`/api/v1/flows/${flowId}`);
  return response.data;
};

export const useGetFlow = (flowId: string) => {
  return useQuery({
    queryKey: ["flow", flowId],
    queryFn: () => getFlow(flowId),
    enabled: !!flowId,  // Only fetch if flowId exists
  });
};

// Component
function FlowCard({ flowId }) {
  const { data: flow } = useGetFlow(flowId);
  return <div>{flow?.name}</div>;
}
```

### Mutations: Creating/Updating Data

```typescript
import { useMutation, useQueryClient } from "@tanstack/react-query";

// API service
export const createFlow = async (data: FlowCreate) => {
  const response = await api.post("/api/v1/flows", data);
  return response.data;
};

// Mutation hook
export const useCreateFlow = () => {
  const queryClient = useQueryClient();

  return useMutation({
    mutationFn: createFlow,
    onSuccess: (newFlow) => {
      // Invalidate flows cache to refetch
      queryClient.invalidateQueries({ queryKey: ["flows"] });

      // Or optimistically update cache
      queryClient.setQueryData(["flows"], (old: Flow[]) => [
        ...old,
        newFlow
      ]);
    },
  });
};

// Usage
function CreateFlowButton() {
  const { mutate, isPending } = useCreateFlow();

  const handleCreate = () => {
    mutate(
      { name: "New Flow" },
      {
        onSuccess: () => toast.success("Flow created!"),
        onError: (error) => toast.error(error.message),
      }
    );
  };

  return (
    <button onClick={handleCreate} disabled={isPending}>
      {isPending ? "Creating..." : "Create Flow"}
    </button>
  );
}
```

## Routing Patterns

File: [src/frontend/src/routes.tsx](../../src/frontend/src/routes.tsx)

### Nested Routes

```typescript
import { createBrowserRouter, Route, Outlet } from "react-router-dom";

const router = createBrowserRouter([
  {
    path: "/",
    element: <AppWrapper />,           // Layout component
    children: [
      {
        path: "",
        element: <ProtectedRoute />,   // Auth guard
        children: [
          {
            path: "flows",
            element: <FlowsPage />,
          },
          {
            path: "flow/:id",
            element: <FlowPage />,     // /flow/abc-123
          },
          {
            path: "settings",
            element: <SettingsPage />,
            children: [
              { path: "general", element: <GeneralSettings /> },
              { path: "api-keys", element: <ApiKeysSettings /> },
            ],
          },
        ],
      },
      {
        path: "login",
        element: <LoginPage />,
      },
    ],
  },
]);
```

**React Parallel**: Nested routes create a component hierarchy:
```
<AppWrapper>
  <ProtectedRoute>
    <SettingsPage>
      <GeneralSettings />
    </SettingsPage>
  </ProtectedRoute>
</AppWrapper>
```

### Route Guards

```typescript
// File: src/components/authorization/authGuard.tsx
function ProtectedRoute({ children }) {
  const isAuthenticated = useAuthStore((state) => state.isAuthenticated);

  if (!isAuthenticated) {
    return <Navigate to="/login" replace />;
  }

  return children;
}
```

**Usage in routes**:
```typescript
<Route
  path="dashboard"
  element={
    <ProtectedRoute>
      <Dashboard />
    </ProtectedRoute>
  }
/>
```

### Dynamic Route Parameters

```typescript
function FlowPage() {
  const { id } = useParams();  // Get :id from URL
  const { data: flow } = useGetFlow(id);

  return <div>Editing flow: {flow?.name}</div>;
}
```

## Component Patterns

### Page vs Component

**Page** (route-level component):
- File: `src/pages/FlowPage/index.tsx`
- Connected to router
- Fetches data
- Manages page-level state
- Can be large and complex

**Component** (reusable):
- File: `src/components/common/Button.tsx`
- Receives props
- Presentational (mostly)
- Small and focused
- Reusable across pages

### Compound Components

Example: Settings Page with Tabs

```typescript
// Parent component manages active tab
function SettingsPage() {
  const [activeTab, setActiveTab] = useState("general");

  return (
    <div>
      <Tabs value={activeTab} onValueChange={setActiveTab}>
        <TabsList>
          <TabsTrigger value="general">General</TabsTrigger>
          <TabsTrigger value="api-keys">API Keys</TabsTrigger>
        </TabsList>

        <TabsContent value="general">
          <GeneralSettings />
        </TabsContent>

        <TabsContent value="api-keys">
          <ApiKeysSettings />
        </TabsContent>
      </Tabs>
    </div>
  );
}
```

### Render Props Pattern

Example: Data fetching component

```typescript
function FlowLoader({ flowId, children }) {
  const { data: flow, isLoading } = useGetFlow(flowId);

  if (isLoading) return <Spinner />;

  // Pass flow to children via render prop
  return children(flow);
}

// Usage
<FlowLoader flowId="123">
  {(flow) => <FlowDetails flow={flow} />}
</FlowLoader>
```

## TypeScript Patterns

### Strict Typing

```typescript
// Define API response types
interface Flow {
  id: string;
  name: string;
  data: object;
  created_at: string;
  user_id: string;
}

interface FlowCreate {
  name: string;
  data?: object;
}

// Type function parameters and returns
const createFlow = async (data: FlowCreate): Promise<Flow> => {
  const response = await api.post<Flow>("/api/v1/flows", data);
  return response.data;
};

// Type component props
interface FlowCardProps {
  flow: Flow;
  onEdit: (flow: Flow) => void;
  onDelete: (flowId: string) => void;
}

const FlowCard: React.FC<FlowCardProps> = ({ flow, onEdit, onDelete }) => {
  return (
    <div>
      <h3>{flow.name}</h3>
      <button onClick={() => onEdit(flow)}>Edit</button>
      <button onClick={() => onDelete(flow.id)}>Delete</button>
    </div>
  );
};
```

### Discriminated Unions

```typescript
type NodeData =
  | { type: "text"; content: string }
  | { type: "image"; src: string; alt: string }
  | { type: "code"; language: string; code: string };

function renderNode(data: NodeData) {
  switch (data.type) {
    case "text":
      return <p>{data.content}</p>;  // TypeScript knows data has 'content'
    case "image":
      return <img src={data.src} alt={data.alt} />;  // knows about src, alt
    case "code":
      return <CodeBlock language={data.language} code={data.code} />;
  }
}
```

## Performance Optimization

### 1. Selector Functions in Zustand

```typescript
// ❌ Bad: Component re-renders on any store change
const state = useFlowStore();

// ✅ Good: Only re-renders when nodes change
const nodes = useFlowStore((state) => state.nodes);
```

### 2. React.memo for Expensive Components

```typescript
import { memo } from "react";

const ExpensiveComponent = memo(({ data }) => {
  // Heavy rendering logic
  return <div>{/* ... */}</div>;
});

// Only re-renders when data changes (shallow comparison)
```

### 3. useMemo and useCallback

```typescript
function FlowPage() {
  const nodes = useFlowStore((state) => state.nodes);

  // Memoize expensive calculation
  const nodeCount = useMemo(() => {
    return nodes.reduce((acc, node) => {
      // Complex calculation
      return acc + node.data.size;
    }, 0);
  }, [nodes]);

  // Memoize callback to prevent child re-renders
  const handleNodeClick = useCallback((nodeId: string) => {
    console.log("Clicked node:", nodeId);
  }, []);

  return <Canvas nodes={nodes} onNodeClick={handleNodeClick} />;
}
```

### 4. Code Splitting with React.lazy

```typescript
import { lazy, Suspense } from "react";

// Lazy load heavy components
const AdminPage = lazy(() => import("./pages/AdminPage"));

function App() {
  return (
    <Suspense fallback={<Loading />}>
      <AdminPage />
    </Suspense>
  );
}
```

This reduces initial bundle size!

## Form Handling

Langflow uses React Hook Form for performant form handling:

```typescript
import { useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import * as z from "zod";

// Define schema with Zod
const flowSchema = z.object({
  name: z.string().min(1, "Name is required").max(100),
  description: z.string().optional(),
});

type FlowFormData = z.infer<typeof flowSchema>;

function CreateFlowForm() {
  const { register, handleSubmit, formState: { errors } } = useForm<FlowFormData>({
    resolver: zodResolver(flowSchema),
  });

  const { mutate } = useCreateFlow();

  const onSubmit = (data: FlowFormData) => {
    mutate(data);
  };

  return (
    <form onSubmit={handleSubmit(onSubmit)}>
      <input {...register("name")} />
      {errors.name && <span>{errors.name.message}</span>}

      <textarea {...register("description")} />

      <button type="submit">Create</button>
    </form>
  );
}
```

**Why React Hook Form?**:
- Uncontrolled inputs (better performance)
- Built-in validation
- Works great with Zod/Yup
- Less boilerplate than Formik

## Error Boundaries

Catch React errors gracefully:

```typescript
import { ErrorBoundary } from "react-error-boundary";

function ErrorFallback({ error, resetErrorBoundary }) {
  return (
    <div>
      <h2>Something went wrong</h2>
      <pre>{error.message}</pre>
      <button onClick={resetErrorBoundary}>Try again</button>
    </div>
  );
}

function App() {
  return (
    <ErrorBoundary FallbackComponent={ErrorFallback}>
      <MyApp />
    </ErrorBoundary>
  );
}
```

## Key Takeaways

1. **Separate client state (Zustand) from server state (TanStack Query)**
2. **Create an API layer** - Don't call axios directly in components
3. **Use service functions** - Keep API logic separate from UI
4. **Type everything with TypeScript** - Catch bugs at compile time
5. **Optimize with selectors** - Subscribe to specific state slices
6. **Use route guards** - Protect authenticated routes
7. **Code split** - Lazy load heavy components
8. **Handle errors gracefully** - Use error boundaries

## Exercises

1. **Explore the flow store**: Open [flowStore.ts](../../src/frontend/src/stores/flowStore.ts) and trace how nodes are added/deleted.

2. **Find API calls**: Search for `useQuery` and `useMutation` in the codebase. See how they're used.

3. **Trace a form**: Find a form component and trace how it validates and submits data.

4. **Understand routing**: Open [routes.tsx](../../src/frontend/src/routes.tsx) and map out the route hierarchy.

5. **Performance check**: Find components using `memo`, `useMemo`, or `useCallback`. Why are they used there?

## Next Steps

Ready to learn about the backend?

👉 **[03-BACKEND-FUNDAMENTALS.md](./03-BACKEND-FUNDAMENTALS.md)** - Understand how the server works

---

## Additional Resources

- [Zustand Documentation](https://zustand-demo.pmnd.rs/)
- [TanStack Query Documentation](https://tanstack.com/query/latest)
- [React Router v6 Tutorial](https://reactrouter.com/en/main/start/tutorial)
- [React Hook Form](https://react-hook-form.com/)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
