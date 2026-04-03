# 🚀 Retail Pipeline Deployment Guide

This guide walks you through connecting your Databricks workspace to GitHub and deploying the CI/CD pipeline.

## ✅ What's Already Configured

Your asset bundle is ready with:
- ✅ `databricks.yml` - Multi-environment configuration (dev/uat/prod)
- ✅ `resources/retail_pipeline.job.yml` - Job orchestration with dependencies
- ✅ `.github/workflows/deploy.yml` - GitHub Actions CI/CD workflow
- ✅ `README.md` - Complete documentation

All files are in: `/Workspace/Users/singhsir789@gmail.com/DB_Phase2_Assesment/databricks_assesment`

---

## 📌 Prerequisites

### 1. Install Git (if not already installed)

```bash
# On Mac (using Homebrew)
brew install git

# On Ubuntu/Debian
sudo apt-get install git

# On Windows (download from)
# https://git-scm.com/download/win
```

### 2. Install Databricks CLI

```bash
pip install databricks-cli
```

### 3. Authenticate with Databricks

```bash
databricks auth login --host https://dbc-9bb91c66-a0e1.cloud.databricks.com
```

This will open a browser window for authentication.

---

## 📦 Step 1: Create GitHub Repository

### Option A: Using GitHub Web UI

1. Go to https://github.com/new
2. Repository name: `databricks-retail-pipeline`
3. Description: "Production-grade retail data pipeline with Databricks"
4. Visibility: **Private** (recommended) or Public
5. ❌ **Do NOT** initialize with README (we already have one)
6. Click **Create repository**

### Option B: Using GitHub CLI

```bash
# Install GitHub CLI if needed
brew install gh  # Mac

# Authenticate
gh auth login

# Create repository
gh repo create databricks-retail-pipeline --private --description "Production-grade retail data pipeline"
```

---

## 🔗 Step 2: Connect Workspace Folder to GitHub

### 2.1 Navigate to Your Bundle Directory

```bash
cd /Workspace/Users/singhsir789@gmail.com/DB_Phase2_Assesment/databricks_assesment
```

**⚠️ Note:** This path is in the Databricks workspace. You may need to sync it locally first:

```bash
# Download workspace folder to local machine
mkdir -p ~/databricks-retail-pipeline
cd ~/databricks-retail-pipeline

# Use Databricks CLI to export
databricks workspace export-dir /Users/singhsir789@gmail.com/DB_Phase2_Assesment/databricks_assesment . --profile DEFAULT
```

### 2.2 Initialize Git Repository

```bash
cd ~/databricks-retail-pipeline

# Initialize git
git init

# Add all files
git add .

# Initial commit
git commit -m "Initial commit: Retail pipeline with CI/CD"
```

### 2.3 Connect to GitHub Remote

Replace `YOUR_GITHUB_USERNAME` with your actual username:

```bash
git remote add origin https://github.com/YOUR_GITHUB_USERNAME/databricks-retail-pipeline.git

# Verify remote
git remote -v
```

### 2.4 Create Branches

```bash
# Create and push main branch
git branch -M main
git push -u origin main

# Create develop branch
git checkout -b develop
git push -u origin develop

# Create uat branch
git checkout -b uat
git push -u origin uat

# Switch back to main
git checkout main
```

---

## 🔐 Step 3: Configure GitHub Secrets

### 3.1 Generate Databricks Access Token

1. Open Databricks workspace: https://dbc-9bb91c66-a0e1.cloud.databricks.com
2. Click your profile icon (top right) → **Settings**
3. Go to **Developer** → **Access tokens**
4. Click **Generate new token**
5. Comment: "GitHub Actions CI/CD"
6. Lifetime: 90 days (or as needed)
7. Click **Generate**
8. **⚠️ Copy the token immediately** (shown only once)

### 3.2 Add Secrets to GitHub

1. Go to your GitHub repository: `https://github.com/YOUR_GITHUB_USERNAME/databricks-retail-pipeline`
2. Click **Settings** tab
3. Left sidebar → **Secrets and variables** → **Actions**
4. Click **New repository secret**

**Secret 1: DATABRICKS_HOST**
- Name: `DATABRICKS_HOST`
- Secret: `https://dbc-9bb91c66-a0e1.cloud.databricks.com`
- Click **Add secret**

**Secret 2: DATABRICKS_TOKEN**
- Name: `DATABRICKS_TOKEN`
- Secret: `<paste-your-token-here>`
- Click **Add secret**

---

## ⚙️ Step 4: Test Local Deployment

Before pushing to GitHub, test locally:

```bash
cd ~/databricks-retail-pipeline

# Validate bundle
databricks bundle validate -t dev

# Deploy to dev environment
databricks bundle deploy -t dev

# Manually run the job
databricks bundle run retail_data_pipeline -t dev
```

**Expected Output:**
```
Starting resource deployment
Resource deployment completed!
Job URL: https://dbc-9bb91c66-a0e1.cloud.databricks.com/#job/...
```

---

## 📤 Step 5: Trigger CI/CD Pipeline

### 5.1 Make a Test Change

```bash
# Switch to develop branch
git checkout develop

# Make a small change (e.g., update README)
echo "

## Latest Update
Added CI/CD pipeline - $(date)" >> README.md

# Commit and push
git add README.md
git commit -m "Test: Trigger CI/CD pipeline"
git push origin develop
```

### 5.2 Monitor GitHub Actions

1. Go to your repository on GitHub
2. Click **Actions** tab
3. You should see a workflow run called "Deploy Retail Pipeline to Databricks"
4. Click on it to see the progress
5. Each step will show:
   - Checkout code
   - Install Databricks CLI
   - Determine target (dev)
   - Validate bundle
   - Deploy bundle
   - Run pipeline

**✅ Success:** All steps show green checkmarks

**❌ Failure:** Click on the failed step to see error details

---

## 🔄 Step 6: Promote Through Environments

### Dev → UAT

```bash
# Merge develop into uat
git checkout uat
git merge develop
git push origin uat
```

→ Automatically deploys to `1_uat` catalog

### UAT → Production

```bash
# Merge uat into main
git checkout main
git merge uat
git push origin main
```

→ Automatically deploys to `1_prod` catalog (does NOT auto-run)

### Run Production Job Manually

```bash
databricks bundle run retail_data_pipeline -t prod
```

Or via Databricks UI:
1. Go to **Workflows** → **Jobs**
2. Find job: "Retail Data Pipeline - prod"
3. Click **Run now**

---

## 📈 Step 7: Verify Deployment

### Check Job Status

```bash
# List deployed jobs
databricks bundle resources list -t dev
```

### Query Tables

```sql
-- Verify bronze tables
SELECT COUNT(*) FROM 1_dev.bronze.customers;
SELECT COUNT(*) FROM 1_dev.bronze.orders;

-- Verify silver tables
SELECT COUNT(*) FROM 1_dev.silver.customers;

-- Verify gold tables
SELECT * FROM 1_dev.gold.fact_sales LIMIT 10;
SELECT * FROM 1_dev.gold.agg_revenue_by_state ORDER BY total_revenue DESC;
```

### Check Optimization Metrics

```sql
-- View table history
DESCRIBE HISTORY 1_dev.gold.fact_sales;

-- Check file stats
DESCRIBE DETAIL 1_dev.gold.fact_sales;
```

---

## 🐞 Troubleshooting

### Issue: "Bundle validation failed"

**Solution:**
```bash
# Check YAML syntax
databricks bundle validate -t dev

# Common issues:
# - Incorrect indentation in databricks.yml
# - Missing required fields
# - Invalid notebook paths
```

### Issue: "Authentication failed"

**Solution:**
```bash
# Re-authenticate
databricks auth login --host https://dbc-9bb91c66-a0e1.cloud.databricks.com

# Or check token expiration in GitHub secrets
```

### Issue: "Notebook not found"

**Solution:**
- Verify notebook paths in `resources/retail_pipeline.job.yml`
- Notebooks must exist at specified workspace paths
- Check case sensitivity (Linux is case-sensitive)

### Issue: "Permission denied on catalog"

**Solution:**
```sql
-- Grant permissions (run as admin)
GRANT ALL PRIVILEGES ON CATALOG 1_dev TO `singhsir789@gmail.com`;
GRANT ALL PRIVILEGES ON CATALOG 1_uat TO `singhsir789@gmail.com`;
GRANT ALL PRIVILEGES ON CATALOG 1_prod TO `singhsir789@gmail.com`;
```

### Issue: "GitHub Actions failing"

**Solution:**
1. Check secrets are correctly set in GitHub
2. Verify token has not expired
3. Review error logs in Actions tab
4. Test deployment locally first

---

## 📚 Next Steps

### 1. Set Up Production Data

If `1_prod` catalog is empty, copy data from dev:

```sql
-- Run once to populate prod
CREATE OR REPLACE TABLE 1_prod.bronze.customers AS SELECT * FROM 1_dev.bronze.customers;
CREATE OR REPLACE TABLE 1_prod.bronze.orders AS SELECT * FROM 1_dev.bronze.orders;
CREATE OR REPLACE TABLE 1_prod.bronze.order_items AS SELECT * FROM 1_dev.bronze.order_items;
CREATE OR REPLACE TABLE 1_prod.bronze.products AS SELECT * FROM 1_dev.bronze.products;
```

### 2. Enable Production Schedule

Edit `resources/retail_pipeline.job.yml`:

```yaml
schedule:
  quartz_cron_expression: "0 0 2 * * ?"  # Daily at 2 AM
  timezone_id: "America/Los_Angeles"
  pause_status: UNPAUSED  # Change from PAUSED to UNPAUSED
```

### 3. Add Monitoring & Alerts

- Configure email notifications in job definition
- Set up Databricks SQL alerts for data quality
- Create dashboards for pipeline metrics

### 4. Optimize for Scale

- Review partition strategy as data grows
- Adjust VACUUM retention period
- Fine-tune broadcast join thresholds
- Consider incremental processing patterns

---

## ❓ Need Help?

Contact: singhsir789@gmail.com

**Useful Resources:**
- [Databricks Asset Bundles Docs](https://docs.databricks.com/dev-tools/bundles/index.html)
- [GitHub Actions Documentation](https://docs.github.com/en/actions)
- [Databricks CLI Reference](https://docs.databricks.com/dev-tools/cli/index.html)
