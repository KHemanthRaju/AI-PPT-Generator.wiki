# GitHub Wiki Pages

This directory contains all the wiki pages for the AI PowerPoint Generator project.

## Wiki Pages Created

1. **Home.md** - Main landing page with project overview
2. **Getting-Started.md** - Setup and installation guide
3. **Architecture.md** - System design and components
4. **API-Reference.md** - API endpoints and usage
5. **Deployment-Guide.md** - Deployment options and instructions
6. **Nova-Canvas-Integration.md** - Image generation setup
7. **Troubleshooting.md** - Common issues and solutions
8. **Contributing.md** - How to contribute to the project
9. **Security.md** - Security guidelines and best practices

## How to Push to GitHub

### Option 1: Automatic (Recommended)

Run the push script from the main project directory:

```bash
cd /Users/etloaner/hemanth/AI_PPT
./push_wiki.sh
```

### Option 2: Manual Push

1. **Initialize Wiki Repository** (if not already done):
   ```bash
   cd /Users/etloaner/hemanth/AI_PPT_WIKI
   git init
   git remote add origin https://github.com/KHemanthRaju/AI-PPT-Generator.wiki.git
   ```

2. **Add and Commit**:
   ```bash
   git add *.md
   git commit -m "Add comprehensive GitHub wiki documentation"
   ```

3. **Push**:
   ```bash
   git push -u origin main
   ```

### Option 3: Initialize via GitHub Web Interface

If the wiki repository doesn't exist yet:

1. Go to: https://github.com/KHemanthRaju/AI-PPT-Generator/settings
2. Scroll to "Features" section
3. Ensure "Wikis" is checked (it should be enabled)
4. Click "Save"
5. Go to: https://github.com/KHemanthRaju/AI-PPT-Generator/wiki
6. Click "Create the first page" (you can create a simple page or skip)
7. Then push these files using Option 2 above

### Option 4: Using GitHub CLI

```bash
cd /Users/etloaner/hemanth/AI_PPT_WIKI
gh auth login  # If not already logged in
git push -u origin main
```

## Troubleshooting

### "Repository not found" Error

This means the wiki repository hasn't been created yet. GitHub creates it automatically when you:
- Make the first edit through the web interface, OR
- Push to it after it's been initialized

**Solution**: Follow Option 3 above to initialize via web interface first.

### Authentication Issues

Make sure you're authenticated:
```bash
gh auth status
gh auth login  # If needed
```

Or use SSH:
```bash
git remote set-url origin git@github.com:KHemanthRaju/AI-PPT-Generator.wiki.git
```

## Viewing the Wiki

Once pushed, view the wiki at:
https://github.com/KHemanthRaju/AI-PPT-Generator/wiki

## Updating Wiki Pages

To update wiki pages:

1. Edit the `.md` files in this directory
2. Commit and push:
   ```bash
   git add .
   git commit -m "Update wiki documentation"
   git push
   ```

## Notes

- Wiki pages use Markdown format
- The `Home.md` file becomes the main wiki landing page
- All pages are automatically linked in the wiki sidebar
- Images can be added by uploading them to the wiki repository

