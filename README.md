# Cee-max Receipts React-Only Version

This is a simple Netlify-ready React version of the Cee-max receipt system.

It includes receipt creation, automatic numbering, search, edit, delete, reports, print, CSV export, Excel export, dark mode, and local login.

## Important

This version stores data in the browser using `localStorage`. It is easy to deploy because it does not need Railway, MySQL, or a backend server.

Use this version when you want a quick working Netlify app.

Use the full `cee-max-receipts` version when you need real multi-user database storage and stronger server security.

## Netlify Settings

If deploying from GitHub:

```text
Build command: npm run build
Publish directory: dist
```

If using Netlify drag-and-drop, first run:

```bash
npm install
npm run build
```

Then upload the generated `dist` folder.

## Login

```text
Admin email: admin@cee-max.local
Admin password: Admin12345!
Sales email: sales@cee-max.local
Sales password: Sales12345!
```
