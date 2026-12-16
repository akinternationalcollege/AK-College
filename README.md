# Priority Siren Alert — APK Download Website

Static GitHub Pages website for downloading `PrioritySirenAlert.apk` on Android phones.

## Publish to GitHub Pages

1. Create a new repository on GitHub (for example: `priority-siren-download`).
2. Push all files inside this `download-site` folder (`index.html`, `PrioritySirenAlert.apk`, `.nojekyll`, `README.md`) to the `main` branch:
   ```powershell
   git init
   git branch -M main
   git add .
   git commit -m "Publish Priority Siren Alert download site"
   git remote add origin https://github.com/<your-username>/priority-siren-download.git
   git push -u origin main
   ```
3. In the GitHub repository, open **Settings → Pages**:
   - **Source:** `Deploy from a branch`
   - **Branch:** `main` / `/ (root)`
   - Click **Save**.
4. Your live download website will open at:
   `https://<your-username>.github.io/priority-siren-download/`
