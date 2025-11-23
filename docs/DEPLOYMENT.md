# Deployment Guide

## 🚀 Deployment Overview

This guide covers deploying the Anandak Certificate Downloader to production environments, with primary focus on Vercel deployment (recommended) and alternative options.

## Table of Contents
- [Pre-Deployment Checklist](#pre-deployment-checklist)
- [Vercel Deployment](#vercel-deployment)
- [Alternative Platforms](#alternative-platforms)
- [Environment Configuration](#environment-configuration)
- [Performance Optimization](#performance-optimization)
- [Post-Deployment](#post-deployment)

---

## Pre-Deployment Checklist

### Code Preparation

- [ ] **All features tested locally**
  ```bash
  npm run dev
  # Test all functionality
  ```

- [ ] **TypeScript compilation successful**
  ```bash
  npm run typecheck
  # Should complete without errors
  ```

- [ ] **ESLint passes**
  ```bash
  npm run lint
  # Fix any issues
  ```

- [ ] **Production build works**
  ```bash
  npm run build
  npm start
  # Test at http://localhost:3000
  ```

- [ ] **Environment variables documented**
  - Create `.env.example` with placeholder values
  - Document required variables

- [ ] **Sensitive data removed**
  - No API keys in code
  - No hardcoded credentials
  - `.env.local` in `.gitignore`

### Data Preparation

- [ ] **Excel data file ready**
  - Located in `src/data/CandidateData.xlsx`
  - Properly formatted
  - Data validated

- [ ] **Images optimized**
  - Logos compressed
  - Proper formats (WebP, PNG)
  - Appropriate dimensions

### Configuration Files

- [ ] **`next.config.ts` optimized**
- [ ] **`package.json` dependencies updated**
- [ ] **`.gitignore` properly configured**

---

## Vercel Deployment

Vercel is the recommended platform for Next.js applications, offering seamless integration and optimal performance.

### Method 1: Git Integration (Recommended)

#### Step 1: Prepare Repository

```bash
# Ensure all changes are committed
git add .
git commit -m "chore: prepare for deployment"
git push origin main
```

#### Step 2: Connect to Vercel

1. **Visit Vercel**
   - Go to [vercel.com](https://vercel.com)
   - Sign up or log in with GitHub

2. **Import Project**
   - Click "Add New Project"
   - Select your repository: `ankits1802/MP-Certificate`
   - Click "Import"

3. **Configure Project**
   ```
   Framework Preset: Next.js
   Root Directory: ./
   Build Command: npm run build
   Output Directory: .next (default)
   Install Command: npm install
   ```

4. **Environment Variables**
   Add in Vercel dashboard:
   ```
   GOOGLE_GENAI_API_KEY=your_actual_api_key_here
   NODE_ENV=production
   ```

5. **Deploy**
   - Click "Deploy"
   - Wait for build to complete (2-5 minutes)
   - Get deployment URL: `https://your-project.vercel.app`

#### Step 3: Configure Custom Domain (Optional)

1. In Vercel dashboard, go to "Settings" → "Domains"
2. Add your domain: `anandak-certificates.com`
3. Configure DNS settings as instructed
4. Wait for SSL certificate (automatic)

### Method 2: Vercel CLI

```bash
# Install Vercel CLI globally
npm i -g vercel

# Login to Vercel
vercel login

# Deploy to preview
vercel

# Deploy to production
vercel --prod
```

### Automatic Deployments

Once connected, Vercel automatically deploys:
- **Production**: Every push to `main` branch
- **Preview**: Every push to other branches
- **Pull Requests**: Preview deployments for each PR

---

## Alternative Platforms

### Netlify

#### Step 1: Build Configuration

Create `netlify.toml`:
```toml
[build]
  command = "npm run build"
  publish = ".next"

[[plugins]]
  package = "@netlify/plugin-nextjs"
```

#### Step 2: Deploy

1. Connect repository on Netlify
2. Set build command: `npm run build`
3. Add environment variables
4. Deploy

### AWS Amplify

#### Step 1: Create `amplify.yml`

```yaml
version: 1
frontend:
  phases:
    preBuild:
      commands:
        - npm ci
    build:
      commands:
        - npm run build
  artifacts:
    baseDirectory: .next
    files:
      - '**/*'
  cache:
    paths:
      - node_modules/**/*
```

#### Step 2: Deploy via Console

1. Open AWS Amplify Console
2. Connect repository
3. Configure build settings
4. Add environment variables
5. Deploy

### Docker Deployment

#### Create `Dockerfile`

```dockerfile
# Dockerfile
FROM node:20-alpine AS base

# Install dependencies only when needed
FROM base AS deps
RUN apk add --no-cache libc6-compat
WORKDIR /app

COPY package*.json ./
RUN npm ci

# Rebuild the source code only when needed
FROM base AS builder
WORKDIR /app
COPY --from=deps /app/node_modules ./node_modules
COPY . .

RUN npm run build

# Production image
FROM base AS runner
WORKDIR /app

ENV NODE_ENV production

RUN addgroup --system --gid 1001 nodejs
RUN adduser --system --uid 1001 nextjs

COPY --from=builder /app/public ./public
COPY --from=builder --chown=nextjs:nodejs /app/.next/standalone ./
COPY --from=builder --chown=nextjs:nodejs /app/.next/static ./.next/static

USER nextjs

EXPOSE 3000

ENV PORT 3000

CMD ["node", "server.js"]
```

#### Build and Run

```bash
# Build image
docker build -t anandak-certificate .

# Run container
docker run -p 3000:3000 \
  -e GOOGLE_GENAI_API_KEY=your_key \
  anandak-certificate
```

### VPS/Self-Hosted

#### Using PM2

```bash
# Install PM2
npm install -g pm2

# Build application
npm run build

# Start with PM2
pm2 start npm --name "anandak-cert" -- start

# Save PM2 configuration
pm2 save

# Setup PM2 to start on boot
pm2 startup
```

#### Nginx Configuration

```nginx
# /etc/nginx/sites-available/anandak-cert
server {
    listen 80;
    server_name your-domain.com;

    location / {
        proxy_pass http://localhost:3000;
        proxy_http_version 1.1;
        proxy_set_header Upgrade $http_upgrade;
        proxy_set_header Connection 'upgrade';
        proxy_set_header Host $host;
        proxy_cache_bypass $http_upgrade;
    }
}
```

---

## Environment Configuration

### Required Environment Variables

```bash
# .env.production
GOOGLE_GENAI_API_KEY=your_google_ai_api_key
NODE_ENV=production
NEXT_PUBLIC_APP_URL=https://your-domain.com
```

### Optional Variables

```bash
# Analytics (automatically enabled on Vercel)
NEXT_PUBLIC_VERCEL_ANALYTICS_ID=auto

# Custom configuration
NEXT_PUBLIC_MAX_SEARCH_RESULTS=10
NEXT_PUBLIC_ENABLE_DEBUG=false
```

### Security Best Practices

1. **Never commit `.env` files**
   ```gitignore
   .env
   .env.local
   .env.production
   ```

2. **Use platform environment variables**
   - Vercel: Dashboard → Settings → Environment Variables
   - Netlify: Site settings → Build & deploy → Environment
   - AWS: Parameter Store or Secrets Manager

3. **Rotate API keys regularly**
   - Google AI API key should be rotated
   - Use separate keys for dev/prod

---

## Performance Optimization

### Build Optimization

#### 1. Enable Compression

In `next.config.ts`:
```typescript
const nextConfig: NextConfig = {
  compress: true,
  // ... other config
};
```

#### 2. Configure Image Optimization

```typescript
const nextConfig: NextConfig = {
  images: {
    formats: ['image/webp', 'image/avif'],
    deviceSizes: [640, 750, 828, 1080, 1200, 1920],
    imageSizes: [16, 32, 48, 64, 96, 128, 256],
    minimumCacheTTL: 60,
  },
};
```

#### 3. Enable SWC Minification

```typescript
const nextConfig: NextConfig = {
  swcMinify: true,
};
```

### Analytics Configuration

Already integrated in `src/app/layout.tsx`:

```typescript
import { Analytics } from '@vercel/analytics/react';
import { SpeedInsights } from '@vercel/speed-insights/next';

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        {children}
        <Analytics />
        <SpeedInsights />
      </body>
    </html>
  );
}
```

**Metrics Tracked**:
- Page views and unique visitors
- Core Web Vitals (LCP, FID, CLS, FCP, TTFB)
- Real user monitoring
- Geographic distribution

### Caching Strategy

#### 1. Static Assets

```typescript
// next.config.ts
const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: '/static/:path*',
        headers: [
          {
            key: 'Cache-Control',
            value: 'public, max-age=31536000, immutable',
          },
        ],
      },
    ];
  },
};
```

#### 2. API Routes

```typescript
// src/app/api/transliterate/route.ts
export async function POST(request: NextRequest) {
  const response = NextResponse.json(data);
  
  response.headers.set(
    'Cache-Control',
    'public, s-maxage=60, stale-while-revalidate=30'
  );
  
  return response;
}
```

### CDN Configuration

Vercel automatically provides CDN. For other platforms:

- **Cloudflare**: Add site to Cloudflare, configure DNS
- **AWS CloudFront**: Create distribution pointing to origin
- **Fastly**: Configure Fastly service

---

## Post-Deployment

### Verification Checklist

#### Functionality Tests
- [ ] Homepage loads correctly
- [ ] Search functionality works
- [ ] District filtering works
- [ ] Candidate selection works
- [ ] Certificate generation works
- [ ] All print modes function
- [ ] Hindi transliteration works
- [ ] Responsive on mobile
- [ ] Responsive on tablet
- [ ] Responsive on desktop

#### Performance Tests
- [ ] Lighthouse score > 90
- [ ] First Contentful Paint < 1.5s
- [ ] Largest Contentful Paint < 2.5s
- [ ] Total Blocking Time < 200ms
- [ ] Cumulative Layout Shift < 0.1

#### Security Tests
- [ ] HTTPS enabled
- [ ] No API keys in client code
- [ ] CSP headers configured
- [ ] XSS protection enabled

### Monitoring Setup

#### 1. Vercel Analytics

Access at: `https://vercel.com/[username]/[project]/analytics`

Monitor:
- Real-time visitors
- Top pages
- Traffic sources
- Geographic distribution

#### 2. Vercel Speed Insights

Access at: `https://vercel.com/[username]/[project]/speed-insights`

Monitor:
- Core Web Vitals
- Performance over time
- Device breakdown
- Geographic performance

#### 3. Error Tracking (Optional)

Integrate Sentry:

```bash
npm install @sentry/nextjs
```

```typescript
// sentry.client.config.ts
import * as Sentry from '@sentry/nextjs';

Sentry.init({
  dsn: process.env.NEXT_PUBLIC_SENTRY_DSN,
  environment: process.env.NODE_ENV,
});
```

### Continuous Monitoring

Set up alerts for:
- **Downtime**: Use UptimeRobot or Vercel monitoring
- **Performance degradation**: Speed Insights alerts
- **Error rate increase**: Sentry alerts
- **Traffic spikes**: Analytics notifications

---

## Rollback Procedure

### Vercel Rollback

1. **Via Dashboard**
   - Go to Deployments
   - Find previous working deployment
   - Click "Promote to Production"

2. **Via CLI**
   ```bash
   vercel rollback
   ```

### Git Rollback

```bash
# Revert to previous commit
git revert HEAD
git push origin main

# Or reset to specific commit
git reset --hard <commit-hash>
git push --force origin main
```

---

## Scaling Considerations

### Vercel Auto-Scaling

- Automatic serverless function scaling
- Global edge network
- No configuration needed

### Manual Scaling (VPS)

```bash
# PM2 cluster mode
pm2 start npm --name "anandak-cert" -i max -- start
```

### Load Balancing

For high traffic, consider:
- **Nginx load balancer**
- **AWS Application Load Balancer**
- **Cloudflare Load Balancing**

---

## Troubleshooting Deployment

### Build Failures

**Issue**: Build fails with TypeScript errors
```bash
# Solution
npm run typecheck
# Fix all type errors
```

**Issue**: Out of memory during build
```bash
# Solution: Increase Node memory
NODE_OPTIONS='--max-old-space-size=4096' npm run build
```

### Runtime Issues

**Issue**: API routes not working
- Check environment variables are set
- Verify API route file structure
- Check serverless function logs

**Issue**: Images not loading
- Verify image paths are correct
- Check `next.config.ts` image configuration
- Ensure images are in `public/` directory

### Performance Issues

**Issue**: Slow initial page load
- Enable compression
- Optimize images
- Check bundle size
- Enable caching

**Issue**: Slow API responses
- Implement caching
- Optimize database queries
- Use CDN for static assets

---

## Security Hardening

### Production Checklist

- [ ] HTTPS enforced
- [ ] Security headers configured
- [ ] CORS properly set
- [ ] Rate limiting enabled
- [ ] Input validation on all forms
- [ ] API keys in environment variables
- [ ] Dependencies updated
- [ ] Vulnerable packages removed

### Security Headers

```typescript
// next.config.ts
const nextConfig: NextConfig = {
  async headers() {
    return [
      {
        source: '/:path*',
        headers: [
          {
            key: 'X-DNS-Prefetch-Control',
            value: 'on'
          },
          {
            key: 'Strict-Transport-Security',
            value: 'max-age=63072000; includeSubDomains; preload'
          },
          {
            key: 'X-Frame-Options',
            value: 'SAMEORIGIN'
          },
          {
            key: 'X-Content-Type-Options',
            value: 'nosniff'
          },
          {
            key: 'Referrer-Policy',
            value: 'origin-when-cross-origin'
          }
        ],
      },
    ];
  },
};
```

---

## Maintenance

### Regular Updates

```bash
# Check for outdated packages
npm outdated

# Update dependencies
npm update

# Update Next.js
npm install next@latest react@latest react-dom@latest
```

### Backup Strategy

1. **Code**: Git repository (GitHub)
2. **Data**: Regular Excel file backups
3. **Configuration**: Document all environment variables

### Monitoring Schedule

- **Daily**: Check error logs
- **Weekly**: Review analytics
- **Monthly**: Performance audit
- **Quarterly**: Security audit

---

**Document Version**: 1.0  
**Last Updated**: November 4, 2025  
**Maintained By**: Development Team
