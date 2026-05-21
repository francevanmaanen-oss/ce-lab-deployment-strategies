# Lab M5.06 - Deployment Strategies (Blue/Green)
 
## Architecture
 
Two S3 static website buckets serve as deployment targets:
- **Blue** — `deploy-lab-blue.s3-website-us-east-1.amazonaws.com`
- **Green** — `deploy-lab-green.s3-website-us-east-1.amazonaws.com`
 
Only one is "active" at a time, tracked by `deployment.json`.
 
## Workflows
 
### Deploy & Switch (`.github/workflows/deploy.yml`)
1. Reads `deployment.json` to find the inactive environment
2. Deploys new content to the inactive bucket
3. Health-checks the deployment (HTTP 200)
4. Switches `active_environment` in `deployment.json`
5. Commits the updated state
 
### Rollback (`.github/workflows/rollback.yml`)
1. Reads `deployment.json` to find the currently active environment
2. Switches back to the previous environment (no redeployment needed)
3. Records rollback reason in history
4. Commits the updated state
 
## Deployment State (`deployment.json`)
Tracks active environment, version, deployer, timestamp, and full history.
 
## Key Learnings
- Blue/green eliminates downtime during deployments
- The inactive environment is always ready for the next deploy
- Rollback is instant — just switch the pointer
- Deployment history provides an audit trail

---

## Issues Encountered & Fixes Applied

### 1. AWS credentials not set in GitHub Actions secrets
**Issue:** The deploy workflow failed with `Unable to locate credentials`. The `AWS_ACCESS_KEY_ID` and `AWS_SECRET_ACCESS_KEY` secrets had not been added to the repository.  
**Fix:** Added both secrets under **Settings → Secrets and variables → Actions** in the GitHub repository.

---

### 2. Bucket names in the workflow didn't match the actual bucket names
**Issue:** The lab instructions used generic bucket names (`deploy-lab-blue`, `deploy-lab-green`), but the actual buckets were created with a personal suffix (`deploy-lab-blue-francevanmaanen`, `deploy-lab-green-francevanmaanen`) to ensure global uniqueness in S3. The `Get bucket name` step in `deploy.yml` constructed the name without this suffix, causing all upload attempts to target a non-existent bucket and return `AccessDenied`.  
**Fix:** Updated the `Get bucket name` step in `.github/workflows/deploy.yml` to append the `-francevanmaanen` suffix:
```yaml
BUCKET_NAME="deploy-lab-${TARGET}-francevanmaanen"
```

---

### 3. Rollback failed due to insufficient deployment history
**Issue:** The rollback workflow exited with `No previous deployment to roll back to` because `deployment.json` only contained one history entry (the initial setup). The rollback logic requires at least two entries.  
**Fix:** This was a cascade failure — the deploy workflow never succeeded, so no second history entry was ever written. Once the deploy workflow ran successfully, the rollback worked as expected.