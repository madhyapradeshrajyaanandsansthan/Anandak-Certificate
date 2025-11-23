# Development Guide

## 🚀 Getting Started with Development

This guide will help you set up your development environment, understand the codebase structure, and contribute to the Anandak Certificate Downloader project.

## Table of Contents
- [Development Environment Setup](#development-environment-setup)
- [Project Structure](#project-structure)
- [Development Workflow](#development-workflow)
- [Code Standards](#code-standards)
- [Testing](#testing)
- [Debugging](#debugging)
- [Performance Optimization](#performance-optimization)

---

## Development Environment Setup

### Required Tools

1. **VS Code** (Recommended IDE)
   - Install from [code.visualstudio.com](https://code.visualstudio.com/)

2. **VS Code Extensions**
   ```json
   {
     "recommendations": [
       "dbaeumer.vscode-eslint",
       "esbenp.prettier-vscode",
       "bradlc.vscode-tailwindcss",
       "ms-vscode.vscode-typescript-next",
       "formulahendry.auto-rename-tag",
       "christian-kohler.path-intellisense",
       "streetsidesoftware.code-spell-checker"
     ]
   }
   ```

3. **Node.js and npm**
   - Version: 18.x or 20.x LTS
   - Check version: `node --version`

### Initial Setup

```bash
# 1. Clone the repository
git clone https://github.com/ankits1802/MP-Certificate.git
cd MP-Certificate

# 2. Install dependencies
npm install

# 3. Create environment file
copy .env.example .env.local  # Windows
# OR
cp .env.example .env.local    # macOS/Linux

# 4. Add your Google AI API key to .env.local
# GOOGLE_GENAI_API_KEY=your_key_here

# 5. Start development server
npm run dev
```

### Development Server Configuration

The project runs on custom port 9002 with Turbopack enabled:

```json
// package.json
{
  "scripts": {
    "dev": "next dev --turbopack --port 9002 --hostname 0.0.0.0"
  }
}
```

Access the application at: `http://localhost:9002`

---

## Project Structure

### Root Directory
```
MP-Certificate/
├── docs/                      # Documentation files
│   ├── OVERVIEW.md
│   ├── INSTALLATION.md
│   ├── API-DOCUMENTATION.md
│   ├── COMPONENT-REFERENCE.md
│   ├── DEVELOPMENT.md (this file)
│   └── blueprint.md
├── public/                    # Static assets
├── src/                       # Source code
│   ├── app/                   # Next.js App Router
│   ├── components/            # React components
│   ├── data/                  # Data files (Excel)
│   ├── hooks/                 # Custom React hooks
│   ├── lib/                   # Utility functions
│   ├── types/                 # TypeScript type definitions
│   └── ai/                    # AI/Genkit configuration
├── .env.local                 # Environment variables (gitignored)
├── next.config.ts             # Next.js configuration
├── package.json               # Dependencies
├── tailwind.config.ts         # Tailwind CSS config
└── tsconfig.json              # TypeScript config
```

### Key Directories Explained

#### `src/app/`
Next.js 15 App Router structure:
```
app/
├── globals.css               # Global styles
├── layout.tsx                # Root layout with Analytics
├── page.tsx                  # Home page (candidate search)
├── api/                      # API routes
│   └── transliterate/
│       └── route.ts          # Transliteration API
└── certificate/
    └── page.tsx              # Certificate display page
```

#### `src/components/`
React components organized by type:
```
components/
├── CandidateDashboardClient.tsx  # Main dashboard
├── certificate.tsx               # Certificate component
├── ScoreGraph.tsx                # Performance charts
├── AnandakLogo.tsx               # Institutional logo
├── IitKgpLogo.tsx                # IIT-KGP logo
├── icons.tsx                     # Icon wrapper
├── icons/                        # Icon components
│   └── index.tsx
└── ui/                           # Radix UI components
    ├── button.tsx
    ├── card.tsx
    ├── input.tsx
    └── ... (30+ components)
```

#### `src/lib/`
Utility functions and shared logic:
```
lib/
├── assessment-data.ts        # Feedback and assessment logic
├── excelDataReader.ts        # Excel file processing
├── fonts.ts                  # Font configuration
└── utils.ts                  # Common utilities (cn, etc.)
```

#### `src/data/`
Data files and interfaces:
```
data/
├── candidates.ts             # Candidate interface and data loading
└── CandidateData.xlsx        # Excel file with candidate data
```

#### `src/ai/`
AI/Genkit configuration:
```
ai/
├── genkit.ts                 # Genkit initialization
└── dev.ts                    # Development AI tools
```

---

## Development Workflow

### Starting Development

1. **Start the dev server**
   ```bash
   npm run dev
   ```

2. **Open in browser**
   - Navigate to `http://localhost:9002`
   - Application hot-reloads on file changes

3. **Make changes**
   - Edit files in `src/`
   - Changes reflect automatically

### Git Workflow

```bash
# 1. Create a new branch for your feature
git checkout -b feature/your-feature-name

# 2. Make your changes
# ... edit files ...

# 3. Stage and commit
git add .
git commit -m "feat: add new feature description"

# 4. Push to remote
git push origin feature/your-feature-name

# 5. Create Pull Request on GitHub
```

### Commit Message Convention

Follow conventional commits:

- `feat:` New feature
- `fix:` Bug fix
- `docs:` Documentation changes
- `style:` Code style changes (formatting)
- `refactor:` Code refactoring
- `test:` Adding tests
- `chore:` Maintenance tasks

**Examples**:
```
feat: add district filtering to search
fix: resolve certificate print layout issue
docs: update API documentation
refactor: optimize candidate search algorithm
```

---

## Code Standards

### TypeScript Guidelines

#### 1. Always Use TypeScript
```typescript
// ✅ Good
interface Candidate {
  name: string;
  district: string;
  scores: {
    que1: number;
    que2: number;
  };
}

function getCandidate(id: number): Candidate {
  // ...
}

// ❌ Bad
function getCandidate(id) {
  // ...
}
```

#### 2. Define Interfaces for Props
```typescript
// ✅ Good
interface ButtonProps {
  label: string;
  onClick: () => void;
  variant?: 'primary' | 'secondary';
}

export function Button({ label, onClick, variant = 'primary' }: ButtonProps) {
  // ...
}

// ❌ Bad
export function Button(props) {
  // ...
}
```

#### 3. Use Type Inference When Obvious
```typescript
// ✅ Good
const name = "Rahul Sharma";  // Type inferred as string
const scores = [1, 2, 3];     // Type inferred as number[]

// ❌ Over-typed
const name: string = "Rahul Sharma";
const scores: number[] = [1, 2, 3];
```

### React Best Practices

#### 1. Component Structure
```typescript
'use client';  // Only if needed

import { useState, useEffect } from 'react';
import { Button } from '@/components/ui/button';

interface MyComponentProps {
  title: string;
  onAction?: () => void;
}

export function MyComponent({ title, onAction }: MyComponentProps) {
  const [state, setState] = useState<string>('');

  useEffect(() => {
    // Side effects
  }, []);

  const handleClick = () => {
    // Handler logic
  };

  return (
    <div>
      <h1>{title}</h1>
      <Button onClick={handleClick}>Action</Button>
    </div>
  );
}
```

#### 2. Client vs Server Components
```typescript
// Server Component (default)
// No 'use client' directive
export default async function Page() {
  const data = await fetchData();
  return <div>{data}</div>;
}

// Client Component (interactive)
'use client';
export function InteractiveComponent() {
  const [count, setCount] = useState(0);
  return <button onClick={() => setCount(count + 1)}>{count}</button>;
}
```

#### 3. Custom Hooks
```typescript
// src/hooks/use-candidate-search.ts
import { useState, useEffect } from 'react';

export function useCandidateSearch(candidates: Candidate[], searchTerm: string) {
  const [results, setResults] = useState<Candidate[]>([]);

  useEffect(() => {
    const filtered = candidates.filter(c => 
      c.name.toLowerCase().includes(searchTerm.toLowerCase())
    );
    setResults(filtered);
  }, [candidates, searchTerm]);

  return results;
}
```

### Styling Guidelines

#### 1. Use Tailwind CSS Classes
```typescript
// ✅ Good
<div className="flex items-center justify-between p-4 bg-white rounded-lg shadow-md">
  <h2 className="text-xl font-bold text-gray-800">Title</h2>
</div>

// ❌ Avoid inline styles
<div style={{ display: 'flex', padding: '16px' }}>
  <h2 style={{ fontSize: '20px' }}>Title</h2>
</div>
```

#### 2. Use cn() for Conditional Classes
```typescript
import { cn } from '@/lib/utils';

<Button
  className={cn(
    "px-4 py-2",
    isActive && "bg-blue-500",
    isDisabled && "opacity-50 cursor-not-allowed"
  )}
>
  Submit
</Button>
```

#### 3. Responsive Design
```typescript
<div className="
  grid 
  grid-cols-1 
  sm:grid-cols-2 
  md:grid-cols-3 
  lg:grid-cols-4 
  gap-4
">
  {/* Cards */}
</div>
```

### File Naming Conventions

- **Components**: PascalCase - `CandidateDashboard.tsx`
- **Utilities**: camelCase - `excelDataReader.ts`
- **Types**: PascalCase - `Candidate.ts`
- **Hooks**: camelCase with `use` prefix - `use-toast.ts`
- **Constants**: UPPER_SNAKE_CASE - `API_ENDPOINTS.ts`

---

## Testing

### Type Checking

```bash
# Run TypeScript type checker
npm run typecheck
```

### Linting

```bash
# Run ESLint
npm run lint

# Auto-fix issues
npm run lint -- --fix
```

### Manual Testing Checklist

#### Search Functionality
- [ ] Search by name works
- [ ] Search by district works
- [ ] Search by mobile number works
- [ ] Real-time suggestions appear
- [ ] District filter works correctly

#### Certificate Generation
- [ ] Candidate selection works
- [ ] Certificate data loads
- [ ] English certificate displays correctly
- [ ] Hindi transliteration works
- [ ] Print modes function properly

#### Responsive Design
- [ ] Mobile view (320px-640px)
- [ ] Tablet view (641px-1024px)
- [ ] Desktop view (1025px+)

#### Performance
- [ ] Page loads in < 3 seconds
- [ ] Search responds in < 100ms
- [ ] Certificate generates in < 2 seconds

### Browser Testing

Test on:
- [ ] Chrome (latest)
- [ ] Firefox (latest)
- [ ] Safari (latest)
- [ ] Edge (latest)
- [ ] Mobile browsers (iOS Safari, Chrome Mobile)

---

## Debugging

### VS Code Debugging

Create `.vscode/launch.json`:

```json
{
  "version": "0.2.0",
  "configurations": [
    {
      "name": "Next.js: debug server-side",
      "type": "node-terminal",
      "request": "launch",
      "command": "npm run dev"
    },
    {
      "name": "Next.js: debug client-side",
      "type": "chrome",
      "request": "launch",
      "url": "http://localhost:9002"
    }
  ]
}
```

### Console Logging

```typescript
// Development logging
if (process.env.NODE_ENV === 'development') {
  console.log('Debug info:', data);
}

// Production-safe logging
console.error('Error occurred:', error);
console.warn('Warning:', message);
```

### React DevTools

Install browser extension:
- [Chrome](https://chrome.google.com/webstore/detail/react-developer-tools/fmkadmapgofadopljbjfkapdkoienihi)
- [Firefox](https://addons.mozilla.org/en-US/firefox/addon/react-devtools/)

### Network Debugging

Monitor API calls in Chrome DevTools:
1. Open DevTools (F12)
2. Navigate to Network tab
3. Filter by XHR/Fetch
4. Inspect API requests/responses

---

## Performance Optimization

### Code Splitting

Next.js automatically code-splits by route. For component-level splitting:

```typescript
import dynamic from 'next/dynamic';

const DynamicChart = dynamic(() => import('@/components/ScoreGraph'), {
  loading: () => <Skeleton className="h-64 w-full" />,
  ssr: false,
});
```

### Image Optimization

```typescript
import Image from 'next/image';

<Image
  src="/logo.png"
  alt="Logo"
  width={200}
  height={100}
  priority  // For above-fold images
/>
```

### Memoization

```typescript
import { useMemo, useCallback } from 'react';

function Component({ data }: Props) {
  // Memoize expensive calculations
  const processedData = useMemo(() => {
    return data.map(item => expensiveOperation(item));
  }, [data]);

  // Memoize callbacks
  const handleClick = useCallback(() => {
    doSomething();
  }, []);

  return <div>...</div>;
}
```

### Analytics Monitoring

With Vercel Speed Insights now integrated:

```typescript
// In layout.tsx (already added)
import { SpeedInsights } from '@vercel/speed-insights/next';

export default function RootLayout({ children }) {
  return (
    <html>
      <body>
        {children}
        <SpeedInsights />
      </body>
    </html>
  );
}
```

Monitor metrics in Vercel dashboard:
- Time to First Byte (TTFB)
- First Contentful Paint (FCP)
- Largest Contentful Paint (LCP)
- Cumulative Layout Shift (CLS)

---

## Common Development Tasks

### Adding a New Component

1. Create component file:
```typescript
// src/components/NewComponent.tsx
'use client';  // If needed

interface NewComponentProps {
  title: string;
}

export function NewComponent({ title }: NewComponentProps) {
  return (
    <div className="p-4">
      <h2>{title}</h2>
    </div>
  );
}
```

2. Export from index (if needed):
```typescript
// src/components/index.ts
export { NewComponent } from './NewComponent';
```

3. Use in page:
```typescript
import { NewComponent } from '@/components/NewComponent';

<NewComponent title="Hello" />
```

### Adding a New API Route

1. Create route file:
```typescript
// src/app/api/new-endpoint/route.ts
import { NextRequest, NextResponse } from 'next/server';

export async function POST(request: NextRequest) {
  try {
    const body = await request.json();
    
    // Process request
    const result = processData(body);
    
    return NextResponse.json({ success: true, data: result });
  } catch (error) {
    return NextResponse.json(
      { success: false, error: 'Processing failed' },
      { status: 500 }
    );
  }
}
```

2. Use in component:
```typescript
const response = await fetch('/api/new-endpoint', {
  method: 'POST',
  body: JSON.stringify(data),
});
const result = await response.json();
```

### Adding a New Page

1. Create page file:
```typescript
// src/app/new-page/page.tsx
export default function NewPage() {
  return (
    <div>
      <h1>New Page</h1>
    </div>
  );
}
```

2. Access at `/new-page`

### Modifying Excel Data Structure

1. Update interface:
```typescript
// src/data/candidates.ts
export interface Candidate {
  sNo: number;
  name: string;
  district: string;
  mobileNo: string;
  newField: string;  // Add new field
  scores: { /* ... */ };
}
```

2. Update Excel reader:
```typescript
// src/lib/excelDataReader.ts
const candidate: Candidate = {
  // ... existing fields
  newField: row[newColumnIndex],
};
```

---

## Troubleshooting Development Issues

### Issue: Port Already in Use

```bash
# Windows
netstat -ano | findstr :9002
taskkill /PID <PID> /F

# macOS/Linux
lsof -ti:9002 | xargs kill -9
```

### Issue: Dependency Conflicts

```bash
# Clear and reinstall
rm -rf node_modules package-lock.json
npm install
```

### Issue: TypeScript Errors Not Showing

```bash
# Restart TS server in VS Code
# Press Ctrl+Shift+P
# Type: "TypeScript: Restart TS Server"
```

### Issue: Tailwind Classes Not Applying

```bash
# Restart dev server
# Clear .next folder
rm -rf .next
npm run dev
```

---

## Additional Resources

### Documentation
- [Next.js Docs](https://nextjs.org/docs)
- [React Docs](https://react.dev)
- [TypeScript Handbook](https://www.typescriptlang.org/docs/handbook/intro.html)
- [Tailwind CSS](https://tailwindcss.com/docs)

### Tools
- [Radix UI](https://www.radix-ui.com/)
- [Lucide Icons](https://lucide.dev/)
- [Recharts](https://recharts.org/)

### Community
- [Next.js Discord](https://discord.gg/nextjs)
- [React Community](https://react.dev/community)

---

**Document Version**: 1.0  
**Last Updated**: November 4, 2025  
**Maintained By**: Development Team
