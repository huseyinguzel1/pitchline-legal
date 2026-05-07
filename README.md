# Pitch Line — Legal Pages Website

Static website for **Pitch Line**, a football match simulation and prediction game.
Hosts all legal pages required by Google Play Store and Apple App Store submissions.

> **Live URL:** `https://<your-username>.github.io/<your-repo-name>/`

---

## Pages

| File | URL | Description |
|---|---|---|
| `index.html` | `/` | Landing page & page directory |
| `privacy.html` | `/privacy.html` | Privacy Policy |
| `terms.html` | `/terms.html` | Terms of Service |
| `delete-account.html` | `/delete-account.html` | Account Deletion instructions |
| `support.html` | `/support.html` | Support & FAQ |
| `styles.css` | — | Shared stylesheet |

---

## Deploy to GitHub Pages

### Option A — Automatic (recommended)

1. **Create a new GitHub repository** (e.g. `pitchline-legal`)

2. **Push this folder's contents:**

   ```bash
   cd pitch-line-website
   git init
   git add .
   git commit -m "Initial commit: Pitch Line legal pages"
   git branch -M main
   git remote add origin https://github.com/<your-username>/pitchline-legal.git
   git push -u origin main
   ```

3. **Enable GitHub Pages:**
   - Go to your repository on GitHub
   - Click **Settings → Pages**
   - Under **Source**, select `Deploy from a branch`
   - Choose branch: `main`, folder: `/ (root)`
   - Click **Save**

4. **Wait 1–3 minutes** — your site will be live at:
   ```
   https://<your-username>.github.io/pitchline-legal/
   ```

### Option B — Custom Domain

After completing Option A:

1. In **Settings → Pages → Custom domain**, enter your domain (e.g. `legal.pitchline.app`)
2. Create a `CNAME` file in the repo root containing your domain:
   ```
   legal.pitchline.app
   ```
3. Update your DNS: add a `CNAME` record pointing to `<your-username>.github.io`
4. Enable **Enforce HTTPS** once the certificate is issued (usually within 24 h)

---

## Before Going Live — Checklist

- [ ] Replace `support@pitchline.app` with your actual support email address (search all `.html` files)
- [ ] Update the **Effective Date** and **Last Updated** date in `privacy.html` and `terms.html`
- [ ] Add your app's actual Google Play and App Store URLs in `index.html`
- [ ] Review and customise the Privacy Policy to reflect your exact Firebase / AdMob configuration
- [ ] Verify the governing law section in `terms.html` matches your jurisdiction
- [ ] Update the copyright year in all footer sections if needed
- [ ] Test all pages on mobile and desktop before submitting to app stores

---

## App Store / Google Play Submission URLs

Once deployed, use these URLs in your store listings:

| Store Field | URL |
|---|---|
| Privacy Policy | `https://your-domain/privacy.html` |
| Terms of Service | `https://your-domain/terms.html` |
| Account Deletion | `https://your-domain/delete-account.html` |
| Support / Contact | `https://your-domain/support.html` |

---

## Tech Stack

- Pure HTML5 / CSS3 / vanilla JS
- No frameworks, no build step, no dependencies
- Google Fonts (Inter + JetBrains Mono) — loaded via CDN
- Fully static — works on any hosting provider

---

## Local Development

No build tools required. Just open any `.html` file in a browser:

```bash
# Using Python (built-in)
cd pitch-line-website
python3 -m http.server 8080
# → http://localhost:8080

# Using Node.js npx
npx serve .
# → http://localhost:3000
```

---

## License

All content is proprietary to Pitch Line. Not for redistribution.
