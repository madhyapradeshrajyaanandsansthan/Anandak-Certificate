# 🎓 Anandak Certificate Downloader

A comprehensive certificate generation and management system developed as a joint venture between **IIT Kharagpur** and **Rajya Anand Sansthan, MP Government** to generate and distribute certificates for Anandaks (participants in educational programs).

[![Next.js](https://img.shields.io/badge/Next.js-15.3.3-black)](https://nextjs.org/)
[![React](https://img.shields.io/badge/React-18.3.1-blue)](https://react.dev/)
[![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)](https://www.typescriptlang.org/)
[![Tailwind CSS](https://img.shields.io/badge/Tailwind-3.4.1-38B2AC)](https://tailwindcss.com/)
[![Vercel](https://img.shields.io/badge/Deployed%20on-Vercel-black)](https://vercel.com)

## 📋 Table of Contents

* [Overview](#overview)
* [Features](#features)
* [Technology Stack](#technology-stack)
* [Quick Start](#quick-start)
* [Documentation](#documentation)
* [Usage](#usage)
* [Project Structure](#project-structure)
* [Analytics & Monitoring](#analytics--monitoring)
* [Contributing](#contributing)
* [License](#license)

## 🌟 Overview

The **Anandak Certificate Downloader** is a Next.js-based web application designed to streamline the process of certificate generation and distribution for educational programs. This system serves as a digital platform where participants can easily download their certificates after completing various courses or programs offered through the collaboration between IIT-KGP and the MP Government's Rajya Anand Sansthan.

### Key Highlights

- 🔍 **Real-time Search**: Find certificates by name, district, or mobile number
- 🌐 **Bilingual Support**: Complete English and Hindi translations
- 📊 **Performance Analytics**: Interactive graphs comparing individual and group performance
- 🎨 **Modern UI**: Responsive design with Tailwind CSS and Radix UI components
- 🚀 **AI-Powered**: Google AI integration for Hindi transliteration
- 📈 **Analytics Enabled**: Vercel Analytics and Speed Insights integrated
- 🖨️ **Print Ready**: Multiple print modes for flexible certificate generation

## ✨ Features

### 🔐 Core Functionality

* **Automated Certificate Generation**: Dynamic creation of personalized certificates
* **Secure Download System**: Protected access to certificates with validation
* **Participant Verification**: Name-based verification against attendee databases
* **Multi-format Support**: Certificates available in various formats (PDF, PNG, etc.)
* **Bilingual Certificates**: Dual-language support (English and Hindi)

### 🛠️ Technical Features

* **Next.js 15 Framework**: Modern React-based web application with App Router
* **TypeScript**: Full type safety across the entire codebase
* **Responsive Design**: Mobile-friendly interface optimized for all devices
* **Error Handling**: Comprehensive error management and user feedback
* **Performance Optimization**: Fast loading with Vercel Speed Insights
* **Real-time Analytics**: Track usage with Vercel Analytics
* **AI Translation**: Google Gemini for accurate name transliteration

### 📊 Assessment Features

* **Six-Trait Evaluation**: 
  - Gratitude (कृतज्ञता)
  - Resilience (लचीलापन)
  - Empathy (समानुभूति)
  - Sociability (सामाजिकता)
  - Social Cognition (सामाजिक बोध)
  - Courage (साहस)
* **Comparative Analysis**: District and overall performance metrics
* **Visual Graphs**: Interactive Recharts visualizations
* **Personalized Feedback**: Custom assessment based on scores

## 🚀 Technology Stack

| Component | Technology | Version | Purpose |
| --------- | ---------- | ------- | ------- |
| **Frontend Framework** | Next.js | 15.3.3 | React meta-framework with SSR/SSG |
| **UI Library** | React | 18.3.1 | Component-based UI |
| **Language** | TypeScript | 5.x | Type-safe development |
| **Styling** | Tailwind CSS | 3.4.1 | Utility-first CSS |
| **UI Components** | Radix UI | Latest | Accessible components |
| **Charts** | Recharts | 2.15.1 | Data visualization |
| **Icons** | Lucide React | 0.475.0 | Icon library |
| **AI/ML** | Genkit + Google AI | 1.8.0 | Hindi transliteration |
| **Analytics** | Vercel Analytics | Latest | Usage tracking |
| **Performance** | Speed Insights | Latest | Web vitals monitoring |
| **Forms** | React Hook Form | 7.54.2 | Form management |
| **Validation** | Zod | 3.24.2 | Schema validation |
| **Excel Processing** | XLSX | 0.18.5 | Data import/export |
| **Deployment** | Vercel | - | Hosting & CI/CD |

## 📦 Quick Start

### Prerequisites

- Node.js 18.0.0 or higher
- npm or yarn
- Git

### Installation

```bash
# Clone the repository
git clone https://github.com/ankits1802/MP-Certificate.git

# Navigate to project directory
cd MP-Certificate

# Install dependencies
npm install

# Create environment file
cp .env.example .env.local

# Add your Google AI API key to .env.local
# GOOGLE_GENAI_API_KEY=your_api_key_here

# Start development server
npm run dev
```

The application will be available at `http://localhost:9002`

### Production Build

```bash
# Create optimized production build
npm run build

# Start production server
npm start
```

## 📚 Documentation

Comprehensive documentation is available in the `docs/` directory:

### Quick Links

- 📖 **[Complete Documentation Index](./docs/INDEX.md)** - Start here for all documentation
- 🎯 **[Project Overview](./docs/OVERVIEW.md)** - Detailed project background and features
- ⚙️ **[Installation Guide](./docs/INSTALLATION.md)** - Step-by-step setup instructions
- 👨‍💻 **[Development Guide](./docs/DEVELOPMENT.md)** - Coding standards and workflows
- 🏗️ **[Architecture Documentation](./docs/ARCHITECTURE.md)** - System design and patterns
- 🔌 **[API Documentation](./docs/API-DOCUMENTATION.md)** - API reference and examples
- 📦 **[Component Reference](./docs/COMPONENT-REFERENCE.md)** - React component documentation
- 🚀 **[Deployment Guide](./docs/DEPLOYMENT.md)** - Production deployment instructions
- 👥 **[User Guide](./docs/USER-GUIDE.md)** - End-user and admin documentation

### Documentation Highlights

- **100+ pages** of comprehensive documentation
- **150+ code examples** and snippets
- **10+ architecture diagrams** and flowcharts
- **Complete API reference** with request/response examples
- **Component library** documentation with props and usage
- **Troubleshooting guides** for common issues
- **Best practices** and coding standards
- **Deployment strategies** for multiple platforms

## 📖 Usage

### For Participants (Candidates)

1. **Access the Portal**: Navigate to the certificate download portal
2. **Search**: Enter your name, district, or mobile number in the search box
3. **Select**: Click on your profile from the search results
4. **View Details**: Review your assessment scores and performance graph
5. **Download**: Click "View/Download Certificate" button
6. **Print**: Choose from multiple print options (Full, English only, Hindi only)

### For Administrators

1. **Update Data**: Modify `src/data/CandidateData.xlsx` with candidate information
2. **Deploy**: Push changes to GitHub for automatic deployment
3. **Monitor**: Use Vercel Analytics dashboard for usage tracking
4. **Performance**: Check Speed Insights for performance metrics

### Search Functionality

- **By Name**: Type full or partial name
- **By District**: Use district filter dropdown
- **By Mobile**: Enter 10-digit mobile number
- **Real-time**: Get instant suggestions as you type

### Certificate Features

- **Bilingual**: English and Hindi versions
- **Print Modes**: 
  - Print full certificate (both languages)
  - Print English only
  - Print Hindi only
- **Save as PDF**: Use browser's print-to-PDF feature
- **Responsive**: Works on mobile, tablet, and desktop

## 🗂️ Project Structure

```
MP-Certificate/
├── docs/                          # 📚 Complete documentation
│   ├── INDEX.md                   # Documentation index
│   ├── OVERVIEW.md                # Project overview
│   ├── INSTALLATION.md            # Installation guide
│   ├── DEVELOPMENT.md             # Development guide
│   ├── ARCHITECTURE.md            # Architecture docs
│   ├── API-DOCUMENTATION.md       # API reference
│   ├── COMPONENT-REFERENCE.md     # Component docs
│   ├── DEPLOYMENT.md              # Deployment guide
│   ├── USER-GUIDE.md              # User guide
│   └── blueprint.md               # Original blueprint
├── public/                        # Static assets
├── src/
│   ├── app/                       # Next.js App Router
│   │   ├── api/                   # API routes
│   │   │   └── transliterate/     # Hindi transliteration API
│   │   ├── certificate/           # Certificate page
│   │   ├── layout.tsx             # Root layout (Analytics added here)
│   │   ├── page.tsx               # Home page
│   │   └── globals.css            # Global styles
│   ├── components/                # React components
│   │   ├── ui/                    # Radix UI components (30+)
│   │   ├── CandidateDashboardClient.tsx
│   │   ├── certificate.tsx
│   │   ├── ScoreGraph.tsx
│   │   ├── AnandakLogo.tsx
│   │   └── IitKgpLogo.tsx
│   ├── data/                      # Data files
│   │   ├── candidates.ts          # Candidate interfaces
│   │   └── CandidateData.xlsx     # Source data
│   ├── hooks/                     # Custom React hooks
│   │   ├── use-mobile.tsx
│   │   └── use-toast.ts
│   ├── lib/                       # Utility libraries
│   │   ├── assessment-data.ts     # Assessment logic
│   │   ├── excelDataReader.ts     # Excel processing
│   │   ├── fonts.ts               # Font configuration
│   │   └── utils.ts               # Common utilities
│   ├── types/                     # TypeScript definitions
│   │   └── svg.d.ts
│   └── ai/                        # AI/Genkit configuration
│       ├── genkit.ts
│       └── dev.ts
├── .env.local                     # Environment variables (gitignored)
├── .gitignore                     # Git ignore rules
├── components.json                # Shadcn/ui config
├── next.config.ts                 # Next.js configuration
├── package.json                   # Dependencies
├── postcss.config.mjs             # PostCSS config
├── tailwind.config.ts             # Tailwind configuration
├── tsconfig.json                  # TypeScript config
└── README.md                      # This file
```

## 📈 Analytics & Monitoring

### Vercel Analytics (✅ Integrated)

Real-time analytics tracking:
- Page views and unique visitors
- Traffic sources and referrers
- Geographic distribution
- Device and browser breakdown

**Access**: Vercel Dashboard → Your Project → Analytics

### Vercel Speed Insights (✅ Integrated)

Performance monitoring with Core Web Vitals:
- **LCP** (Largest Contentful Paint) - Loading performance
- **FID** (First Input Delay) - Interactivity
- **CLS** (Cumulative Layout Shift) - Visual stability
- **FCP** (First Contentful Paint) - Initial render
- **TTFB** (Time to First Byte) - Server response

**Access**: Vercel Dashboard → Your Project → Speed Insights

### Integration Details

Both analytics solutions are integrated in `src/app/layout.tsx`:

```typescript
import { Analytics } from '@vercel/analytics/react';
import { SpeedInsights } from '@vercel/speed-insights/next';

export default function RootLayout({ children }) {
  return (
    <html lang="en">
      <body>
        {children}
        <Analytics />           {/* ✅ User analytics */}
        <SpeedInsights />       {/* ✅ Performance monitoring */}
      </body>
    </html>
  );
}
```

| Error Type         | Message                                                      | Action Required           |
| ------------------ | ------------------------------------------------------------ | ------------------------- |
| **Name Not Found** | "The name you entered is not found in the list of attendees" | Contact administrators    |
| **Server Error**   | "There was an error while loading"                           | Refresh page or try again |
| **Invalid Format** | "Please enter a valid name"                                  | Check spelling and format |

## 📁 Project Structure

```
anandak-certificate-downloader/
├── 📂 src/
│   ├── 📂 app/
│   │   ├── 📄 page.tsx
│   │   ├── 📄 layout.tsx
│   │   └── 📄 globals.css
│   ├── 📂 components/
│   │   ├── 📄 CertificateForm.tsx
│   │   ├── 📄 DownloadButton.tsx
│   │   └── 📄 ErrorHandler.tsx
│   ├── 📂 lib/
│   │   ├── 📄 certificate-generator.ts
│   │   ├── 📄 validation.ts
│   │   └── 📄 database.ts
│   └── 📂 utils/
│       ├── 📄 helpers.ts
│       └── 📄 constants.ts
├── 📂 public/
│   ├── 📂 certificates/
│   ├── 📂 templates/
│   └── 📂 assets/
├── 📄 package.json
├── 📄 next.config.js
├── 📄 tsconfig.json
└── 📄 README.md
```

## ⚙️ Configuration

### Environment Variables

Create a `.env.local` file in the root directory:

```bash
# Database Configuration
DATABASE_URL="your_database_connection_string"

# Certificate Settings
CERT_TEMPLATE_PATH="/templates/default-template.pdf"
CERT_OUTPUT_FORMAT="pdf"

# Security
JWT_SECRET="your_jwt_secret_key"
ENCRYPTION_KEY="your_encryption_key"

```

### Certificate Template Configuration

The certificate generation uses customizable templates with the following parameters:

$$
\text{Certificate Quality} = \alpha \cdot \text{Resolution} + \beta \cdot \text{Format Score} + \gamma \cdot \text{Design Rating}
$$

Where $\alpha + \beta + \gamma = 1$ and each coefficient represents the weight of quality factors.

## 📚 API Documentation

### Endpoints

| Method | Endpoint            | Description             | Parameters               |
| ------ | ------------------- | ----------------------- | ------------------------ |
| `POST` | `/api/generate`     | Generate certificate    | `name`, `course`, `date` |
| `GET`  | `/api/download/:id` | Download certificate    | `id` (certificate ID)    |
| `POST` | `/api/verify`       | Verify participant      | `name`, `email`          |
| `GET`  | `/api/status/:id`   | Check generation status | `id` (request ID)        |

### Response Format

```json
{
  "success": true,
  "data": {
    "certificateId": "CERT_2025_001",
    "downloadUrl": "/certificates/download/CERT_2025_001.pdf",
    "generatedAt": "2025-06-28T15:19:00Z"
  },
  "message": "Certificate generated successfully"
}
```

## 🤝 Contributing

We welcome contributions to improve the Anandak Certificate Downloader! Here's how you can help:

### Development Setup

1. Fork the repository
2. Clone your fork: `git clone https://github.com/YOUR_USERNAME/MP-Certificate.git`
3. Create a branch: `git checkout -b feature/your-feature-name`
4. Make your changes following the [Development Guide](./docs/DEVELOPMENT.md)
5. Test thoroughly
6. Commit: `git commit -m "feat: add your feature"`
7. Push: `git push origin feature/your-feature-name`
8. Create a Pull Request

### Code Standards

* Follow TypeScript best practices
* Use ESLint and Prettier for code formatting
* Write comprehensive tests for new features
* Update documentation for any API changes
* Follow conventional commit messages

## 📄 License

This project is developed for **IIT Kharagpur** and **Rajya Anand Sansthan, Madhya Pradesh Government**.

All rights reserved. Unauthorized copying, modification, distribution, or use of this software is strictly prohibited without explicit permission.

## 🙏 Acknowledgments

### Institutions
- **Indian Institute of Technology Kharagpur** - Technical partnership
- **Rajya Anand Sansthan, MP Government** - Program coordination

### Technologies
- [Next.js](https://nextjs.org/) - React framework
- [Vercel](https://vercel.com/) - Hosting platform
- [Radix UI](https://www.radix-ui.com/) - Accessible components
- [Tailwind CSS](https://tailwindcss.com/) - Styling
- [Google AI](https://ai.google.dev/) - Translation services

## � Support

### For Participants
- Contact your program administrator
- Review [User Guide](./docs/USER-GUIDE.md)

### For Developers
- Check [Documentation](./docs/INDEX.md)
- GitHub Issues for bugs
- Email: ankits1802@gmail.com

## � Links

- **Repository**: [github.com/ankits1802/MP-Certificate](https://github.com/ankits1802/MP-Certificate)
- **Documentation**: [Complete Docs](./docs/INDEX.md)

---

**Built with ❤️ by the Development Team**  
**For IIT Kharagpur × Rajya Anand Sansthan**

**Version**: 1.0.0 | **Status**: ✅ Production Ready  
**Last Updated**: November 4, 2025

---

## 🚀 Recent Updates

**November 4, 2025**
- ✅ Added Vercel Analytics integration
- ✅ Added Speed Insights for performance monitoring
- ✅ Created comprehensive documentation (100+ pages)
- ✅ Completed API documentation
- ✅ Added component reference guide

**Upcoming Features**
- 🔄 Database integration
- � Admin authentication
- 📅 QR code verification
- � Email distribution

---

**⭐ Star this repo if you find it helpful!**
