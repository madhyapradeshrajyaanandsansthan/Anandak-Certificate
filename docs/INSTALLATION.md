# Installation Guide

## 📋 Prerequisites

Before installing the Anandak Certificate Downloader, ensure your system meets the following requirements:

### System Requirements

#### Hardware
- **CPU**: Modern multi-core processor (Intel i5/AMD Ryzen 5 or better)
- **RAM**: Minimum 4GB (8GB recommended)
- **Storage**: 500MB free space for project files
- **Internet**: Stable connection for package downloads

#### Software
- **Operating System**: 
  - Windows 10/11
  - macOS 10.15+
  - Linux (Ubuntu 20.04+, Debian, Fedora, etc.)
- **Node.js**: Version 18.0.0 or higher (20.x LTS recommended)
- **npm**: Version 9.0.0 or higher (comes with Node.js)
- **Git**: Latest stable version

### Optional Tools
- **VS Code**: Recommended IDE with extensions:
  - ESLint
  - Prettier
  - Tailwind CSS IntelliSense
  - TypeScript and JavaScript Language Features
- **Postman**: For API testing
- **Chrome DevTools**: For debugging

## 🚀 Installation Steps

### Step 1: Install Node.js

#### Windows
1. Download Node.js from [nodejs.org](https://nodejs.org/)
2. Run the installer (`.msi` file)
3. Follow the installation wizard
4. Verify installation:
```cmd
node --version
npm --version
```

#### macOS
```bash
# Using Homebrew
brew install node

# Verify installation
node --version
npm --version
```

#### Linux (Ubuntu/Debian)
```bash
# Using NodeSource repository
curl -fsSL https://deb.nodesource.com/setup_20.x | sudo -E bash -
sudo apt-get install -y nodejs

# Verify installation
node --version
npm --version
```

### Step 2: Install Git

#### Windows
1. Download Git from [git-scm.com](https://git-scm.com/)
2. Run the installer
3. Use default settings (or customize as needed)
4. Verify:
```cmd
git --version
```

#### macOS
```bash
# Using Homebrew
brew install git

# Verify
git --version
```

#### Linux
```bash
# Ubuntu/Debian
sudo apt-get update
sudo apt-get install git

# Verify
git --version
```

### Step 3: Clone the Repository

```bash
# Navigate to your preferred directory
cd your-workspace-folder

# Clone the repository
git clone https://github.com/ankits1802/MP-Certificate.git

# Navigate into the project
cd MP-Certificate
```

### Step 4: Install Project Dependencies

```bash
# Install all npm packages
npm install

# This will install:
# - Next.js and React
# - TypeScript
# - Tailwind CSS
# - Radix UI components
# - Recharts
# - Excel processing libraries
# - AI/Genkit packages
# - Vercel Analytics & Speed Insights
# - And all other dependencies
```

**Note**: Installation may take 3-5 minutes depending on your internet speed.

### Step 5: Environment Configuration

#### Create Environment File

Create a `.env.local` file in the project root:

```bash
# Windows
copy .env.example .env.local

# macOS/Linux
cp .env.example .env.local
```

If `.env.example` doesn't exist, create `.env.local` manually:

```env
# Google AI API Key (for transliteration)
GOOGLE_GENAI_API_KEY=your_api_key_here

# Optional: Analytics Configuration
NEXT_PUBLIC_ANALYTICS_ID=your_analytics_id

# Optional: Environment
NODE_ENV=development
```

#### Get Google AI API Key

1. Visit [Google AI Studio](https://makersuite.google.com/app/apikey)
2. Sign in with your Google account
3. Create a new API key
4. Copy the key and paste it in `.env.local`

### Step 6: Prepare Data Files

#### Excel Data Setup

1. Navigate to `src/data/` directory
2. Place your candidate data Excel file named `CandidateData.xlsx`
3. **File Structure Requirements**:
   - First sheet: Can be metadata/headers (will be skipped)
   - Subsequent sheets: One per district
   - Sheet name should be the district name

#### Excel Format Example

**Sheet Name**: Bhopal

| Name | Mobile | Q1 | Q2 | Q3 | Q4 | Q5 | Q6 |
|------|--------|----|----|----|----|----|----|
| Rahul Sharma | 9876543210 | 3 | 2 | 3 | 3 | 2 | 3 |
| Priya Patel | 9876543211 | 2 | 3 | 2 | 3 | 3 | 2 |

**Required Columns**:
- **Name**: Candidate's full name
- **Mobile**: 10-digit mobile number
- **Q1-Q6**: Question scores (0-3 scale)

### Step 7: Verify Installation

```bash
# Run the development server
npm run dev
```

You should see output similar to:
```
▲ Next.js 15.3.3
- Local:        http://localhost:9002
- Network:      http://192.168.1.x:9002

✓ Ready in 3.2s
```

Open your browser and navigate to `http://localhost:9002`

## 🔧 Configuration Options

### Port Configuration

To change the development port, edit `package.json`:

```json
{
  "scripts": {
    "dev": "next dev --turbopack --port 9002 --hostname 0.0.0.0"
  }
}
```

Change `9002` to your preferred port.

### Tailwind CSS Configuration

The project has two Tailwind config files:
- `tailwind.config.ts` (root level)
- `src/tailwind.config.ts` (source level)

Customize colors, fonts, and breakpoints in these files.

### TypeScript Configuration

Adjust TypeScript settings in `tsconfig.json`:

```json
{
  "compilerOptions": {
    "strict": true,
    "esModuleInterop": true,
    "skipLibCheck": true,
    "forceConsistentCasingInFileNames": true
  }
}
```

## 🧪 Testing the Installation

### 1. Check Homepage
- Visit `http://localhost:9002`
- Should see the Anandak Certificate Downloader interface

### 2. Test Search Functionality
- Type a name in the search box
- Verify autocomplete suggestions appear

### 3. Test Certificate Generation
- Select a candidate
- Click "View/Download Certificate"
- Verify certificate page loads

### 4. Test Print Functionality
- On certificate page, try print buttons
- Verify different print modes work

## 🐛 Troubleshooting

### Common Issues and Solutions

#### Issue 1: Port Already in Use
```
Error: listen EADDRINUSE: address already in use :::9002
```

**Solution**:
```bash
# Find and kill the process using the port
# Windows
netstat -ano | findstr :9002
taskkill /PID <process_id> /F

# macOS/Linux
lsof -ti:9002 | xargs kill -9
```

#### Issue 2: Module Not Found
```
Error: Cannot find module 'xxx'
```

**Solution**:
```bash
# Clear node_modules and reinstall
rm -rf node_modules package-lock.json
npm install
```

#### Issue 3: Excel File Not Loading
```
Warning: File not found: CandidateData.xlsx
```

**Solution**:
- Ensure `CandidateData.xlsx` is in `src/data/` directory
- Check file name spelling (case-sensitive on Linux/macOS)
- Verify file permissions

#### Issue 4: TypeScript Errors
```
Type error: Cannot find name 'xxx'
```

**Solution**:
```bash
# Clear TypeScript cache
npm run typecheck

# If persists, restart TS server in VS Code
# Press Ctrl+Shift+P > "TypeScript: Restart TS Server"
```

#### Issue 5: Tailwind Styles Not Applying

**Solution**:
```bash
# Rebuild the project
npm run build
npm run dev
```

#### Issue 6: API Key Not Working

**Solution**:
- Verify `.env.local` is in project root
- Restart the development server after adding API key
- Check API key validity in Google AI Studio
- Ensure no extra spaces in the key

### Performance Issues

If the app runs slowly:

1. **Clear Browser Cache**
   - Hard reload: `Ctrl+Shift+R` (Windows/Linux) or `Cmd+Shift+R` (macOS)

2. **Disable Browser Extensions**
   - Test in incognito/private mode

3. **Check Node.js Version**
   ```bash
   node --version
   # Should be 18.0.0 or higher
   ```

4. **Increase Node.js Memory** (for large datasets)
   ```json
   // package.json
   {
     "scripts": {
       "dev": "NODE_OPTIONS='--max-old-space-size=4096' next dev --turbopack --port 9002"
     }
   }
   ```

## 📦 Building for Production

### Development Build
```bash
npm run dev
```

### Production Build
```bash
# Create optimized production build
npm run build

# Start production server
npm start
```

### Type Checking
```bash
npm run typecheck
```

### Linting
```bash
npm run lint
```

## 🔄 Updating the Project

### Update Dependencies
```bash
# Check for outdated packages
npm outdated

# Update all packages
npm update

# Update specific package
npm install package-name@latest
```

### Pull Latest Changes
```bash
# Fetch and merge latest changes
git pull origin main

# Reinstall dependencies if package.json changed
npm install
```

## 🌐 Deployment

### Vercel (Recommended)

1. Install Vercel CLI:
```bash
npm i -g vercel
```

2. Deploy:
```bash
vercel
```

3. Follow the prompts to deploy

### Environment Variables for Production

In Vercel dashboard, add:
- `GOOGLE_GENAI_API_KEY`
- Any other environment variables

### Alternative Deployment Options

- **Netlify**: Connect Git repository
- **AWS Amplify**: Use the AWS console
- **Docker**: Use the provided Dockerfile (if available)

## 📚 Additional Resources

- [Next.js Documentation](https://nextjs.org/docs)
- [React Documentation](https://react.dev)
- [Tailwind CSS Documentation](https://tailwindcss.com/docs)
- [TypeScript Documentation](https://www.typescriptlang.org/docs)

## ✅ Installation Checklist

- [ ] Node.js 18+ installed
- [ ] Git installed
- [ ] Repository cloned
- [ ] Dependencies installed (`npm install`)
- [ ] `.env.local` file created
- [ ] Google AI API key configured
- [ ] Excel data file placed in `src/data/`
- [ ] Development server runs (`npm run dev`)
- [ ] Homepage loads successfully
- [ ] Search functionality works
- [ ] Certificate generation works
- [ ] Analytics and Speed Insights configured

---

**Need Help?** Open an issue on GitHub or contact the development team.

**Document Version**: 1.0  
**Last Updated**: November 4, 2025
