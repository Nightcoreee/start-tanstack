# Copilot Instructions for StackShop

## Build, Test, and Lint

### Development
```bash
npm run dev         # Start dev server on port 3000
```

### Testing
```bash
npm run test        # Run test suite once
npm run test -- --watch  # Run tests in watch mode (for TDD)
npm run test -- path/to/test.spec.ts  # Run a single test file
```

### Linting & Formatting
```bash
npm run lint        # Check for linting errors
npm run format      # Check for formatting issues
npm run check       # Fix both linting and formatting (--fix)
```

### Building
```bash
npm run build       # Build for production
npm run preview     # Preview the production build locally
```

## Architecture Overview

**StackShop** is a full-stack e-commerce demo built on **TanStack Start** — a modern React meta-framework that handles both client and server rendering.

### Key Technology Stack
- **TanStack Start**: Full-stack React framework with integrated routing
- **TanStack Router**: File-based routing system (`src/routes/`)
- **React 19**: UI components
- **Tailwind CSS 4**: Styling
- **Vite**: Build tool and dev server
- **Nitro**: Server runtime for API routes and server functions
- **Vitest**: Testing framework
- **TypeScript**: Strict type checking

### Directory Structure
```
src/
  routes/          # File-based routing (TanStack Router)
    __root.tsx     # Root layout wrapping all pages
    index.tsx      # Home page (/)
    about.tsx      # About page (/about)
    products/
      index.tsx    # Products listing (/products)
      $id.tsx      # Dynamic product detail (/products/:id)
  components/      # Reusable React components
    Header.tsx     # Navigation and branding
    Footer.tsx     # Footer
    ThemeToggle.tsx # Light/dark theme switcher
  router.tsx       # Router configuration
  styles.css       # Global styles (includes Tailwind imports)
  routeTree.gen.ts # Auto-generated route types (do not edit)
```

## Key Conventions

### Routing Conventions
- **File-based routing**: Each `.tsx` file in `src/routes/` automatically becomes a route
- **Dynamic segments**: Use `$name` syntax for dynamic route parameters (e.g., `$id.tsx` creates `/products/:id`)
- **Exports**: Each route file exports `Route` using `createFileRoute()` with a `component` property
- **Layout pattern**: Root layout in `__root.tsx` wraps all pages; use `{children}` placeholder for content

### Component Patterns
- Components are functional React components without wrapper files
- Use named exports for reusable components
- Import components using path alias `#/components/ComponentName` (maps to `src/components/`)

### Styling
- **Tailwind CSS** is the primary styling solution
- **CSS Variables** for theming: `var(--header-bg)`, `var(--sea-ink)`, `var(--chip-bg)`, etc.
- **Theme system**: Light/dark mode toggle via `data-theme` attribute and localStorage
- Theme initialization happens in `__root.tsx` with inline script to prevent flash

### TypeScript Configuration
- **Strict mode** enabled: requires explicit null checks and full type coverage
- **Path aliases**: `#/*` → `src/*` and `@/*` → `src/*` (both map to `src/`)
- **No unused variables/parameters**: `noUnusedLocals` and `noUnusedParameters` enforced
- **Import extensions**: TypeScript files can import without `.ts` extension due to `allowImportingTsExtensions`

### Formatting & Linting
- **Prettier config**: No semicolons, single quotes, trailing commas on all
- **ESLint**: Uses TanStack's shared eslint-config; disabled rules include import-order (flexibility preferred)
- Run `npm run check` before committing to auto-fix formatting and linting issues

### Server Functions
- Use `createServerFn()` from `@tanstack/react-start` for server-side logic
- Server functions execute only on the server; ideal for database calls, authentication, etc.

### API Routes
- Define API handlers in route files using the `server` property:
  ```tsx
  export const Route = createFileRoute('/api/endpoint')({
    server: {
      handlers: {
        GET: () => json({ ... }),
        POST: () => json({ ... }),
      }
    }
  })
  ```

### Data Loading
- Use TanStack Router's `loader` property for pre-fetching route data
- Loaders execute before rendering and can be accessed via `Route.useLoaderData()`
- Preferred over ad-hoc `useEffect` fetching for route-level data

## Development Tools
- **TanStack Devtools**: Available in browser devtools (bottom-right panel) for Router and React inspection
- **React Router Devtools Panel**: Shows current route state and matches
- Both tools are automatically included in root layout

## Advanced Patterns

### TanStack Router - Detailed Patterns

#### File-Based Routing
Every `.tsx` file in `src/routes/` becomes a route. Routes export a `Route` object using `createFileRoute()`:

```tsx
// Basic route
export const Route = createFileRoute('/')({
  component: HomePage,
})

// Dynamic route with parameters
export const Route = createFileRoute('/products/$id')({
  component: ProductDetail,
})

function ProductDetail() {
  const { id } = Route.useParams()  // Type-safe parameter access
  return <div>Product ID: {id}</div>
}
```

#### Route Configuration
- Located in `src/router.tsx`
- Uses `scrollRestoration: true` to restore scroll position when navigating back
- `defaultPreload: 'intent'` preloads routes on link hover for better UX

#### Type-Safe Navigation
Always use the `Link` component from `@tanstack/react-router`:
```tsx
import { Link } from '@tanstack/react-router'

<Link to="/products/$id" params={{ id: '123' }}>
  View Product
</Link>

<Link to="/" activeProps={{ className: 'is-active' }}>
  Home
</Link>
```

#### Loaders (Not Currently Used - Pattern Available)
For pre-fetching data before rendering, use the `loader` property:
```tsx
export const Route = createFileRoute('/products')({
  loader: async () => {
    const response = await fetch('/api/products')
    return response.json()
  },
  component: ProductList,
})

function ProductList() {
  const products = Route.useLoaderData()
  return <ul>{products.map(p => <li key={p.id}>{p.name}</li>)}</ul>
}
```

#### Root Layout
The `__root.tsx` route file serves as the global shell component that wraps all pages:
```tsx
export const Route = createRootRoute({
  head: () => ({ meta: [...], links: [...] }),
  shellComponent: RootDocument,
})

function RootDocument({ children }) {
  return (
    <html>
      <body>
        <Header />
        {children}  {/* Page content renders here */}
        <Footer />
        <Scripts />
      </body>
    </html>
  )
}
```

### Server Functions (Infrastructure Ready)

Server functions allow you to write backend code that integrates seamlessly with React components. The infrastructure is set up but no server functions are currently implemented.

#### Pattern (Not Currently Used)
```tsx
import { createServerFn } from '@tanstack/react-start'

// Define a server function
const getProductData = createServerFn({
  method: 'GET',
}).handler(async () => {
  // This runs ONLY on the server
  const data = await fetchFromDatabase()
  return data
})

// Use in a component
function ProductPage() {
  const [data, setData] = useState(null)
  
  useEffect(() => {
    getProductData().then(setData)
  }, [])
  
  return <div>{data?.name}</div>
}
```

#### When to Use Server Functions
- Database queries
- Authentication checks
- Sensitive operations (API keys, etc.)
- Server-side computations
- Accessing environment variables

#### Implementation Notes
- Use `@tanstack/react-start` v1.132.0 (already installed)
- Server functions are type-safe across client-server boundary
- Errors on server propagate to client with appropriate handling

### State Management

Currently uses **React's built-in hooks**. No global state library is installed.

#### useState for Local State
```tsx
// Example from ThemeToggle.tsx
export default function ThemeToggle() {
  const [mode, setMode] = useState<'light' | 'dark' | 'auto'>('auto')
  
  function toggleMode() {
    setMode(prev => {
      const next = prev === 'light' ? 'dark' : prev === 'dark' ? 'auto' : 'light'
      window.localStorage.setItem('theme', next)  // Persist preference
      return next
    })
  }
  
  return <button onClick={toggleMode}>{mode}</button>
}
```

#### useEffect for Side Effects
```tsx
// Listen to system theme preference changes
useEffect(() => {
  const media = window.matchMedia('(prefers-color-scheme: dark)')
  const onChange = () => applyThemeMode('auto')
  
  media.addEventListener('change', onChange)
  return () => media.removeEventListener('change', onChange)
}, [])
```

#### Adding Global State
If you need shared state across components, consider:
1. **TanStack Query** (for server state): `npm install @tanstack/react-query`
2. **Context API** (for simple global state): Use `useContext` + `createContext`
3. **Zustand or Jotai** (for lightweight client state)

### Data Fetching

Currently **no data fetching infrastructure** is in place. You have three options:

#### Option 1: TanStack Router Loaders (Recommended for Route Data)
Pre-fetch data before rendering a route:
```tsx
export const Route = createFileRoute('/users')({
  loader: async () => {
    const users = await fetch('/api/users').then(r => r.json())
    return { users }
  },
  component: UserList,
})
```

#### Option 2: Server Functions (Recommended for Server Logic)
Call server functions from client components:
```tsx
const fetchUserData = createServerFn({
  method: 'GET',
}).handler(async () => {
  return await db.users.findAll()
})
```

#### Option 3: TanStack Query (If Installing)
```bash
npm install @tanstack/react-query
```

```tsx
import { useQuery } from '@tanstack/react-query'

function UserList() {
  const { data, isLoading } = useQuery({
    queryKey: ['users'],
    queryFn: () => fetch('/api/users').then(r => r.json()),
  })
  
  return <div>{data?.map(u => <div key={u.id}>{u.name}</div>)}</div>
}
```

### API Routes (Not Currently Implemented)

The infrastructure is set up via Nitro. To add API routes:

#### Pattern
```tsx
// src/routes/api/products.tsx
import { createFileRoute } from '@tanstack/react-router'
import { json } from '@tanstack/react-start'

export const Route = createFileRoute('/api/products')({
  server: {
    handlers: {
      GET: () => json({ products: [...] }),
      POST: async (event) => {
        const body = await event.request.json()
        // Process and save
        return json({ success: true })
      },
    },
  },
})
```

### Component Patterns with Tailwind

All components are built with **Tailwind CSS** utility classes. Key patterns:

#### Responsive Design
```tsx
{/* Hidden on small screens, visible on sm and up */}
<div className="hidden sm:block">Desktop content</div>

{/* Stack on mobile, row on larger screens */}
<div className="flex flex-col sm:flex-row gap-4">...</div>
```

#### CSS Variables for Theming
```tsx
// Defined in styles.css, updated by theme toggle
<button className="text-[var(--sea-ink)] bg-[var(--header-bg)] hover:bg-[var(--link-bg-hover)]">
  Styled with theme variables
</button>
```

#### Accessibility Classes
```tsx
{/* Screen reader only text */}
<span className="sr-only">Navigation</span>

{/* Focus visible states */}
<button className="focus-visible:outline-2 focus-visible:outline-offset-2">...</button>
```

### Custom Component Organization

Components are simple functional components without additional wrapper files:

```tsx
// src/components/ProductCard.tsx
export default function ProductCard({ product }: { product: Product }) {
  return (
    <div className="border rounded-lg p-4">
      <h3 className="font-semibold">{product.name}</h3>
      <p className="text-gray-600">{product.description}</p>
    </div>
  )
}
```

#### Using Components
```tsx
import ProductCard from '#/components/ProductCard'

export default function ProductList() {
  return products.map(p => <ProductCard key={p.id} product={p} />)
}
```

## Notes
- `routeTree.gen.ts` is auto-generated by TanStack Router — do not edit it manually
- Demo route files (prefixed with `demo` in earlier versions) are safe to delete
- The app suppresses hydration warnings in the root document for theme initialization
- **Not Currently Used**: Server functions, loaders, TanStack Query, shadcn/ui, and API routes are ready to be implemented but not active yet — this is intentional for a clean starter template
