# AI PowerPoint Generator

An AI-powered system that automatically creates professional PowerPoint presentations by searching the web, generating content with Amazon Bedrock, creating images with Amazon Nova Canvas, and providing downloadable presentation files.

## 🚀 Features

- **Web Content Extraction**: Automatically scrapes and extracts content from provided URLs
- **AI-Powered Content Generation**: Uses Claude 3.5 Sonnet to create structured, professional slide content
- **AI Image Generation**: Automatically generates context-aware images for slides using Amazon Nova Canvas
- **Professional Presentations**: Creates polished PPTX files with custom colors, formatting, and layouts
- **Serverless Architecture**: Built on AWS Lambda for scalability and cost-efficiency
- **Multiple Frontend Options**: Streamlit web interface and React-based Amplify frontend
- **Real-time Processing**: Fast generation with downloadable S3 links

## 🏗️ Architecture

The system uses a serverless architecture with:

- **Amazon Bedrock**: AI model orchestration (Claude 3.5 Sonnet for content, Nova Canvas for images)
- **AWS Lambda**: Serverless compute for backend processing
- **Amazon S3**: Storage for generated PowerPoint files
- **Amazon API Gateway**: REST API endpoints
- **Streamlit/AWS Amplify**: Frontend interfaces

## 📋 Quick Start

1. **Prerequisites**
   - AWS Account with Bedrock access
   - Python 3.9+
   - AWS CLI configured

2. **Installation**
   ```bash
   pip install -r requirements.txt
   ```

3. **Deploy Backend**
   ```bash
   ./deployment/deploy_lambda.sh
   ```

4. **Run Frontend**
   ```bash
   streamlit run chatbot_frontend.py
   ```

For detailed setup instructions, see [Getting Started](Getting-Started).

## 📚 Documentation

- [Getting Started](Getting-Started) - Setup and installation guide
- [Architecture](Architecture) - System design and components
- [API Reference](API-Reference) - API endpoints and usage
- [Deployment Guide](Deployment-Guide) - Deployment options and instructions
- [Nova Canvas Integration](Nova-Canvas-Integration) - Image generation setup
- [Troubleshooting](Troubleshooting) - Common issues and solutions
- [Contributing](Contributing) - How to contribute to the project

## 💡 Usage Examples

```
"Research the latest AI trends and create a PowerPoint"
"Create slides about Amazon Bedrock features"
"Research quantum computing and make a presentation with 8 slides"
```

## 🛠️ Technologies

- **Backend**: Python 3.9+, boto3, python-pptx, Pillow
- **AI Models**: Amazon Bedrock (Claude 3.5 Sonnet, Nova Canvas)
- **Infrastructure**: AWS Lambda, S3, API Gateway, CloudFormation
- **Frontend**: Streamlit, React, AWS Amplify

## 📊 Cost Optimization

The system uses serverless architecture to minimize costs:
- Lambda functions only run when triggered
- S3 storage for generated files
- Bedrock pay-per-use pricing
- Estimated cost: ~$0.18-0.22 per presentation (with images)

## 🔒 Security

- IAM roles with least privilege
- Presigned URLs with 24-hour expiry
- Environment variable configuration
- No hardcoded credentials

See [Security Guidelines](Security) for more details.

## 📝 License

This project is open source. See LICENSE file for details.

## 🤝 Contributing

We welcome contributions! See [Contributing](Contributing) for guidelines.

## 📞 Support

For issues and questions:
- Open an issue on GitHub
- Check [Troubleshooting](Troubleshooting) guide
- Review [API Reference](API-Reference) for API usage

---

**Version**: 2.0 (with Nova Canvas integration)  
**Last Updated**: 2024-11-05

