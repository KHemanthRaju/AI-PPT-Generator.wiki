# Contributing

Thank you for your interest in contributing to the AI PowerPoint Generator! This document provides guidelines and instructions for contributing.

## How to Contribute

### Reporting Bugs

If you find a bug, please open an issue with:

1. **Clear Title**: Brief description of the issue
2. **Description**: Detailed explanation of the problem
3. **Steps to Reproduce**: How to reproduce the issue
4. **Expected Behavior**: What should happen
5. **Actual Behavior**: What actually happens
6. **Environment**:
   - Python version
   - AWS region
   - Lambda configuration
   - Any relevant versions
7. **Logs**: CloudWatch log snippets (if applicable)
8. **Screenshots**: If applicable

### Suggesting Features

We welcome feature suggestions! Please open an issue with:

1. **Feature Description**: Clear explanation of the feature
2. **Use Case**: Why this feature would be useful
3. **Proposed Implementation**: How you think it could be implemented (optional)
4. **Alternatives**: Other solutions you've considered (optional)

### Submitting Code

1. **Fork the Repository**
2. **Create a Branch**: `git checkout -b feature/your-feature-name`
3. **Make Changes**: Follow coding standards
4. **Test Your Changes**: Ensure everything works
5. **Commit**: Write clear commit messages
6. **Push**: Push to your fork
7. **Pull Request**: Open a PR with description

## Development Setup

### Prerequisites

- Python 3.9+
- AWS CLI configured
- Git
- Virtual environment (recommended)

### Setup Steps

```bash
# Clone repository
git clone https://github.com/KHemanthRaju/AI-PPT-Generator.git
cd AI-PPT-Generator

# Create virtual environment
python -m venv venv
source venv/bin/activate  # On Windows: venv\Scripts\activate

# Install dependencies
pip install -r requirements.txt

# Install development dependencies
pip install -r requirements-dev.txt  # If exists
```

### Testing

```bash
# Test Lambda function locally
python test_lambda_local.py

# Test Nova Canvas integration
python examples/test_nova_canvas.py

# Run any test suite
pytest tests/  # If tests exist
```

## Coding Standards

### Python Style

- Follow PEP 8 style guide
- Use meaningful variable names
- Add docstrings to functions
- Keep functions focused and small
- Add comments for complex logic

### Code Structure

```python
"""
Module docstring describing the module.
"""

import standard_library
import third_party
import local_modules

# Constants
CONSTANT_VALUE = "value"

def function_name(param1, param2):
    """
    Function docstring.
    
    Args:
        param1: Description
        param2: Description
    
    Returns:
        Description of return value
    """
    # Implementation
    pass
```

### Commit Messages

Use clear, descriptive commit messages:

```
Good: "Add parallel image generation support"
Good: "Fix S3 upload timeout issue"
Bad: "fix"
Bad: "updates"
```

Format:
```
<type>: <subject>

<body (optional)>

<footer (optional)>
```

Types:
- `feat`: New feature
- `fix`: Bug fix
- `docs`: Documentation
- `style`: Code style changes
- `refactor`: Code refactoring
- `test`: Adding tests
- `chore`: Maintenance tasks

## Project Structure

```
AI_PPT/
├── src/
│   ├── backend/          # Backend code
│   └── utils/            # Utility functions
├── deployment/           # Deployment scripts
├── examples/             # Example code
├── amplify-frontend/     # React frontend
├── lambda_final.py       # Main Lambda handler
├── chatbot_frontend.py   # Streamlit frontend
├── requirements.txt      # Python dependencies
└── README.md            # Project documentation
```

## Areas for Contribution

### High Priority

- [ ] Parallel image generation (faster processing)
- [ ] Image caching for common topics
- [ ] Better error handling and user feedback
- [ ] Unit tests and integration tests
- [ ] API authentication/authorization
- [ ] Rate limiting
- [ ] Webhook support for async processing

### Medium Priority

- [ ] Multiple image styles/presets
- [ ] User-configurable slide layouts
- [ ] Support for other image models
- [ ] Batch processing support
- [ ] Improved prompt engineering
- [ ] Cost optimization features

### Low Priority

- [ ] Additional frontend frameworks
- [ ] CLI tool
- [ ] Docker images
- [ ] Kubernetes deployment
- [ ] Multi-language support

## Pull Request Process

1. **Update Documentation**: Update relevant docs if needed
2. **Add Tests**: Add tests for new features (if applicable)
3. **Update CHANGELOG**: Document your changes
4. **Ensure Tests Pass**: All tests should pass
5. **Request Review**: Request review from maintainers

### PR Checklist

- [ ] Code follows style guidelines
- [ ] Documentation updated
- [ ] Tests added/updated
- [ ] All tests pass
- [ ] No breaking changes (or documented)
- [ ] Commit messages are clear

## Code Review

All submissions require review. We aim to:

- Respond within 48 hours
- Provide constructive feedback
- Help improve code quality
- Merge quickly for good contributions

## Questions?

- Open an issue for questions
- Check existing documentation
- Review closed issues/PRs

## License

By contributing, you agree that your contributions will be licensed under the same license as the project.

## Recognition

Contributors will be:
- Listed in CONTRIBUTORS.md (if exists)
- Credited in release notes
- Appreciated! 🎉

---

Thank you for contributing! 🚀

