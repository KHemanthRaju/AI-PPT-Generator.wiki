# Nova Canvas Integration

Complete guide for using Amazon Nova Canvas image generation in the AI PowerPoint Generator.

## Overview

Amazon Nova Canvas is Amazon's advanced image generation model that creates high-quality, professional images from text descriptions. This integration automatically generates context-aware images for presentation slides.

## Features

- **Automatic Image Generation**: Images are generated for each content slide
- **Context-Aware**: Images are tailored to slide content and presentation theme
- **Professional Quality**: Premium quality settings ensure presentation-ready visuals
- **Seamless Integration**: Images are automatically embedded into PowerPoint slides
- **Optional Feature**: Can be enabled/disabled via environment variable

## How It Works

### Image Generation Flow

```
Slide Content (from Claude)
    ↓
Generate Image Prompt
    ↓
Call Nova Canvas API
    ↓
Decode Base64 Image
    ↓
Embed in PowerPoint Slide
```

### Image Positioning

Images are positioned on the **right side** of slides:
- **Left Side**: Bullet points (text content)
- **Right Side**: Generated image (4 inches wide)
- **Position**: 5.5 inches from left, 2 inches from top

## Setup Instructions

### Step 1: Enable Nova Canvas in Bedrock

1. Go to [AWS Bedrock Console](https://console.aws.amazon.com/bedrock/)
2. Navigate to **Model access** in the left sidebar
3. Click **Enable specific models**
4. Find **Amazon Nova Canvas v1** and click **Enable**
5. Wait for approval (usually instant for AWS accounts)

**Available Regions**:
- `us-east-1` (N. Virginia)
- `us-west-2` (Oregon)
- `eu-west-1` (Ireland)

### Step 2: Update IAM Permissions

Your Lambda execution role needs permission to invoke Nova Canvas:

```json
{
  "Effect": "Allow",
  "Action": ["bedrock:InvokeModel"],
  "Resource": [
    "arn:aws:bedrock:*::foundation-model/amazon.nova-canvas-v1:0"
  ]
}
```

### Step 3: Configure Environment Variable

Set in Lambda environment variables:

```bash
ENABLE_NOVA_CANVAS=true
```

To disable image generation:

```bash
ENABLE_NOVA_CANVAS=false
```

### Step 4: Verify Setup

Test the integration:

```bash
python examples/test_nova_canvas.py
```

Or test directly:

```python
from src.utils.nova_canvas import NovaCanvasGenerator

generator = NovaCanvasGenerator()
result = generator.test_nova_canvas()
print(result)
```

## API Usage

### Basic Image Generation

```python
import boto3
import json
import base64

bedrock = boto3.client('bedrock-runtime', region_name='us-east-1')

prompt = "Professional presentation illustration for: Machine Learning Overview. Clean, modern, professional business presentation visual."

body = {
    "taskType": "TEXT_IMAGE",
    "textToImageParams": {
        "text": prompt
    },
    "imageGenerationConfig": {
        "numberOfImages": 1,
        "width": 1024,
        "height": 768,
        "cfgScale": 7.5,
        "quality": "premium"
    }
}

response = bedrock.invoke_model(
    modelId='amazon.nova-canvas-v1:0',
    contentType="application/json",
    accept="application/json",
    body=json.dumps(body)
)

response_body = json.loads(response['body'].read())
image_base64 = response_body['images'][0]
image_bytes = base64.b64decode(image_base64)

# Save or use image_bytes
```

### Using the Utility Module

```python
from src.utils.nova_canvas import NovaCanvasGenerator

generator = NovaCanvasGenerator()

# Generate single image
image_bytes = generator.generate_image(
    prompt="Professional presentation illustration...",
    width=1024,
    height=768,
    cfg_scale=7.5
)

# Generate image for a slide
image_bytes = generator.generate_image_prompt(
    slide_title="Machine Learning Algorithms",
    slide_content=["Neural networks", "Deep learning", "Transformers"],
    presentation_topic="Artificial Intelligence"
)

# Generate images for multiple slides
slides_data = [
    {
        "title": "Slide 1",
        "content": ["Point 1", "Point 2"]
    },
    {
        "title": "Slide 2",
        "content": ["Point 3", "Point 4"]
    }
]

generator.generate_slide_images(
    slides_data=slides_data,
    presentation_topic="AI Overview",
    save_dir="./images"
)
```

## Configuration Options

### Image Generation Parameters

| Parameter | Description | Default | Range |
|-----------|-------------|---------|-------|
| `width` | Image width in pixels | 1024 | 512-1024 |
| `height` | Image height in pixels | 768 | 512-1024 |
| `cfgScale` | Guidance scale (higher = more adherence to prompt) | 7.5 | 1.0-20.0 |
| `quality` | Image quality | `"premium"` | `"standard"`, `"premium"` |
| `numberOfImages` | Number of images to generate | 1 | 1-4 |

### Recommended Settings

**For Presentations**:
```python
{
    "width": 1024,
    "height": 768,
    "cfgScale": 7.5,
    "quality": "premium"
}
```

**For Faster Generation** (lower quality):
```python
{
    "width": 768,
    "height": 512,
    "cfgScale": 6.0,
    "quality": "standard"
}
```

## Prompt Engineering

### Automatic Prompt Generation

The system automatically generates prompts based on:
- Slide title
- Slide content (first 3 bullet points)
- Overall presentation topic

**Example**:
```
Slide Title: "Machine Learning Algorithms"
Content: ["Neural networks", "Deep learning", "Transformers"]
Topic: "Artificial Intelligence"

Generated Prompt:
"Professional presentation illustration for: Machine Learning Algorithms

Context: Artificial Intelligence
Key concepts: Neural networks Deep learning Transformers

Style: Clean, modern, professional business presentation visual.
Minimalist design with relevant icons, diagrams, or conceptual imagery.
Suitable for corporate slideshow. High quality, well-composed."
```

### Custom Prompts

You can customize prompts by modifying `generate_image_prompt()` in `src/utils/nova_canvas.py`:

```python
def generate_image_prompt(self, slide_title, slide_content, presentation_topic):
    # Customize prompt format here
    content_summary = ' '.join(slide_content[:3])
    prompt = f"Your custom prompt format: {slide_title}..."
    return prompt
```

## Performance

### Generation Times

- **Single Image**: 5-8 seconds
- **4 Images** (typical presentation): 20-32 seconds
- **Sequential Processing**: Current implementation
- **Parallel Processing**: Future enhancement (would reduce to ~10-15s)

### File Sizes

- **Individual Images**: 400-800 KB (PNG, 1024x768)
- **PPTX with Images**: 2-5 MB (vs 50-100 KB text-only)

## Cost

### Pricing (as of 2024)

- **Standard Quality**: ~$0.04 per image
- **Premium Quality**: ~$0.04 per image
- **Per Presentation** (4-5 images): ~$0.16-0.20

### Cost Optimization

1. **Disable for Development**: Set `ENABLE_NOVA_CANVAS=false` during testing
2. **Use Standard Quality**: For non-critical presentations
3. **Reduce Image Count**: Generate images only for key slides
4. **Cache Images**: Reuse images for similar topics (future feature)

## Troubleshooting

### "Model not found" Error

**Cause**: Nova Canvas not enabled in Bedrock

**Solution**:
1. Go to Bedrock Console → Model access
2. Enable Amazon Nova Canvas v1
3. Wait for approval

### "Access Denied" Error

**Cause**: Lambda role missing permissions

**Solution**:
1. Add `bedrock:InvokeModel` permission
2. Resource: `arn:aws:bedrock:*::foundation-model/amazon.nova-canvas-v1:0`
3. Update Lambda role

### Images Not Appearing in PPTX

**Possible Causes**:
1. `ENABLE_NOVA_CANVAS=false` or not set
2. Image generation failed (check CloudWatch logs)
3. Lambda timeout before images generated
4. Insufficient `/tmp/` space

**Solution**:
1. Check environment variable
2. Review CloudWatch logs
3. Increase Lambda timeout
4. Check Lambda memory (1024 MB minimum)

### Poor Image Quality

**Solutions**:
1. Increase `cfgScale` to 8.0-9.0
2. Use `quality="premium"`
3. Improve prompt quality
4. Increase image dimensions (1024x768 recommended)

### Timeout Errors

**Cause**: Image generation takes too long

**Solutions**:
1. Increase Lambda timeout to 300 seconds
2. Reduce number of slides requiring images
3. Use standard quality instead of premium
4. Reduce image dimensions

## Best Practices

1. **Enable for Production**: Use `ENABLE_NOVA_CANVAS=true` for best results
2. **Monitor Costs**: Track image generation usage
3. **Check Logs**: Review CloudWatch logs for errors
4. **Test First**: Use test script before deploying
5. **Handle Failures**: System gracefully handles image generation failures
6. **Optimize Prompts**: Better prompts = better images

## Advanced Usage

### Custom Image Styles

Modify prompt generation to include style preferences:

```python
prompt = f"""Professional presentation illustration for: {slide_title}

Style: [Your custom style description]
Color scheme: [Preferred colors]
Mood: [Professional/Creative/Technical]
"""
```

### Batch Processing

Generate images in parallel (future enhancement):

```python
import concurrent.futures

with concurrent.futures.ThreadPoolExecutor(max_workers=4) as executor:
    futures = [
        executor.submit(generate_image, prompt)
        for prompt in prompts
    ]
    images = [f.result() for f in futures]
```

## Limitations

1. **Sequential Processing**: Images generated one at a time
2. **No Image Caching**: Each request generates new images
3. **Fixed Layout**: Images always on right side
4. **Single Image per Slide**: One image per content slide
5. **Region Availability**: Only available in specific regions

## Future Enhancements

- [ ] Parallel image generation
- [ ] Image caching for common topics
- [ ] Multiple image styles/presets
- [ ] User-configurable image positions
- [ ] Multiple images per slide
- [ ] Integration with other image models

## Support

For issues:
1. Check [Troubleshooting](#troubleshooting) section
2. Review CloudWatch logs
3. Test with `examples/test_nova_canvas.py`
4. Open GitHub issue

---

**Integration Version**: 1.0  
**Last Updated**: 2024-11-05

