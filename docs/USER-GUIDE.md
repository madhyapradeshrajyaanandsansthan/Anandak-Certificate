# User Guide

## 👥 Anandak Certificate Downloader - User Guide

This guide explains how to use the Anandak Certificate Downloader system for different types of users.

## Table of Contents
- [For Candidates](#for-candidates)
- [For Administrators](#for-administrators)
- [Frequently Asked Questions](#frequently-asked-questions)
- [Troubleshooting](#troubleshooting)

---

## For Candidates

### Accessing the System

1. **Open the Website**
   - Visit: `https://your-deployment-url.vercel.app`
   - Or the custom domain provided by your institution

2. **System Requirements**
   - Any modern web browser (Chrome, Firefox, Safari, Edge)
   - Internet connection
   - JavaScript enabled

### Searching for Your Certificate

#### Method 1: Search by Name

1. **Locate the Search Box**
   - At the top of the page, you'll see a search input field
   - Placeholder text: "Search by name, district, or mobile"

2. **Enter Your Name**
   - Type your full name or partial name
   - Example: "Rahul" or "Rahul Sharma"

3. **View Suggestions**
   - As you type, matching candidates appear below
   - Suggestions show: Name, District, Mobile Number

4. **Select Your Profile**
   - Click on your name from the suggestions
   - Your candidate profile will display

#### Method 2: Search by Mobile Number

1. Enter your 10-digit mobile number in the search box
2. Example: `9876543210`
3. Your profile appears in suggestions
4. Click to select

#### Method 3: Filter by District

1. **Select District Filter**
   - Click the "Select District" dropdown
   - Choose your district from the list

2. **Browse Results**
   - All candidates from selected district appear
   - Use search box to narrow down further

3. **Find Your Name**
   - Scroll through the filtered list
   - Click on your name

### Understanding Your Results

Once you select your profile, you'll see:

#### 1. Candidate Information
```
Name: Your Full Name
District: Your District
Mobile: Your Mobile Number
```

#### 2. Assessment Scores

Six question scores displayed:
- **Question 1 (Gratitude/कृतज्ञता)**: Your score / 3
- **Question 2 (Resilience/लचीलापन)**: Your score / 3
- **Question 3 (Empathy/समानुभूति)**: Your score / 3
- **Question 4 (Sociability/सामाजिकता)**: Your score / 3
- **Question 5 (Social Cognition/सामाजिक बोध)**: Your score / 3
- **Question 6 (Courage/साहस)**: Your score / 3

**Total Score**: Sum of all six scores (Max: 18)

#### 3. Performance Graph

Interactive chart showing:
- **Blue Bars**: Your individual scores
- **Red Line**: District average
- **Green Line**: Overall average
- **Dotted Lines**: High scores (district and overall)

#### 4. Performance Remarks

Based on your total score:
- **Excellent Performance**: 15-18 points
- **Good Performance**: 9-14 points
- **Needs Improvement**: 0-8 points

### Downloading Your Certificate

1. **Click "View/Download Certificate" Button**
   - Located below your performance graph
   - Blue button with download icon

2. **Wait for Certificate Generation**
   - System translates your name to Hindi
   - Typically takes 1-3 seconds
   - "Preparing certificate..." message appears

3. **Certificate Page Loads**
   - Both English and Hindi certificates display
   - Shows your name, scores, and feedback

### Printing Your Certificate

On the certificate page, you have four options:

#### Option 1: Print Full Certificate
- Click "Print Full Certificate" (blue button)
- Prints both English and Hindi versions
- Recommended for official records

#### Option 2: Print English Only
- Click "Print English Only" (outline button)
- Prints only the English version
- Useful for standard documentation

#### Option 3: Print Hindi Only
- Click "Print Hindi Only" (outline button)
- Prints only the Hindi version
- Useful for regional requirements

#### Option 4: Save as PDF
When print dialog opens:
1. Select "Save as PDF" as printer
2. Click "Save"
3. Choose location on your computer
4. Click "Save" again

### Understanding Your Certificate

#### English Certificate Components

1. **Header**
   - Institutional logos (IIT-KGP and Anandak)
   - "Certificate of Participation"
   - Organization names

2. **Recipient Information**
   - "This is to certify that"
   - Your Name (Title Case)
   - State and District

3. **Assessment Details**
   - Date of certificate
   - Six trait scores with feedback
   - Each trait explained with context

4. **Final Assessment**
   - Overall performance summary
   - Personalized feedback based on scores

5. **Footer**
   - Signatures (placeholder)
   - Official seals

#### Hindi Certificate Components

Same structure as English, with:
- Hindi transliteration of your name
- Complete Hindi translations
- Hindi date format (Devanagari numerals)
- Hindi feedback text

### Tips for Best Results

#### Searching
- ✅ Use correct spelling of your name
- ✅ Try variations if not found (e.g., "Kumar" vs "Kumarr")
- ✅ Use mobile number for exact match
- ❌ Don't include titles (Dr., Mr., Mrs.)

#### Certificate Quality
- ✅ Use Chrome or Firefox for best print quality
- ✅ Select "Landscape" orientation for wider certificates
- ✅ Choose "Fit to Page" in print settings
- ✅ Use good quality paper (120 GSM recommended)

#### Saving Digital Copies
- ✅ Save as PDF for archival
- ✅ Take screenshot for quick sharing
- ✅ Keep multiple backups
- ✅ Note your scores for reference

---

## For Administrators

### Data Management

#### Updating Candidate Data

1. **Prepare Excel File**
   - File name: `CandidateData.xlsx`
   - Location: `src/data/`

2. **Excel Structure**
   ```
   Sheet 1: Metadata (skipped by system)
   Sheet 2: District 1 (e.g., "Bhopal")
   Sheet 3: District 2 (e.g., "Indore")
   ...and so on
   ```

3. **Required Columns**
   | Column | Description | Example |
   |--------|-------------|---------|
   | Name | Full name | Rahul Sharma |
   | Mobile | 10 digits | 9876543210 |
   | Q1 | Score (0-3) | 3 |
   | Q2 | Score (0-3) | 2 |
   | Q3 | Score (0-3) | 3 |
   | Q4 | Score (0-3) | 3 |
   | Q5 | Score (0-3) | 2 |
   | Q6 | Score (0-3) | 3 |

4. **Deploy Update**
   ```bash
   # Local testing
   npm run dev
   
   # Commit and push
   git add src/data/CandidateData.xlsx
   git commit -m "data: update candidate records"
   git push origin main
   
   # Vercel auto-deploys
   ```

#### Adding New Districts

1. Add new sheet to Excel file
2. Name sheet with district name
3. Follow same column structure
4. System automatically detects new district

#### Monitoring Usage

##### Vercel Analytics Dashboard

1. Log in to Vercel
2. Select project
3. Navigate to "Analytics" tab
4. View:
   - Total visitors
   - Page views
   - Top pages
   - Traffic sources
   - Geographic distribution

##### Speed Insights Dashboard

1. In Vercel, go to "Speed Insights"
2. Monitor:
   - Core Web Vitals
   - Performance Score
   - Real User Metrics
   - Device breakdown

### Common Administrative Tasks

#### Task 1: Add New Candidates

1. Open `CandidateData.xlsx`
2. Navigate to appropriate district sheet
3. Add new row with candidate data
4. Save file
5. Deploy update

#### Task 2: Correct Candidate Information

1. Locate candidate in Excel
2. Update incorrect information
3. Save and deploy
4. Verify on live site

#### Task 3: Remove Candidates

1. Delete row from Excel
2. Save file
3. Deploy update

#### Task 4: Bulk Updates

For large-scale changes:
1. Export current data
2. Use Excel formulas/scripts for bulk edits
3. Validate all data
4. Import updated data
5. Test locally before deploying

### System Maintenance

#### Regular Checks (Weekly)

- [ ] Verify site is accessible
- [ ] Check search functionality
- [ ] Test certificate generation
- [ ] Review error logs
- [ ] Check analytics for anomalies

#### Monthly Tasks

- [ ] Review performance metrics
- [ ] Update dependencies if needed
- [ ] Backup candidate data
- [ ] Check SSL certificate status
- [ ] Review and respond to user feedback

#### Quarterly Tasks

- [ ] Comprehensive security audit
- [ ] Performance optimization review
- [ ] Update documentation
- [ ] Review and update assessment criteria
- [ ] Plan feature enhancements

---

## Frequently Asked Questions

### For Candidates

**Q: I can't find my name. What should I do?**

A: Try these steps:
1. Check spelling variations
2. Search by mobile number
3. Filter by your district first
4. Contact your program administrator if still not found

**Q: My name is spelled incorrectly on the certificate. How can I fix it?**

A: Contact your program administrator with:
- Your mobile number
- Correct spelling of your name
- Screenshot of current certificate

**Q: Can I download my certificate multiple times?**

A: Yes! The system allows unlimited downloads. Your certificate data is always available.

**Q: Why is my Hindi name different from expected?**

A: The system uses AI translation. If pronunciation is significantly different, contact administrators for manual correction.

**Q: What if my score seems incorrect?**

A: Contact your assessment coordinator immediately with:
- Your name and mobile number
- Question numbers with concerns
- Any supporting documentation

**Q: Can I share my certificate on social media?**

A: Yes! You can:
1. Save as PDF and share
2. Take screenshot
3. Print and photograph

Always ensure image quality is good for verification.

**Q: Is there an expiry date for certificates?**

A: No, certificates remain valid indefinitely. Data remains accessible in the system.

**Q: What browser should I use?**

A: Any modern browser works:
- Google Chrome (recommended)
- Mozilla Firefox
- Safari (Mac/iOS)
- Microsoft Edge

**Q: Can I access this on my mobile phone?**

A: Yes! The system is fully responsive and works on:
- Smartphones (Android/iOS)
- Tablets
- Desktop computers

**Q: Do I need to create an account?**

A: No account needed! Simply search and download your certificate.

### For Administrators

**Q: How do I add new candidates after initial deployment?**

A: Update the Excel file and push to GitHub. Vercel auto-deploys within minutes.

**Q: Can I customize the certificate design?**

A: Yes, edit `src/components/certificate.tsx`. Requires development knowledge.

**Q: How do I handle large datasets (1000+ candidates)?**

A: The system handles this well. For 10,000+ consider database migration.

**Q: What if the transliteration API stops working?**

A: System falls back to English names. Check API key and Google AI service status.

**Q: How can I track who downloaded certificates?**

A: Currently not tracked. Consider adding custom analytics for this feature.

**Q: Can I export usage statistics?**

A: Yes, Vercel Analytics provides CSV exports.

**Q: What's the cost of running this system?**

A: 
- Vercel: Free for hobby projects, Pro plan for commercial use
- Google AI: Free tier (60 req/min), paid for higher usage
- Total: $0-50/month depending on traffic

**Q: How do I backup the entire system?**

A:
1. Code: Automatically backed up on GitHub
2. Data: Regular Excel file backups
3. Consider database backup if migrated

---

## Troubleshooting

### Common Issues and Solutions

#### Issue 1: "No candidates found"

**Symptoms**: Search returns no results

**Solutions**:
1. Check spelling
2. Try partial name
3. Use mobile number
4. Clear browser cache
5. Try different browser

#### Issue 2: Certificate not loading

**Symptoms**: Blank page or infinite loading

**Solutions**:
1. Check internet connection
2. Refresh the page (F5)
3. Clear browser cache
4. Try incognito/private mode
5. Check if ad-blocker is interfering

#### Issue 3: Hindi text not displaying correctly

**Symptoms**: Boxes or gibberish instead of Hindi

**Solutions**:
1. Ensure browser supports Devanagari fonts
2. Update browser to latest version
3. Install Hindi language support (Windows/Mac)

#### Issue 4: Print quality is poor

**Symptoms**: Blurry or pixelated certificate

**Solutions**:
1. Use Chrome or Firefox
2. Select "High quality" in print settings
3. Print at 100% scale
4. Use good quality printer and paper
5. Try "Save as PDF" first

#### Issue 5: Certificate data is outdated

**Symptoms**: Old information showing

**Solutions**:
1. Clear browser cache
2. Hard refresh (Ctrl+Shift+R)
3. Check if latest data was deployed
4. Contact administrator

#### Issue 6: Mobile layout broken

**Symptoms**: Text overlapping, buttons not clickable

**Solutions**:
1. Rotate device to portrait mode
2. Zoom out (pinch gesture)
3. Update browser
4. Try different browser app

#### Issue 7: Search is slow

**Symptoms**: Delay in showing suggestions

**Solutions**:
1. Check internet speed
2. Close unnecessary tabs
3. Restart browser
4. Clear cache
5. Try wired connection instead of WiFi

### Getting Help

#### For Candidates

Contact your program administrator with:
- Name and mobile number
- Description of issue
- Screenshots if possible
- Browser and device information

#### For Administrators

Technical support channels:
1. Check documentation in `docs/` folder
2. Review GitHub Issues
3. Consult development team
4. Check Vercel support docs

---

## Glossary

**Candidate**: An individual who completed the Anandak assessment

**District**: Administrative region in Madhya Pradesh

**Assessment**: The 6-question evaluation measuring various traits

**Transliteration**: Converting English text to Hindi script

**Certificate**: Official document certifying assessment completion

**Core Web Vitals**: Performance metrics (LCP, FID, CLS)

**Server-Side Rendering**: Page generation on server before sending to browser

**API**: Application Programming Interface for system communication

**Excel Sheet**: Data file containing candidate information

**Vercel**: Cloud platform hosting the application

---

## Appendix

### Keyboard Shortcuts

| Shortcut | Action |
|----------|--------|
| `/` | Focus search box |
| `Esc` | Clear search / Close modal |
| `Ctrl+P` | Print page |
| `F5` | Refresh page |
| `Ctrl+Shift+R` | Hard refresh (clear cache) |

### Score Interpretation Guide

#### Individual Question Scores
- **3**: Excellent understanding
- **2**: Good understanding
- **1**: Basic understanding
- **0**: Needs improvement

#### Total Score Ranges
- **15-18**: Outstanding performance
- **12-14**: Very good performance
- **9-11**: Good performance
- **6-8**: Satisfactory performance
- **0-5**: Needs significant improvement

### Assessment Traits Explained

1. **Gratitude (कृतज्ञता)**: Appreciation and thankfulness
2. **Resilience (लचीलापन)**: Ability to recover from difficulties
3. **Empathy (समानुभूति)**: Understanding others' feelings
4. **Sociability (सामाजिकता)**: Comfort in social situations
5. **Social Cognition (सामाजिक बोध)**: Understanding social dynamics
6. **Courage (साहस)**: Bravery and confidence

---

**Document Version**: 1.0  
**Last Updated**: November 4, 2025  
**For Support**: Contact your program administrator
