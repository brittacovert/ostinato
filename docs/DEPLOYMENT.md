# Deployment

## GitHub Pages

1. Create a repository and add the public Ostinato files.
2. Confirm `notion-data.js` is absent from the repository and its history.
3. Push the default branch to GitHub.
4. Open **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select the default branch and `/ (root)`, then save.
7. Open the generated HTTPS URL and hard-refresh once.

GitHub Pages publishes updates after each push. The service worker uses a cache
version in `service-worker.js`; increment it whenever cached application files
change so installed copies update promptly.

## Other static hosts

Upload the same files to any HTTPS static host. No environment variables,
database, build command, or server routes are required.

## Before release

- Verify the manifest and icons at 192px and 512px.
- Test install, offline reload, and update behavior.
- Test at 390px and a desktop viewport.
- Confirm a fresh browser starts empty.
- Confirm an existing browser keeps its tasks after deployment.
