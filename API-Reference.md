# API Reference

Complete reference for the AI PowerPoint Generator API.

## Base URL

```
https://your-api-gateway-url.execute-api.region.amazonaws.com/prod
```

## Endpoints

### Generate PowerPoint

Creates a PowerPoint presentation from a description and optional URLs.

**Endpoint**: `POST /generate-ppt`

**Request Headers**:
```
Content-Type: application/json
```

**Request Body**:
```json
{
  "description": "string (required)",
  "urls": ["string (optional)"],
  "slide_count": number (optional, default: 6)
}
```

**Request Parameters**:

| Parameter | Type | Required | Default | Description |
|-----------|------|----------|---------|-------------|
| `description` | string | Yes | - | Topic or description for the presentation |
| `urls` | array[string] | No | `[]` | URLs to scrape for content |
| `slide_count` | number | No | `6` | Total number of slides (includes title and thank you slides) |

**Example Request**:
```bash
curl -X POST https://your-api-gateway-url/generate-ppt \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Introduction to Machine Learning",
    "urls": [
      "https://en.wikipedia.org/wiki/Machine_learning",
      "https://www.ibm.com/cloud/learn/machine-learning"
    ],
    "slide_count": 8
  }'
```

**Example Request (Minimal)**:
```bash
curl -X POST https://your-api-gateway-url/generate-ppt \
  -H "Content-Type: application/json" \
  -d '{
    "description": "AI Trends 2024"
  }'
```

## Response Format

### Success Response

**Status Code**: `200 OK`

**Response Body**:
```json
{
  "statusCode": 200,
  "body": {
    "message": "PowerPoint created successfully",
    "download_url": "https://s3.amazonaws.com/bucket/presentation_abc123.pptx?X-Amz-Algorithm=...",
    "slides": {
      "slides": [
        {
          "title": "Introduction to Machine Learning",
          "content": [
            "Machine learning is a subset of artificial intelligence",
            "It enables systems to learn from data",
            "Applications include image recognition and natural language processing"
          ],
          "bg_color": "#1f4e79",
          "text_color": "#ffffff"
        }
      ]
    },
    "pptx_info": {
      "filename": "presentation_abc123.pptx",
      "size_bytes": 2458631,
      "slide_count": 6,
      "format": "pptx"
    }
  }
}
```

**Response Fields**:

| Field | Type | Description |
|-------|------|-------------|
| `statusCode` | number | HTTP status code (200 for success) |
| `body.message` | string | Success message |
| `body.download_url` | string | Presigned S3 URL (24-hour expiry) |
| `body.slides` | object | Generated slide data structure |
| `body.slides.slides` | array | Array of slide objects |
| `body.slides.slides[].title` | string | Slide title |
| `body.slides.slides[].content` | array[string] | Bullet points |
| `body.slides.slides[].bg_color` | string | Background color (hex) |
| `body.slides.slides[].text_color` | string | Text color (hex) |
| `body.pptx_info` | object | PowerPoint file metadata |
| `body.pptx_info.filename` | string | Generated filename |
| `body.pptx_info.size_bytes` | number | File size in bytes |
| `body.pptx_info.slide_count` | number | Number of slides |
| `body.pptx_info.format` | string | File format ("pptx") |

### Error Responses

#### 400 Bad Request

**Status Code**: `400`

**Response Body**:
```json
{
  "statusCode": 400,
  "body": {
    "error": "Invalid request: description is required"
  }
}
```

**Common Causes**:
- Missing required `description` field
- Invalid JSON format
- Invalid `slide_count` (must be positive number)

#### 500 Internal Server Error

**Status Code**: `500`

**Response Body**:
```json
{
  "statusCode": 500,
  "body": {
    "error": "Failed to create PowerPoint: [error details]"
  }
}
```

**Common Causes**:
- Bedrock model access denied
- S3 upload failure
- Lambda timeout
- Invalid slide data from Claude

## Usage Examples

### Python

```python
import requests
import json

url = "https://your-api-gateway-url/generate-ppt"

payload = {
    "description": "Introduction to Quantum Computing",
    "urls": [
        "https://en.wikipedia.org/wiki/Quantum_computing"
    ],
    "slide_count": 8
}

headers = {
    "Content-Type": "application/json"
}

response = requests.post(url, json=payload, headers=headers)

if response.status_code == 200:
    data = response.json()
    download_url = data["body"]["download_url"]
    print(f"Presentation ready: {download_url}")
else:
    print(f"Error: {response.text}")
```

### JavaScript/Node.js

```javascript
const axios = require('axios');

const url = 'https://your-api-gateway-url/generate-ppt';

const payload = {
  description: 'Introduction to Quantum Computing',
  urls: ['https://en.wikipedia.org/wiki/Quantum_computing'],
  slide_count: 8
};

axios.post(url, payload, {
  headers: {
    'Content-Type': 'application/json'
  }
})
.then(response => {
  const downloadUrl = response.data.body.download_url;
  console.log(`Presentation ready: ${downloadUrl}`);
})
.catch(error => {
  console.error('Error:', error.response?.data || error.message);
});
```

### cURL

```bash
curl -X POST https://your-api-gateway-url/generate-ppt \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Introduction to Quantum Computing",
    "urls": ["https://en.wikipedia.org/wiki/Quantum_computing"],
    "slide_count": 8
  }' \
  | jq '.body.download_url'
```

## Rate Limiting

- **Default**: No explicit rate limiting (depends on API Gateway configuration)
- **Lambda Concurrency**: AWS account limits apply
- **Bedrock**: Subject to AWS service quotas

## Timeout

- **API Gateway**: 29 seconds (default)
- **Lambda**: 300 seconds (5 minutes) - configurable
- **Typical Response Time**: 27-44 seconds (with images), 6-11 seconds (text-only)

## Download URL

The `download_url` in the response is a presigned S3 URL with:
- **Expiry**: 24 hours
- **Method**: GET
- **Format**: Direct download link

**Example**:
```
https://ppt-bucket.s3.amazonaws.com/presentation_abc123.pptx?X-Amz-Algorithm=AWS4-HMAC-SHA256&X-Amz-Credential=...
```

## Image Generation

Images are automatically generated if:
- `ENABLE_NOVA_CANVAS` environment variable is set to `true`
- Nova Canvas model is enabled in Bedrock
- Slide is a content slide (not title or thank you slide)

Images are included in the PPTX file but not returned separately in the API response.

## Best Practices

1. **Error Handling**: Always check `statusCode` before accessing response data
2. **Timeout**: Set appropriate timeout values (recommended: 60+ seconds)
3. **Retry Logic**: Implement retry for 500 errors with exponential backoff
4. **URL Validation**: Validate URLs before sending (optional but recommended)
5. **Slide Count**: Keep slide count reasonable (6-15 slides recommended)
6. **URL Count**: Limit URLs to 3-5 for best performance

## Testing

### Test with Minimal Request

```bash
curl -X POST https://your-api-gateway-url/generate-ppt \
  -H "Content-Type: application/json" \
  -d '{"description": "Test Presentation"}'
```

### Test with Full Request

```bash
curl -X POST https://your-api-gateway-url/generate-ppt \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Comprehensive Test",
    "urls": [
      "https://en.wikipedia.org/wiki/Artificial_intelligence"
    ],
    "slide_count": 10
  }'
```

## Webhook Support

Currently not supported. Future enhancement may include:
- Webhook URL in request
- Async processing
- Webhook notification on completion

## Authentication

Currently, the API is open (no authentication). For production:
- Add API Gateway API keys
- Use AWS Cognito for user authentication
- Implement custom authorizer

## CORS

CORS is enabled for the following origins:
- `http://localhost:8501` (Streamlit default)
- `http://localhost:3000` (React default)
- Custom origins can be configured in API Gateway

---

**API Version**: 2.0  
**Last Updated**: 2024-11-05

