# brkmb.github.io — root site for Google OAuth branding

GitHub **project** sites live at `username.github.io/RepoName/` (404 on the root).

Google OAuth branding needs a working **home page on the domain root**:
`https://brkmb.github.io/`

## One-time setup

1. On GitHub create a **new public** repository named exactly: **`brkmb.github.io`**
   (must match your username; no README if GitHub offers — use empty repo)

2. Push this folder’s contents to that repo root:

```bash
cd site-root
git init
git add index.html privacy.html terms.html googled43c02064faa9f4f.html .nojekyll
git commit -m "BlinkOTP public site for OAuth branding"
git branch -M main
git remote add origin https://github.com/BRKMB/brkmb.github.io.git
git push -u origin main
```

3. GitHub → **brkmb.github.io** repo → **Settings** → **Pages**
   - Source: **Deploy from a branch**
   - Branch: `main` → **`/ (root)`** (not `/docs`)
   - Save

4. After 2 minutes, open:
   - https://brkmb.github.io/
   - https://brkmb.github.io/privacy.html
   - https://brkmb.github.io/googled43c02064faa9f4f.html

5. **Google Cloud → Branding** — update URLs (no `/BlinkOTP`):

| Field | URL |
|-------|-----|
| Home | `https://brkmb.github.io/` |
| Privacy | `https://brkmb.github.io/privacy.html` |
| Terms | `https://brkmb.github.io/terms.html` |

6. **Search Console** — add property `https://brkmb.github.io/` and verify (same HTML file).

7. **Verify branding** again in Google Auth Platform.

The `/BlinkOTP/` URLs can stay for the code repo; OAuth should use the root URLs above.
