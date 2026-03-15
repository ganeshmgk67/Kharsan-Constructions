# 🚨 SECURITY ALERT - Credentials Exposed on GitHub

## What Happened
Your Google Cloud Service Account credentials were exposed in `backend.py` and/or `firebase_credentials.json`. GitHub's secret scanning detected this and alerted you. **This is critical!**

## Immediate Actions Required

### Step 1: Rotate Your Firebase Credentials (URGENT!)
Since your credentials are now exposed on GitHub, they could be used maliciously. You MUST regenerate them:

1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Select **kharsan-constructions** project
3. Go to **Service Accounts** (IAM & Admin → Service Accounts)
4. Click **firebase-adminsdk-fbsvc@kharsan-constructions.iam.gserviceaccount.com**
5. Go to **Keys** tab
6. Find the key and click **Delete** (the one ending in 6dbdc9f4b8.json)
7. Click **Create New Key** → **JSON**
8. A new JSON file downloads - **save this securely**
9. Use the new credentials (see Step 2 below)

### Step 2: Use Environment Variables (Secure Way)
Instead of storing credentials in files, use environment variables:

**Create a `.env` file (already in .gitignore - won't be committed):**

```
FIREBASE_PROJECT_ID=kharsan-constructions
FIREBASE_PRIVATE_KEY_ID=your_private_key_id
FIREBASE_PRIVATE_KEY=your_private_key
FIREBASE_CLIENT_EMAIL=firebase-adminsdk-fbsvc@kharsan-constructions.iam.gserviceaccount.com
FIREBASE_CLIENT_ID=103517378729096769998
```

**Update backend.py to use environment variables:**

```python
import os
from dotenv import load_dotenv

load_dotenv()

try:
    cred_dict = {
        "type": "service_account",
        "project_id": os.getenv("FIREBASE_PROJECT_ID"),
        "private_key_id": os.getenv("FIREBASE_PRIVATE_KEY_ID"),
        "private_key": os.getenv("FIREBASE_PRIVATE_KEY").replace('\\n', '\n'),
        "client_email": os.getenv("FIREBASE_CLIENT_EMAIL"),
        "client_id": os.getenv("FIREBASE_CLIENT_ID"),
        "auth_uri": "https://accounts.google.com/o/oauth2/auth",
        "token_uri": "https://oauth2.googleapis.com/token",
        "auth_provider_x509_cert_url": "https://www.googleapis.com/oauth2/v1/certs",
        "client_x509_cert_url": os.getenv("FIREBASE_CLIENT_X509_CERT_URL", "")
    }
    cred = credentials.Certificate(cred_dict)
    firebase_admin.initialize_app(cred)
except Exception as e:
    print(f"Firebase not configured: {e}")
```

### Step 3: Install python-dotenv
```bash
pip install python-dotenv
```

### Step 4: Remove Credentials from GitHub History

**Option A: If you haven't pushed yet:**
```bash
git rm --cached firebase_credentials.json
git rm --cached backend.py  # to remove from history
git commit -m "Remove credentials from repository"
git push
```

**Option B: If already pushed (recommended):**
This is more complex. You should:
1. Create a new repository with proper security setup
2. Or use GitHub's BFG Repo-Cleaner to remove from history

For now, mark as "I'll fix it later" in GitHub and focus on disallowing future commits.

---

## Prevent This From Happening Again

### ✅ .gitignore Already Created
The `.gitignore` file is now properly set up to exclude:
- `firebase_credentials.json` (or any .json files)
- `__pycache__/`
- `flask_session/`
- `.env` files

### ✅ Use Credentials Properly Going Forward

**Good (Secure):**
- ✅ Credentials in `.env` file (which is ignored by git)
- ✅ Environment variables in production
- ✅ GitHub Secrets for CI/CD

**Bad (Insecure):**
- ❌ Credentials in source code
- ❌ Credentials in JSON files in git
- ❌ Hardcoded secrets

---

## For GitHub Upload

Before you push again:

1. ✅ Delete `firebase_credentials.json` from git history
2. ✅ Create `.env` file with new rotated credentials
3. ✅ Verify `.gitignore` excludes sensitive files
4. ✅ Run: `git status` to confirm no secrets are staged

---

## What to Commit to GitHub

**Safe to commit:**
```
✅ backend.py (without embedded credentials)
✅ login.html
✅ register.html
✅ base.html
✅ templates/
✅ static/
✅ db.sql
✅ .gitignore
✅ .env.example (with dummy values - instructions on what to fill in)
```

**Never commit:**
```
❌ firebase_credentials.json
❌ .env (your actual secrets)
❌ __pycache__/
❌ flask_session/
❌ *.db
```

---

## Create .env.example (For Other Developers)

```bash
# .env.example - Copy to .env and fill in your values
FIREBASE_PROJECT_ID=kharsan-constructions
FIREBASE_PRIVATE_KEY_ID=your_key_id_here
FIREBASE_PRIVATE_KEY=your_private_key_here
FIREBASE_CLIENT_EMAIL=your-email@kharsan-constructions.iam.gserviceaccount.com
FIREBASE_CLIENT_ID=your_client_id_here
FIREBASE_CLIENT_X509_CERT_URL=https://www.googleapis.com/robot/v1/metadata/x509/...
```

---

## Quick Checklist

- [ ] Rotate Firebase credentials in Google Cloud Console
- [ ] Create `.env` file with new credentials
- [ ] Install `python-dotenv`: `pip install python-dotenv`
- [ ] Update backend.py to use environment variables
- [ ] Verify `.gitignore` exists and is correct
- [ ] Run `git status` to confirm no secrets staged
- [ ] Create `.env.example` with dummy values
- [ ] Clean git history or start fresh repository
- [ ] Test app locally before pushing to GitHub

---

## Important Notes

🔴 **Your old credentials are compromised** - Anyone with access to GitHub commit history can see them. Generate new ones immediately.

🟡 **This is a critical security issue** - Don't upload those old credentials anywhere else.

🟢 **Going forward** - Always use `.env` files + `.gitignore` for secrets.

If you need help with environment variables, let me know!
