# 🚀 Setup Guide - Marie Antoinette Research Workflow

## 📋 **Prerequisites**

Before setting up this workflow, ensure you have:
- **n8n instance** (self-hosted or cloud)
- **Notion account** with API access
- **Google Cloud Console** account
- **Anthropic API** account
- **Basic understanding** of workflow automation

---

## 🔧 **Step 1: API Credentials Setup**

### **1.1 Anthropic Claude AI**
```bash
# Sign up at: https://console.anthropic.com/
# Navigate to: API Keys → Create Key

Required Information:
├── API Key: sk-ant-api03-xxxxx
└── Model Access: claude-3-sonnet-20240229
```

**n8n Configuration:**
1. Go to **Settings → Credentials**
2. Click **+ Add Credential**
3. Select **Anthropic API**
4. Enter your API key
5. Test connection

### **1.2 Google APIs (Search + YouTube)**
```bash
# Go to: https://console.cloud.google.com/
# Create new project: "Marie-Antoinette-Research"
# Enable APIs:
#   - Custom Search API
#   - YouTube Data API v3
```

**Custom Search Engine Setup:**
1. Go to [Google Custom Search](https://cse.google.com/)
2. Create new search engine
3. **Sites to search:** 
   - `jstor.org`
   - `academia.edu` 
   - `fashionhistorytimeline.org`
   - `vam.ac.uk`
4. Get **Search Engine ID**

**n8n Configuration:**
```json
{
  "name": "Google APIs",
  "type": "googleApi",
  "data": {
    "apiKey": "AIzaSyXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
    "searchEngineId": "017576662512468239146:omuauf_lfve"
  }
}
```

### **1.3 Notion API**
```bash
# Go to: https://www.notion.so/my-integrations
# Click: + New integration
# Name: "Marie Antoinette Research"
# Capabilities: Read content, Update content, Insert content
```

**Database Setup:**
1. Create new Notion page: "Marie Antoinette Court Dress Research"
2. Add database with properties:

| Property Name | Type | Options |
|---------------|------|---------|
| **Title** | Title | - |
| **Type** | Multi-select | Grand Habit de Cour, Robe de Cour, Petit Habit de Cour, Court Accessories |
| **Materials** | Multi-select | silk, velvet, gold thread, silver, lace, brocade, taffeta |
| **Colors** | Multi-select | royal blue, gold, white, pink, green, purple, silver |
| **Occasions** | Multi-select | coronation, court presentation, daily court, ceremony |
| **Date Range** | Rich text | - |
| **Construction Details** | Rich text | - |
| **Political Context** | Rich text | - |
| **Sources** | URL | - |
| **Credibility** | Select | high, medium, low |
| **Research Status** | Select | New, Reviewed, Verified |
| **AI Summary** | Rich text | - |
| **Scholarly Debates** | Rich text | - |

3. **Share database with integration:**
   - Click **...** menu on database
   - Select **Add connections**
   - Choose your "Marie Antoinette Research" integration

4. **Get Database ID:**
   - Copy database URL: `https://notion.so/DATABASE_ID?v=VIEW_ID`
   - Extract DATABASE_ID (32-character string)

**n8n Configuration:**
```json
{
  "name": "Notion - Marie Antoinette Research",
  "type": "notionApi",
  "data": {
    "apiKey": "secret_XXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXXX",
    "databaseId": "12345678-1234-1234-1234-123456789012"
  }
}
```

### **1.4 Email Configuration**
**For Gmail (recommended):**
1. Enable 2FA on your Google account
2. Generate App Password:
   - Google Account → Security → 2-Step Verification → App passwords
   - Select app: Mail, Select device: Other
   - Copy generated password

**n8n Configuration:**
```json
{
  "name": "Gmail - Research Reports",
  "type": "smtp",
  "data": {
    "user": "your-email@gmail.com",
    "password": "your-app-password",
    "host": "smtp.gmail.com",
    "port": 587,
    "secure": false,
    "requireTLS": true
  }
}
```

---

## 📥 **Step 2: Import Workflow**

### **2.1 Download Workflow**
```bash
# Save the workflow JSON file locally
# File: marie-antoinette-research-workflow.json
```

### **2.2 Import into n8n**
1. Open n8n interface
2. Click **+ Add workflow**
3. Click **Import from file**
4. Select the JSON file
5. Click **Import**

### **2.3 Configure Credentials**
After import, you'll see credential warnings. For each node:

1. **Google Search Node:**
   - Click node → Credentials → Select "Google APIs"
   
2. **YouTube API Node:**
   - Click node → Credentials → Select "Google APIs"
   
3. **Claude Analyzer Node:**
   - Click node → Credentials → Select "Anthropic API"
   
4. **Notion Create Entry Node:**
   - Click node → Credentials → Select "Notion - Marie Antoinette Research"
   
5. **Email Summary Node:**
   - Click node → Credentials → Select "Gmail - Research Reports"
   - Update **fromEmail** and **toEmail** addresses

---

## 🧪 **Step 3: Testing & Validation**

### **3.1 Test Individual Nodes**

**Test Google Search:**
```bash
1. Click "Google Search - Academic Sources" node
2. Click "Execute Node"
3. Verify: Returns 10 search results with titles, snippets, links
```

**Test Met Museum API:**
```bash
1. Click "Met Museum API Search" node  
2. Click "Execute Node"
3. Verify: Returns objectIDs array (may be empty, that's normal)
```

**Test YouTube API:**
```bash
1. Click "YouTube API Search" node
2. Click "Execute Node"
3. Verify: Returns video results with titles, descriptions, videoIds
```

**Test Versailles API:**
```bash
1. Click "Palace of Versailles API" node
2. Click "Execute Node"
3. Verify: Returns search results (may be in French)
```

### **3.2 Test Data Processing**

**Test Merge Node:**
```bash
1. Execute all 4 API nodes first
2. Click "Merge Search Results" node
3. Click "Execute Node"
4. Verify: Single array with standardized format
```

**Test Claude Analysis:**
```bash
1. Ensure Merge node has data
2. Click "Claude Content Analyzer" node
3. Click "Execute Node"  
4. Verify: Returns structured analysis with garment_type, materials, etc.
```

**Test Notion Creation:**
```bash
1. Ensure previous nodes have data
2. Click "Create Notion Entry" node
3. Click "Execute Node"
4. Check Notion database for new entry
```

### **3.3 Full Workflow Test**

**Manual Execution:**
```bash
1. Click "Manual Research Trigger" node
2. Click "Execute Workflow"
3. Monitor execution progress
4. Check for errors in any node
5. Verify final email delivery
6. Confirm new entries in Notion database
```

---

## ⚙️ **Step 4: Configuration & Customization**

### **4.1 Adjust Search Terms**

**Google Search Node:**
```javascript
// Current search query:
"Marie Antoinette court dress \"robe de cour\" \"grand habit\" site:jstor.org OR site:academia.edu OR site:fashionhistorytimeline.org OR site:vam.ac.uk"

// Customize for different focus:
"Marie Antoinette panniers construction \"court dress\" site:jstor.org"
"18th century French court fashion \"robe à la française\" site:vam.ac.uk"
```

**YouTube Search Node:**
```javascript
// Current query:
"Marie Antoinette court dress reconstruction historical sewing"

// Alternative focuses:
"18th century court dress sewing pattern"
"Marie Antoinette costume construction tutorial"
"historical dress making 1780s French court"
```

### **4.2 Modify AI Analysis**

**Claude System Prompt Customization:**
```javascript
// For construction focus:
"You are a historical seamstress specializing in 18th-century court dress construction. Focus on: sewing techniques, pattern pieces, fabric requirements, construction sequence, fitting methods, historical tools and techniques."

// For historical context focus:
"You are a cultural historian specializing in French court culture 1774-1792. Focus on: social significance, political symbolism, etiquette requirements, seasonal variations, rank indicators, ceremonial protocols."
```

### **4.3 Email Notification Customization**

**Modify Email Template:**
```html
<!-- Add custom sections -->
<h3>🧵 Sewing Insights:</h3>
<ul>
  <li>New construction techniques: {{ $json.construction_count }}</li>
  <li>Pattern pieces identified: {{ $json.pattern_count }}</li>
  <li>Fabric requirements: {{ $json.fabric_details }}</li>
</ul>

<h3>📚 Research Priorities:</h3>
<ul>
  <li>High-priority patterns: {{ $json.priority_patterns }}</li>
  <li>Missing measurements: {{ $json.missing_data }}</li>
</ul>
```

### **4.4 Schedule Optimization**

**Modify Cron Expression:**
```bash
# Current: Every Monday at 9 AM
"0 9 * * 1"

# Alternatives:
"0 9 * * 1,3,5"  # Monday, Wednesday, Friday
"0 6 * * 1"      # Monday at 6 AM  
"0 9 1 * *"      # First day of each month
"0 9 * * 0"      # Every Sunday
```

---

## 🔍 **Step 5: Troubleshooting**

### **5.1 Common Issues**

**API Rate Limits:**
```bash
Error: "Quota exceeded for quota metric"
Solution: 
- Add delays between API calls
- Reduce search result counts
- Upgrade API plans if needed
```

**Claude Parsing Errors:**
```bash
Error: "Failed to parse Claude response"
Solution:
- Check Claude system prompt formatting
- Verify JSON structure in response
- Review max_tokens setting (increase if needed)
```

**Notion Database Errors:**
```bash
Error: "Could not find database"
Solution:
- Verify database ID is correct (32 characters)
- Ensure integration is shared with database
- Check property names match exactly
```

**Email Delivery Issues:**
```bash
Error: "Authentication failed"
Solution:
- Use App Password instead of regular password
- Verify SMTP settings
- Check firewall/security settings
```

### **5.2 Performance Optimization**

**Reduce Execution Time:**
```javascript
// Add delays in merge node:
const delay = (ms) => new Promise(resolve => setTimeout(resolve, ms));

// Batch processing for large result sets:
const batchSize = 5;
for (let i = 0; i < results.length; i += batchSize) {
  const batch = results.slice(i, i + batchSize);
  await processBatch(batch);
  await delay(1000); // 1-second delay between batches
}
```

**Memory Management:**
```javascript
// Clear large objects after processing:
delete processedData.largeArrays;
processedData = null;

// Limit result sizes:
const maxResults = 20;
if (results.length > maxResults) {
  results = results.slice(0, maxResults);
}
```

### **5.3 Monitoring & Logging**

**Add Debug Logging:**
```javascript
// In JavaScript nodes:
console.log('Processing started:', new Date().toISOString());
console.log('Input data count:', inputData.length);
console.log('Processing completed:', new Date().toISOString());

// Log errors with context:
try {
  // processing code
} catch (error) {
  console.error('Processing failed:', {
    error: error.message,
    timestamp: new Date().toISOString(),
    inputData: inputData.slice(0, 2) // First 2 items for context
  });
  throw error;
}
```

---

## 📊 **Step 6: Success Metrics**

### **6.1 Workflow Health Indicators**

**Weekly Success Metrics:**
- ✅ **Execution Success Rate:** >95%
- ✅ **New Entries Created:** 10-50 per week
- ✅ **High-Credibility Sources:** >70%
- ✅ **API Response Time:** <30 seconds total
- ✅ **Email Delivery:** 100% success

**Quality Metrics:**
- ✅ **Claude Parsing Success:** >90%
- ✅ **Quality Filter Pass Rate:** >80%
- ✅ **Duplicate Prevention:** <5% duplicates
- ✅ **Research Gap Coverage:** New areas discovered weekly

### **6.2 Monitoring Dashboard**

Create a simple monitoring setup:

**Notion Dashboard Page:**
```markdown
# 📊 Workflow Monitoring Dashboard

## 📈 Weekly Statistics
- Last Execution: {{date}}
- Entries Created: {{count}}
- Success Rate: {{percentage}}
- Errors: {{error_count}}

## 🔍 Research Progress  
- Total Database Entries: {{total}}
- Garment Types Covered: {{types}}
- Time Period Coverage: {{dates}}
- Source Diversity: {{sources}}

## 🎯 Next Steps
- [ ] Review new entries for accuracy
- [ ] Identify research gaps
- [ ] Update search terms based on findings
- [ ] Plan follow-up manual research
```

---

## 🎉 **Step 7: Go Live!**

### **7.1 Production Deployment**

**Enable Scheduled Execution:**
1. Ensure all tests pass
2. Activate the workflow: **Toggle ON**
3. Verify schedule trigger is active
4. Monitor first scheduled execution

**Production Checklist:**
- [ ] All API credentials configured and tested
- [ ] Notion database properly structured
- [ ] Email notifications working
- [ ] Error handling tested
- [ ] Performance optimized
- [ ] Monitoring in place

### **7.2 Maintenance Schedule**

**Weekly:**
- Review email summaries
- Check Notion database for quality
- Monitor API usage/costs
- Update search terms if needed

**Monthly:**
- Review and verify database entries
- Analyze research gaps and trends
- Optimize workflow performance
- Update AI prompts based on results

**Quarterly:**
- Review API costs and usage
- Expand to new research areas
- Update workflow based on learnings
- Share findings with research community

---

## 🚀 **You're Ready!**

Your Marie Antoinette Court Dress Research Workflow is now fully configured and ready to automatically discover, analyze, and organize historical fashion research! 

**Next Steps:**
1. **Monitor** the first few executions closely
2. **Refine** search terms based on initial results  
3. **Expand** to related historical periods or figures
4. **Share** your findings with the historical research community

**Happy Researching!** 🎭✨

---

*This setup guide demonstrates advanced workflow automation, API integration, and systematic research methodology - perfect for showcasing technical skills in automation, data engineering, and digital humanities roles.*
