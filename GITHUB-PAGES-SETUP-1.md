# GitHub Pages Setup Guide for Woodside Inventory PWA

## Complete Step-by-Step Instructions

This guide will walk you through setting up your Woodside Inventory app on GitHub Pages so you can install it as an Android app.

---

## 📋 Before You Start

Make sure you have all 5 files ready:
- [ ] woodside-inventory.html
- [ ] manifest.json
- [ ] service-worker.js
- [ ] icon-192.png (generate this first!)
- [ ] icon-512.png (generate this first!)

### Generate Your Icons First

1. Open **create-icons.html** in any web browser (Chrome, Firefox, Edge, etc.)
2. Click the **"Generate Icons"** button
3. Two files will download: **icon-192.png** and **icon-512.png**
4. Keep these with your other 3 files

---

## Step 1: Create a GitHub Account

### If you don't have a GitHub account:

1. Go to **https://github.com/signup**
2. Enter your email address
3. Click **Continue**
4. Create a password
5. Choose a username (examples: "TerrySmith", "Woodside2025", "TerryInventory")
   - This will be part of your URL: `https://YOUR-USERNAME.github.io/`
6. Verify you're human (puzzle/captcha)
7. Click **Create account**
8. **Check your email** for verification code
9. Enter the code
10. You're in!

### If you already have a GitHub account:

1. Go to **https://github.com/login**
2. Sign in

---

## Step 2: Create a New Repository

A repository is just a folder for your project.

1. Once logged in, click the **green "New"** button (top left, or go to https://github.com/new)

2. **Repository name**: Type `woodside-inventory`
   - Must be lowercase
   - No spaces (use hyphens if needed)

3. **Description** (optional): Type something like "My home inventory management app"

4. **Public or Private?**
   - Select **Public** (required for free GitHub Pages)
   - Don't worry - your inventory data is NOT in this repo, only the app code

5. **Initialize options** - Leave all checkboxes UNCHECKED:
   - ❌ Do NOT add README
   - ❌ Do NOT add .gitignore
   - ❌ Do NOT choose a license

6. Click the green **"Create repository"** button

You'll see a page with setup instructions - ignore those, we're doing it the easy way!

---

## Step 3: Upload Your Files

Now you'll see your empty repository. Let's add your 5 files:

1. Look for the link that says **"uploading an existing file"** (it's in blue text)
   - Full text: "Get started by creating a new file or uploading an existing file"
   - Click **"uploading an existing file"**

2. You'll see a page that says **"Drag files here to add them to your repository"**

3. **Drag and drop all 5 files** into the box:
   - woodside-inventory.html
   - manifest.json
   - service-worker.js
   - icon-192.png
   - icon-512.png

   OR click **"choose your files"** and select all 5 files

4. Wait for upload to complete (you'll see green checkmarks)

5. Scroll down to **"Commit changes"** section
   - In the text box, it says "Add files via upload"
   - Leave it as is, or change to something like "Initial upload"

6. Click the green **"Commit changes"** button

**Done!** Your files are now on GitHub.

---

## Step 4: Enable GitHub Pages

Now we make your app accessible on the web:

1. Click the **"Settings"** tab (top right of your repository page)
   - It's next to "Insights"

2. In the left sidebar, scroll down and click **"Pages"**
   - Under "Code and automation" section

3. Under **"Source"**:
   - Select **"Deploy from a branch"** (probably already selected)

4. Under **"Branch"**:
   - Click the dropdown that says "None"
   - Select **"main"** (or "master" if that's what shows)
   - Leave the folder as **"/ (root)"**
   - Click **"Save"**

5. You'll see a message: **"GitHub Pages source saved"**

6. **Wait 1-2 minutes** for deployment

7. **Refresh the page** and you'll see a blue box at the top that says:
   **"Your site is live at https://YOUR-USERNAME.github.io/woodside-inventory/"**

---

## Step 5: Get Your App URL

Your app is now live! The URL is:

```
https://YOUR-USERNAME.github.io/woodside-inventory/woodside-inventory.html
```

Replace **YOUR-USERNAME** with your actual GitHub username.

**Example:**
- If your username is "TerrySmith"
- Your URL is: `https://terrysmith.github.io/woodside-inventory/woodside-inventory.html`

**Test it:**
1. Copy your URL
2. Open it in your desktop browser
3. You should see your Woodside Inventory app!

---

## Step 6: Install on Your Android Phone

Now for the exciting part - installing it as an app!

### On Your Android Phone:

1. Open **Google Chrome** browser
   - Must be Chrome (not Firefox or Samsung Internet)

2. **Visit your app URL** that you got from Step 5
   - Example: `https://terrysmith.github.io/woodside-inventory/woodside-inventory.html`

3. **Test it loads** - you should see the Woodside Inventory interface

4. Tap the **three dots menu (⋮)** in the top-right corner of Chrome

5. Look for one of these options:
   - **"Add to Home screen"**
   - **"Install app"**
   - **"Install Woodside Inventory"**

6. A popup appears asking to confirm:
   - **Name**: Change if you want (default is "Woodside Inventory")
   - Tap **"Add"** or **"Install"**

7. **Done!** You'll see the Woodside icon appear on your home screen

---

## Step 7: First-Time Setup in the App

1. **Tap the Woodside icon** on your phone's home screen

2. The app opens fullscreen (no browser UI - like a real app!)

3. **Add your Claude API Key:**
   - Get your API key from https://console.anthropic.com
   - Go to "API Keys" and create a new key
   - Copy the key (starts with `sk-ant-`)
   - Paste it in the "API Key" field in your app
   - Tap "Save Key"

4. **Add your inventory:**
   - Copy your Inventory_Woodside.md content from Obsidian
   - Paste it into the "Inventory Data" textarea
   - Tap "Save Inventory"

5. **Test a query:**
   - Type: "Where is my Enfield?"
   - Tap "Ask Claude"
   - You should get: "Workshop"

**You're all set!**

---

## 📱 Using Your App Daily

**To use the app:**
- Just tap the Woodside icon on your home screen
- It opens like any other Android app
- No need to open a browser

**The app works offline for:**
- ✅ Viewing your inventory
- ✅ Editing your inventory
- ✅ Exporting to markdown

**Needs internet for:**
- ❌ Asking Claude questions (API calls)

---

## 🔄 Updating Your App

### To Update the Inventory (Easy):
Just edit it directly in the app:
1. Open app
2. Edit the inventory text
3. Tap "Save Inventory"
4. Done - it's stored locally on your phone

### To Update the App Code (Advanced):
If you want to change the app itself:

1. Go to your repository: `https://github.com/YOUR-USERNAME/woodside-inventory`
2. Click on the file you want to update
3. Click the pencil icon (Edit)
4. Make your changes
5. Click "Commit changes"
6. Wait 1-2 minutes
7. Refresh the app on your phone (swipe down)
8. New version loads!

### To Upload New Files:
1. Go to your repository
2. Click "Add file" → "Upload files"
3. Drag new files
4. Commit changes

---

## 🔧 Troubleshooting

### "Add to Home screen" doesn't appear in Chrome:
- Make sure you're using Chrome (not another browser)
- Check all 5 files uploaded correctly
- Make sure you're on HTTPS (GitHub Pages is automatic HTTPS)
- Try opening in Incognito mode
- Clear Chrome cache and try again

### App won't install:
- Verify all files are in the repository
- Check GitHub Pages is enabled (Settings → Pages)
- Make sure manifest.json is in the same folder as HTML
- Wait 2-3 minutes after enabling Pages

### "Your site is not yet ready" message:
- GitHub Pages can take 1-2 minutes to deploy
- Refresh the Settings → Pages page
- Check "Actions" tab for build status

### App shows but queries don't work:
- Check your API key is correct (starts with `sk-ant-`)
- Make sure you have internet connection
- Verify your API key hasn't expired
- Check console.anthropic.com for API key status

### Icons don't show up:
- Make sure you generated icon-192.png and icon-512.png
- Verify both icon files were uploaded to GitHub
- Check filenames are exactly: `icon-192.png` and `icon-512.png`

### App doesn't work offline:
- Make sure service-worker.js was uploaded
- Clear browser cache on phone
- Reinstall the app (remove from home screen, install again)

---

## 🔒 Privacy & Security Reminder

**What's on GitHub (Public):**
- ✅ The app code (HTML, CSS, JavaScript)
- ✅ The app design
- ✅ Icons

**What's NOT on GitHub (Private):**
- ❌ Your inventory data (stored only on your phone)
- ❌ Your Claude API key (stored only on your phone)
- ❌ Your queries
- ❌ Any information you enter in the app

**Who can access your inventory?**
- Only you! The data never leaves your phone
- GitHub only hosts the empty app template

---

## 📊 Your Final Setup

After completing all steps, you'll have:

```
Repository on GitHub:
https://github.com/YOUR-USERNAME/woodside-inventory
├── woodside-inventory.html
├── manifest.json
├── service-worker.js
├── icon-192.png
└── icon-512.png

Live Website:
https://YOUR-USERNAME.github.io/woodside-inventory/woodside-inventory.html

Android App:
📱 Woodside Inventory (icon on home screen)
```

---

## ✅ Success Checklist

- [ ] GitHub account created
- [ ] Repository created: woodside-inventory
- [ ] All 5 files uploaded
- [ ] GitHub Pages enabled
- [ ] App URL opens in desktop browser
- [ ] App URL opens on Android Chrome
- [ ] App installed on home screen
- [ ] API key saved in app
- [ ] Inventory saved in app
- [ ] Test query works!

---

## 🎉 You're Done!

You now have:
- ✅ A professional PWA hosted on GitHub
- ✅ Native-feeling Android app
- ✅ AI-powered inventory queries
- ✅ Offline inventory management
- ✅ Free hosting forever

Enjoy your AI-powered inventory system!

---

## 💡 Tips

**Bookmark your repository:**
- `https://github.com/YOUR-USERNAME/woodside-inventory`
- Easy to find when you need to update files

**Bookmark your live app:**
- `https://YOUR-USERNAME.github.io/woodside-inventory/woodside-inventory.html`
- Quick access from desktop

**Sync with Obsidian:**
- Keep your master inventory in Obsidian
- Copy/paste updates to the app
- Or export from app back to Obsidian

**Share with family:**
- Send them your app URL
- They install on their phones
- They use their own API key
- Perfect for shared household inventory!

---

## Need Help?

If you get stuck at any step, just let me know which step number and what's happening - I'll help you troubleshoot!
