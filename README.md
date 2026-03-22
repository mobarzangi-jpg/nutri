# nutri - Android App

Generated from web app using Capacitor.

## 🚀 QUICK START GUIDE

### Step 1: Create Repository
1. Go to https://github.com/new
2. Name your repository (e.g., "my-android-app")
3. Make it **PUBLIC** (for free GitHub Actions)
4. Click **Create repository**

### Step 2: Enable Permissions (CRITICAL!)
**This step is required or the build will fail:**

1. In your new repo, click **Settings** tab
2. Click **Actions** → **General** in left sidebar
3. Scroll to **Workflow permissions**
4. Select **Read and write permissions**
5. Click **Save**

### Step 3: Upload Files
1. Extract the ZIP you downloaded from this tool
2. In your repo, click **Add file** → **Upload files**
3. Drag ALL files from the extracted folder (not the folder itself)
4. Required files to verify:
   - `package.json`
   - `capacitor.config.json`
   - `src/` folder with your web app
   - `.github/workflows/build-android.yml`
5. Click **Commit changes**

### Step 4: Run the Build
1. Click **Actions** tab at the top
2. Click **Build Android APK** in the left sidebar
3. Click the **Run workflow** dropdown button
4. Click the green **Run workflow** button
5. Wait 3-5 minutes for the build to complete

### Step 5: Download APK
1. Click the completed workflow run (green checkmark)
2. Scroll down to **Artifacts** section
3. Download `app-debug.apk`
4. Transfer to your Android device and install

## 🔧 Troubleshooting

**Problem:** Workflow runs but no artifact appears  
**Solution:** You didn't enable "Read and write permissions" in Settings → Actions → General

**Problem:** Build fails with "capacitor.config.json not found"  
**Solution:** Make sure you uploaded capacitor.config.json to the root of the repository

**Problem:** Build fails with "Could not find index.html"  
**Solution:** Ensure your web app files are in the `src/` folder with `index.html` at the root of that folder

**Problem:** APK installs but shows blank screen  
**Solution:** Check browser console for errors. Ensure all paths in your HTML are relative (`./` not `/`)

**Problem:** Workflow not showing in Actions tab  
**Solution:** Push a new commit or trigger it manually. The workflow file must be in `.github/workflows/` folder.

## 📱 Detected Features
- Basic WebView

## 📝 File Structure
```
nutri-android/
├── src/                    # Your web app files
│   ├── index.html         # Main entry point
│   └── ...                # Other assets
├── package.json           # Dependencies
├── capacitor.config.json  # Capacitor config
├── ionic.config.json      # Ionic compatibility
├── .github/
│   └── workflows/
│       └── build-android.yml  # GitHub Actions workflow
└── README.md              # This file
```

## 🔄 Making Updates
1. Update files in your repository
2. Go to Actions tab
3. Run the workflow again
4. Download new APK

---
*Generated with ❤️ by Web to Android Converter*  
*Fixed Version - March 2025*