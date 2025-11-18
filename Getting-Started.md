# Getting Started

This guide will help you set up and run the AI PowerPoint Generator on your local machine or AWS.

## Prerequisites

### Required
- **AWS Account** with access to:
  - Amazon Bedrock
  - AWS Lambda
  - Amazon S3
  - Amazon API Gateway
- **Python 3.9+** installed
- **AWS CLI** configured with credentials
- **Git** for cloning the repository

### Optional
- **Node.js 16+** (for React frontend)
- **Docker** (for containerized deployment)

## Step 1: Clone the Repository

```bash
git clone https://github.com/KHemanthRaju/AI-PPT-Generator.git
cd AI-PPT-Generator
```

## Step 2: Install Python Dependencies

```bash
pip install -r requirements.txt
```

Required packages:
- `streamlit==1.29.0` - Web interface
- `boto3==1.34.0` - AWS SDK
- `python-pptx==0.6.21` - PowerPoint generation
- `Pillow>=10.0.0` - Image processing

## Step 3: Configure AWS Services

### 3.1 Enable Amazon Bedrock Models

1. Go to [AWS Bedrock Console](https://console.aws.amazon.com/bedrock/)
2. Navigate to **Model access**
3. Enable the following models:
   - **Claude 3.5 Sonnet v2** (for content generation)
   - **Amazon Nova Canvas v1** (for image generation, optional)

### 3.2 Create S3 Bucket

```bash
aws s3 mb s3://your-ppt-bucket-name --region us-east-1
```

Or use the AWS Console:
1. Go to S3 Console
2. Click "Create bucket"
3. Choose a unique name
4. Select your preferred region

### 3.3 Set Up IAM Permissions

Create an IAM role for Lambda with these permissions:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Action": [
        "bedrock:InvokeModel"
      ],
      "Resource": [
        "arn:aws:bedrock:*::foundation-model/anthropic.claude-3-5-sonnet-20241022-v2:0",
        "arn:aws:bedrock:*::foundation-model/amazon.nova-canvas-v1:0"
      ]
    },
    {
      "Effect": "Allow",
      "Action": [
        "s3:PutObject",
        "s3:GetObject"
      ],
      "Resource": "arn:aws:s3:::your-ppt-bucket-name/*"
    },
    {
      "Effect": "Allow",
      "Action": [
        "logs:CreateLogGroup",
        "logs:CreateLogStream",
        "logs:PutLogEvents"
      ],
      "Resource": "arn:aws:logs:*:*:*"
    }
  ]
}
```

## Step 4: Deploy Backend (AWS Lambda)

### Option A: Using Deployment Script

```bash
cd deployment
./deploy_lambda.sh
```

### Option B: Manual Deployment

1. **Create Lambda Layer** (for dependencies):
   ```bash
   ./build_layer.sh
   ```

2. **Create Lambda Function**:
   - Runtime: Python 3.9 or later
   - Handler: `lambda_final.lambda_handler`
   - Memory: 1024 MB (minimum for image generation)
   - Timeout: 300 seconds (5 minutes)
   - Environment variables:
     - `S3_BUCKET=your-ppt-bucket-name`
     - `ENABLE_NOVA_CANVAS=true` (optional, for image generation)

3. **Attach Lambda Layer**:
   - Upload the layer created in step 1
   - Attach to your Lambda function

4. **Create API Gateway**:
   - Create REST API
   - Create POST method: `/generate-ppt`
   - Integration: Your Lambda function
   - Enable CORS

## Step 5: Configure Environment Variables

### For Local Development

Create a `.env` file (or export variables):

```bash
export S3_BUCKET=your-ppt-bucket-name
export AWS_REGION=us-east-1
export ENABLE_NOVA_CANVAS=true
export API_URL=https://your-api-gateway-url/generate-ppt
```

### For Lambda

Set in Lambda console under Configuration → Environment variables:
- `S3_BUCKET`: Your S3 bucket name
- `ENABLE_NOVA_CANVAS`: `true` or `false`
- `AWS_REGION`: Your AWS region (e.g., `us-east-1`)

## Step 6: Run Frontend

### Option A: Streamlit (Recommended for Development)

```bash
streamlit run chatbot_frontend.py
```

The app will open at `http://localhost:8501`

### Option B: React Frontend (AWS Amplify)

```bash
cd amplify-frontend
npm install
npm start
```

For Amplify deployment, see [Deployment Guide](Deployment-Guide).

## Step 7: Test the System

### Test API Endpoint

```bash
curl -X POST https://your-api-gateway-url/generate-ppt \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Introduction to Machine Learning",
    "urls": ["https://en.wikipedia.org/wiki/Machine_learning"],
    "slide_count": 6
  }'
```

### Test Nova Canvas (Image Generation)

```bash
python examples/test_nova_canvas.py
```

## Verification Checklist

- [ ] AWS CLI configured: `aws sts get-caller-identity`
- [ ] Bedrock models enabled: `aws bedrock list-foundation-models`
- [ ] S3 bucket created and accessible
- [ ] Lambda function deployed with correct permissions
- [ ] API Gateway endpoint working
- [ ] Frontend can connect to API
- [ ] Test request generates a presentation

## Common Issues

### "Model not found" Error
- Ensure Bedrock models are enabled in the console
- Check IAM permissions include `bedrock:InvokeModel`

### "Access Denied" for S3
- Verify Lambda role has S3 permissions
- Check bucket name in environment variables

### Timeout Errors
- Increase Lambda timeout to 300 seconds
- Reduce number of slides if generating images

### Images Not Appearing
- Check `ENABLE_NOVA_CANVAS=true` is set
- Verify Nova Canvas model is enabled
- Check CloudWatch logs for errors

## Next Steps

- Read [Architecture](Architecture) to understand the system design
- Check [API Reference](API-Reference) for API usage
- See [Nova Canvas Integration](Nova-Canvas-Integration) for image generation setup
- Review [Troubleshooting](Troubleshooting) for common issues

## Local Development Tips

1. **Test Lambda Locally**:
   ```bash
   python test_lambda_local.py
   ```

2. **Use Local PPTX Creation**:
   ```python
   from src.utils.create_pptx_local import create_pptx_from_slides
   # Create PPTX without Lambda
   ```

3. **Debug Mode**:
   - Enable verbose logging in Lambda
   - Check CloudWatch logs for detailed errors
   - Use `print()` statements for debugging

## Support

If you encounter issues:
1. Check [Troubleshooting](Troubleshooting) guide
2. Review CloudWatch logs
3. Open an issue on GitHub

---

**Ready to generate presentations?** Try: `"Create a presentation about AI trends"`

