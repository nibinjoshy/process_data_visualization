# Quick Deployment Commands

Copy and paste these commands to deploy your Chemical Plant Monitor to GitHub Pages.

## 🚀 Setup (First Time)

```bash
# 1. Create repository on GitHub.com first, then:

# 2. Clone your empty repository
git clone https://github.com/YOUR-USERNAME/YOUR-REPO-NAME.git
cd YOUR-REPO-NAME

# 3. Copy all files from github-pages-site folder to this directory
# (Copy: index.html, README.md, LICENSE, .gitignore, DEPLOYMENT.md, GETTING-STARTED.md, data/, .github/)

# 4. Add and commit all files
git add .
git commit -m "Initial commit: Chemical Plant Monitor application"

# 5. Push to GitHub
git push origin main

# 6. Enable GitHub Pages (do this on GitHub.com):
#    Settings → Pages → Source: main branch, / (root) → Save
```

## 🔄 Update Existing Deployment

```bash
# Navigate to your repository
cd path/to/your-repo

# Make changes to files...

# Add changes
git add .

# Commit with message
git commit -m "Update: describe your changes here"

# Push to GitHub
git push origin main

# Wait 1-2 minutes - GitHub Pages auto-deploys!
```

## 📝 Before You Start - Checklist

- [ ] GitHub account created
- [ ] Git installed (`git --version` to check)
- [ ] Repository created on GitHub
- [ ] All files copied to repository folder
- [ ] README.md updated with your username/repo name

## 🔗 URLs to Remember

**Your repository**:
```
https://github.com/YOUR-USERNAME/YOUR-REPO-NAME
```

**Your live site**:
```
https://YOUR-USERNAME.github.io/YOUR-REPO-NAME/
```

**Raw CSV data**:
```
https://raw.githubusercontent.com/YOUR-USERNAME/YOUR-REPO-NAME/main/data/stream1.csv
```

## ⚙️ Configuration

Replace `YOUR-USERNAME` and `YOUR-REPO-NAME` in:
- [ ] This file (for reference)
- [ ] README.md (in URL examples)
- [ ] DEPLOYMENT.md (in URL examples)
- [ ] GETTING-STARTED.md (in URL examples)

## 🎯 One-Line Deploy

After initial setup, deploying updates is just:

```bash
git add . && git commit -m "Update" && git push
```

## 📱 Testing Locally

Before deploying, test locally:

```bash
# Option 1: Python
python -m http.server 8000

# Option 2: Node.js
npx http-server

# Then open: http://localhost:8000
```

## 🆘 Quick Fixes

**Forgot to enable Pages?**
```
Settings → Pages → Source: main branch → Save
```

**Site not updating?**
```bash
# Check deployment status
# Go to: https://github.com/YOUR-USERNAME/YOUR-REPO-NAME/actions
```

**Wrong branch?**
```bash
# List branches
git branch -a

# Switch to main
git checkout main
```

## ✅ Verify Deployment

1. ✅ Repository exists on GitHub
2. ✅ Files pushed successfully
3. ✅ GitHub Pages enabled
4. ✅ Site accessible at github.io URL
5. ✅ Sample data loading correctly

## 📚 Full Documentation

- README.md - Project overview
- DEPLOYMENT.md - Detailed deployment guide  
- GETTING-STARTED.md - User guide
- data/README.md - CSV data documentation

---

**Ready to deploy?** Follow the commands above! 🚀
