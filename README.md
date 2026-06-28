# Call Sheet — Game Plan Builder

A single-file football call sheet and playbook builder that can run directly in a browser or be hosted on GitHub Pages.

## What is included

- `index.html` — the full app, ready for GitHub Pages.
- `.nojekyll` — tells GitHub Pages to serve this as a plain static site.
- `sample-data/global_unique_plays.csv` — the CSV play database used for testing/importing.

## How to upload to GitHub

1. Create a new repository on GitHub.
2. Upload these files to the root of the repository:
   - `index.html`
   - `.nojekyll`
   - `.gitignore`
   - `README.md`
   - `sample-data/global_unique_plays.csv` if you want to keep the sample CSV with the project.
3. Commit the files.
4. Go to **Settings → Pages**.
5. Under **Build and deployment**, choose **Deploy from a branch**.
6. Select your `main` branch and `/ root`, then click **Save**.
7. GitHub will give you a Pages link when the site is published.

## Important storage note

This app uses browser storage. That means:

- The app itself can be hosted on GitHub.
- Each user/device has its own saved playbook, uploaded CSV database, corrections, scout data, and in-game data.
- To move the exact same setup to another device, use the app’s **Download playbook** button, then upload that backup on the other device.

## Updating the app later

To update the hosted version, replace `index.html` in the GitHub repository with the newest fixed app file and commit the change.

## Privacy note

Do not publish private team notes, opponent notes, or sensitive data in the repository if the repository or GitHub Pages site is public.
