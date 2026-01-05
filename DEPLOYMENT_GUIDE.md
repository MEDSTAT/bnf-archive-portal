# 📚 Step-by-Step Deployment Guide

This guide will walk you through deploying your BnF Archive Portal to GitHub Pages so anyone can access it online.

## ⚡ Quick Start (Web Interface - No Coding Required!)

### Step 1: Create a GitHub Account (if you don't have one)
1. Go to https://github.com
2. Click "Sign up"
3. Follow the registration process

### Step 2: Create a New Repository
1. Once logged in, click the **"+"** icon in the top-right corner
2. Select **"New repository"**
3. Fill in the details:
   - **Repository name**: `bnf-archive-portal` (or any name you prefer)
   - **Description**: "Web portal for accessing BnF digital archives"
   - **Public**: ✅ Select this (required for free GitHub Pages)
   - **DO NOT** check "Initialize with README" (we already have one)
4. Click **"Create repository"**

### Step 3: Upload Your Files
1. On the new repository page, you'll see "Quick setup" options
2. Click the link that says **"uploading an existing file"**
3. Drag and drop these files into the upload area:
   - `index.html`
   - `README.md`
   - `.gitignore`
4. Scroll down and click **"Commit changes"**

### Step 4: Enable GitHub Pages
1. In your repository, click **"Settings"** (top menu)
2. Scroll down and click **"Pages"** (left sidebar)
3. Under **"Source"**:
   - Select branch: **"main"** (or "master")
   - Keep folder as **"/ (root)"**
4. Click **"Save"**
5. Wait 1-2 minutes for deployment

### Step 5: Access Your Site! 🎉
- Your site URL will be: `https://YOUR-USERNAME.github.io/bnf-archive-portal/`
- GitHub will show this URL at the top of the Pages settings
- Click "Visit site" to see it live!

---

## 🖥️ Advanced: Using Git Command Line

If you're comfortable with command line tools:

### Prerequisites
- Git installed on your computer ([download here](https://git-scm.com/downloads))
- GitHub account

### Commands

```bash
# Navigate to your project folder
cd /path/to/bnf-archive-site

# Initialize git (if not already done)
git init

# Add all files
git add .

# Commit files
git commit -m "Initial commit: BnF Archive Portal"

# Add your GitHub repository as remote
# Replace YOUR-USERNAME and YOUR-REPO with your details
git remote add origin https://github.com/YOUR-USERNAME/YOUR-REPO.git

# Push to GitHub
git branch -M main
git push -u origin main
```

Then follow Step 4 above to enable GitHub Pages.

---

## 🔧 Troubleshooting

### Site shows 404 error
- Wait 2-3 minutes after enabling Pages (deployment takes time)
- Check that your main file is named `index.html` (not `bnf_archive.html`)
- Verify GitHub Pages is enabled in Settings → Pages

### Changes not showing up
- After pushing updates, wait 1-2 minutes for GitHub to rebuild
- Clear your browser cache (Ctrl+Shift+R or Cmd+Shift+R)

### Repository is private
- GitHub Pages requires a **public** repository (for free tier)
- Go to Settings → Danger Zone → Change visibility

---

## 🔄 Updating Your Site

### Via Web Interface:
1. Go to your repository on GitHub
2. Click on `index.html`
3. Click the pencil icon (✏️) to edit
4. Make your changes
5. Scroll down and click "Commit changes"
6. Wait 1-2 minutes for changes to appear

### Via Command Line:
```bash
# Make your changes to index.html locally
# Then:
git add .
git commit -m "Description of your changes"
git push
```

---

## 🌐 Custom Domain (Optional)

Want to use your own domain name?

1. Buy a domain from any registrar (GoDaddy, Namecheap, etc.)
2. In GitHub: Settings → Pages → Custom domain
3. Enter your domain (e.g., `bnf-archive.com`)
4. In your domain registrar, add these DNS records:
   ```
   Type: A
   Name: @
   Value: 185.199.108.153
   
   Type: A
   Name: @
   Value: 185.199.109.153
   
   Type: A
   Name: @
   Value: 185.199.110.153
   
   Type: A
   Name: @
   Value: 185.199.111.153
   ```
5. Wait 24-48 hours for DNS propagation

---

## 📊 Tracking Visitors (Optional)

To see how many people visit your site:

1. Sign up for [Google Analytics](https://analytics.google.com)
2. Get your tracking code
3. Add it to `index.html` before the closing `</head>` tag
4. Commit and push changes

---

## 🎯 Next Steps

Once deployed, you can:
- Share the URL with colleagues, students, researchers
- Add it to your CV or portfolio
- Customize the design and content
- Add more features or collections

---

## 💡 Tips

- **Test locally first**: Open `index.html` in your browser before deploying
- **Mobile friendly**: The site is already responsive, but test on mobile devices
- **SEO**: The site includes proper meta tags for search engines
- **Accessibility**: All links open in new tabs to preserve user context

---

## 🆘 Need Help?

- GitHub Pages Documentation: https://docs.github.com/en/pages
- GitHub Community Forum: https://github.community
- Create an issue in your repository for specific problems

---

**Good luck with your deployment! 🚀**
