# Security Guidelines

Security best practices for the AI PowerPoint Generator.

## API Key Management

### ❌ Never Commit Secrets

**Do NOT commit**:
- API keys
- AWS access keys
- Secret tokens
- Credentials of any kind

### ✅ Use Environment Variables

```bash
# Local development
export S3_BUCKET=your-bucket-name
export AWS_ACCESS_KEY_ID=your-key
export AWS_SECRET_ACCESS_KEY=your-secret

# Or use .env file (add to .gitignore)
```

### ✅ Use AWS Secrets Manager (Production)

For production deployments:

```python
import boto3
import json

def get_secret(secret_name):
    client = boto3.client('secretsmanager')
    response = client.get_secret_value(SecretId=secret_name)
    return json.loads(response['SecretString'])

# Usage
secrets = get_secret('ai-ppt-secrets')
api_key = secrets['firecrawl_api_key']
```

## IAM Best Practices

### Least Privilege Principle

Grant only the minimum permissions needed:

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
      "Resource": "arn:aws:s3:::specific-bucket/*"
    }
  ]
}
```

### Avoid Wildcards

❌ **Bad**:
```json
{
  "Resource": "*"
}
```

✅ **Good**:
```json
{
  "Resource": "arn:aws:s3:::specific-bucket/*"
}
```

## S3 Security

### Bucket Policies

Restrict access appropriately:

```json
{
  "Version": "2012-10-17",
  "Statement": [
    {
      "Effect": "Allow",
      "Principal": {
        "Service": "lambda.amazonaws.com"
      },
      "Action": ["s3:PutObject"],
      "Resource": "arn:aws:s3:::bucket-name/*",
      "Condition": {
        "StringEquals": {
          "aws:SourceAccount": "YOUR_ACCOUNT_ID"
        }
      }
    }
  ]
}
```

### Presigned URLs

- Use appropriate expiry times (24 hours default)
- Don't expose bucket names unnecessarily
- Rotate URLs regularly if needed

### Lifecycle Policies

Automatically delete old files:

```json
{
  "Rules": [
    {
      "Id": "DeleteOldFiles",
      "Status": "Enabled",
      "Expiration": {
        "Days": 7
      }
    }
  ]
}
```

## API Gateway Security

### API Keys

Add API keys for production:

```bash
# Create API key
aws apigateway create-api-key \
  --name production-key \
  --enabled

# Create usage plan
aws apigateway create-usage-plan \
  --name production-plan \
  --api-stages apiId=API_ID,stage=prod
```

### Rate Limiting

Implement rate limiting:

```bash
aws apigateway create-usage-plan \
  --name rate-limited-plan \
  --throttle burstLimit=10,rateLimit=5
```

### CORS Configuration

Configure CORS properly:

```json
{
  "Access-Control-Allow-Origin": "https://your-domain.com",
  "Access-Control-Allow-Methods": "POST, OPTIONS",
  "Access-Control-Allow-Headers": "Content-Type, Authorization"
}
```

## Input Validation

### Validate User Input

```python
import re
from urllib.parse import urlparse

def validate_url(url):
    """Validate URL format and domain."""
    try:
        result = urlparse(url)
        if not all([result.scheme, result.netloc]):
            return False
        if result.scheme not in ['http', 'https']:
            return False
        # Add domain whitelist if needed
        return True
    except:
        return False

def validate_slide_count(count):
    """Validate slide count is reasonable."""
    if not isinstance(count, int):
        return False
    return 1 <= count <= 50  # Reasonable limit
```

### Sanitize Output

Don't expose sensitive information in error messages:

```python
# ❌ Bad
return {"error": f"Failed: {str(e)}"}  # May expose internals

# ✅ Good
logger.error(f"Internal error: {str(e)}")
return {"error": "Failed to create presentation. Please try again."}
```

## Logging Security

### Don't Log Sensitive Data

```python
# ❌ Bad
logger.info(f"API key: {api_key}")

# ✅ Good
logger.info("API key retrieved from secrets manager")
```

### Use Structured Logging

```python
import logging

logger = logging.getLogger()
logger.setLevel(logging.INFO)

# Log without sensitive data
logger.info("Request received", extra={
    "slide_count": slide_count,
    "has_urls": bool(urls)
    # Don't log URLs or descriptions
})
```

## Dependency Security

### Keep Dependencies Updated

```bash
# Check for vulnerabilities
pip list --outdated

# Use security scanners
pip-audit
safety check
```

### Pin Versions

```txt
# requirements.txt
boto3==1.34.0  # Pinned version
python-pptx==0.6.21
```

## Network Security

### Use HTTPS

- Always use HTTPS for API endpoints
- Use TLS 1.2 or higher
- Configure SSL certificates properly

### VPC Configuration (Optional)

For enhanced security, deploy Lambda in VPC:

```yaml
VpcConfig:
  SubnetIds:
    - subnet-12345
  SecurityGroupIds:
    - sg-12345
```

## Monitoring and Alerting

### CloudWatch Alarms

Set up alarms for:
- Unusual API activity
- High error rates
- Unauthorized access attempts

```bash
aws cloudwatch put-metric-alarm \
  --alarm-name high-error-rate \
  --metric-name 5XXError \
  --threshold 10 \
  --comparison-operator GreaterThanThreshold
```

### CloudTrail

Enable CloudTrail for audit logging:

```bash
aws cloudtrail create-trail \
  --name ai-ppt-audit-trail \
  --s3-bucket-name audit-logs-bucket
```

## Incident Response

### If Credentials Are Exposed

1. **Immediately revoke** compromised credentials
2. **Generate new credentials**
3. **Update all applications**
4. **Review access logs** for unauthorized access
5. **Notify affected users** if necessary

### Security Checklist

- [ ] No secrets in code or commits
- [ ] IAM roles use least privilege
- [ ] S3 buckets have appropriate policies
- [ ] API Gateway has authentication
- [ ] Input validation implemented
- [ ] Error messages don't expose internals
- [ ] Logging doesn't include sensitive data
- [ ] Dependencies are up to date
- [ ] HTTPS enabled for all endpoints
- [ ] CloudWatch alarms configured
- [ ] CloudTrail enabled

## Compliance

### Data Privacy

- Don't store user data unnecessarily
- Delete files after expiry
- Comply with GDPR/CCPA if applicable

### Data Retention

- Set S3 lifecycle policies
- Delete temporary files promptly
- Don't log user content

## Security Updates

Keep informed about:
- AWS security bulletins
- Dependency vulnerabilities
- Best practice updates

## Reporting Security Issues

If you find a security vulnerability:

1. **Do NOT** open a public issue
2. Email security concerns privately
3. Provide detailed information
4. Allow time for fix before disclosure

---

**Security is everyone's responsibility.** Stay vigilant! 🔒

