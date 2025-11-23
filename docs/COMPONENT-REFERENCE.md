# Component Reference Guide

## 📦 Overview

This document provides comprehensive documentation for all React components in the Anandak Certificate Downloader project. Components are organized by category and include usage examples, props documentation, and implementation notes.

## Table of Contents
- [Page Components](#page-components)
- [Feature Components](#feature-components)
- [UI Components](#ui-components)
- [Icon Components](#icon-components)
- [Utility Components](#utility-components)

---

## Page Components

### Home Page (`src/app/page.tsx`)

The main landing page displaying the candidate search dashboard.

**Type**: Server Component (RSC)

**Functionality**:
- Loads candidate data from Excel on server
- Calculates statistics (averages, highs)
- Renders bilingual header with institutional logos
- Passes data to client dashboard component

**Props**: None (route component)

**Usage**:
```typescript
// Automatic route - accessed at "/"
export default async function Home() {
  const currentCandidates = candidatesData;
  const currentStats = statsData;

  return (
    <div className="min-h-screen bg-background">
      <header className="p-4 sm:p-6 flex justify-between items-center gap-4">
        <AnandakLogo />
        <IitKgpLogo />
      </header>
      
      <div className="text-center my-4 sm:my-8">
        <h1 className="text-3xl sm:text-4xl font-bold text-primary">
          Anandak Certificate Downloader
        </h1>
        <p className="text-2xl sm:text-3xl font-semibold text-foreground mt-2">
          आनंदक प्रमाणपत्र डाउनलोडर
        </p>
      </div>

      <CandidateDashboardClient 
        initialCandidates={currentCandidates} 
        initialStats={currentStats} 
      />
    </div>
  );
}
```

**Metadata**:
- Title: "Anandak Certificate Downloader"
- Description: "Generate and download certificates for the Anandak Assessment."

---

### Certificate Page (`src/app/certificate/page.tsx`)

Displays the generated certificate with print options.

**Type**: Client Component

**Functionality**:
- Retrieves certificate data from localStorage
- Displays bilingual certificate
- Provides multiple print modes
- Handles navigation back to home

**Props**: None (route component)

**State**:
```typescript
const [certData, setCertData] = useState<CertificateData | null>(null);
const [isLoading, setIsLoading] = useState(true);
```

**Usage**:
```typescript
// Automatic route - accessed at "/certificate"
// Data passed via localStorage from dashboard
```

**Print Modes**:
1. **All**: Both English and Hindi certificates
2. **English Only**: English certificate only
3. **Hindi Only**: Hindi certificate only

**Implementation**:
```typescript
const handlePrint = useCallback((mode: PrintMode) => {
  const handleAfterPrint = () => {
    document.body.classList.remove(`print-mode-${mode}`);
    window.removeEventListener('afterprint', handleAfterPrint);
  };
  window.addEventListener('afterprint', handleAfterPrint);
  document.body.classList.add(`print-mode-${mode}`);
  window.print();
}, []);
```

---

### Root Layout (`src/app/layout.tsx`)

The application root layout wrapping all pages.

**Type**: Server Component

**Functionality**:
- Sets up HTML document structure
- Loads fonts (Poppins from Google Fonts)
- Includes global UI components (Toaster)
- Integrates Analytics and Speed Insights

**Props**:
```typescript
interface RootLayoutProps {
  children: React.ReactNode;
}
```

**Updated Implementation**:
```typescript
import { Analytics } from '@vercel/analytics/react';
import { SpeedInsights } from '@vercel/speed-insights/next';

export default function RootLayout({ children }: RootLayoutProps) {
  return (
    <html lang="en">
      <head>
        <link rel="preconnect" href="https://fonts.googleapis.com" />
        <link rel="preconnect" href="https://fonts.gstatic.com" crossOrigin="anonymous" />
        <link href="https://fonts.googleapis.com/css2?family=Poppins:..." rel="stylesheet" />
      </head>
      <body className="font-sans antialiased">
        {children}
        <Toaster />
        <Analytics />
        <SpeedInsights />
      </body>
    </html>
  );
}
```

---

## Feature Components

### CandidateDashboardClient

The main dashboard component for searching and selecting candidates.

**File**: `src/components/CandidateDashboardClient.tsx`

**Type**: Client Component

**Props**:
```typescript
interface CandidateDashboardClientProps {
  initialCandidates: Candidate[];
  initialStats: Stats;
}
```

**State Management**:
```typescript
const [searchTerm, setSearchTerm] = useState('');
const [selectedDistrictFilter, setSelectedDistrictFilter] = useState<string>('');
const [filteredSuggestions, setFilteredSuggestions] = useState<Candidate[]>([]);
const [selectedCandidate, setSelectedCandidate] = useState<Candidate | null>(null);
const [isPreparingCertificate, setIsPreparingCertificate] = useState(false);
```

**Key Features**:
1. **Real-time Search**: Filters candidates by name, district, or mobile
2. **District Filtering**: Filter by specific district
3. **Candidate Selection**: Click to select and view details
4. **Score Visualization**: Graph comparing performance
5. **Certificate Generation**: Navigate to certificate page

**Usage**:
```typescript
<CandidateDashboardClient 
  initialCandidates={candidatesData}
  initialStats={statsData}
/>
```

**Search Algorithm**:
```typescript
useEffect(() => {
  let candidatesToSearch = allCandidatesData;

  if (selectedDistrictFilter) {
    candidatesToSearch = allCandidatesData.filter(candidate =>
      candidate.district && toTitleCase(candidate.district) === selectedDistrictFilter
    );
  }

  if (searchTerm.length > 1) {
    const lowerSearchTerm = searchTerm.toLowerCase();
    const suggestions = candidatesToSearch.filter(candidate =>
      candidate.name.toLowerCase().includes(lowerSearchTerm) ||
      (candidate.district && toTitleCase(candidate.district).toLowerCase().includes(lowerSearchTerm)) ||
      candidate.mobileNo.includes(searchTerm)
    ).slice(0, 10);
    setFilteredSuggestions(suggestions);
  } else {
    setFilteredSuggestions(candidatesToSearch.slice(0, 10));
  }
}, [searchTerm, selectedDistrictFilter, allCandidatesData]);
```

---

### Certificate

Renders the actual certificate with candidate information.

**File**: `src/components/certificate.tsx`

**Type**: Client Component

**Props**:
```typescript
interface CertificateProps {
  data: CertificateData;
}

interface CertificateData extends UserInfo {
  date: string;
  assessmentData: AnswerDetail[];
  finalAssessmentText: string;
}
```

**Sub-Components**:
- `CertificateContent`: Renders either English or Hindi version
- `formatDateHindi`: Converts dates to Hindi format

**Features**:
1. **Bilingual Display**: English and Hindi side-by-side
2. **Dynamic Content**: Name, date, scores, feedback
3. **Institutional Logos**: IIT-KGP and Anandak logos
4. **Print Optimization**: CSS for different print modes

**Usage**:
```typescript
<Certificate data={certificateData} />
```

**Certificate Structure**:
```typescript
interface AnswerDetail {
  id: number;
  trait: 'Gratitude' | 'Resilience' | 'Empathy' | 'Sociability' | 'Social Cognition' | 'Courage';
  score: number;
  feedback: string;
}
```

**Hindi Date Formatting**:
```typescript
const formatDateHindi = (dateString: string): string => {
  const hindiMonths = {
    'January': 'जनवरी', 'February': 'फ़रवरी', ...
  };
  const devanagariDigits = {
    '0': '०', '1': '१', '2': '२', ...
  };
  // Converts: "4 November, 2025" → "४ नवंबर, २०२५"
};
```

---

### ScoreGraph

Visual chart comparing candidate scores with averages.

**File**: `src/components/ScoreGraph.tsx`

**Type**: Client Component

**Props**:
```typescript
interface ScoreGraphProps {
  candidateScores: {
    que1: number;
    que2: number;
    que3: number;
    que4: number;
    que5: number;
    que6: number;
  };
  districtAverage: number;
  districtHigh: number;
  overallAverage: number;
  overallHigh: number;
}
```

**Dependencies**:
- Recharts library
- Custom chart configuration

**Features**:
1. **Bar Chart**: Individual question scores
2. **Reference Lines**: District and overall averages/highs
3. **Responsive**: Adapts to screen size
4. **Color-coded**: Different colors for different metrics

**Usage**:
```typescript
<ScoreGraph
  candidateScores={selectedCandidate.scores}
  districtAverage={districtStats.average}
  districtHigh={districtStats.high}
  overallAverage={currentStats.overallAverage}
  overallHigh={currentStats.overallHigh}
/>
```

**Chart Configuration**:
```typescript
const chartData = [
  { name: 'Q1', score: candidateScores.que1 },
  { name: 'Q2', score: candidateScores.que2 },
  // ... Q3-Q6
];

<ResponsiveContainer width="100%" height={300}>
  <BarChart data={chartData}>
    <CartesianGrid strokeDasharray="3 3" />
    <XAxis dataKey="name" />
    <YAxis domain={[0, 3]} />
    <Tooltip />
    <Legend />
    <Bar dataKey="score" fill="#8884d8" />
    <ReferenceLine y={districtAverage} stroke="red" label="District Avg" />
    <ReferenceLine y={overallAverage} stroke="green" label="Overall Avg" />
  </BarChart>
</ResponsiveContainer>
```

---

### Logo Components

#### AnandakLogo

Displays the Rajya Anand Sansthan logo.

**File**: `src/components/AnandakLogo.tsx`

**Type**: Client Component

**Props**: None

**Usage**:
```typescript
<AnandakLogo />
```

**Implementation**: SVG component rendering institutional logo

---

#### IitKgpLogo

Displays the IIT Kharagpur logo.

**File**: `src/components/IitKgpLogo.tsx`

**Type**: Client Component

**Props**: None

**Usage**:
```typescript
<IitKgpLogo />
```

---

## UI Components

The project uses Radix UI for accessible, customizable components. All UI components are located in `src/components/ui/`.

### Button

**File**: `src/components/ui/button.tsx`

**Props**:
```typescript
interface ButtonProps {
  variant?: 'default' | 'destructive' | 'outline' | 'secondary' | 'ghost' | 'link';
  size?: 'default' | 'sm' | 'lg' | 'icon';
  className?: string;
  children: React.ReactNode;
  onClick?: () => void;
  disabled?: boolean;
}
```

**Usage**:
```typescript
<Button variant="default" size="lg" onClick={handleClick}>
  Click Me
</Button>

<Button variant="outline">
  <Icons.download className="mr-2 h-4 w-4" />
  Download
</Button>
```

**Variants**:
- `default`: Primary blue button
- `destructive`: Red for delete/danger actions
- `outline`: Bordered button
- `secondary`: Muted secondary action
- `ghost`: Transparent with hover effect
- `link`: Text link styling

---

### Card

**File**: `src/components/ui/card.tsx`

**Sub-components**:
- `Card`: Main container
- `CardHeader`: Top section
- `CardTitle`: Header title
- `CardDescription`: Subtitle
- `CardContent`: Main content area
- `CardFooter`: Bottom section

**Usage**:
```typescript
<Card>
  <CardHeader>
    <CardTitle>Candidate Details</CardTitle>
    <CardDescription>Assessment results and scores</CardDescription>
  </CardHeader>
  <CardContent>
    <p>Name: {candidate.name}</p>
    <p>District: {candidate.district}</p>
  </CardContent>
  <CardFooter>
    <Button>View Certificate</Button>
  </CardFooter>
</Card>
```

---

### Input

**File**: `src/components/ui/input.tsx`

**Props**:
```typescript
interface InputProps extends React.InputHTMLAttributes<HTMLInputElement> {
  type?: string;
  placeholder?: string;
  value?: string;
  onChange?: (e: React.ChangeEvent<HTMLInputElement>) => void;
  className?: string;
}
```

**Usage**:
```typescript
<Input
  type="text"
  placeholder="Search by name, district, or mobile"
  value={searchTerm}
  onChange={(e) => setSearchTerm(e.target.value)}
/>
```

---

### Select

**File**: `src/components/ui/select.tsx`

**Components**:
- `Select`: Container
- `SelectTrigger`: Click trigger
- `SelectValue`: Selected value display
- `SelectContent`: Dropdown content
- `SelectItem`: Individual option

**Usage**:
```typescript
<Select value={selectedDistrict} onValueChange={setSelectedDistrict}>
  <SelectTrigger>
    <SelectValue placeholder="Select District" />
  </SelectTrigger>
  <SelectContent>
    <SelectItem value="all">All Districts</SelectItem>
    <SelectItem value="bhopal">Bhopal</SelectItem>
    <SelectItem value="indore">Indore</SelectItem>
  </SelectContent>
</Select>
```

---

### Toast / Toaster

**Files**: 
- `src/components/ui/toast.tsx`
- `src/components/ui/toaster.tsx`
- `src/hooks/use-toast.ts`

**Hook Usage**:
```typescript
import { useToast } from "@/hooks/use-toast";

function MyComponent() {
  const { toast } = useToast();

  const showNotification = () => {
    toast({
      title: "Success!",
      description: "Certificate generated successfully.",
      variant: "default",
    });
  };

  const showError = () => {
    toast({
      title: "Error",
      description: "Failed to load certificate.",
      variant: "destructive",
    });
  };

  return <Button onClick={showNotification}>Show Toast</Button>;
}
```

**Toaster Setup** (in layout):
```typescript
<body>
  {children}
  <Toaster />
</body>
```

---

### ScrollArea

**File**: `src/components/ui/scroll-area.tsx`

**Usage**:
```typescript
<ScrollArea className="h-72 w-full rounded-md border p-4">
  {filteredSuggestions.map((candidate) => (
    <div key={candidate.sNo} className="mb-2">
      {candidate.name}
    </div>
  ))}
</ScrollArea>
```

---

### Complete UI Component List

| Component | File | Purpose |
|-----------|------|---------|
| Accordion | `accordion.tsx` | Collapsible sections |
| Alert Dialog | `alert-dialog.tsx` | Confirmation modals |
| Alert | `alert.tsx` | Notifications |
| Avatar | `avatar.tsx` | User avatars |
| Badge | `badge.tsx` | Status indicators |
| Button | `button.tsx` | Interactive buttons |
| Calendar | `calendar.tsx` | Date picker |
| Card | `card.tsx` | Content containers |
| Chart | `chart.tsx` | Data visualizations |
| Checkbox | `checkbox.tsx` | Boolean inputs |
| Dialog | `dialog.tsx` | Modal dialogs |
| Dropdown Menu | `dropdown-menu.tsx` | Context menus |
| Form | `form.tsx` | Form wrapper |
| Input | `input.tsx` | Text inputs |
| Label | `label.tsx` | Form labels |
| Menubar | `menubar.tsx` | Menu bars |
| Popover | `popover.tsx` | Floating content |
| Progress | `progress.tsx` | Progress bars |
| Radio Group | `radio-group.tsx` | Radio buttons |
| Scroll Area | `scroll-area.tsx` | Custom scrollbars |
| Select | `select.tsx` | Dropdown selects |
| Separator | `separator.tsx` | Visual dividers |
| Sheet | `sheet.tsx` | Slide-out panels |
| Sidebar | `sidebar.tsx` | Navigation sidebars |
| Skeleton | `skeleton.tsx` | Loading placeholders |
| Slider | `slider.tsx` | Range inputs |
| Switch | `switch.tsx` | Toggle switches |
| Table | `table.tsx` | Data tables |
| Tabs | `tabs.tsx` | Tabbed interfaces |
| Textarea | `textarea.tsx` | Multi-line inputs |
| Toast | `toast.tsx` | Toast notifications |
| Tooltip | `tooltip.tsx` | Hover tooltips |

---

## Icon Components

### Icons

**File**: `src/components/icons.tsx`

**Type**: Lucide React wrapper

**Usage**:
```typescript
import { Icons } from '@/components/icons';

<Icons.search className="h-5 w-5" />
<Icons.download className="h-5 w-5" />
<Icons.home className="h-5 w-5" />
```

**Available Icons**: All Lucide React icons are available through this wrapper

---

## Utility Components

### Skeleton

Loading placeholder component.

**File**: `src/components/ui/skeleton.tsx`

**Usage**:
```typescript
function CandidateSkeleton() {
  return (
    <div className="space-y-4">
      <Skeleton className="h-12 w-full" />
      <Skeleton className="h-4 w-3/4" />
      <Skeleton className="h-4 w-1/2" />
    </div>
  );
}
```

---

## Component Best Practices

### 1. Type Safety
Always define prop interfaces:
```typescript
interface ComponentProps {
  required: string;
  optional?: number;
  children: React.ReactNode;
}
```

### 2. Client vs Server Components
- Use `'use client'` only when necessary
- Server components by default for better performance
- Client components for interactivity

### 3. Accessibility
- Use Radix UI for accessible primitives
- Include proper ARIA labels
- Keyboard navigation support

### 4. Performance
- Memo for expensive computations
- useCallback for event handlers
- Lazy loading for large components

### 5. Styling
- Use Tailwind CSS classes
- Leverage cn() utility for conditional classes
- Maintain consistent spacing/sizing

---

**Document Version**: 1.0  
**Last Updated**: November 4, 2025  
**Maintained By**: Development Team
