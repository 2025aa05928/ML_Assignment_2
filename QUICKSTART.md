# 🚀 Quick Start Guide

## For Immediate Use

### Option 1: Local Setup (5 minutes)

```bash
# 1. Create virtual environment
python3 -m venv venv

# 2. Activate it
source venv/bin/activate  # macOS/Linux
# or
venv\Scripts\activate  # Windows

# 3. Install dependencies
pip install -r requirements.txt

# 4. Run the app
streamlit run app.py
```

Open browser: http://localhost:8501

### Option 2: Test Models Only

```bash
# Activate virtual environment first
source venv/bin/activate

# Run test script
python test_models.py
```

This will train all 8 models on Iris dataset and show results.

---

## Using the App

### Step 1: Choose Dataset
**Sidebar → Select Dataset**
- Sample: Iris, Breast Cancer, or Wine
- Upload: Your own CSV/Excel file

### Step 2: Configure
**Sidebar → Model Configuration**
- Test set size: 20% (default)
- Feature scaling: ON (recommended)
- Random state: 42 (for reproducibility)

### Step 3: Train
**Click: 🚀 Train All Models**
- Trains 8 different classifiers
- Takes 10-30 seconds

### Step 4: Analyze
**View Results**
- Performance table
- Comparison charts
- ROC curves
- Confusion matrices
- Detailed metrics

---

## The 8 Models

1. **Logistic Regression** - Linear baseline
2. **Random Forest** - Ensemble of trees
3. **SVM** - Support Vector Machine
4. **KNN** - K-Nearest Neighbors
5. **Decision Tree** - Single tree
6. **Gradient Boosting** - Boosted trees
7. **XGBoost** - Optimized boosting
8. **Naive Bayes** - Probabilistic

---

## Metrics Explained

- **Accuracy**: Overall correctness (higher is better)
- **Precision**: Quality of positive predictions
- **Recall**: Coverage of actual positives
- **F1-Score**: Balance of precision and recall
- **ROC AUC**: Model's ranking ability (binary only)
- **CV Score**: Cross-validation (5-fold)

---

## For Assignment Submission

### You Need:
1. ✅ GitHub repository URL
2. ✅ Live Streamlit app URL
3. ✅ BITS Lab screenshot (if required)

### Quick Deploy:
```bash
# 1. Init git (if not done)
git init
git branch -m main

# 2. Commit
git add .
git commit -m "ML Assignment 2: Classification models"

# 3. Push to GitHub
git remote add origin YOUR_GITHUB_URL
git push -u origin main

# 4. Deploy on Streamlit
# → Go to share.streamlit.io
# → New app
# → Select your repo
# → Deploy!
```

See `DEPLOYMENT_GUIDE.md` for detailed instructions.

---

## Troubleshooting

**App won't start?**
```bash
# Check dependencies
pip list

# Reinstall if needed
pip install -r requirements.txt --force-reinstall
```

**Models taking too long?**
- Use smaller dataset
- Reduce cross-validation folds in code
- Try faster models first (Logistic Regression, Naive Bayes)

**Import errors?**
```bash
# Make sure you're in virtual environment
which python  # Should show venv path

# Reinstall dependencies
pip install -r requirements.txt
```

---

## Pro Tips

1. **Start with sample datasets** - They're pre-cleaned and work perfectly
2. **Enable feature scaling** - Especially important for SVM and KNN
3. **Compare multiple metrics** - Don't just look at accuracy
4. **Check confusion matrices** - See which classes are confused
5. **Use fixed random_state** - For reproducible results

---

## Need Help?

- Read `DEPLOYMENT_GUIDE.md` for deployment
- Read `README.md` for full documentation
- Email: neha.vinayak@pilani.bits-pilani.ac.in

---

**Now go train some models!** 🤖

