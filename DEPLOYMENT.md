# Deployment Guide - GitHub Pages

This guide will walk you through deploying the Chemical Plant Monitor to GitHub Pages.

## 📋 Prerequisites

- GitHub account
- Git installed on your computer
- Basic familiarity with command line

## 🚀 Quick Start (5 minutes)

### Step 1: Create GitHub Repository

1. Go to [GitHub](https://github.com)
2. Click the **"+"** icon (top right) → **"New repository"**
3. Fill in:
   - **Repository name**: `chemical-plant-monitor` (or your choice)
   - **Description**: "Web-based PFD builder and chemical plant data monitor"
   - **Public** or **Private** (both work with GitHub Pages)
   - ✅ Check **"Add a README file"**
4. Click **"Create repository"**

### Step 2: Clone and Add Files

```bash
# Clone your repository
git clone https://github.com/YOUR-USERNAME/chemical-plant-monitor.git
cd chemical-plant-monitor

# Copy all files from the github-pages-site folder to your repository
# (index.html, README.md, LICENSE, .gitignore, data/)

# Add all files to git
git add .

# Commit
git commit -m "Initial commit: Add Chemical Plant Monitor application"

# Push to GitHub
git push origin main
```

### Step 3: Enable GitHub Pages

1. Go to your repository on GitHub
2. Click **Settings** (top navigation)
3. Click **Pages** (left sidebar under "Code and automation")
4. Under **"Source"**:
   - Branch: Select `main` (or `master`)
   - Folder: Select `/ (root)`
5. Click **Save**
6. Wait 1-2 minutes for deployment

### Step 4: Access Your Site

Your app will be live at:
```
https://YOUR-USERNAME.github.io/chemical-plant-monitor/
```

🎉 **That's it! Your app is now live!**

---

## 📁 File Structure

After setup, your repository should look like this:

```
chemical-plant-monitor/
├── index.html              # Main application
├── README.md               # Project documentation
├── DEPLOYMENT.md           # This file
├── LICENSE                 # MIT License
├── .gitignore             # Git ignore rules
└── data/                  # Sample CSV data
    ├── stream1.csv
    ├── stream2.csv
    └── stream3.csv
```

---

## 📊 Adding Sample CSV Data from GitHub

### Option 1: Include CSV in Your Repository

1. **Add CSV files** to the `data/` folder
2. **Commit and push**:
   ```bash
   git add data/
   git commit -m "Add sample CSV data"
   git push
   ```

3. **Access URLs**:
   ```
   https://raw.githubusercontent.com/YOUR-USERNAME/chemical-plant-monitor/main/data/stream1.csv
   ```

4. **Use in the app**:
   - Click on a stream
   - In the upload modal, paste the raw GitHub URL
   - Or download locally and upload

### Option 2: Link to External Repository

If you have CSV data in another repository:

```
https://raw.githubusercontent.com/YOUR-USERNAME/OTHER-REPO/main/data/mydata.csv
```

Just use the raw GitHub URL in the upload modal.

### CSV Format Requirements

```csv
index,temperature,pressure,flowrate,concentration
0,45.2,2.3,150.5,75.2
1,46.1,2.4,151.2,75.8
...
```

**Required columns** (exact order):
- `index` - Integer
- `temperature` - Float (°C)
- `pressure` - Float (bar)
- `flowrate` - Float (kg/h)
- `concentration` - Float (%)

---

## 🔧 Configuration Options

### Custom Domain (Optional)

1. Go to **Settings → Pages**
2. Under **"Custom domain"**, enter: `your-domain.com`
3. Add a `CNAME` file to your repository:
   ```bash
   echo "your-domain.com" > CNAME
   git add CNAME
   git commit -m "Add custom domain"
   git push
   ```
4. Configure DNS with your domain provider:
   - Add CNAME record: `www` → `YOUR-USERNAME.github.io`
   - Add A records for apex domain (see [GitHub docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site))

### HTTPS Enforcement

1. Go to **Settings → Pages**
2. ✅ Check **"Enforce HTTPS"**
3. (May take a few minutes to activate)

---

## 🐛 Troubleshooting

### Site Not Loading?

**Check deployment status**:
1. Go to **Actions** tab in your repository
2. Look for latest workflow run
3. If failed, click to see error details

**Common issues**:
- ❌ `index.html` not in root → Move file to repository root
- ❌ Branch name mismatch → Ensure you selected the correct branch in Pages settings
- ❌ 404 error → Wait 2-3 minutes after enabling Pages
- ❌ Cache issue → Try incognito/private browsing mode

### CSV Upload Not Working?

**For GitHub raw URLs**:
- ✅ Use `raw.githubusercontent.com` URLs
- ✅ Format: `https://raw.githubusercontent.com/USER/REPO/BRANCH/path/file.csv`
- ❌ Don't use `github.com` URLs (won't work)

**CORS issues**:
- GitHub raw URLs should work without CORS issues
- If using external URLs, ensure CORS is enabled

### Page Shows Old Version?

**Clear cache**:
- Browser: Ctrl+Shift+R (Windows) or Cmd+Shift+R (Mac)
- GitHub: Wait 2-3 minutes for new deployment
- Check: Go to **Actions** tab to confirm deployment completed

---

## 🔄 Updating Your Site

To update your deployed site:

```bash
# Make changes to index.html or other files

# Add changes
git add .

# Commit with message
git commit -m "Update: Description of changes"

# Push to GitHub
git push origin main

# Wait 1-2 minutes for automatic redeployment
```

GitHub Pages automatically rebuilds when you push to the main branch!

---

## 📱 Mobile Considerations

The app is desktop-optimized but can be viewed on mobile:
- Pan/zoom works with touch gestures
- Best experience on tablets
- For mobile-first design, consider responsive breakpoints

---

## 🔐 Security & Privacy

**Client-Side Only**:
- ✅ All processing happens in the browser
- ✅ No data sent to servers
- ✅ CSV data stays local
- ✅ Safe for sensitive process data

**GitHub Pages**:
- ✅ HTTPS encryption
- ✅ Static hosting only (no server-side code)
- ✅ Free for public repositories
- ✅ Also available for private repos (on paid plans)

---

## 📚 Additional Resources

- [GitHub Pages Documentation](https://docs.github.com/en/pages)
- [GitHub Actions for Pages](https://github.com/actions/deploy-pages)
- [Custom Domain Setup](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site)

---

## ✅ Post-Deployment Checklist

- [ ] Repository created
- [ ] Files committed and pushed
- [ ] GitHub Pages enabled
- [ ] Site accessible at `https://YOUR-USERNAME.github.io/REPO-NAME/`
- [ ] Sample CSV data added (optional)
- [ ] README.md updated with your username/repo name
- [ ] Tested on different browsers
- [ ] Shared link with team

---

## 🎓 Next Steps

1. **Customize**: Edit colors, add equipment types, modify labels
2. **Add data**: Upload your own CSV data
3. **Share**: Send the GitHub Pages URL to colleagues
4. **Collaborate**: Invite contributors to your repository
5. **Document**: Add screenshots and usage guides to README

---

**Questions?** Open an issue on the repository!

**Updates?** Star ⭐ the repository to stay notified!
