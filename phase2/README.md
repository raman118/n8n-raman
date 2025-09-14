# Healthcare Blog Automation (Phase 2)

An advanced n8n workflow that automates the creation of medically accurate, SEO-optimized healthcare blog content with cultural sensitivity and mandatory human oversight.

##  Overview

This workflow autonomously produces high-quality healthcare blog content by:
- Ingesting strategic content briefs from a content calendar
- Performing real-time trend analysis for topic selection
- Generating medically accurate, cited content
- Creating culturally appropriate visuals
- Maintaining strict quality control through human approval gates

##  Architecture

### Stage 1: Automated Initiation & Strategic Data Ingestion
- 6 AM IST daily trigger
- Integrates with Google Sheets content calendar
- Extracts comprehensive strategic brief (theme, SEO focus, audience, etc.)

### Stage 2: Dynamic Trend Analysis
- AI-powered content strategy using GPT-4
- Real-time web research via Tavily API
- Data-driven topic selection focused on Indian healthcare context

### Stage 3: SEO Foundation
- Automated sitemap analysis for internal linking
- AI-generated content outline
- Strategic trust signal placement

### Stage 4: Content Generation
- Modular section-by-section writing
- Mandatory medical citation system
- Localized language and cultural context
- Target audience-specific tone

### Stage 5: Content Packaging
- Content assembly and editing
- SEO metadata generation
- Culturally-aware image generation
- WordPress media processing

### Stage 6: Quality Assurance
- Draft logging system
- Email notification system
- Human approval gateway

### Stage 7: WordPress Publishing
- Automated draft creation
- Metadata and image assignment

## 🛠️ Technical Requirements

### APIs & Integrations
- n8n instance
- OpenAI API (GPT-4)
- Tavily API
- Google Sheets API
- WordPress API
- SMTP Email Service

### Credentials Required
- OpenAI API key
- Tavily API key
- Google Sheets OAuth
- WordPress credentials
- SMTP credentials

## 📋 Setup Instructions

1. **Environment Variables**
   ```
   GOOGLE_SHEET_ID_DRAFTS=your_sheet_id
   N8N_INSTANCE_URL=your_n8n_url
   ```

2. **Google Sheets Setup**
   - Content Calendar Sheet
   - Drafts Log Sheet

3. **WordPress Configuration**
   - Author accounts
   - Categories
   - API access

4. **Email Configuration**
   - SMTP server details
   - Review team email addresses

## 🔄 Workflow Logic

```mermaid
graph TD
    A[Schedule Trigger] --> B[Get Content Brief]
    B --> C[Topic Research]
    C --> D[Content Structure]
    D --> E[Content Generation]
    E --> F[Content Assembly]
    F --> G[Image Generation]
    G --> H[Draft Creation]
    H --> I[Human Review]
    I --> J{Approved?}
    J -->|Yes| K[Publish]
    J -->|No| L[Feedback Loop]
```

## 🔍 Monitoring & Maintenance

### Logs
- Execution logs in n8n
- Draft logs in Google Sheets
- WordPress draft history

### Error Handling
- Email notifications for failures
- Automatic retry mechanisms
- Human intervention points

## 📝 Content Guidelines

### Medical Accuracy
- All claims must be cited
- Sources must be authoritative
- Local medical context maintained

### Cultural Sensitivity
- India-specific examples
- Local healthcare system context
- Cultural appropriateness in visuals

## 🔐 Security & Compliance

- Human approval required for publishing
- Medical information verification
- API key security
- Data privacy compliance

## 📊 Performance Metrics

Monitor:
- Execution success rate
- Content generation time
- Approval turnaround time
- Publication frequency



## 🔄 Version History

- v5.0 - Current version


---
© 2024 Advino Healthcare. All rights reserved.
