# 🎓 MentalHealthScorePredictorUsingML

An end-to-end Machine Learning web application that predicts a student's **Mental Health Score** (on a continuous scale from ~3 to 10) based on daily social media usage, phone unlocks, study hours, physical activity, sleep duration, and self-reported stress levels.

---

## ⚡ Quick Start & Commands Reference

### 1. Git Workflow
Check repository status, sync remote changes, and push updates:

```bash
# Check current working tree status
git status

# Fetch GitHub's changes and merge them into local main
git pull --no-rebase origin main

# Push local commits to GitHub
git push origin main
```

### 2. Conda Environment & Backend Setup
Create the isolated Conda environment, install dependencies, and freeze `requirements.txt`:

```bash
cd backend

# Create and activate Conda environment
conda create -n mh_api python=3.12 -y
conda activate mh_api

# Install required Python packages (pin scikit-learn==1.6.1 to match trained model)
pip install fastapi uvicorn scikit-learn==1.6.1 pandas joblib pydantic

# Export exact dependencies for Render deployment
pip freeze > requirements.txt
```

### 3. Run the FastAPI Server
```bash
# Start on default port (8000)
uvicorn main:app --reload

# Or start on port 8001 (if port 8000 is already in use)
uvicorn main:app --reload --port 8001
```
# mentalHealthBackend
