# Class 12 Study Hub

A simple, responsive, static website starter for a CBSE Class 12 study-material portal.

## Files
- `index.html` — complete website (HTML, CSS and JavaScript in one file).

## Preview on your phone/computer
Open `index.html` in a browser. For publishing, use GitHub Pages.

## Add your own PDFs
1. Upload a PDF to Google Drive.
2. Open Share settings for that PDF.
3. Under General access choose **Anyone with the link** and set role to **Viewer**.
4. Copy the link.
5. Open `index.html` in a text editor.
6. Find `const MATERIALS = [` near the bottom.
7. Add an entry like this (replace the sample values):

```js
{subject:"accountancy", title:"Chapter 1 Notes", type:"Notes", chapter:"Accounting for Partnership Firms", url:"PASTE_GOOGLE_DRIVE_LINK_HERE"},
```

Allowed subject IDs:
- `accountancy`
- `economics`
- `business`
- `english`
- `hindi`
- `fine-arts`

Allowed material types:
- `Notes`
- `Important Questions`
- `Sample Papers`
- `Previous Year Papers`

You can add as many entries as you need. Do not leave the example placeholder entries once you start adding your own materials.

## Publish free with GitHub Pages
1. Create/sign in to a GitHub account.
2. Create a new **public** repository named `class-12-study-hub`.
3. Upload `index.html` to the repository root (not inside another folder).
4. Open repository **Settings → Pages**.
5. Under Build and deployment, choose **Deploy from a branch**.
6. Select branch `main` and folder `/ (root)`, then Save.
7. Wait for GitHub Pages to publish. Your site address will look like:
   `https://YOUR-USERNAME.github.io/class-12-study-hub/`

## Admin and security notes
- Only people with write access to your GitHub repository can change the website files. Do not share your GitHub password or give others write access.
- A public GitHub Pages site and its source code are public. Visitors can view the code, but cannot edit your repository just by visiting the website.
- Do not put passwords, private data, API keys or secret links in `index.html`.
- Anyone with access to a public Google Drive PDF link may view and download it. Do not upload private or copyrighted material unless you have permission.
- This is a static website: it has no private admin dashboard or in-browser upload system. To add or change PDFs, update the `MATERIALS` list and publish the updated file. This keeps the hosting free and the public site read-only.
