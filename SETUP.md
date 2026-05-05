# Crowe Audit Report Builder — Word Add-in Setup Guide

## What you'll end up with
A sidebar inside Microsoft Word with the full audit report builder — opinion selector, qualifications library, ISA paragraphs, accounting policies, and Claude AI built in. Inserts formatted text directly into your Word document at the cursor. No copy-paste.

---

## Step 1 — Put the files on GitHub Pages (5 minutes)

### 1.1 Create a GitHub account (if you don't have one)
Go to https://github.com and sign up. Free account is fine.

### 1.2 Create a new repository
1. Click the **+** icon (top right) → **New repository**
2. Name it: `audit-addin`
3. Set to **Public** (required for GitHub Pages free hosting)
4. Click **Create repository**

### 1.3 Upload the files
1. Click **uploading an existing file** (or drag and drop)
2. Upload these files from this folder:
   - `index.html`
   - `manifest.xml`
   - The `assets/` folder (icons)
3. Click **Commit changes**

### 1.4 Enable GitHub Pages
1. Go to your repository → **Settings** tab
2. Left sidebar → **Pages**
3. Under **Source**, select **Deploy from a branch**
4. Branch: **main**, folder: **/ (root)**
5. Click **Save**
6. Wait ~2 minutes. Your site URL will appear: `https://YOUR-USERNAME.github.io/audit-addin/`

### 1.5 Update the manifest.xml with your URL
1. Open `manifest.xml` in a text editor (Notepad is fine)
2. Replace ALL instances of `YOUR-USERNAME` with your actual GitHub username
3. Re-upload the updated `manifest.xml` to GitHub (same upload process as above)

---

## Step 2 — Sideload the Add-in into Word (3 minutes)

### On Windows:
1. Open **File Explorer**
2. Navigate to: `C:\Users\YOUR-WINDOWS-USERNAME\AppData\Roaming\Microsoft\Word\STARTUP`
   - If the folder doesn't exist, create it
3. Copy `manifest.xml` into this folder
4. Open Word
5. Go to **Insert** tab → **My Add-ins** → **Shared Folder**
6. You should see **Audit Report Builder** — click **Add**

### Alternative (if Shared Folder doesn't show it):
1. In Word, go to **Insert** → **Get Add-ins** → **My Add-ins**
2. Click **Upload My Add-in** at the top right
3. Browse to your `manifest.xml` and click **Upload**

### The add-in will appear:
- As a button in the **Home** tab ribbon: **"Audit Report Builder"**
- Click it to open the task pane sidebar

---

## Step 3 — Add your Anthropic API Key

1. Open the add-in in Word
2. Click the **⚙ Settings** icon (top right)
3. Paste your Anthropic API key (starts with `sk-ant-...`)
4. Click **Save Key**

To get an API key:
- Go to https://console.anthropic.com
- Sign in or create account
- Go to **API Keys** → **Create Key**
- Copy and paste into the add-in settings

**Cost**: Very low. Claude Sonnet is ~$3 per million input tokens. Each AI call in the add-in uses maybe 500-1000 tokens. You'd need to do thousands of drafts to spend $1.

---

## Step 4 — Using the Add-in

### Basic workflow:
1. Open your audit report Word document
2. Open the add-in (Home tab → Audit Report Builder)
3. Fill in **Engagement** details
4. Select **Opinion** type
5. Click in your Word document **where you want to insert**
6. Click the insert button in the add-in

### Inserting the full report:
- Fill in Engagement tab → Click **Insert Full Auditor's Report at Cursor**
- Inserts everything: opinion heading, opinion paragraph, basis section, management responsibilities, auditor responsibilities, sign-off block

### Inserting just the opinion section:
- Opinion tab → **Insert Opinion + Basis Paragraphs at Cursor**

### Inserting qualifications:
- Qualifications → Library tab: browse, expand, click **Insert Now** to insert directly
- Or **Add to Report** to collect multiple, then insert all at once from Added tab
- Or AI Draft tab: describe the issue, Claude writes it, insert at cursor

### Inserting ISA paragraphs (EOM, KAM, etc.):
- Paragraphs → Library tab: expand any paragraph, click **Insert at Cursor**
- Or AI Draft tab: select type, describe the matter, Claude drafts it

### Inserting accounting policies:
- Policies → Select tab: check the policies you want
- AI Expand tab: pick a policy, add client-specific details, Claude generates full text
- Selected tab: set note number (e.g. 3), click **Insert All Selected Policies at Cursor**
- Inserts with auto-numbered headings (3.1, 3.2...) in Heading 2 style

### AI General Assistant:
- AI tab: ask anything — "draft going concern paragraph for a resort with 40% revenue decline"
- Quick action buttons for common tasks
- Insert the response at cursor with one click

---

## Troubleshooting

**Add-in not appearing in ribbon:**
- Make sure GitHub Pages is live (visit the URL in a browser — it should show the app)
- Check manifest.xml has your correct GitHub username
- Try: Word → File → Options → Trust Center → Trust Center Settings → Trusted Add-in Catalogs

**"Insert error" when clicking insert buttons:**
- Make sure your Word document is not in Protected View (check yellow bar at top)
- If opening from email attachment, click **Enable Editing** first

**API calls not working:**
- Check your API key is saved in Settings
- Check you have credits at console.anthropic.com
- The add-in calls api.anthropic.com directly from Word — needs internet connection

**GitHub Pages URL not working:**
- Wait 5 minutes after enabling — it takes time to propagate
- Make sure repository is Public, not Private

---

## Updating the Add-in Later

If you want to update the app (add more qualifications, fix something):
1. Edit `index.html` on GitHub (click the file → pencil icon to edit)
2. Commit changes
3. Wait ~1 minute for GitHub Pages to update
4. Reload the task pane in Word (close and reopen the sidebar)

No need to re-sideload the manifest — it only needs to be loaded once.

---

## File Summary

| File | Purpose |
|------|---------|
| `index.html` | The full add-in app (all features, UI, Office.js integration, Claude API) |
| `manifest.xml` | Tells Word where to find the app and how to register it |
| `assets/` | Icon files (required by manifest — 16px, 32px, 80px) |
| `SETUP.md` | This guide |
