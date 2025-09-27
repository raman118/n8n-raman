# Automated Blog Publishing Workflow

## Overview

This n8n workflow automates the complete blog publishing process from content planning to WordPress publication. The system reads blog topics from Google Sheets, generates comprehensive articles with AI assistance, creates featured images, and publishes everything to WordPress as draft posts.

## Architecture

### Workflow Diagram

```mermaid
graph TD
    A[Schedule Trigger<br/>Daily at 4:00 AM] --> B[Google Sheets<br/>Read Content Calendar]
    B --> C{Date Validation<br/>Check Publish Date}
    C -->|Date Match| D[Get Website Sitemap]
    C -->|No Match| Z[End Workflow]
    
    D --> E[XML Parser<br/>Parse Sitemap]
    E --> F[Extract URLs<br/>For Internal Linking]
    F --> G[Aggregate URLs]
    
    G --> H[Table of Contents Generator<br/>AI Agent + Tavily Research]
    H --> I[Create Article Sections<br/>Split TOC into Individual Sections]
    I --> J[Generate Content<br/>AI Agent + Research Citations]
    
    J --> K[Merge Content<br/>Combine All Sections]
    K --> L[Content Editor<br/>Final Article Assembly]
    L --> M[Title Maker<br/>SEO-Optimized Headlines]
    M --> N[Slug Generator<br/>URL-Friendly Format]
    N --> O[Meta Description<br/>160 Character Summary]
    
    O --> P[Image Prompt Creator<br/>Healthcare Theme Generator]
    P --> Q[Alt Text Generator<br/>Accessibility Description]
    Q --> R[DALL-E Image Generation<br/>Professional Healthcare Illustrations]
    R --> S[Image Resize<br/>Optimize for Web]
    S --> T[Upload to WordPress<br/>Media Library]
    T --> U[Update Image Metadata<br/>Title, Alt Text, Caption]
    
    U --> V[Create WordPress Post<br/>Draft Status]
    V --> W[Set Featured Image<br/>Link Generated Image]
    W --> X[Publication Complete<br/>Ready for Review]
    
    subgraph "Stage 1: Content Planning"
        A
        B
        C
    end
    
    subgraph "Stage 2: Research & Structure"
        D
        E
        F
        G
        H
        I
    end
    
    subgraph "Stage 3: Content Generation"
        J
        K
        L
    end
    
    subgraph "Stage 4: Metadata & SEO"
        M
        N
        O
    end
    
    subgraph "Stage 5: Image Processing"
        P
        Q
        R
        S
        T
        U
    end
    
    subgraph "Stage 6: WordPress Publishing"
        V
        W
        X
    end
    
    style A fill:#e1f5fe
    style X fill:#e8f5e8
    style Z fill:#ffebee
```

### Workflow Components

The workflow consists of six main stages:

1. **Content Planning & Scheduling**
2. **Research & Structure Generation**
3. **Content Creation**
4. **Metadata & SEO Optimization**
5. **Image Generation & Processing**
6. **WordPress Publishing**

## Features

- **Automated Scheduling**: Runs daily at 4 AM to check for content ready to publish
- **AI-Powered Content Creation**: Uses GPT-4O-mini for content generation and editing
- **Research Integration**: Leverages Tavily search tool for accurate, cited content
- **Image Generation**: Creates professional healthcare illustrations using DALL-E
- **SEO Optimization**: Generates meta descriptions, slugs, and alt text
- **WordPress Integration**: Automatically publishes to WordPress as draft posts
- **Internal Linking**: Dynamically links to existing website content

## Technical Requirements

### Services & APIs

- **n8n**: Workflow automation platform
- **Google Sheets API**: Content calendar management
- **OpenAI API**: Content generation and image creation
- **Tavily API**: Web research and fact-checking
- **WordPress REST API**: Content publishing

### Node Types Used

- Schedule Trigger
- Google Sheets
- OpenAI Chat Models & Image Generation
- Langchain Agents
- HTTP Requests
- XML Parser
- Data Transformation (Split Out, Merge, Aggregate)

## Workflow Process

### Stage 1: Content Planning & Scheduling

```
Schedule Trigger → Google Sheets → Date Validation
```

- Triggers daily at 4:00 AM
- Reads content calendar from Google Sheets
- Validates publication dates against current date
- Retrieves content parameters (topic, style, target audience, etc.)

### Stage 2: Content Generation

```
Sitemap Retrieval → Table of Contents → Section Generation → Content Assembly
```

1. **Sitemap Processing**: Fetches and parses website sitemap for internal linking
2. **Table of Contents Creation**: AI agent researches topic and creates structured outline
3. **Section Writing**: Individual sections generated with research citations
4. **Content Assembly**: Professional editor combines sections into cohesive article

### Stage 3: Metadata Creation

```
Title Generation → Slug Creation → Meta Description
```

- Creates SEO-optimized titles
- Generates URL-friendly slugs
- Produces 160-character meta descriptions

### Stage 4: Image Generation & Processing

```
Image Prompt → DALL-E Generation → Alt Text → Image Resize → WordPress Upload
```

- Creates healthcare-focused image prompts
- Generates professional illustrations (1792x1024)
- Produces accessibility-compliant alt text
- Optimizes images for web publishing

### Stage 5: WordPress Publishing

```
Article Upload → Featured Image Assignment → Draft Publication
```

- Creates WordPress draft posts
- Assigns featured images
- Configures all metadata and SEO elements

## Configuration

### Google Sheets Structure

The workflow expects a Google Sheets document with the following columns:

- **Date To Be Published**: Publication date (YYYY-MM-DD format)
- **General Theme**: Main topic/subject area
- **Target Audience**: Intended readership
- **Trust Signals**: Authority/credibility markers
- **Style**: Content style (professional, conversational, etc.)
- **Search Phrase**: Primary keyword/topic
- **Chapters**: Number of sections to create

### Environment Setup

1. **API Credentials Required**:
   - OpenAI API key
   - Google Sheets OAuth2 credentials
   - WordPress REST API credentials
   - Tavily API key

2. **WordPress Configuration**:
   - REST API enabled
   - Proper user permissions for content creation
   - Media upload capabilities

## Content Quality Features

### Research & Citations

- Automated fact-checking through Tavily integration
- Inline hyperlinked citations
- Credible source verification
- Internal linking to existing content

### SEO Optimization

- Keyword-optimized titles and content
- Meta descriptions within character limits
- Image alt text for accessibility
- Clean URL slug generation

### Professional Standards

- Healthcare industry focus
- Trust signal integration
- Professional tone and style
- Citation and source management

## Monitoring & Output

### Success Metrics

- Articles published as drafts in WordPress
- Proper metadata assignment
- Featured image upload and assignment
- Internal and external link integration

### Quality Assurance

- Content length: 500-700 words
- Citation requirements: All claims backed by sources
- Image specifications: Professional healthcare illustrations
- SEO compliance: All metadata fields populated

## Deployment Instructions

1. **Import Workflow**: Load JSON configuration into n8n instance
2. **Configure Credentials**: Set up all required API connections
3. **Test Components**: Verify each stage independently
4. **Schedule Activation**: Enable daily trigger
5. **Monitor Execution**: Review logs and output quality

