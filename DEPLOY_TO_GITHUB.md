# How to Deploy CareMap Naija to GitHub - 3 Minute Guide 🇳🇬

## Option 1: GitHub Website (Easiest - No Code Needed)

### Step 1: Create Repo
1. Go to https://github.com/new
2. Repo name: `caremap-naija`
3. Description: `Find the right hospital for Naija - Federal, State, Private, Church/Mission hospitals across 36 states + FCT`
4. Make it **Public** (for GitHub Pages free)
5. Check ✅ Add a README file (we will overwrite)
6. Click **Create repository**

### Step 2: Upload Files
1. Inside your new repo, click **Add file** -> **Upload files**
2. Go to your computer, download the zip I prepared (see below), unzip it
3. Drag and drop ALL files from `caremap-naija` folder:
   - `index.html`
   - `README.md`
   - `LICENSE`
   - `docs/` folder
   - `assets/` folder
4. Click **Commit changes**

### Step 3: Enable GitHub Pages (Make it Live!)
1. In your repo, click **Settings** (top menu)
2. Left sidebar -> **Pages**
3. Under **Build and deployment**:
   - Source: **Deploy from a branch**
   - Branch: **main** (or master) / **root**
   - Click **Save**
4. Wait 1-2 minutes, refresh - you go see link: `https://yourusername.github.io/caremap-naija/`
5. **YOUR APP DON LIVE!** Share the link!

---

## Option 2: Using Git Command Line (For Developers)

If you have git installed:

```bash
# 1. Download and unzip caremap-naija.zip
cd caremap-naija

# 2. Init and push (replace YOURUSERNAME)
git init
git branch -M main
git add .
git commit -m "Deploy CareMap Naija - All 4 hospital types"

# 3. Create repo on GitHub first (github.com/new) - don't add README
# 4. Then link and push
git remote add origin https://github.com/YOURUSERNAME/caremap-naija.git
git push -u origin main

# 5. Enable Pages in Settings -> Pages -> Branch: main
```

If you need token for push (GitHub no longer allows password):
- Go to GitHub -> Settings -> Developer settings -> Personal access tokens -> Tokens (classic) -> Generate new token
- Check `repo` scope
- Copy token and use as password when pushing
- OR use GitHub CLI: `gh auth login`

---

## Option 3: I Push For You (If You Give Me Token)

If you want me to push directly now:

1. Create empty repo on GitHub (https://github.com/new) named `caremap-naija`
2. Give me:
   - Repo URL: `https://github.com/YOURUSERNAME/caremap-naija.git`
   - A Personal Access Token (create at https://github.com/settings/tokens)
3. I will push immediately and enable Pages

**Security:** Token will only be used for this push, then deleted. Or create token with expiry 1 day.

---

## What You Get After Deploy

- Live URL: `https://yourusername.github.io/caremap-naija/`
- Works on phone, no server needed (pure HTML/JS)
- Map works (needs internet for OpenStreetMap tiles)
- Shareable: Send link to nurses, doctors, market women for testing

## Next Steps After Live

1. Test with 10 people in Port Harcourt: "Search belle, search accident"
2. Collect feedback: Which filter missing?
3. Add more hospitals: Use template in docs/
4. Custom domain (optional): Buy caremap.com.ng and add in Pages settings

## Need Help?

- If upload fails, make sure `index.html` is in root (not inside folder)
- If map no show, check internet - Leaflet needs OpenStreetMap
- If Pages shows 404, wait 2 mins and check Branch is set to main/root

Good luck! Your app fit save life for Naija.
