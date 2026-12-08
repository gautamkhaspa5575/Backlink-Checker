# Backlink Monitor: static preview

This folder is an HTML copy of the Backlink Monitor's screens, made so the app can be viewed on GitHub Pages.

**This preview is read-only.** The real Backlink Monitor is a Python application (Flask, a SQLite database, and browser-based link checks). It needs a server running all the time, which GitHub Pages can't provide, and hosting it online needs a paid service. This copy shows the app with **made-up sample clients**:

- **Works:** the dashboard, client pages and tabs, and client reports.
- **Turned off:** adding clients, saving changes, link checks and downloads. These show a message explaining why.

## Publish on GitHub Pages

1. Create a repository on GitHub and upload **the contents of this folder** (`index.html`, `static/`, `report/`, `.nojekyll`) to the root of the repository.
2. In the repository, go to **Settings → Pages**.
3. Under **Build and deployment**, choose **Deploy from a branch**, select **main** and **/ (root)**, and click **Save**.
4. After a minute the address appears at the top of that page, in the form `https://<username>.github.io/<repository>/`.

## Update the preview

The preview is rebuilt from the app's code. In the app's folder, run:

```
python build_github_pages.py
```

This writes a fresh `github-pages/` folder. Your real client data is never included: the build uses a temporary database with sample clients only.
