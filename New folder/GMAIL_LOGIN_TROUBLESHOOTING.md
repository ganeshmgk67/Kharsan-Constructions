# Gmail Login Button Not Working - Troubleshooting Guide

## Quick Diagnostic Steps

### Step 1: Check Browser Console for Errors
1. Open login page: http://localhost:5000/login
2. Press `F12` to open Developer Tools
3. Go to **Console** tab
4. Click "Login with Gmail" button
5. Look for any red error messages

**Common errors to look for:**
- `Client ID mismatch` - OAuth Client ID is wrong
- `Origin mismatch` - Need to add `http://localhost:5000` to authorized origins
- `Unauthorized`
- `CORS error`

---

## Problem-Specific Solutions

### Issue 1: "Client ID mismatch" or "Invalid client"
**Cause**: OAuth Client ID is not valid or not configured

**Solution**:
1. Go to [Google Cloud Console](https://console.cloud.google.com/)
2. Select **kharsan-constructions** project
3. Click **Credentials** in left sidebar
4. Look for **OAuth 2.0 Web Client ID** credential
5. If it doesn't exist, create it:
   - Click **Create Credentials** → **OAuth client ID**
   - Select **Web application**
   - Add to **Authorized JavaScript origins**: `http://localhost:5000`
   - Add to **Authorized redirect URIs**: `http://localhost:5000/auth/google`
   - Copy the Client ID
6. Replace the client ID in both `login.html` and `register.html`:
   ```bash
   Search for: 488417404070-uq5iq0u8bkrb8s4gvfc2u6u4f8sk3c95.apps.googleusercontent.com
   Replace with: YOUR_ACTUAL_CLIENT_ID.apps.googleusercontent.com
   ```

### Issue 2: "Origin mismatch"
**Cause**: Your localhost URL is not authorized

**Solution**:
1. Go to [Google Cloud Console](https://console.cloud.google.com/) → **Credentials**
2. Click your OAuth 2.0 Client ID to edit it
3. Add these Authorized JavaScript Origins:
   ```
   http://localhost:5000
   http://localhost:5001
   http://localhost:8000
   http://127.0.0.1:5000
   ```
4. Save changes
5. Refresh the page (Ctrl+F5)

### Issue 3: Firebase not initialized
**Cause**: Firebase JavaScript library failed to load

**Solution**:
1. Check browser console (F12) for Firebase errors
2. Clear browser cache: `Ctrl+Shift+Delete`
3. Open login page in incognito/private window
4. Try again

### Issue 4: Nothing happens when clicking button
**Cause**: JavaScript hasn't loaded properly or Google Sign-In library failed

**Solution**:
1. Open browser console (F12)
2. Type: `google.accounts` and press Enter
3. If you see an object, Google library is loaded
4. If Error, reload page with `Ctrl+F5` (hard refresh)

---

## Step-by-Step Fix Process

### 1. Get Your Real OAuth Client ID
```
Go to: https://console.cloud.google.com/
Project: kharsan-constructions
Menu: Credentials
Look for: OAuth 2.0 Web Client ID
Copy: The long string ending with .apps.googleusercontent.com
```

### 2. Update Both Login & Register Pages
In **templates/login.html**, find this line (around line 270):
```javascript
client_id: '488417404070-uq5iq0u8bkrb8s4gvfc2u6u4f8sk3c95.apps.googleusercontent.com',
```

Replace with your actual Client ID:
```javascript
client_id: 'YOUR_ACTUAL_CLIENT_ID.apps.googleusercontent.com',
```

Do the same in **templates/register.html**

### 3. Ensure Authorized Origins are Set
[Google Cloud Console](https://console.cloud.google.com/) → Credentials → OAuth Client ID → Edit
- Add: `http://localhost:5000`

### 4. Test the Flow
1. Start Flask app: `python backend.py`
2. Open: http://localhost:5000/login
3. Click "Login with Gmail"
4. Check console (F12) for errors
5. You should see a Google sign-in dialog or One Tap UI

---

## Enable Google Sign-In in Firebase (Important!)

Even if OAuth is working, you need Google Sign-In enabled in Firebase:

1. Go to [Firebase Console](https://console.firebase.google.com/)
2. Select **kharsan-constructions** project
3. Click **Authentication** (left sidebar)
4. Click **Sign-in method** tab
5. Find **Google** and click it
6. Toggle **Enable** to ON
7. Select your Support email
8. Click **Save**

---

## Testing with Console Logs

I've added detailed console logging to help debug. When you click the Gmail button:

**You should see in console**:
```
Login page loaded
Gmail button clicked  
Google Sign-In initialized successfully
Prompt notification: ...
Credential received, sending to backend...
Response status: 200
Backend response: {success: true, redirect: "/dashboard"}
```

If you see errors instead, share them and I can help fix!

---

## Quick Reference: Required Settings

| Setting | Value |
|---------|-------|
| **OAuth Client ID** | Get from Google Cloud Console |
| **Authorized Origin** | `http://localhost:5000` |
| **Authorized Redirect URI** | `http://localhost:5000/auth/google` |
| **Firebase Project** | kharsan-constructions |
| **Google Sign-In Enabled** | ✅ Yes (in Firebase) |

---

## If Still Not Working

1. **Check backend is running**: `python backend.py`
   - Should see: `Running on http://127.0.0.1:5000`

2. **Verify firebase_credentials.json exists** in project folder

3. **Clear everything and restart**:
   ```bash
   Ctrl+Shift+Delete (clear browser cache)
   Close all browser tabs
   Restart Flask: Press Ctrl+C, then python backend.py again
   Open http://localhost:5000/login in fresh browser
   ```

4. **Share console errors** - Open F12, click Gmail button, paste errors here!

---

## Next Steps

1. ✅ Get OAuth Client ID from Google Cloud Console
2. ✅ Update client_id in login.html and register.html
3. ✅ Add http://localhost:5000 to Authorized Origins
4. ✅ Enable Google Sign-In in Firebase
5. ✅ Test and check console for errors

Good luck! 🚀
