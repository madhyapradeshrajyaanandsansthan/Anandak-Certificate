# API Documentation

## 📡 Overview

The Anandak Certificate Downloader uses Next.js API Routes to provide server-side functionality. This document details all available API endpoints, their request/response formats, and usage examples.

## Table of Contents
- [API Architecture](#api-architecture)
- [Endpoints](#endpoints)
- [Error Handling](#error-handling)
- [Rate Limiting](#rate-limiting)
- [Examples](#examples)

## API Architecture

### Technology Stack
- **Framework**: Next.js API Routes
- **Runtime**: Node.js Edge Runtime (where applicable)
- **Format**: JSON for request/response
- **Authentication**: Not required (public API)

### Base URL
```
Development: http://localhost:9002/api
Production: https://your-domain.com/api
```

## Endpoints

### 1. Transliteration API

Converts English text to Hindi (Devanagari script) using Google AI.

#### Endpoint
```
POST /api/transliterate
```

#### Request Headers
```http
Content-Type: application/json
```

#### Request Body
```json
{
  "text": "Rahul Sharma"
}
```

**Parameters**:
- `text` (string, required): The English text to transliterate
  - Min length: 1 character
  - Max length: 500 characters
  - Must be valid UTF-8

#### Response (Success)
```json
{
  "transliteration": "राहुल शर्मा",
  "original": "Rahul Sharma",
  "success": true
}
```

**Response Fields**:
- `transliteration` (string): Hindi transliteration of input text
- `original` (string): Original input text
- `success` (boolean): Operation status

#### Response (Error)
```json
{
  "error": "Invalid input text",
  "message": "Text parameter is required and must be a non-empty string",
  "success": false
}
```

**HTTP Status Codes**:
- `200`: Success
- `400`: Bad Request (invalid input)
- `500`: Internal Server Error (AI service failure)

#### Code Example

**JavaScript/TypeScript**:
```typescript
async function transliterateText(text: string): Promise<string> {
  try {
    const response = await fetch('/api/transliterate', {
      method: 'POST',
      headers: {
        'Content-Type': 'application/json',
      },
      body: JSON.stringify({ text }),
    });

    if (!response.ok) {
      throw new Error('Transliteration failed');
    }

    const data = await response.json();
    return data.transliteration;
  } catch (error) {
    console.error('Transliteration error:', error);
    return text; // Fallback to original text
  }
}

// Usage
const hindiName = await transliterateText('Priya Patel');
console.log(hindiName); // Output: प्रिया पटेल
```

**cURL**:
```bash
curl -X POST http://localhost:9002/api/transliterate \
  -H "Content-Type: application/json" \
  -d '{"text":"Ankit Singh"}'
```

#### Implementation Details

**File**: `src/app/api/transliterate/route.ts`

```typescript
import { NextRequest, NextResponse } from 'next/server';
import { geminiFlash15 } from '@/ai/genkit';
import { generate } from 'genkit';

export async function POST(request: NextRequest) {
  try {
    const { text } = await request.json();

    if (!text || typeof text !== 'string') {
      return NextResponse.json(
        { error: 'Invalid input', success: false },
        { status: 400 }
      );
    }

    const result = await generate({
      model: geminiFlash15,
      prompt: `Transliterate this to Hindi: ${text}`,
      config: { temperature: 0.1 },
    });

    return NextResponse.json({
      transliteration: result.text,
      original: text,
      success: true,
    });
  } catch (error) {
    return NextResponse.json(
      { error: 'Transliteration failed', success: false },
      { status: 500 }
    );
  }
}
```

**AI Model Configuration**:
- **Model**: Gemini 1.5 Flash
- **Temperature**: 0.1 (low for consistent translations)
- **Max Tokens**: Default (auto)
- **API Provider**: Google AI

#### Performance Considerations
- **Average Response Time**: 500-1500ms
- **Caching**: Consider implementing client-side cache for repeated names
- **Batch Processing**: For multiple transliterations, send separate requests
- **Error Handling**: Always implement fallback to original text

#### Rate Limits
- **Google AI Free Tier**: 60 requests per minute
- **Recommended**: Implement client-side debouncing
- **Best Practice**: Cache transliterations in localStorage

```typescript
// Example caching implementation
const transliterationCache = new Map<string, string>();

async function cachedTransliterate(text: string): Promise<string> {
  if (transliterationCache.has(text)) {
    return transliterationCache.get(text)!;
  }

  const result = await transliterateText(text);
  transliterationCache.set(text, result);
  return result;
}
```

## Server Actions

In addition to API routes, the application uses Next.js Server Actions for server-side data processing.

### loadCandidatesFromExcel

Loads candidate data from Excel file on the server.

#### Function Signature
```typescript
async function loadCandidatesFromExcel(
  filePath: string
): Promise<Candidate[]>
```

#### Location
`src/lib/excelDataReader.ts`

#### Usage
```typescript
import { loadCandidatesFromExcel } from '@/lib/excelDataReader';
import path from 'path';

const filePath = path.join(process.cwd(), 'src', 'data', 'CandidateData.xlsx');
const candidates = await loadCandidatesFromExcel(filePath);
```

#### Return Type
```typescript
interface Candidate {
  sNo: number;
  name: string;
  district: string;
  mobileNo: string;
  scores: {
    que1: number;
    que2: number;
    que3: number;
    que4: number;
    que5: number;
    que6: number;
  };
  totalScore: number;
  remarks: string;
}
```

#### Processing Logic
1. Reads Excel file from specified path
2. Skips first sheet (metadata/headers)
3. Processes remaining sheets (one per district)
4. Extracts candidate data from each row
5. Calculates total scores
6. Generates performance remarks
7. Returns array of all candidates

#### Remarks Calculation
```typescript
function determineRemarks(totalScore: number): string {
  if (totalScore >= 15) return "Excellent Performance";
  if (totalScore >= 9) return "Good Performance";
  return "Needs Improvement";
}
```

**Score Ranges**:
- **Excellent**: 15-18 points
- **Good**: 9-14 points
- **Needs Improvement**: 0-8 points

## Error Handling

### Standard Error Response Format
```json
{
  "error": "Error type",
  "message": "Detailed error description",
  "success": false,
  "timestamp": "2025-11-04T10:30:00.000Z"
}
```

### Common Error Codes

| Code | Meaning | Common Causes |
|------|---------|---------------|
| 400 | Bad Request | Invalid input, missing parameters |
| 401 | Unauthorized | Missing or invalid API key (if auth added) |
| 404 | Not Found | Invalid endpoint |
| 429 | Too Many Requests | Rate limit exceeded |
| 500 | Internal Server Error | Server-side failure |
| 503 | Service Unavailable | External service (Google AI) down |

### Error Handling Best Practices

```typescript
async function apiCall() {
  try {
    const response = await fetch('/api/endpoint', {
      method: 'POST',
      body: JSON.stringify(data),
    });

    if (!response.ok) {
      const error = await response.json();
      console.error('API Error:', error);
      
      // Handle specific error codes
      switch (response.status) {
        case 400:
          // Show user-friendly message
          showToast('Invalid input', 'error');
          break;
        case 500:
          // Retry logic
          await retryWithBackoff(apiCall);
          break;
        default:
          showToast('An error occurred', 'error');
      }
      
      return null;
    }

    return await response.json();
  } catch (error) {
    // Network errors
    console.error('Network error:', error);
    showToast('Connection failed', 'error');
    return null;
  }
}
```

## Rate Limiting

### Current Implementation
Currently, no server-side rate limiting is implemented. The application relies on:
- Google AI API rate limits (60 req/min free tier)
- Vercel serverless function limits
- Browser request throttling

### Recommended Client-Side Implementation

```typescript
// Debounce utility
function debounce<T extends (...args: any[]) => any>(
  func: T,
  wait: number
): (...args: Parameters<T>) => void {
  let timeout: NodeJS.Timeout | null = null;

  return function executedFunction(...args: Parameters<T>) {
    const later = () => {
      timeout = null;
      func(...args);
    };

    if (timeout) {
      clearTimeout(timeout);
    }
    timeout = setTimeout(later, wait);
  };
}

// Usage with transliteration
const debouncedTransliterate = debounce(
  async (text: string) => {
    const result = await transliterateText(text);
    setHindiText(result);
  },
  300 // 300ms delay
);
```

### Future Rate Limiting

Planned implementation using middleware:

```typescript
// middleware.ts
import { NextResponse } from 'next/server';
import type { NextRequest } from 'next/server';

const rateLimitMap = new Map<string, number[]>();

export function middleware(request: NextRequest) {
  const ip = request.ip ?? 'anonymous';
  const now = Date.now();
  const windowMs = 60000; // 1 minute
  const maxRequests = 100;

  const timestamps = rateLimitMap.get(ip) ?? [];
  const recentTimestamps = timestamps.filter(t => now - t < windowMs);

  if (recentTimestamps.length >= maxRequests) {
    return NextResponse.json(
      { error: 'Rate limit exceeded' },
      { status: 429 }
    );
  }

  recentTimestamps.push(now);
  rateLimitMap.set(ip, recentTimestamps);

  return NextResponse.next();
}

export const config = {
  matcher: '/api/:path*',
};
```

## Testing APIs

### Using VS Code REST Client

Create a file `test.http`:

```http
### Transliterate English to Hindi
POST http://localhost:9002/api/transliterate
Content-Type: application/json

{
  "text": "Rajesh Kumar"
}

### Transliterate with special characters
POST http://localhost:9002/api/transliterate
Content-Type: application/json

{
  "text": "Dr. Anjali Sharma, M.D."
}

### Invalid request (missing text)
POST http://localhost:9002/api/transliterate
Content-Type: application/json

{
  "invalid": "parameter"
}
```

### Using Postman

1. Create new request
2. Set method to POST
3. URL: `http://localhost:9002/api/transliterate`
4. Headers: `Content-Type: application/json`
5. Body (raw JSON):
```json
{
  "text": "Test Name"
}
```

### Automated Testing

```typescript
// __tests__/api/transliterate.test.ts
import { POST } from '@/app/api/transliterate/route';

describe('Transliteration API', () => {
  it('should transliterate English to Hindi', async () => {
    const request = new Request('http://localhost/api/transliterate', {
      method: 'POST',
      body: JSON.stringify({ text: 'Rahul' }),
    });

    const response = await POST(request);
    const data = await response.json();

    expect(data.success).toBe(true);
    expect(data.transliteration).toBeTruthy();
  });

  it('should handle invalid input', async () => {
    const request = new Request('http://localhost/api/transliterate', {
      method: 'POST',
      body: JSON.stringify({ invalid: 'param' }),
    });

    const response = await POST(request);
    expect(response.status).toBe(400);
  });
});
```

## Analytics Integration

### Vercel Analytics

Analytics are automatically tracked via the `<Analytics />` component in the layout.

**Tracked Events**:
- Page views
- Route changes
- Web vitals (CLS, FID, LCP, FCP, TTFB)

### Vercel Speed Insights

Performance metrics tracked via `<SpeedInsights />`:
- Time to First Byte (TTFB)
- First Contentful Paint (FCP)
- Largest Contentful Paint (LCP)
- First Input Delay (FID)
- Cumulative Layout Shift (CLS)

### Custom Event Tracking (Future)

```typescript
import { track } from '@vercel/analytics';

// Track certificate downloads
track('certificate_download', {
  candidateName: candidate.name,
  district: candidate.district,
  timestamp: new Date().toISOString(),
});

// Track search queries
track('search', {
  query: searchTerm,
  resultsCount: results.length,
});
```

## Security Considerations

### API Security Checklist

- [ ] **Input Validation**: All inputs validated and sanitized
- [ ] **CORS**: Configure allowed origins in production
- [ ] **Rate Limiting**: Implement request throttling
- [ ] **Authentication**: Add API keys for sensitive endpoints (future)
- [ ] **HTTPS Only**: Enforce HTTPS in production
- [ ] **Error Messages**: Don't expose sensitive information
- [ ] **Logging**: Log all API requests for auditing
- [ ] **Dependencies**: Keep packages updated

### Production Configuration

```typescript
// next.config.ts
const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: '/api/:path*',
        headers: [
          { key: 'Access-Control-Allow-Origin', value: 'https://yourdomain.com' },
          { key: 'Access-Control-Allow-Methods', value: 'GET,POST,OPTIONS' },
          { key: 'Access-Control-Allow-Headers', value: 'Content-Type' },
        ],
      },
    ];
  },
};
```

## Future API Endpoints (Planned)

### Certificate Verification
```
GET /api/verify/:certificateId
```

### Bulk Data Upload
```
POST /api/upload/candidates
```

### Statistics
```
GET /api/stats/district/:districtName
GET /api/stats/overall
```

### Admin Operations
```
POST /api/admin/refresh-data (Authentication required)
DELETE /api/admin/candidate/:id (Authentication required)
```

---

**Document Version**: 1.0  
**Last Updated**: November 4, 2025  
**Maintained By**: Development Team
