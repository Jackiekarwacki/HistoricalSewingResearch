# 🎨 Workflow Visual Documentation

## 📊 **Complete Workflow Map**

```
                    🎭 MARIE ANTOINETTE COURT DRESS RESEARCH WORKFLOW
                                        
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                                   🕘 TRIGGERS                                        │
├─────────────────────┬───────────────────────────────────────────┬─────────────────────┤
│   Schedule Trigger  │                                           │  Manual Trigger     │
│   ⏰ Every Mon 9AM  │                                           │  🔘 On-Demand       │
│   Cron: 0 9 * * 1   │                                           │  Research           │
└─────────────────────┴───────────────────┬───────────────────────┴─────────────────────┘
                                          │
                                          ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                           📚 PARALLEL DATA COLLECTION                               │
├─────────────────────┬─────────────────────┬─────────────────────┬─────────────────────┤
│   🎓 Google Search  │   🏛️ Met Museum     │   📹 YouTube API    │   🏰 Versailles    │
│   Academic Sources  │   Collection API    │   Video Research    │   Palace API        │
│                     │                     │                     │                     │
│ • JSTOR            │ • Authentic         │ • Reconstruction   │ • Primary           │
│ • Academia.edu     │   Artifacts         │   Videos           │   Historical        │
│ • Fashion History  │ • 1774-1792        │ • Educational      │   Source            │
│ • V&A Museum       │ • Images Only      │   Content          │ • Court Records     │
│                     │                     │ • Post-2020        │ • French/English   │
│ 🔸 Credibility:    │ 🔸 Credibility:     │ 🔸 Credibility:    │ 🔸 Credibility:     │
│    HIGH            │    HIGH             │    MEDIUM          │    HIGH             │
└─────────────────────┴─────────────────────┴─────────────────────┴─────────────────────┘
                                          │
                                          ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                          🔄 DATA AGGREGATION & MERGING                              │
├─────────────────────────────────────────────────────────────────────────────────────┤
│  📝 JavaScript Code Node: "Merge Search Results"                                   │
│                                                                                     │
│  ✅ Standardize Format:                                                            │
│     • Google → {source: 'academic', title, snippet, link, credibility: 'high'}   │
│     • Met → {source: 'museum', objectId, link, credibility: 'high'}              │
│     • YouTube → {source: 'youtube', title, description, videoId, credibility}    │
│     • Versailles → {source: 'versailles', title, description, credibility}       │
│                                                                                     │
│  ✅ Deduplication Logic                                                            │
│  ✅ Error Handling for Failed APIs                                                 │
│  ✅ Result Prioritization by Credibility                                           │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                        🧠 AI-POWERED CONTENT ANALYSIS                               │
├─────────────────────────────────────────────────────────────────────────────────────┤
│  🤖 Claude AI (Anthropic) - Fashion History Expert                                │
│                                                                                     │
│  📋 System Prompt:                                                                 │
│     "You are a fashion historian specializing in Marie Antoinette's court dress   │
│      (1774-1792). Analyze content focusing on: Grand Habit de Cour construction   │
│      and etiquette, seasonal variations, political symbolism, technical details,   │
│      primary source citations."                                                    │
│                                                                                     │
│  🎯 Extraction Targets:                                                            │
│     • garment_type (Grand Habit, Robe de Cour, etc.)                             │
│     • construction_details (technical sewing information)                          │
│     • materials (silk, velvet, gold thread, lace)                                 │
│     • colors (royal blue, gold, white, political significance)                    │
│     • occasions (coronation, court presentation, daily court)                     │
│     • political_context (symbolic meaning, historical significance)               │
│     • dates (specific periods, fashion evolution)                                 │
│     • measurements (historical sizing data)                                       │
│     • sources (academic citations, provenance)                                    │
│     • scholarly_debates (academic discussions)                                    │
│     • summary (comprehensive analysis)                                            │
│                                                                                     │
│  ⚙️ Model: claude-3-sonnet-20240229                                               │
│  📊 Max Tokens: 4000 (comprehensive analysis)                                     │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                       📝 STRUCTURED DATA PROCESSING                                 │
├─────────────────────────────────────────────────────────────────────────────────────┤
│  🔧 JavaScript Code Node: "Structure Analysis Data"                               │
│                                                                                     │
│  🔍 JSON Parsing Logic:                                                            │
│     • Extract structured JSON from Claude's response                              │
│     • Fallback to text parsing if JSON fails                                      │
│     • Add metadata (original_title, original_link, research_date)                 │
│     • Set research_status to "New"                                                │
│                                                                                     │
│  🛡️ Error Recovery:                                                               │
│     • Comprehensive try/catch handling                                            │
│     • Detailed error logging                                                      │
│     • Graceful degradation for parsing failures                                   │
│                                                                                     │
│  📊 Output Format:                                                                 │
│     {                                                                              │
│       garment_type: "Grand Habit de Cour",                                       │
│       construction_details: "Detailed technical information...",                  │
│       materials: ["silk", "gold thread", "velvet"],                              │
│       colors: ["royal blue", "gold"],                                            │
│       occasions: ["coronation", "court presentation"],                           │
│       political_context: "Symbolic significance analysis...",                    │
│       credibility: "high",                                                       │
│       research_date: "2024-01-15T10:00:00.000Z"                                 │
│     }                                                                              │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                           🔍 QUALITY CONTROL FILTER                                 │
├─────────────────────────────────────────────────────────────────────────────────────┤
│  ⚖️ IF Node: "Quality Filter"                                                     │
│                                                                                     │
│  ✅ Validation Criteria (ALL must pass):                                          │
│     • garment_type ≠ "Unknown"                                                    │
│     • garment_type ≠ "Parse Error"                                                │
│     • construction_details.length > 50                                            │
│     • credibility ∈ ["high", "medium"]                                           │
│                                                                                     │
│  🎯 Quality Assurance:                                                            │
│     • Filters out incomplete analysis                                             │
│     • Prevents database pollution                                                 │
│     • Ensures research value                                                      │
│     • Maintains academic standards                                                │
│                                                                                     │
│  📊 Routing:                                                                       │
│     • TRUE → Continue to Notion Database                                          │
│     • FALSE → Skip entry (logged for analysis)                                    │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                        🗄️ STRUCTURED DATABASE STORAGE                              │
├─────────────────────────────────────────────────────────────────────────────────────┤
│  📊 Notion API: "Create Notion Entry"                                             │
│                                                                                     │
│  🏗️ Database Schema:                                                              │
│  ┌─────────────────────┬─────────────────┬─────────────────────────────────────┐  │
│  │ Property            │ Type            │ Purpose                             │  │
│  ├─────────────────────┼─────────────────┼─────────────────────────────────────┤  │
│  │ Title               │ Title           │ Garment name/research topic         │  │
│  │ Type                │ Multi-Select    │ Grand Habit, Robe de Cour, etc.   │  │
│  │ Materials           │ Multi-Select    │ Historical fabrics and components   │  │
│  │ Colors              │ Multi-Select    │ Color analysis and significance     │  │
│  │ Occasions           │ Multi-Select    │ When garments were worn            │  │
│  │ Date Range          │ Rich Text       │ Historical time periods            │  │
│  │ Construction Details│ Rich Text       │ Technical sewing information       │  │
│  │ Political Context   │ Rich Text       │ Historical significance            │  │
│  │ Sources             │ URL             │ Links to original research         │  │
│  │ Credibility         │ Select          │ Source reliability rating          │  │
│  │ Research Status     │ Select          │ New/Reviewed/Verified              │  │
│  │ AI Summary          │ Rich Text       │ Generated analysis                 │  │
│  │ Scholarly Debates   │ Rich Text       │ Academic discussions               │  │
│  └─────────────────────┴─────────────────┴─────────────────────────────────────┘  │
│                                                                                     │
│  🔧 Dynamic Property Mapping:                                                      │
│     • Multi-select arrays automatically formatted                                  │
│     • Rich text with proper formatting                                            │
│     • URL validation and linking                                                  │
│     • Select values from predefined options                                       │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                         📈 RESEARCH ANALYTICS & REPORTING                           │
├─────────────────────────────────────────────────────────────────────────────────────┤
│  📊 JavaScript Code Node: "Generate Research Summary"                             │
│                                                                                     │
│  🔢 Analytics Calculation:                                                         │
│     • total_entries: Count of new database entries                                │
│     • sources_processed: Breakdown by API source                                  │
│     • garment_types_found: Distribution of garment categories                     │
│     • high_credibility_count: Academic/museum source count                        │
│     • research_date: Execution timestamp                                          │
│                                                                                     │
│  🎯 Key Findings Generation:                                                       │
│     • "Found X references to Grand Habit de Cour"                                │
│     • "X high-credibility sources processed"                                      │
│     • "Y new construction techniques discovered"                                   │
│                                                                                     │
│  🔍 Research Gap Analysis:                                                         │
│     • Court dress seasonal variations                                             │
│     • Specific construction techniques for court trains                           │
│     • Political symbolism in fabric choices                                       │
│     • Comparison with other European courts                                       │
│                                                                                     │
│  📊 Output Example:                                                                │
│     {                                                                              │
│       total_entries: 15,                                                          │
│       sources_processed: { high: 10, medium: 5 },                                │
│       garment_types_found: { "Grand Habit": 3, "Robe de Cour": 7 },            │
│       key_findings: ["15 high-credibility sources processed"],                   │
│       suggested_research: ["Court dress seasonal variations"]                    │
│     }                                                                              │
└─────────────────────────────────────────────────────────────────────────────────────┘
                                          │
                                          ▼
┌─────────────────────────────────────────────────────────────────────────────────────┐
│                          📧 INTELLIGENT NOTIFICATIONS                               │
├─────────────────────────────────────────────────────────────────────────────────────┤
│  🔄 IF Node: "Check Entries Exist"                                                │
│     • Condition: total_entries > 0                                                │
│     • TRUE → Send Success Email                                                   │
│     • FALSE → Log Error for Investigation                                         │
│                                                                                     │
│  📧 Email Node: "Email Research Summary"                                          │
│                                                                                     │
│  📝 Email Template:                                                                │
│  ┌─────────────────────────────────────────────────────────────────────────────┐ │
│  │ 📧 Subject: Marie Antoinette Court Dress Research - Weekly Summary 2024-01-15│ │
│  │                                                                               │ │
│  │ 📊 RESEARCH SUMMARY                                                           │ │
│  │ • Date: 2024-01-15                                                           │ │
│  │ • Total Entries Added: 15                                                    │ │
│  │ • High-Credibility Sources: 10                                               │ │
│  │                                                                               │ │
│  │ 📚 SOURCES PROCESSED:                                                         │ │
│  │ • Academic: 8 entries                                                        │ │
│  │ • Museum: 4 entries                                                          │ │
│  │ • Educational: 3 entries                                                     │ │
│  │                                                                               │ │
│  │ 👗 GARMENT TYPES FOUND:                                                       │ │
│  │ • Grand Habit de Cour: 3 references                                          │ │
│  │ • Robe de Cour: 7 references                                                 │ │
│  │ • Court Accessories: 5 references                                            │ │
│  │                                                                               │ │
│  │ 🔍 KEY FINDINGS:                                                              │ │
│  │ • 3 new construction techniques discovered                                    │ │
│  │ • 10 high-credibility sources processed                                      │ │
│  │                                                                               │ │
│  │ 📋 SUGGESTED RESEARCH AREAS:                                                  │ │
│  │ • Court dress seasonal variations                                            │ │
│  │ • Specific construction techniques for court trains                          │ │
│  │ • Political symbolism in fabric choices during different periods            │ │
│  └─────────────────────────────────────────────────────────────────────────────┘ │
│                                                                                     │
│  🛡️ Error Handling Node: "Error Handler - No Entries"                            │
│     • Logs execution details for troubleshooting                                  │
│     • Identifies potential causes (API failures, parsing errors)                  │
│     • Provides next steps for resolution                                          │
└─────────────────────────────────────────────────────────────────────────────────────┘
```

---

## 🔄 **Execution Flow States**

### **🟢 Successful Execution Path**
```
Trigger → APIs (4 parallel) → Merge → Claude Analysis → Structure → Quality Filter ✅ 
→ Notion Create → Summary → Check ✅ → Email Success
```

### **🟡 Partial Success Path**
```
Trigger → APIs (2-3 succeed) → Merge → Claude Analysis → Structure → Quality Filter ✅ 
→ Notion Create → Summary → Check ✅ → Email with Warnings
```

### **🔴 Error Recovery Path**
```
Trigger → APIs (failures) → Merge (empty) → Summary → Check ❌ → Error Handler → Log
```

---

## 🎯 **Node-by-Node Breakdown**

### **Input Nodes (2)**
| Node | Type | Purpose | Configuration |
|------|------|---------|---------------|
| `Weekly Research Schedule` | Schedule Trigger | Automated weekly execution | Cron: `0 9 * * 1` |
| `Manual Research Trigger` | Manual Trigger | On-demand research | User-activated |

### **Data Collection Nodes (4)**
| Node | Type | API | Rate Limit | Credibility |
|------|------|-----|------------|-------------|
| `Google Search - Academic Sources` | HTTP Request | Google Custom Search | 100/day | High |
| `Met Museum API Search` | HTTP Request | Met Museum Collection | Unlimited* | High |
| `YouTube API Search` | HTTP Request | YouTube Data v3 | 10,000 units/day | Medium |
| `Palace of Versailles API` | HTTP Request | Versailles Collections | Unlimited* | High |

*Respectful usage policies apply

### **Processing Nodes (3)**
| Node | Type | Function | Input | Output |
|------|------|----------|-------|--------|
| `Merge Search Results` | Code (JavaScript) | Standardize & aggregate | 4 API responses | Unified array |
| `Claude Content Analyzer` | HTTP Request | AI content analysis | Search results | Structured JSON |
| `Structure Analysis Data` | Code (JavaScript) | Parse AI response | Claude output | Database-ready |

### **Quality Control Nodes (1)**
| Node | Type | Validation | Pass Criteria | Fail Action |
|------|------|------------|---------------|-------------|
| `Quality Filter` | IF | Content validation | Complete data + credibility | Skip entry |

### **Storage Nodes (1)**
| Node | Type | Database | Schema | Properties |
|------|------|----------|--------|------------|
| `Create Notion Entry` | Notion API | Research database | 13 properties | Multi-type fields |

### **Analytics Nodes (2)**
| Node | Type | Function | Metrics | Output |
|------|------|----------|---------|--------|
| `Generate Research Summary` | Code (JavaScript) | Analytics calculation | Counts, distributions | Summary object |
| `Check Entries Exist` | IF | Success validation | Entry count > 0 | Route decision |

### **Notification Nodes (2)**
| Node | Type | Purpose | Trigger | Content |
|------|------|---------|---------|---------|
| `Email Research Summary` | Email Send | Success notification | Entries exist | HTML summary |
| `Error Handler - No Entries` | Code (JavaScript) | Error logging | No entries | Debug info |

---

## 📊 **Data Flow Visualization**

```
📥 INPUT DATA TYPES:
├── 🎓 Academic Papers (Google Search)
│   ├── Title: String
│   ├── Snippet: String (150-300 chars)
│   ├── Link: URL
│   └── Source Domain: String
│
├── 🏛️ Museum Artifacts (Met Museum)
│   ├── Object ID: Number
│   ├── Image URL: String
│   ├── Date Range: String
│   └── Collection: String
│
├── 📹 Educational Videos (YouTube)
│   ├── Video Title: String
│   ├── Description: String (up to 5000 chars)
│   ├── Video ID: String
│   ├── Published Date: ISO String
│   └── Channel: String
│
└── 🏰 Historical Records (Versailles)
    ├── Record Title: String
    ├── Description: String
    ├── Collection URL: String
    └── Language: String (French/English)

                    ⬇️ TRANSFORMATION ⬇️

🧠 AI ANALYSIS OUTPUT:
├── garment_type: String (Controlled vocabulary)
├── construction_details: String (Rich text, 500-2000 chars)
├── materials: Array<String> (Multi-select options)
├── colors: Array<String> (Multi-select options)
├── occasions: Array<String> (Multi-select options)
├── political_context: String (Rich text, 200-1000 chars)
├── dates: String (Historical periods)
├── measurements: String (Historical sizing)
├── sources: String (Citation format)
├── scholarly_debates: String (Academic discussions)
└── summary: String (Comprehensive overview)

                    ⬇️ STORAGE ⬇️

📊 NOTION DATABASE RECORD:
├── 🏷️ Title: "Grand Habit de Cour Construction Analysis"
├── 🎭 Type: ["Grand Habit de Cour"]
├── 🧵 Materials: ["silk", "gold thread", "velvet", "lace"]
├── 🎨 Colors: ["royal blue", "gold", "white"]
├── 🎪 Occasions: ["coronation", "court presentation"]
├── 📅 Date Range: "1774-1792, peak popularity 1780-1785"
├── 🔧 Construction: "Detailed technical sewing information..."
├── 🏛️ Political Context: "Symbolic representation of royal authority..."
├── 🔗 Sources: "https://www.metmuseum.org/art/collection/..."
├── ⭐ Credibility: "High"
├── 📋 Status: "New"
├── 🤖 AI Summary: "Comprehensive analysis of construction..."
└── 💬 Scholarly Debates: "Academic discussions on authenticity..."
```

---

This visual documentation demonstrates the sophisticated data processing pipeline, multi-API integration patterns, AI-powered content analysis, and enterprise-grade quality control - perfect for showcasing advanced automation and data engineering skills to potential employers! 🎯
