# 🚀 Deployment Guide for ML Classification Project

## Complete Step-by-Step Instructions

### Part 1: GitHub Repository Setup

#### 1.1 Create GitHub Repository
1. Go to [github.com](https://github.com)
2. Click the "+" icon in top right → "New repository"
3. Fill in details:
   - Repository name: `ml-classification-models` (or your choice)
   - Description: "ML Assignment 2 - Multiple Classification Models with Streamlit"
   - **Make it PUBLIC** (required for free Streamlit deployment)
   - Do NOT initialize with README (we already have one)
4. Click "Create repository"

#### 1.2 Push Code to GitHub

Open terminal in your project directory and run:

```bash
# If not already initialized
git init
git branch -m main

# Add all files
git add .

# Create initial commit
git commit -m "Initial commit: ML classification models with Streamlit app"

# Add remote (replace with YOUR repository URL)
git remote add origin https://github.com/YOUR_USERNAME/ml-classification-models.git

# Push to GitHub
git push -u origin main
```

#### 1.3 Verify Upload
- Go to your GitHub repository URL
- You should see all files: app.py, ml_models.py, requirements.txt, etc.

---

### Part 2: Streamlit Community Cloud Deployment

#### 2.1 Sign Up / Login
1. Go to [share.streamlit.io](https://share.streamlit.io/)
2. Click "Sign in with GitHub"
3. Authorize Streamlit to access your GitHub repositories

#### 2.2 Deploy Your App

1. Click **"New app"** button (top right)

2. Fill in deployment settings:
   - **Repository**: Select your repo (e.g., `YOUR_USERNAME/ml-classification-models`)
   - **Branch**: `main`
   - **Main file path**: `app.py`
   - **App URL** (optional): Choose a custom name or use auto-generated

3. Click **"Deploy!"**

4. Wait for deployment (2-5 minutes):
   - You'll see real-time logs
   - Installation of dependencies
   - App startup

5. Once complete, you'll get your live URL:
   ```
   https://YOUR-APP-NAME.streamlit.app
   ```

#### 2.3 Test Your Deployed App
1. Click on the provided URL
2. Test all features:
   - Load sample datasets
   - Train models
   - View visualizations
   - Check confusion matrices

---

### Part 3: Assignment Submission

#### 3.1 Required Links

Collect these two links:

1. **GitHub Repository URL**:
   ```
   https://github.com/YOUR_USERNAME/ml-classification-models
   ```

2. **Live Streamlit App URL**:
   ```
   https://your-app-name.streamlit.app
   ```

#### 3.2 BITS Lab Screenshot (if required)

If you need to run on BITS Lab:

1. Connect to BITS Virtual Lab
2. Open terminal and run:
   ```bash
   git clone https://github.com/YOUR_USERNAME/ml-classification-models.git
   cd ml-classification-models
   python3 -m venv venv
   source venv/bin/activate
   pip install -r requirements.txt
   streamlit run app.py
   ```
3. Take screenshot showing:
   - Terminal with commands
   - Running Streamlit app
   - BITS Lab environment visible

4. Save as: `BITS_Lab_Screenshot.png`

#### 3.3 Submission Checklist

- [ ] Code uploaded to GitHub (public repository)
- [ ] App deployed on Streamlit Community Cloud
- [ ] GitHub URL is accessible and clickable
- [ ] Streamlit app URL works and all features functional
- [ ] BITS Lab screenshot (if required)
- [ ] Submitted (not just saved as draft)

---

### Part 4: Troubleshooting

#### Problem: Streamlit app shows "Error loading file"

**Solution**: Check if `ml_models.py` is in the same directory as `app.py`

#### Problem: Dependencies installation fails

**Solution**: 
- Check `requirements.txt` format
- Try updating package versions
- Check Streamlit logs for specific error

#### Problem: App is slow or times out

**Solution**:
- Use smaller datasets for demo
- Reduce number of models
- Increase Streamlit timeout in settings

#### Problem: GitHub repository not showing in Streamlit

**Solution**:
- Make sure repository is PUBLIC
- Re-authorize Streamlit with GitHub
- Refresh the repository list

#### Problem: Import errors in deployed app

**Solution**:
- Verify all dependencies in `requirements.txt`
- Check Python version compatibility
- Review Streamlit deployment logs

---

### Part 5: Local Testing Before Deployment

Always test locally first:

```bash
# Activate virtual environment
source venv/bin/activate  # macOS/Linux
# or
venv\Scripts\activate  # Windows

# Install dependencies
pip install -r requirements.txt

# Test models
python test_models.py

# Run Streamlit app
streamlit run app.py

# Test in browser
# Open: http://localhost:8501
```

---

### Part 6: Post-Deployment Updates

If you need to update your app:

```bash
# Make changes to your code
# ...

# Commit and push
git add .
git commit -m "Description of changes"
git push origin main

# Streamlit will auto-redeploy (takes 2-3 minutes)
```

---

### 📞 Support Contacts

**For BITS Lab Issues:**
- Email: neha.vinayak@pilani.bits-pilani.ac.in
- Subject: "ML Assignment 2: BITS Lab issue"

**For Technical Issues:**
- Check this guide first
- Review Streamlit documentation: [docs.streamlit.io](https://docs.streamlit.io)
- Check scikit-learn docs: [scikit-learn.org](https://scikit-learn.org)

---

### ✅ Final Verification

Before submission, verify:

1. ✓ GitHub repository is public and accessible
2. ✓ All files are present in repository
3. ✓ Streamlit app loads without errors
4. ✓ Can select datasets (Iris, Breast Cancer, Wine)
5. ✓ Can train all 8 models successfully
6. ✓ Performance metrics display correctly
7. ✓ Visualizations render properly
8. ✓ Confusion matrices show correctly
9. ✓ Both URLs work on different browsers/devices
10. ✓ Screenshot taken (if required)

---

**Good luck with your assignment!** 🎓

Last Updated: February 15, 2026
