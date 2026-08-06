# Cross-Word King — Privacy Policy Site

Static site for GitHub Pages: a home page and the Privacy Policy page required for Google Play.

## Files
```
index.html            Home page (links to Privacy Policy + contact)
privacy-policy.html   Full privacy policy (this is the URL for Play Console)
assets/logo.png       Game logo, used in the page header
assets/favicon-32.png Browser tab icon
assets/favicon-256.png Larger favicon (for bookmarks/PWA-style use)
assets/style.css      Shared styling
```

## How to publish on GitHub Pages

1. Create a new GitHub repository (e.g. `crossword-king-legal`) — it can be public and doesn't need to match your app's real repo.
2. Upload all files in this folder to the repository, keeping the `assets/` folder structure intact.
3. In the repo, go to **Settings > Pages**.
4. Under **Source**, choose **Deploy from a branch**, pick the `main` branch and `/ (root)` folder, then **Save**.
5. GitHub will give you a URL like:
   ```
   https://<your-github-username>.github.io/crossword-king-legal/
   ```
   It can take a minute or two to go live the first time.
6. Your **Privacy Policy URL** for Google Play Console will be:
   ```
   https://<your-github-username>.github.io/crossword-king-legal/privacy-policy.html
   ```

## Where to paste it in Play Console

- **Play Console > Policy > App content > Privacy policy** — paste the `privacy-policy.html` URL above.
- **Play Console > Policy > App content > Data safety** — fill out the form so it matches what the policy states (installation ID, nickname, app activity/stats, crash logs, and Advertising ID via AdMob).

## Updating later

Edit `privacy-policy.html` directly (or re-upload a changed version) and update the "Last updated" date near the top — Google expects the policy to stay current with what your app actually collects.
