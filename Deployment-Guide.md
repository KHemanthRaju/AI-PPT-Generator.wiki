# Deployment Guide

Complete guide for deploying the AI PowerPoint Generator to AWS.

## Deployment Options

1. **AWS Lambda + API Gateway** (Recommended) - Serverless, cost-effective
2. **AWS Amplify** - Frontend hosting
3. **EC2/ECS** - Containerized deployment
4. **Local Development** - For testing

## Option 1: AWS Lambda Deployment (Recommended)

### Prerequisites

- AWS CLI configured
- AWS account with appropriate permissions
- Python 3.9+ installed locally
- S3 bucket created

### Step 1: Create Lambda Layer

The Lambda layer contains all Python dependencies.

```bash
./build_layer.sh
```

Or manually:

```bash
mkdir -p lambda-layer/python
pip install -r requirements-lambda.txt -t lambda-layer/python/
cd lambda-layer
zip -r ../lambda-layer.zip python/
```

### Step 2: Create S3 Bucket

```bash
aws s3 mb s3://your-ppt-bucket-name --region us-east-1
```

### Step 3: Create IAM Role

Create an IAM role for Lambda with these policies:

**Trust Policy**:
```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": "sts:AssumeRole"
    }
  ]
}
```

**Permissions Policy**:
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

### Step 4: Deploy Lambda Function

#### Using Deployment Script

```bash
cd deployment
./deploy_lambda.sh
```

#### Manual Deployment

1. **Package Lambda Code**:
   ```bash
   zip -r lambda-deployment.zip lambda_final.py
   ```

2. **Create Lambda Function**:
   ```bash
   aws lambda create-function \
     --function-name ai-ppt-generator \
     --runtime python3.9 \
     --role arn:aws:iam::ACCOUNT_ID:role/lambda-execution-role \
     --handler lambda_final.lambda_handler \
     --zip-file fileb://lambda-deployment.zip \
     --timeout 300 \
     --memory-size 1024 \
     --environment Variables="{
       S3_BUCKET=your-ppt-bucket-name,
       ENABLE_NOVA_CANVAS=true,
       AWS_REGION=us-east-1
     }"
   ```

3. **Upload Lambda Layer**:
   ```bash
   aws lambda publish-layer-version \
     --layer-name ai-ppt-dependencies \
     --zip-file fileb://lambda-layer.zip \
     --compatible-runtimes python3.9
   ```

4. **Attach Layer to Function**:
   ```bash
   aws lambda update-function-configuration \
     --function-name ai-ppt-generator \
     --layers arn:aws:lambda:REGION:ACCOUNT_ID:layer:ai-ppt-dependencies:1
   ```

### Step 5: Create API Gateway

1. **Create REST API**:
   ```bash
   aws apigateway create-rest-api \
     --name ai-ppt-api \
     --description "AI PowerPoint Generator API"
   ```

2. **Create Resource and Method**:
   - Use AWS Console or CloudFormation template
   - Resource: `/generate-ppt`
   - Method: `POST`
   - Integration: Lambda function `ai-ppt-generator`

3. **Enable CORS**:
   - Add CORS headers in API Gateway
   - Or use the provided `fix-cors.js` script

4. **Deploy API**:
   ```bash
   aws apigateway create-deployment \
     --rest-api-id YOUR_API_ID \
     --stage-name prod
   ```

### Step 6: Test Deployment

```bash
curl -X POST https://YOUR_API_ID.execute-api.REGION.amazonaws.com/prod/generate-ppt \
  -H "Content-Type: application/json" \
  -d '{
    "description": "Test Presentation",
    "slide_count": 6
  }'
```

## Option 2: CloudFormation Deployment

Use the provided CloudFormation template for automated deployment.

### Deploy with CloudFormation

```bash
cd deployment
./deploy-cloudformation.sh
```

Or manually:

```bash
aws cloudformation create-stack \
  --stack-name ai-ppt-generator \
  --template-body file://cloudformation-template.yaml \
  --parameters ParameterKey=S3BucketName,ParameterValue=your-ppt-bucket \
               ParameterKey=EnableNovaCanvas,ParameterValue=true \
  --capabilities CAPABILITY_NAMED_IAM
```

### CloudFormation Template Parameters

| Parameter | Description | Default |
|-----------|-------------|---------|
| `S3BucketName` | S3 bucket for storing PPTX files | Required |
| `EnableNovaCanvas` | Enable image generation | `true` |
| `LambdaMemorySize` | Lambda memory (MB) | `1024` |
| `LambdaTimeout` | Lambda timeout (seconds) | `300` |

## Option 3: Frontend Deployment (AWS Amplify)

### Deploy React Frontend

1. **Push to GitHub**:
   ```bash
   git add .
   git commit -m "Deploy frontend"
   git push origin main
   ```

2. **Connect to Amplify**:
   - Go to AWS Amplify Console
   - Click "New app" → "Host web app"
   - Connect to GitHub repository
   - Select `amplify-frontend` as root directory

3. **Configure Build Settings**:
   ```yaml
   version: 1
   frontend:
     phases:
       preBuild:
         commands:
           - cd amplify-frontend
           - npm install
       build:
         commands:
           - npm run build
     artifacts:
       baseDirectory: amplify-frontend/build
       files:
         - '**/*'
     cache:
       paths:
         - amplify-frontend/node_modules/**/*
   ```

4. **Set Environment Variables**:
   - `REACT_APP_API_URL`: Your API Gateway URL

5. **Deploy**:
   - Amplify will automatically deploy on push

### Deploy Streamlit Frontend (Alternative)

For Streamlit, use Streamlit Cloud or EC2:

```bash
# On EC2 instance
pip install streamlit
streamlit run chatbot_frontend.py --server.port 8501
```

## Option 4: Docker Deployment

### Build Docker Image

```dockerfile
FROM python:3.9-slim

WORKDIR /app

COPY requirements.txt .
RUN pip install -r requirements.txt

COPY . .

CMD ["streamlit", "run", "chatbot_frontend.py", "--server.port", "8501", "--server.address", "0.0.0.0"]
```

### Build and Run

```bash
docker build -t ai-ppt-generator .
docker run -p 8501:8501 \
  -e S3_BUCKET=your-bucket \
  -e API_URL=https://your-api-url/generate-ppt \
  ai-ppt-generator
```

### Deploy to ECS/Fargate

```bash
# Push to ECR
aws ecr create-repository --repository-name ai-ppt-generator
docker tag ai-ppt-generator:latest ACCOUNT.dkr.ecr.REGION.amazonaws.com/ai-ppt-generator:latest
docker push ACCOUNT.dkr.ecr.REGION.amazonaws.com/ai-ppt-generator:latest

# Create ECS task definition and service
# (Use AWS Console or CLI)
```

## Environment Variables

### Lambda Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `S3_BUCKET` | Yes | S3 bucket name for storing PPTX files |
| `ENABLE_NOVA_CANVAS` | No | Enable image generation (`true`/`false`) |
| `AWS_REGION` | No | AWS region (default: `us-east-1`) |

### Frontend Environment Variables

| Variable | Required | Description |
|----------|----------|-------------|
| `API_URL` | Yes | API Gateway endpoint URL |
| `REACT_APP_API_URL` | Yes | API URL for React app (Amplify) |

## Monitoring and Logging

### CloudWatch Logs

Lambda logs are automatically sent to CloudWatch:

```bash
# View logs
aws logs tail /aws/lambda/ai-ppt-generator --follow
```

### CloudWatch Metrics

Monitor:
- Lambda invocations
- Lambda errors
- Lambda duration
- API Gateway requests
- API Gateway 4xx/5xx errors

### Alarms

Set up CloudWatch alarms for:
- High error rate (>5%)
- High latency (>60s)
- Lambda throttles

## Updating Deployment

### Update Lambda Function

```bash
# Package new code
zip -r lambda-deployment.zip lambda_final.py

# Update function
aws lambda update-function-code \
  --function-name ai-ppt-generator \
  --zip-file fileb://lambda-deployment.zip
```

### Update Lambda Layer

```bash
# Rebuild layer
./build_layer.sh

# Publish new version
aws lambda publish-layer-version \
  --layer-name ai-ppt-dependencies \
  --zip-file fileb://lambda-layer.zip \
  --compatible-runtimes python3.9

# Update function to use new layer version
aws lambda update-function-configuration \
  --function-name ai-ppt-generator \
  --layers arn:aws:lambda:REGION:ACCOUNT_ID:layer:ai-ppt-dependencies:2
```

## Rollback

### Rollback Lambda Function

```bash
# List versions
aws lambda list-versions-by-function --function-name ai-ppt-generator

# Update alias to previous version
aws lambda update-alias \
  --function-name ai-ppt-generator \
  --name PROD \
  --function-version PREVIOUS_VERSION
```

### Rollback CloudFormation

```bash
aws cloudformation cancel-update-stack --stack-name ai-ppt-generator
```

## Troubleshooting Deployment

### Lambda Deployment Issues

**Issue**: "Module not found"
- **Solution**: Ensure Lambda layer is attached and contains all dependencies

**Issue**: "Timeout"
- **Solution**: Increase Lambda timeout to 300 seconds

**Issue**: "Out of memory"
- **Solution**: Increase Lambda memory to 1024 MB or higher

### API Gateway Issues

**Issue**: "CORS error"
- **Solution**: Enable CORS in API Gateway or use `fix-cors.js` script

**Issue**: "502 Bad Gateway"
- **Solution**: Check Lambda logs, ensure Lambda is working correctly

### S3 Issues

**Issue**: "Access Denied"
- **Solution**: Verify Lambda IAM role has S3 permissions

## Cost Optimization

1. **Lambda**: Use appropriate memory (1024 MB minimum for images)
2. **S3**: Set lifecycle policies to delete old files
3. **API Gateway**: Use caching for repeated requests
4. **Bedrock**: Monitor usage, consider caching common requests

## Security Checklist

- [ ] IAM roles use least privilege
- [ ] S3 bucket has appropriate bucket policy
- [ ] API Gateway has authentication (if needed)
- [ ] Environment variables don't contain secrets
- [ ] CloudWatch logs don't expose sensitive data
- [ ] Presigned URLs have appropriate expiry

## Production Recommendations

1. **Enable API Gateway API Keys** or Cognito authentication
2. **Set up CloudWatch alarms** for monitoring
3. **Configure S3 lifecycle policies** for automatic cleanup
4. **Enable CloudTrail** for audit logging
5. **Use AWS WAF** for API Gateway protection
6. **Set up CI/CD pipeline** for automated deployments
7. **Implement rate limiting** in API Gateway
8. **Use AWS Secrets Manager** for sensitive configuration

---

**Deployment Version**: 2.0  
**Last Updated**: 2024-11-05

