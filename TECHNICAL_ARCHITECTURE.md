# 🏗️ Technical Architecture - Marie Antoinette Research Workflow

## 🔧 **System Overview**

This document provides a deep-dive into the technical implementation of the automated historical research workflow, designed to showcase advanced n8n development, API integration patterns, and AI-powered content analysis.

---

## 📊 **Architecture Diagram**

```
┌─────────────────┐    ┌─────────────────┐
│   TRIGGERS      │    │   DATA SOURCES  │
├─────────────────┤    ├─────────────────┤
│ • Schedule      │───▶│ • Google Search │
│   (Cron)        │    │ • Met Museum    │
│ • Manual        │    │ • YouTube API   │
│   (On-demand)   │    │ • Versailles    │
└─────────────────┘    └─────────────────┘
                                │
                                ▼
                       ┌─────────────────┐
                       │ DATA AGGREGATION│
                       ├─────────────────┤
                       │ • Merge Results │
                       │ • Deduplicate   │
                       │ • Format Data   │
                       └─────────────────┘
                                │
                                ▼
                       ┌─────────────────┐
                       │  AI ANALYSIS    │
                       ├─────────────────┤
                       │ • Claude AI     │
                       │ • Content Parse │
                       │ • Structured    │
                       │   Extraction    │
                       └─────────────────┘
                                │
                                ▼
                       ┌─────────────────┐
                       │ QUALITY CONTROL │
                       ├─────────────────┤
                       │ • Validation    │
                       │ • Error Filter  │
                       │ • Credibility   │
                       │   Scoring       │
                       └─────────────────┘
                                │
                                ▼
                       ┌─────────────────┐    ┌─────────────────┐
                       │ DATA STORAGE    │───▶│   REPORTING     │
                       ├─────────────────┤    ├─────────────────┤
                       │ • Notion DB     │    │ • Summary Gen   │
                       │ • Structured    │    │ • Email Alert   │
                       │   Properties    │    │ • Gap Analysis  │
                       └─────────────────┘    └─────────────────┘
```

---

## 🔌 **API Integration Details**

### **1. Google Custom Search API**
```javascript
// Configuration
{
  "url": "https://www.googleapis.com/customsearch/v1",
  "authentication": "predefinedCredentialType",
  "queryParameters": {
    "key": "{{$credentials.googleApi.apiKey}}",
    "cx": "{{$credentials.googleApi.searchEngineId}}",
    "q": "Marie Antoinette court dress \"robe de cour\" \"grand habit\" site:jstor.org OR site:academia.edu",
    "num": "10"
  }
}
```

**Purpose:** Academic source discovery  
**Rate Limits:** 100 queries/day (free tier)  
**Response Format:** JSON with title, snippet, link, displayLink  
**Error Handling:** Fallback to reduced query complexity  

### **2. Met Museum Collection API**
```javascript
// Search Endpoint
{
  "url": "https://collectionapi.metmuseum.org/public/collection/v1/search",
  "queryParameters": {
    "q": "Marie Antoinette court dress",
    "hasImages": "true",
    "dateBegin": "1774",
    "dateEnd": "1792"
  }
}
```

**Purpose:** Authentic artifact discovery  
**Rate Limits:** No official limits (respectful usage)  
**Response Format:** Array of object IDs for detailed lookup  
**Data Quality:** High - museum-verified artifacts  

### **3. YouTube Data API v3**
```javascript
// Video Search
{
  "url": "https://www.googleapis.com/youtube/v3/search",
  "queryParameters": {
    "key": "{{$credentials.googleApi.apiKey}}",
    "part": "snippet",
    "q": "Marie Antoinette court dress reconstruction historical sewing",
    "type": "video",
    "order": "relevance",
    "publishedAfter": "2020-01-01T00:00:00Z",
    "maxResults": "10"
  }
}
```

**Purpose:** Modern reconstruction research  
**Rate Limits:** 10,000 units/day  
**Content Filter:** Recent educational content only  
**Quality Control:** Manual review recommended  

### **4. Palace of Versailles API**
```javascript
// Collections Search
{
  "url": "http://collections.chateauversailles.fr/api/search",
  "queryParameters": {
    "query": "Marie Antoinette dress court",
    "format": "json",
    "limit": "20"
  }
}
```

**Purpose:** Primary historical source access  
**Authentication:** None required (public API)  
**Data Quality:** Highest - primary historical source  
**Language:** Mixed French/English content  

---

## 🧠 **AI Processing Pipeline**

### **Claude AI Integration**
```javascript
// Anthropic API Configuration
{
  "url": "https://api.anthropic.com/v1/messages",
  "authentication": "predefinedCredentialType",
  "headers": {
    "anthropic-version": "2023-06-01",
    "content-type": "application/json"
  },
  "body": {
    "model": "claude-3-sonnet-20240229",
    "max_tokens": 4000,
    "system": "You are a fashion historian specializing in Marie Antoinette's court dress (1774-1792)...",
    "messages": [
      {
        "role": "user",
        "content": "Analyze this research content about Marie Antoinette's court dress..."
      }
    ]
  }
}
```

### **System Prompt Engineering**
```
You are a fashion historian specializing in Marie Antoinette's court dress (1774-1792). 

Analyze content focusing on:
• Grand Habit de Cour construction and etiquette
• Seasonal court dress variations  
• Political symbolism in fabric/color choices
• Technical construction details
• Primary source citations

Extract information as structured JSON with fields:
garment_type, construction_details, materials, colors, occasions, 
political_context, dates, measurements, sources, scholarly_debates, summary
```

### **Response Processing**
```javascript
// Parse Claude's structured response
try {
  const content = claudeResponse.content?.[0]?.text || '';
  const jsonMatch = content.match(/\{[\s\S]*\}/);
  
  if (jsonMatch) {
    analysisResult = JSON.parse(jsonMatch[0]);
  } else {
    // Fallback to text parsing
    analysisResult = {
      garment_type: 'Unknown',
      construction_details: content,
      // ... structured fallback
    };
  }
} catch (error) {
  // Error handling with detailed logging
  console.log('Claude parsing error:', error);
}
```

---

## 🗄️ **Database Architecture**

### **Notion Database Schema**
```javascript
// Property Configuration
{
  "Title": { "type": "title" },
  "Type": { 
    "type": "multi_select",
    "options": [
      "Grand Habit de Cour",
      "Robe de Cour", 
      "Petit Habit de Cour",
      "Court Accessories"
    ]
  },
  "Materials": {
    "type": "multi_select",
    "options": ["silk", "velvet", "gold thread", "silver", "lace"]
  },
  "Colors": {
    "type": "multi_select", 
    "options": ["royal blue", "gold", "white", "pink", "green"]
  },
  "Credibility": {
    "type": "select",
    "options": ["high", "medium", "low"]
  },
  "Research Status": {
    "type": "select",
    "options": ["New", "Reviewed", "Verified"]
  }
}
```

### **Data Relationships**
- **Sources → Entries:** One-to-many relationship via URL field
- **Garment Types → Materials:** Many-to-many via multi-select
- **Research Status → Workflow:** Progressive validation states
- **Credibility → Priority:** Automated research prioritization

---

## 🔄 **Workflow Execution Logic**

### **1. Parallel API Execution**
```javascript
// Simultaneous API calls for efficiency
const triggers = [
  "Google Search - Academic Sources",
  "Met Museum API Search", 
  "YouTube API Search",
  "Palace of Versailles API"
];

// All execute in parallel from single trigger
```

### **2. Data Aggregation Strategy**
```javascript
// Merge diverse API responses into unified format
const allResults = [];

// Process each API response type
googleResults.forEach(item => {
  allResults.push({
    source: 'academic',
    title: item.title,
    snippet: item.snippet,
    link: item.link,
    credibility: 'high'
  });
});

// Standardized output regardless of source API
```

### **3. Quality Control Pipeline**
```javascript
// Multi-stage validation
const qualityChecks = [
  // Stage 1: Data completeness
  (item) => item.garment_type !== 'Unknown',
  
  // Stage 2: Error filtering  
  (item) => item.garment_type !== 'Parse Error',
  
  // Stage 3: Content validation
  (item) => item.construction_details.length > 50,
  
  // Stage 4: Source credibility
  (item) => ['high', 'medium'].includes(item.credibility)
];
```

### **4. Error Recovery Mechanisms**
```javascript
// Graceful degradation for API failures
if (googleSearchFailed) {
  console.log('Google Search failed, continuing with other sources...');
  // Workflow continues with remaining APIs
}

// Retry logic for transient failures
const retryWithBackoff = async (apiCall, maxRetries = 3) => {
  for (let i = 0; i < maxRetries; i++) {
    try {
      return await apiCall();
    } catch (error) {
      if (i === maxRetries - 1) throw error;
      await delay(Math.pow(2, i) * 1000); // Exponential backoff
    }
  }
};
```

---

## 📈 **Performance Optimization**

### **Rate Limiting Strategy**
```javascript
// Intelligent delays based on API limits
const apiLimits = {
  'google': { rpm: 100, delay: 600 },    // 100/day = ~4/hour
  'youtube': { rpm: 100, delay: 600 },   // Conservative usage  
  'met': { rpm: 60, delay: 1000 },       // Respectful usage
  'versailles': { rpm: 30, delay: 2000 } // Conservative approach
};

// Dynamic delay calculation
const calculateDelay = (apiType, resultCount) => {
  const baseDelay = apiLimits[apiType].delay;
  return baseDelay + (resultCount * 100); // Scale with result volume
};
```

### **Memory Management**
```javascript
// Process results in batches to prevent memory issues
const batchSize = 10;
const batches = [];

for (let i = 0; i < allResults.length; i += batchSize) {
  batches.push(allResults.slice(i, i + batchSize));
}

// Process each batch sequentially
for (const batch of batches) {
  await processBatch(batch);
}
```

### **Caching Strategy**
```javascript
// Prevent duplicate processing within execution
const processedHashes = new Set();

const generateHash = (item) => {
  return item.title.toLowerCase()
    .replace(/[^a-z0-9]/g, '')
    .substring(0, 50);
};

// Skip if already processed
if (processedHashes.has(itemHash)) {
  continue;
}
processedHashes.add(itemHash);
```

---

## 🛡️ **Security & Privacy**

### **API Key Management**
- **n8n Credentials Store:** Encrypted storage for all API keys
- **Environment Separation:** Different keys for dev/prod environments  
- **Access Control:** Principle of least privilege for API permissions
- **Key Rotation:** Regular credential updates

### **Data Privacy**
- **Public APIs Only:** No personal data collection
- **Historical Focus:** All content is historical/academic
- **Retention Policy:** Automated cleanup of temporary processing data
- **Compliance:** Respects robots.txt and API terms of service

### **Error Handling Security**
```javascript
// Sanitize error messages to prevent information disclosure
const sanitizeError = (error) => {
  return {
    timestamp: new Date().toISOString(),
    type: error.type || 'Unknown',
    message: 'Processing error occurred', // Generic message
    // Never expose API keys or sensitive data
  };
};
```

---

## 🔮 **Scalability Considerations**

### **Horizontal Scaling**
- **Multi-Period Support:** Extend to other historical periods
- **Language Support:** Multi-language research capabilities
- **Geographic Expansion:** Different court systems (English, Spanish, etc.)

### **Vertical Scaling**  
- **Enhanced AI Models:** GPT-4 Vision for image analysis
- **Advanced NLP:** Named entity recognition for historical figures
- **Machine Learning:** Pattern recognition for construction techniques

### **Infrastructure Scaling**
- **Database Sharding:** Separate databases per historical period
- **CDN Integration:** Cached API responses for common queries
- **Load Balancing:** Multiple n8n instances for high availability

---

## 📊 **Monitoring & Analytics**

### **Execution Metrics**
```javascript
// Track workflow performance
const metrics = {
  execution_time: Date.now() - startTime,
  api_calls_made: apiCallCount,
  results_processed: processedCount,
  quality_filter_pass_rate: passCount / totalCount,
  notion_entries_created: notionCreateCount,
  errors_encountered: errorCount
};
```

### **Research Quality Metrics**
- **Source Diversity:** Distribution across API sources
- **Credibility Score:** Weighted average of source credibility
- **Content Depth:** Average length of extracted details
- **Scholarly Coverage:** Academic vs. popular source ratio

### **Business Intelligence**
- **Research Gap Analysis:** Automated identification of understudied areas
- **Trend Detection:** Emerging research topics and methodologies  
- **ROI Measurement:** Research hours saved vs. manual methods

---

This technical architecture demonstrates advanced workflow automation, sophisticated API integration patterns, AI-powered content analysis, and enterprise-grade error handling - perfect for showcasing technical expertise in automation, data engineering, and AI implementation roles.
