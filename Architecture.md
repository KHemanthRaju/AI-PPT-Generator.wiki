# Architecture

This document describes the system architecture, components, and data flow of the AI PowerPoint Generator.

## System Overview

The AI PowerPoint Generator is a serverless application that combines web scraping, AI content generation, AI image generation, and PowerPoint creation into a single automated workflow.

## High-Level Architecture

```
┌─────────────────────────────────────────────────────────────┐
│                        USER INTERFACE                        │
│  ┌──────────────┐              ┌──────────────┐            │
│  │  Streamlit   │              │  React/Amplify│            │
│  │   Frontend   │              │   Frontend    │            │
│  └──────┬───────┘              └──────┬───────┘            │
└─────────┼──────────────────────────────┼────────────────────┘
          │                              │
          └──────────────┬───────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    AMAZON API GATEWAY                        │
│              POST /generate-ppt                              │
└────────────────────────┬─────────────────────────────────────┘
                         │
                         ▼
┌─────────────────────────────────────────────────────────────┐
│                    AWS LAMBDA FUNCTION                       │
│                  (lambda_final.py)                           │
│                                                              │
│  ┌────────────────────────────────────────────────────┐     │
│  │  1. Web Scraping                                   │     │
│  │     - Extract content from URLs                    │     │
│  │     - Clean HTML and extract text                  │     │
│  └────────────────────────────────────────────────────┘     │
│                         │                                    │
│                         ▼                                    │
│  ┌────────────────────────────────────────────────────┐     │
│  │  2. Content Generation (Claude 3.5 Sonnet)         │     │
│  │     - Generate slide structure                     │     │
│  │     - Create titles and bullet points              │     │
│  │     - Assign colors and formatting                 │     │
│  └────────────────────────────────────────────────────┘     │
│                         │                                    │
│                         ▼                                    │
│  ┌────────────────────────────────────────────────────┐     │
│  │  3. Image Generation (Nova Canvas) [Optional]      │     │
│  │     - Generate context-aware images                │     │
│  │     - One image per content slide                  │     │
│  └────────────────────────────────────────────────────┘     │
│                         │                                    │
│                         ▼                                    │
│  ┌────────────────────────────────────────────────────┐     │
│  │  4. PowerPoint Creation (python-pptx)              │     │
│  │     - Create slides with layout                    │     │
│  │     - Add text, images, and formatting             │     │
│  └────────────────────────────────────────────────────┘     │
│                         │                                    │
│                         ▼                                    │
│  ┌────────────────────────────────────────────────────┐     │
│  │  5. S3 Upload & URL Generation                     │     │
│  │     - Upload PPTX to S3                           │     │
│  │     - Generate presigned download URL              │     │
│  └────────────────────────────────────────────────────┘     │
└────────────────────────┬─────────────────────────────────────┘
                         │
          ┌──────────────┼──────────────┐
          │              │              │
          ▼              ▼              ▼
┌──────────────┐ ┌──────────────┐ ┌──────────────┐
│ Amazon       │ │ Amazon       │ │ Amazon S3    │
│ Bedrock      │ │ Bedrock      │ │              │
│ (Claude)     │ │ (Nova Canvas)│ │ (Storage)    │
└──────────────┘ └──────────────┘ └──────────────┘
```

## Component Details

### 1. Frontend Layer

#### Streamlit Frontend (`chatbot_frontend.py`)
- **Purpose**: Interactive web interface for users
- **Features**:
  - Chat-based input
  - Real-time progress indicators
  - Download links for generated presentations
- **Technology**: Streamlit 1.29.0

#### React/Amplify Frontend (`amplify-frontend/`)
- **Purpose**: Production-ready web application
- **Features**:
  - Modern React UI
  - AWS Amplify hosting
  - Responsive design
- **Technology**: React 18.2.0, AWS Amplify

### 2. API Layer

#### Amazon API Gateway
- **Endpoint**: `/generate-ppt` (POST)
- **Integration**: AWS Lambda
- **CORS**: Enabled for frontend access
- **Authentication**: Optional (can add API keys or Cognito)

### 3. Compute Layer

#### AWS Lambda Function (`lambda_final.py`)
- **Runtime**: Python 3.9+
- **Memory**: 1024 MB (minimum for image generation)
- **Timeout**: 300 seconds (5 minutes)
- **Handler**: `lambda_handler(event, context)`

**Key Functions**:
- `extract_text_from_html()`: Web scraping and content extraction
- `generate_image_with_nova()`: AI image generation
- `lambda_handler()`: Main orchestration function

### 4. AI Services

#### Amazon Bedrock - Claude 3.5 Sonnet
- **Model**: `anthropic.claude-3-5-sonnet-20241022-v2:0`
- **Purpose**: Content generation
- **Input**: Presentation description + scraped web content
- **Output**: Structured JSON with slide data
- **Processing Time**: 3-5 seconds

#### Amazon Bedrock - Nova Canvas
- **Model**: `amazon.nova-canvas-v1:0`
- **Purpose**: Image generation
- **Input**: Slide title, content, and presentation topic
- **Output**: Base64-encoded PNG images
- **Processing Time**: 5-8 seconds per image
- **Optional**: Controlled by `ENABLE_NOVA_CANVAS` environment variable

### 5. Storage Layer

#### Amazon S3
- **Purpose**: Store generated PowerPoint files
- **Bucket**: Configurable via `S3_BUCKET` environment variable
- **File Naming**: `presentation_<uuid>.pptx`
- **Access**: Presigned URLs with 24-hour expiry
- **Lifecycle**: Files can be automatically deleted after expiry

## Data Flow

### Request Flow

1. **User Input**:
   ```json
   {
     "description": "Introduction to Machine Learning",
     "urls": ["https://example.com/ml-article"],
     "slide_count": 6
   }
   ```

2. **Web Scraping**:
   - Extract HTML from URLs
   - Clean and extract text (max 2000 chars per URL)
   - Aggregate all content

3. **Content Generation**:
   - Send to Claude 3.5 Sonnet with prompt
   - Receive structured JSON:
     ```json
     {
       "slides": [
         {
           "title": "Slide Title",
           "content": ["bullet 1", "bullet 2"],
           "bg_color": "#1f4e79",
           "text_color": "#ffffff"
         }
       ]
     }
     ```

4. **Image Generation** (if enabled):
   - For each content slide:
     - Generate prompt from slide content
     - Call Nova Canvas API
     - Decode base64 image
     - Store image bytes

5. **PowerPoint Creation**:
   - Create PPTX file using python-pptx
   - Add slides with:
     - Background colors
     - Titles and bullet points
     - Generated images (if available)
   - Save to `/tmp/` directory

6. **S3 Upload**:
   - Upload PPTX to S3
   - Generate presigned URL (24-hour expiry)
   - Clean up local files

7. **Response**:
   ```json
   {
     "statusCode": 200,
     "body": {
       "message": "PowerPoint created successfully",
       "download_url": "https://s3.amazonaws.com/...",
       "slides": {...},
       "pptx_info": {
         "filename": "presentation_abc123.pptx",
         "size_bytes": 2458631,
         "slide_count": 6
       }
     }
   }
   ```

## Slide Layout

Each slide follows this structure:

```
┌─────────────────────────────────────────────────────┐
│                    SLIDE TITLE                       │
│                  (Custom Color)                      │
│                                                      │
│  • Bullet Point 1        [AI-Generated Image]       │
│  • Bullet Point 2        [  1024 x 768 px  ]       │
│  • Bullet Point 3        [   Professional   ]       │
│  • Bullet Point 4        [     Styled       ]       │
│                                                      │
└─────────────────────────────────────────────────────┘
```

- **Left Side**: Bullet points (text content)
- **Right Side**: Generated image (if enabled)
- **Background**: Custom color per slide
- **Text Color**: Contrasting color for readability

## Performance Characteristics

### Timing Breakdown (6-slide presentation)

| Step | Time | Notes |
|------|------|-------|
| Web Scraping | 2-3s | Depends on URL count |
| Claude Content Generation | 3-5s | Consistent |
| Nova Canvas (4 images) | 20-32s | Sequential (5-8s each) |
| PowerPoint Creation | 1-2s | Fast |
| S3 Upload | 1-2s | Depends on file size |
| **Total** | **27-44s** | With images |
| **Total (no images)** | **6-11s** | Text-only |

### File Sizes

- **Text-only PPTX**: 50-100 KB
- **PPTX with images**: 2-5 MB
- **Individual images**: 400-800 KB each (PNG, 1024x768)

## Cost Analysis

### Per Presentation (6 slides with images)

| Service | Usage | Cost |
|---------|-------|------|
| Claude 3.5 Sonnet | ~5K tokens | ~$0.015 |
| Nova Canvas | 4 images × 1024×768 | ~$0.160 |
| Lambda | 1024MB × 45s | ~$0.001 |
| S3 Storage | 3MB × 1 day | <$0.001 |
| **Total** | | **~$0.18** |

### Per Presentation (text-only)

| Service | Usage | Cost |
|---------|-------|------|
| Claude 3.5 Sonnet | ~5K tokens | ~$0.015 |
| Lambda | 512MB × 10s | <$0.001 |
| S3 Storage | 80KB × 1 day | <$0.001 |
| **Total** | | **~$0.02** |

## Error Handling

### Strategy

1. **Web Scraping Failure**:
   - Log error for specific URL
   - Continue with other URLs
   - Use available content

2. **Claude Generation Failure**:
   - Catch JSON decode errors
   - Use fallback template
   - Return error response

3. **Nova Canvas Failure**:
   - Log warning (non-critical)
   - Continue without image
   - Presentation still succeeds

4. **PowerPoint Creation Failure**:
   - Fall back to JSON response
   - Client can create PPTX locally

5. **S3 Upload Failure**:
   - Return 500 error
   - Log to CloudWatch
   - User can retry

## Security Considerations

1. **IAM Roles**: Least privilege principle
2. **Presigned URLs**: 24-hour expiry
3. **Input Validation**: URL and JSON validation
4. **Temporary Files**: Automatic cleanup
5. **Error Messages**: Sanitized (no sensitive info)

## Scalability

- **Auto-scaling**: Lambda automatically scales
- **Concurrent Requests**: Handled independently
- **S3**: Unlimited storage capacity
- **Bedrock**: High throughput available

## Monitoring

- **CloudWatch Logs**: Lambda execution logs
- **CloudWatch Metrics**: Invocations, errors, duration
- **S3 Access Logs**: File access tracking
- **API Gateway Logs**: Request/response logging

## Future Enhancements

- Parallel image generation (faster processing)
- Image caching for common topics
- Multiple image styles/presets
- User-configurable layouts
- Integration with other image models
- Batch processing support

---

**Architecture Version**: 2.0 (with Nova Canvas)  
**Last Updated**: 2024-11-05

