# LINK HUB

*A personal digital directory with a pink cyberpunk / Matrix-inspired interface.*

LINK HUB is a static website hosted with GitHub Pages. It displays two independently managed lists:

- **My Websites** — personal websites and projects.
- **Quick Links** — frequently used websites and resources.

The interface features animated pink digital rain, responsive two-column layout on desktop, stacked modules on mobile, and searchable link lists.

## How it works

The page loads its content from two public JSON files:

- `data/websites.json`
- `data/quicklinks.json`

No database, server-side application, or third-party storage service is required.

## Add, edit, or remove links

1. Open the appropriate JSON file in the GitHub repository.
2. Click the pencil icon to edit.
3. Add, change, or remove an object in the array.
4. Commit the changes.
5. Wait for GitHub Pages to publish the update, then refresh the website.

Example entry:

```json
{
  "name": "My Website",
  "url": "https://example.com/",
  "description": "A short description"
}
```

For Quick Links, `description` is optional. Keep valid JSON syntax: use double quotes, separate entries with commas, and do not leave a comma after the last entry.

## Repository structure

```text
pinkhub/
├── index.html
├── README.md
└── data/
    ├── websites.json
    └── quicklinks.json
```

## Deployment with GitHub Pages

1. Create a public repository named `pinkhub` under your GitHub account.
2. Upload all files and folders from this project, keeping the structure shown above.
3. Open **Settings → Pages**.
4. Under **Build and deployment**, select **Deploy from a branch**.
5. Select the `main` branch and `/ (root)` folder, then save.
6. GitHub Pages will publish the site at `https://YOUR-USERNAME.github.io/pinkhub/`.

## Customization

Panel height and scrollbar appearance can be adjusted directly in the <style> section of index.html.

## Favicon

- Transparent background.
- PNG format (favicon.png).
- Configured directly in the HTML <head> section.
- Displayed in browser tabs and bookmarks.

## Important notes

- This is a fully public directory. Anyone can view the page and read both JSON files.
- Do not add passwords, private URLs, access tokens, personal information, or confidential links.
- Only use `http://` or `https://` URLs.
- Links are opened in a new browser tab.
- Panels remain stable as new links are added.
- The site reads files from the same repository; keep the `data/` folder and filenames unchanged unless you also update `index.html`.
- GitHub Pages publishing and browser caching can cause a short delay before edits appear.

## Technologies

HTML5 · CSS3 · JavaScript · JSON · GitHub Pages

---

**PINK HUB**  
*Your space · Your links · Your world*
