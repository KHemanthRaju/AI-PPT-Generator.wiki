# Troubleshooting

Common issues and solutions for the AI PowerPoint Generator.

## General Issues

### API Returns 500 Error

**Symptoms**: API Gateway returns 500 Internal Server Error

**Possible Causes**:
1. Lambda function error
2. Bedrock model access denied
3. S3 upload failure
4. Lambda timeout

**Solutions**:
1. Check CloudWatch logs for Lambda function
2. Verify Bedrock models are enabled
3. Check S3 bucket permissions
4. Increase Lambda timeout to 300 seconds

**Check Logs**:
```bash
aws logs tail /aws/lambda/ai-ppt-generator --follow
```

### "Model not found" Error

**Symptoms**: Error message about Bedrock model not found

**Cause**: Bedrock models not enabled in your AWS account

**Solution**:
1. Go to [AWS Bedrock Console](https://console.aws.amazon.com/bedrock/)
2. Navigate to **Model access**
3. Enable:
   - Claude 3.5 Sonnet v2
   - Amazon Nova Canvas v1 (if using images)

### "Access Denied" Error

**Symptoms**: Permission denied errors from AWS services

**Possible Causes**:
1. Lambda IAM role missing permissions
2. S3 bucket policy too restrictive
3. Bedrock access not granted

**Solutions**:

1. **Check Lambda Role Permissions**:
   ```json
   {
     "Effect": "Allow",
     "Action": [
       "bedrock:InvokeModel",
       "s3:PutObject",
       "s3:GetObject",
       "logs:CreateLogGroup",
       "logs:CreateLogStream",
       "logs:PutLogEvents"
     ],
     "Resource": "*"
   }
   ```

2. **Verify S3 Bucket Policy**:
   ```json
   {
     "Effect": "Allow",
     "Principal": {
       "Service": "lambda.amazonaws.com"
     },
     "Action": ["s3:PutObject", "s3:GetObject"],
     "Resource": "arn:aws:s3:::your-bucket/*"
   }
   ```

3. **Check Bedrock Model Access**:
   - Ensure models are enabled in Bedrock console
   - Verify IAM role has `bedrock:InvokeModel` permission

## Lambda Issues

### Lambda Timeout

**Symptoms**: Request times out before completion

**Cause**: Lambda execution exceeds timeout limit

**Solutions**:
1. Increase Lambda timeout to 300 seconds (5 minutes)
2. Reduce number of slides
3. Disable image generation if not needed
4. Optimize code for faster execution

**Update Timeout**:
```bash
aws lambda update-function-configuration \
  --function-name ai-ppt-generator \
  --timeout 300
```

### Lambda Out of Memory

**Symptoms**: Lambda runs out of memory

**Cause**: Insufficient memory allocation

**Solutions**:
1. Increase Lambda memory to 1024 MB (minimum for images)
2. For text-only, 512 MB may be sufficient

**Update Memory**:
```bash
aws lambda update-function-configuration \
  --function-name ai-ppt-generator \
  --memory-size 1024
```

### Module Not Found Errors

**Symptoms**: `ModuleNotFoundError` in Lambda logs

**Cause**: Dependencies not included in Lambda layer

**Solutions**:
1. Rebuild Lambda layer with all dependencies
2. Ensure layer is attached to Lambda function
3. Check layer version is correct

**Rebuild Layer**:
```bash
./build_layer.sh
aws lambda update-function-configuration \
  --function-name ai-ppt-generator \
  --layers arn:aws:lambda:REGION:ACCOUNT:layer:ai-ppt-dependencies:VERSION
```

## Image Generation Issues

### Images Not Appearing in PPTX

**Symptoms**: PowerPoint created but no images

**Possible Causes**:
1. `ENABLE_NOVA_CANVAS` not set or set to `false`
2. Nova Canvas model not enabled
3. Image generation failed silently
4. Lambda timeout before images generated

**Solutions**:
1. Check environment variable: `ENABLE_NOVA_CANVAS=true`
2. Verify Nova Canvas is enabled in Bedrock
3. Check CloudWatch logs for image generation errors
4. Increase Lambda timeout

**Check Environment Variable**:
```bash
aws lambda get-function-configuration \
  --function-name ai-ppt-generator \
  --query 'Environment.Variables.ENABLE_NOVA_CANVAS'
```

### Poor Image Quality

**Symptoms**: Generated images are low quality or not relevant

**Solutions**:
1. Increase `cfgScale` to 8.0-9.0 in code
2. Use `quality="premium"` setting
3. Improve prompt quality
4. Increase image dimensions (1024x768 recommended)

**Update Code**:
```python
"imageGenerationConfig": {
    "cfgScale": 8.0,  # Increase from 7.5
    "quality": "premium"
}
```

### Image Generation Timeout

**Symptoms**: Images take too long to generate

**Solutions**:
1. Increase Lambda timeout
2. Reduce number of slides requiring images
3. Use standard quality instead of premium
4. Reduce image dimensions

## S3 Issues

### S3 Upload Fails

**Symptoms**: Error uploading PPTX to S3

**Possible Causes**:
1. Bucket doesn't exist
2. Lambda role lacks S3 permissions
3. Bucket policy too restrictive
4. Incorrect bucket name in environment variable

**Solutions**:
1. Verify bucket exists: `aws s3 ls s3://your-bucket-name`
2. Check Lambda role has `s3:PutObject` permission
3. Verify bucket name in `S3_BUCKET` environment variable
4. Check bucket policy allows Lambda access

### Presigned URL Not Working

**Symptoms**: Download link doesn't work or expires immediately

**Solutions**:
1. Check URL expiry time (default: 24 hours)
2. Verify S3 bucket is accessible
3. Check CORS configuration if accessing from browser

## API Gateway Issues

### CORS Errors

**Symptoms**: Browser shows CORS error when calling API

**Solutions**:
1. Enable CORS in API Gateway
2. Add CORS headers manually
3. Use provided `fix-cors.js` script

**Enable CORS**:
- Go to API Gateway Console
- Select your API and method
- Click "Actions" → "Enable CORS"
- Deploy API

### 502 Bad Gateway

**Symptoms**: API Gateway returns 502 error

**Cause**: Lambda function error or timeout

**Solutions**:
1. Check Lambda function logs
2. Verify Lambda is working correctly
3. Check Lambda timeout settings
4. Ensure Lambda is in same region as API Gateway

## Frontend Issues

### Frontend Can't Connect to API

**Symptoms**: Frontend shows connection error

**Solutions**:
1. Verify API Gateway URL is correct
2. Check CORS is enabled
3. Verify API Gateway is deployed
4. Check network/firewall settings

**Update API URL**:
```python
# In chatbot_frontend.py
API_URL = os.environ.get('API_URL', 'https://your-api-url/generate-ppt')
```

### Streamlit Not Starting

**Symptoms**: Streamlit app won't start

**Solutions**:
1. Check Python version (3.9+)
2. Install dependencies: `pip install -r requirements.txt`
3. Check port 8501 is available
4. Verify Streamlit is installed: `pip install streamlit`

## Content Generation Issues

### Claude Returns Invalid JSON

**Symptoms**: Error parsing Claude response

**Solutions**:
1. Check CloudWatch logs for Claude response
2. Verify Claude model is enabled
3. Check prompt format is correct
4. System has fallback template if JSON parsing fails

### Slides Are Empty or Malformed

**Symptoms**: Generated slides have no content or wrong structure

**Solutions**:
1. Provide better description in request
2. Include relevant URLs for content
3. Check Claude response in logs
4. Verify slide_count is reasonable (6-15 recommended)

## Performance Issues

### Slow Response Times

**Symptoms**: API takes too long to respond

**Possible Causes**:
1. Image generation (adds 20-32 seconds)
2. Slow web scraping
3. Large number of slides
4. Bedrock API latency

**Solutions**:
1. Disable image generation for faster responses
2. Reduce number of URLs
3. Reduce slide count
4. Use regions closer to your location

### High Costs

**Symptoms**: AWS costs higher than expected

**Solutions**:
1. Monitor Bedrock usage (images are expensive)
2. Set S3 lifecycle policies to delete old files
3. Disable image generation if not needed
4. Optimize Lambda memory allocation

## Debugging Tips

### Enable Verbose Logging

Add print statements in Lambda:

```python
import logging
logger = logging.getLogger()
logger.setLevel(logging.INFO)

def lambda_handler(event, context):
    logger.info(f"Event: {json.dumps(event)}")
    # ... rest of code
```

### Test Locally

Test Lambda function locally:

```bash
python test_lambda_local.py
```

### Check CloudWatch Metrics

Monitor:
- Lambda invocations
- Lambda errors
- Lambda duration
- API Gateway 4xx/5xx errors

### Test Individual Components

1. **Test Bedrock Access**:
   ```bash
   aws bedrock list-foundation-models
   ```

2. **Test S3 Access**:
   ```bash
   aws s3 ls s3://your-bucket-name
   ```

3. **Test Nova Canvas**:
   ```bash
   python examples/test_nova_canvas.py
   ```

## Getting Help

If you're still experiencing issues:

1. **Check Logs**: Review CloudWatch logs for detailed errors
2. **Verify Setup**: Go through [Getting Started](Getting-Started) again
3. **Test Components**: Test each component individually
4. **Open Issue**: Create a GitHub issue with:
   - Error message
   - CloudWatch log snippets
   - Steps to reproduce
   - Environment details

## Common Error Messages

### "Invalid request: description is required"
- **Solution**: Include `description` field in request body

### "Failed to create PowerPoint"
- **Solution**: Check CloudWatch logs for specific error

### "Timeout waiting for response"
- **Solution**: Increase Lambda timeout or reduce slide count

### "S3 bucket not found"
- **Solution**: Verify `S3_BUCKET` environment variable is correct

### "Bedrock model access denied"
- **Solution**: Enable models in Bedrock console and check IAM permissions

---

**Last Updated**: 2024-11-05

