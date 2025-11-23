# Project Architecture

## 🏗️ System Architecture Documentation

This document provides a comprehensive overview of the Anandak Certificate Downloader's technical architecture, design patterns, and system components.

## Table of Contents
- [Architecture Overview](#architecture-overview)
- [Technology Stack](#technology-stack)
- [System Components](#system-components)
- [Data Flow](#data-flow)
- [Design Patterns](#design-patterns)
- [Security Architecture](#security-architecture)

---

## Architecture Overview

### High-Level Architecture

```
┌─────────────────────────────────────────────────────────────────┐
│                         CLIENT LAYER                            │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │   Browser    │  │  React App   │  │  State Management    │  │
│  │  (Chrome,    │◄─┤  Components  │◄─┤  (useState, hooks)   │  │
│  │  Firefox..)  │  │              │  │                      │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │ HTTPS
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                    APPLICATION LAYER                            │
│  ┌──────────────────────────────────────────────────────────┐  │
│  │              Next.js 15 Application                       │  │
│  │  ┌──────────────┐  ┌──────────────┐  ┌──────────────┐   │  │
│  │  │  App Router  │  │  API Routes  │  │  Middleware  │   │  │
│  │  │  (Pages)     │  │              │  │              │   │  │
│  │  └──────────────┘  └──────────────┘  └──────────────┘   │  │
│  └──────────────────────────────────────────────────────────┘  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                      SERVICE LAYER                              │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Excel Data  │  │  Assessment  │  │  AI Translation      │  │
│  │  Reader      │  │  Logic       │  │  (Genkit + Gemini)   │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└────────────────────────────┬────────────────────────────────────┘
                             │
                             │
┌────────────────────────────▼────────────────────────────────────┐
│                       DATA LAYER                                │
│  ┌──────────────┐  ┌──────────────┐  ┌──────────────────────┐  │
│  │  Excel Files │  │  Static Data │  │  LocalStorage        │  │
│  │  (.xlsx)     │  │  (JSON)      │  │  (Client-side)       │  │
│  └──────────────┘  └──────────────┘  └──────────────────────┘  │
└─────────────────────────────────────────────────────────────────┘
```

### Deployment Architecture

```
┌──────────────────────────────────────────────────────────────┐
│                    GLOBAL CDN (Vercel Edge)                  │
│                  ┌────────────────────────┐                  │
│                  │  Static Assets Cache   │                  │
│                  │  (Images, CSS, JS)     │                  │
│                  └────────────────────────┘                  │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│              SERVERLESS FUNCTIONS (Regional)                 │
│  ┌────────────────┐  ┌────────────────┐  ┌───────────────┐  │
│  │  Page Render   │  │  API Routes    │  │  Middleware   │  │
│  │  (SSR/SSG)     │  │  (Functions)   │  │  (Edge)       │  │
│  └────────────────┘  └────────────────┘  └───────────────┘  │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌──────────────────────────────────────────────────────────────┐
│                   EXTERNAL SERVICES                          │
│  ┌────────────────┐  ┌────────────────┐  ┌───────────────┐  │
│  │  Google AI     │  │  Vercel        │  │  GitHub       │  │
│  │  (Gemini API)  │  │  Analytics     │  │  (Source)     │  │
│  └────────────────┘  └────────────────┘  └───────────────┘  │
└──────────────────────────────────────────────────────────────┘
```

---

## Technology Stack

### Frontend Stack

#### Core Framework
- **Next.js 15.3.3**
  - Purpose: React meta-framework
  - Features: App Router, SSR, SSG, API Routes
  - Reason: Performance, SEO, developer experience

#### UI Framework
- **React 18.3.1**
  - Purpose: Component-based UI library
  - Features: Hooks, Server Components, Concurrent rendering
  - Reason: Industry standard, large ecosystem

#### Type System
- **TypeScript 5.x**
  - Purpose: Static typing for JavaScript
  - Features: Interfaces, type inference, generics
  - Reason: Type safety, better IDE support, fewer bugs

#### Styling
- **Tailwind CSS 3.4.1**
  - Purpose: Utility-first CSS framework
  - Features: JIT compilation, responsive design, customization
  - Reason: Rapid development, consistent design

#### UI Components
- **Radix UI**
  - Purpose: Accessible component primitives
  - Features: WAI-ARIA compliant, unstyled, composable
  - Reason: Accessibility, flexibility, quality

#### State Management
- **React Hooks (useState, useEffect, etc.)**
  - Purpose: Local component state
  - Features: Built-in, simple API
  - Reason: No need for complex state management

#### Form Handling
- **React Hook Form 7.54.2**
  - Purpose: Form state management
  - Features: Validation, performance optimization
  - Integration: Zod for schema validation

#### Data Visualization
- **Recharts 2.15.1**
  - Purpose: Chart library
  - Features: Responsive, customizable, React-friendly
  - Reason: Easy integration, good documentation

### Backend Stack

#### Runtime
- **Node.js 18+/20+**
  - Purpose: JavaScript runtime
  - Features: V8 engine, async I/O, npm ecosystem
  - Reason: JavaScript everywhere, performance

#### API Layer
- **Next.js API Routes**
  - Purpose: Serverless API endpoints
  - Features: File-based routing, edge runtime support
  - Reason: Integrated with Next.js, serverless by default

#### Data Processing
- **XLSX 0.18.5**
  - Purpose: Excel file reading/writing
  - Features: Multiple format support, streaming
  - Reason: Robust, well-maintained

#### AI/ML
- **Genkit 1.8.0**
  - Purpose: AI application framework
  - Features: Model abstraction, prompt engineering
  - Integration: Google AI (Gemini)

- **Google AI (Gemini)**
  - Purpose: Text transliteration (English → Hindi)
  - Model: Gemini 1.5 Flash
  - Reason: Fast, accurate, cost-effective

### DevOps & Monitoring

#### Hosting Platform
- **Vercel**
  - Purpose: Deployment platform
  - Features: Auto-deploy, global CDN, serverless
  - Reason: Native Next.js support, excellent DX

#### Analytics
- **Vercel Analytics**
  - Purpose: Usage tracking
  - Features: Real-time data, privacy-friendly
  - Metrics: Page views, unique visitors, traffic sources

#### Performance Monitoring
- **Vercel Speed Insights**
  - Purpose: Performance monitoring
  - Features: Core Web Vitals, real user monitoring
  - Metrics: LCP, FID, CLS, FCP, TTFB

#### Version Control
- **Git + GitHub**
  - Purpose: Source control
  - Features: Branching, PR reviews, CI/CD integration
  - Reason: Industry standard, integration with Vercel

---

## System Components

### 1. Client-Side Components

#### Search Component
**File**: `CandidateDashboardClient.tsx`

**Responsibilities**:
- Handle user search input
- Filter candidates in real-time
- Manage district filtering
- Display search results

**Key Features**:
```typescript
// Real-time filtering algorithm
useEffect(() => {
  if (searchTerm.length > 1) {
    const filtered = candidates.filter(c =>
      c.name.toLowerCase().includes(searchTerm.toLowerCase()) ||
      c.district.toLowerCase().includes(searchTerm.toLowerCase()) ||
      c.mobileNo.includes(searchTerm)
    ).slice(0, 10);
    setFilteredSuggestions(filtered);
  }
}, [searchTerm, candidates]);
```

**State Management**:
- `searchTerm`: Current search query
- `filteredSuggestions`: Matching candidates
- `selectedCandidate`: Currently selected candidate
- `selectedDistrictFilter`: Active district filter

#### Certificate Component
**File**: `certificate.tsx`

**Responsibilities**:
- Render certificate layout
- Display bilingual content (English/Hindi)
- Handle transliteration
- Prepare print layouts

**Sub-components**:
- `CertificateContent`: Individual language version
- `formatDateHindi`: Hindi date formatter

**Key Features**:
```typescript
// Dynamic transliteration
useEffect(() => {
  if (lang === 'hi') {
    transliterateText(data.state, setTransliteratedState);
    transliterateText(data.district, setTransliteratedDistrict);
  }
}, [lang, data]);
```

#### Score Graph Component
**File**: `ScoreGraph.tsx`

**Responsibilities**:
- Visualize assessment scores
- Show comparative data
- Responsive charting

**Chart Configuration**:
```typescript
<ResponsiveContainer width="100%" height={300}>
  <BarChart data={chartData}>
    <Bar dataKey="score" fill="#8884d8" />
    <ReferenceLine y={districtAverage} stroke="red" />
    <ReferenceLine y={overallAverage} stroke="green" />
  </BarChart>
</ResponsiveContainer>
```

### 2. Server-Side Components

#### Page Rendering
**File**: `app/page.tsx`

**Type**: React Server Component (RSC)

**Responsibilities**:
- Load candidate data on server
- Calculate statistics
- Render initial HTML
- Pass data to client components

**Data Flow**:
```typescript
export default async function Home() {
  // Server-side data loading
  const candidates = candidatesData;
  const stats = statsData;
  
  // Pass to client component
  return <CandidateDashboardClient 
    initialCandidates={candidates}
    initialStats={stats}
  />;
}
```

#### Excel Data Reader
**File**: `lib/excelDataReader.ts`

**Type**: Server Action

**Responsibilities**:
- Read Excel file from filesystem
- Parse sheets (one per district)
- Extract candidate data
- Calculate scores and remarks

**Processing Pipeline**:
```typescript
1. Read file: fs.readFileSync(filePath)
2. Parse workbook: XLSX.read(buffer)
3. Iterate sheets: workbook.SheetNames.forEach()
4. Extract data: XLSX.utils.sheet_to_json()
5. Transform data: map rows to Candidate objects
6. Calculate stats: averages and highs per district
```

### 3. API Endpoints

#### Transliteration API
**File**: `app/api/transliterate/route.ts`

**Method**: POST

**Purpose**: Convert English text to Hindi

**Request**:
```json
{
  "text": "Rahul Sharma"
}
```

**Response**:
```json
{
  "transliteration": "राहुल शर्मा",
  "original": "Rahul Sharma",
  "success": true
}
```

**Implementation**:
```typescript
export async function POST(request: NextRequest) {
  const { text } = await request.json();
  
  const result = await generate({
    model: geminiFlash15,
    prompt: `Transliterate this to Hindi: ${text}`,
    config: { temperature: 0.1 },
  });
  
  return NextResponse.json({
    transliteration: result.text,
    success: true,
  });
}
```

### 4. Utility Libraries

#### Assessment Data
**File**: `lib/assessment-data.ts`

**Responsibilities**:
- Define trait mappings
- Generate feedback text
- Provide translations
- Calculate final assessments

**Data Structures**:
```typescript
export const traitMap = {
  1: 'Gratitude',
  2: 'Resilience',
  3: 'Empathy',
  4: 'Sociability',
  5: 'Social Cognition',
  6: 'Courage',
};

export const translations = {
  en: { /* English text */ },
  hi: { /* Hindi text */ },
};
```

#### Utility Functions
**File**: `lib/utils.ts`

**Common Utilities**:
```typescript
// Class name merger
export function cn(...inputs: ClassValue[]) {
  return twMerge(clsx(inputs));
}

// Title case converter
export function toTitleCase(str: string): string {
  return str
    .toLowerCase()
    .split(' ')
    .map(word => word.charAt(0).toUpperCase() + word.slice(1))
    .join(' ');
}
```

---

## Data Flow

### Search Flow

```
1. User Input
   │
   ├─► onChange event
   │
   ├─► setSearchTerm(value)
   │
   ├─► useEffect triggers
   │
   ├─► Filter candidates array
   │   ├─ Match name
   │   ├─ Match district
   │   └─ Match mobile
   │
   ├─► setFilteredSuggestions(results)
   │
   └─► UI updates with suggestions
```

### Certificate Generation Flow

```
1. User selects candidate
   │
   ├─► handleSelectCandidate(candidate)
   │
   ├─► setSelectedCandidate(candidate)
   │
   ├─► Display candidate details
   │
   ├─► User clicks "View Certificate"
   │
   ├─► handleViewCertificate()
   │   │
   │   ├─► Call transliteration API
   │   │   ├─ POST /api/transliterate
   │   │   ├─ Send English name
   │   │   └─ Receive Hindi name
   │   │
   │   ├─► Generate certificate data
   │   │   ├─ User info
   │   │   ├─ Assessment scores
   │   │   ├─ Feedback text
   │   │   └─ Final assessment
   │   │
   │   ├─► Store in localStorage
   │   │   └─ key: 'anandakAssessmentCertificate'
   │   │
   │   └─► Navigate to /certificate
   │
   └─► Certificate page renders
       ├─► Load data from localStorage
       ├─► Render English certificate
       ├─► Render Hindi certificate
       └─► Show print options
```

### Data Loading Flow (Server-Side)

```
1. Application starts
   │
   ├─► Next.js builds
   │
   ├─► Server component executes
   │   │
   │   ├─► loadCandidatesFromExcel()
   │   │   ├─ Read Excel file
   │   │   ├─ Parse sheets
   │   │   ├─ Extract data
   │   │   └─ Return Candidate[]
   │   │
   │   └─► calculateStats()
   │       ├─ Calculate averages
   │       ├─ Find high scores
   │       └─ Group by district
   │
   ├─► Pass data to client component
   │   └─ initialCandidates, initialStats
   │
   └─► Hydrate client component
       └─ Client-side interactivity ready
```

---

## Design Patterns

### 1. Component Composition

```typescript
// Compound component pattern for UI
<Card>
  <CardHeader>
    <CardTitle>Title</CardTitle>
    <CardDescription>Description</CardDescription>
  </CardHeader>
  <CardContent>
    {/* Content */}
  </CardContent>
  <CardFooter>
    {/* Actions */}
  </CardFooter>
</Card>
```

### 2. Container/Presentational Pattern

```typescript
// Container (logic)
function CandidateDashboardClient({ initialCandidates }: Props) {
  const [searchTerm, setSearchTerm] = useState('');
  const [filtered, setFiltered] = useState([]);
  
  // Business logic here
  
  return <CandidateList candidates={filtered} />;
}

// Presentational (UI)
function CandidateList({ candidates }: Props) {
  return (
    <div>
      {candidates.map(c => <CandidateCard key={c.id} {...c} />)}
    </div>
  );
}
```

### 3. Custom Hooks Pattern

```typescript
// Reusable logic extraction
function useCandidateSearch(candidates: Candidate[], term: string) {
  const [results, setResults] = useState<Candidate[]>([]);
  
  useEffect(() => {
    const filtered = candidates.filter(/* ... */);
    setResults(filtered);
  }, [candidates, term]);
  
  return results;
}
```

### 4. Server/Client Component Split

```typescript
// Server Component (data fetching)
export default async function Page() {
  const data = await getData(); // Server-only
  return <ClientComponent data={data} />;
}

// Client Component (interactivity)
'use client';
export function ClientComponent({ data }: Props) {
  const [state, setState] = useState();
  // Interactive logic
  return <div>{/* UI */}</div>;
}
```

### 5. Provider Pattern

```typescript
// Toast provider for global notifications
<body>
  {children}
  <Toaster />  {/* Provider for toast notifications */}
</body>

// Usage anywhere in component tree
function Component() {
  const { toast } = useToast();
  toast({ title: "Success!" });
}
```

---

## Security Architecture

### Authentication & Authorization

**Current State**: No authentication (public access)

**Future Enhancement**:
```typescript
// Planned admin authentication
middleware.ts:
  - Check admin routes
  - Verify JWT token
  - Redirect unauthorized users
```

### Data Security

#### Input Validation
```typescript
// API route validation
export async function POST(request: NextRequest) {
  const { text } = await request.json();
  
  // Validate input
  if (!text || typeof text !== 'string') {
    return NextResponse.json(
      { error: 'Invalid input' },
      { status: 400 }
    );
  }
  
  // Sanitize
  const sanitized = text.trim().slice(0, 500);
  
  // Process...
}
```

#### Environment Variables
```typescript
// Secure API key storage
process.env.GOOGLE_GENAI_API_KEY  // Server-only

// Client-safe variables (prefixed)
process.env.NEXT_PUBLIC_APP_URL   // Available in browser
```

### Network Security

#### HTTPS Enforcement
```typescript
// Automatic on Vercel
// For custom deployments:
next.config.ts:
  async redirects() {
    return [
      {
        source: '/:path*',
        has: [{ type: 'header', key: 'x-forwarded-proto', value: 'http' }],
        destination: 'https://yourdomain.com/:path*',
        permanent: true,
      },
    ];
  }
```

#### CORS Configuration
```typescript
// API route CORS
export async function OPTIONS(request: NextRequest) {
  return new NextResponse(null, {
    headers: {
      'Access-Control-Allow-Origin': 'https://yourdomain.com',
      'Access-Control-Allow-Methods': 'POST, OPTIONS',
      'Access-Control-Allow-Headers': 'Content-Type',
    },
  });
}
```

### Client-Side Security

#### XSS Prevention
```typescript
// React automatically escapes
<div>{userInput}</div>  // Safe

// Dangerous (avoid):
<div dangerouslySetInnerHTML={{ __html: userInput }} />
```

#### Content Security Policy
```typescript
// next.config.ts
async headers() {
  return [
    {
      source: '/:path*',
      headers: [
        {
          key: 'Content-Security-Policy',
          value: "default-src 'self'; script-src 'self' 'unsafe-eval' 'unsafe-inline';"
        }
      ]
    }
  ];
}
```

---

**Document Version**: 1.0  
**Last Updated**: November 4, 2025  
**Maintained By**: Development Team
