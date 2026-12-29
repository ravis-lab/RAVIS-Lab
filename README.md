# RAVIS Lab – Academic Website

This static GitHub Pages export contains the latest academic website, including the updated Team page, research profiles, portraits, projects, publications, news, and contact form.

## Publish or update the existing GitHub Pages site

1. Extract this ZIP file.
2. Open the existing GitHub repository (RAVIS-Lab).
3. Upload the extracted files into the repository root, replacing the matching website files. Keep index.html and .nojekyll at that level. Preserve unrelated repository files and any existing CNAME file.
4. Commit the changes.
5. In Settings > Pages, use your existing deployment configuration. For branch-based deployment, select the main branch and / (root) if that is where these files are placed.
6. Open the published GitHub Pages URL after deployment.

## Contact form

The form posts to FormSubmit and is configured for ravis.ai.lab@gmail.com. Submit a test message from the published GitHub Pages site; if an activation email arrives, confirm it. Verify delivery to the inbox. The contact form uses a third-party provider and is not a local server.

## Publications

The Publications page attempts to load current entries from OpenAlex, with a bundled JSON snapshot as a fallback. Serve the site over HTTP(S), including when testing locally.

## Local test

From the extracted folder run: python -m http.server 8000
Then open http://localhost:8000/ in your browser.

This package needs no build process. All website paths are relative so it can be hosted in a GitHub Pages repository subdirectory.
