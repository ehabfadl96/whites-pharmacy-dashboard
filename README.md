# Whites Pharmacy Dashboard — GitHub Pages

This package contains the V6.13.11 dashboard as `index.html` for GitHub Pages publishing.

## Publish
1. Create a new GitHub repository named `whites-pharmacy-dashboard`.
2. Upload `index.html` to the repository root and commit it to `main`.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select **main** and **/(root)**, then save.
6. After deployment completes, open `https://YOUR-USERNAME.github.io/whites-pharmacy-dashboard/`.

## Important privacy and data notes
- GitHub Pages sites are publicly accessible unless the organization uses GitHub Enterprise Cloud private publishing.
- Do not upload GH001 reports, Premium/Brand Target workbooks, staff sales files, backups, or other internal business data to this repository.
- The dashboard keeps its browser-side data separately for each user and browser. Hosting the file does not synchronize coworkers' data.
- Moving from a local HTML file to the hosted HTTPS address creates a different browser storage origin. Export a dashboard backup before switching and test restoration on the hosted version before relying on it.
- For an update, replace this `index.html` with the new tested dashboard build and commit the change. Keep the same GitHub Pages URL.
