# Manual Git Setup Instructions

## Step 1: Configure Git (One-time setup)

Open **Command Prompt** or **PowerShell** as Administrator and run:

```bash
git config --global user.name "Rohit Bind"
git config --global user.email "your.email@example.com"
```

Replace `your.email@example.com` with your actual email address.

## Step 2: Navigate to Your Project

```bash
cd "C:\Users\Rohit Bind\Desktop\LangGraph"
```

## Step 3: Initialize Git Repository

```bash
git init
```

## Step 4: Add All Files

```bash
git add .
```

## Step 5: Create Initial Commit

```bash
git commit -m "Initial commit: LangGraph AI Applications - Quadratic Solver, Sentiment Analyzer, Essay Evaluator, Tweet Generator"
```

## Step 6: Create GitHub Repository

1. Go to [GitHub.com](https://github.com)
2. Sign in or create account
3. Click the "+" icon → "New repository"
4. **Repository name**: `LangGraph-AI-Applications`
5. **Description**: `Collection of AI applications built with LangGraph - Quadratic Solver, Sentiment Analyzer, Essay Evaluator, and Tweet Generator`
6. **Public** repository (recommended)
7. **DO NOT** check "Add README", "Add .gitignore", or "Choose a license" (we already have these)
8. Click "Create repository"

## Step 7: Connect Local Repository to GitHub

After creating the GitHub repository, copy the repository URL and run:

```bash
git remote add origin https://github.com/YOUR_USERNAME/LangGraph-AI-Applications.git
git branch -M main
git push -u origin main
```

Replace `YOUR_USERNAME` with your actual GitHub username.

## Alternative: Using GitHub Desktop (Easier)

If command line is giving issues:

1. **Download GitHub Desktop**: [desktop.github.com](https://desktop.github.com/)
2. **Install and sign in** with your GitHub account
3. **Add Local Repository**: 
   - File → "Add Local Repository"
   - Browse to: `C:\Users\Rohit Bind\Desktop\LangGraph`
   - Click "Add Repository"
4. **Publish Repository**:
   - Click "Publish repository" 
   - Name: `LangGraph-AI-Applications`
   - Description: Add the description
   - Make sure "Keep this code private" is **unchecked**
   - Click "Publish Repository"

## Troubleshooting

### If you get permission errors:
- Run Command Prompt as Administrator
- Or use GitHub Desktop (easier option)

### If git commands don't work:
- Restart Command Prompt/PowerShell
- Try GitHub Desktop instead

## What's Included in Your Repository

✅ **4 Complete AI Applications**:
- Quadratic Equation Solver
- Sentiment Analysis System  
- Essay Evaluator
- Tweet Generator & Optimizer

✅ **Professional Documentation**:
- Main README with project overview
- Individual README for each project
- Setup and installation guides
- MIT License

✅ **Security Best Practices**:
- .gitignore excludes sensitive files
- Environment variables protected
- API keys not exposed

✅ **Clean Code Structure**:
- Organized project folders
- Comprehensive Jupyter notebooks
- Requirements and dependencies listed

## Your Repository URL

After creation, your repository will be available at:
`https://github.com/YOUR_USERNAME/LangGraph-AI-Applications`

This makes an excellent portfolio piece demonstrating your AI and LangGraph expertise! 🚀

## Need Help?

If you run into any issues:
1. Try GitHub Desktop (much easier)
2. Check that Git is properly installed
3. Make sure you're running commands as Administrator
4. Feel free to ask for assistance with any specific errors
