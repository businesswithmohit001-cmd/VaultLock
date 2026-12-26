# VaultLock PWA — GitHub Pages package

## Files
- `index.html`: your VaultLock app, retained from the uploaded HTML.
- `manifest.webmanifest`: installable-app metadata.
- `sw.js`: offline app-shell caching.
- `icons/vaultlock.svg`: app icon.
- `.github/workflows/deploy.yml`: deploys the site to GitHub Pages on pushes to `main`.

## Publish using GitHub
1. Open your existing `VaultLock` repository.
2. Upload the **contents** of this ZIP into the repository root (not the ZIP file itself). Keep the `.github/workflows/deploy.yml` path intact.
3. Commit the files to the `main` branch.
4. Open the repository's **Actions** tab and allow the workflow to finish.
5. Open **Settings → Pages**. Set the source to **GitHub Actions** if it is not already selected.
6. When the workflow succeeds, open the Pages URL shown in the workflow run.
7. On Android, open that URL in Chrome → menu (⋮) → **Install app** or **Add to Home screen**.

## Important security note
This package makes the app shell installable and available offline after its first successful load. It does not independently audit or certify the vault's cryptography. Do not use the demo credentials for real private information. Keep encrypted backups somewhere safe, and test restore before relying on them.
