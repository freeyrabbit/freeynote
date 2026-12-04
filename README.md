# FreeyNote website

This folder contains a static website for FreeyNote, built with plain HTML, CSS and a small amount of JavaScript. It is suitable for GitHub Pages.

## Files

- `index.html` — page content and structure
- `style.css` — layout, typography, colours and responsive styling
- `script.js` — mobile navigation and automatic copyright year
- `assets/icon.png` — supplied FreeyNote icon
- `assets/screenshots/` — supplied application screenshots

## Before publishing: make these edits

1. Open `index.html` in a text editor.
2. Search for every occurrence of `YOUR-GITHUB-USERNAME`.
3. Replace it with your actual GitHub username (or organisation name).
4. Change the GitHub repository path too if your repository is not named `freeynote`.
5. The download link currently points to the repository's GitHub Releases page. Create a release and attach the `.deb` file there when it is ready.
6. Check the compatibility section against the release you intend to publish. It deliberately distinguishes the Ubuntu version actually tested from distributions expected to work based on dependency versions.
7. If you have chosen a licence, add its exact name and link to the website and include the corresponding `LICENSE` file in the source repository.

## Preview locally on Debian

### Option A: open the file directly

1. Extract the ZIP archive.
2. Open the `freeynote-site` folder.
3. Double-click `index.html`, or run:

   ```bash
   xdg-open index.html
   ```

This is enough to preview this static website.

### Option B: run a local web server

From inside the `freeynote-site` folder:

```bash
python3 -m http.server 8000
```

Then open this address in your browser:

```text
http://localhost:8000
```

Stop the server with `Ctrl+C`.

## Publish using GitHub Pages

### 1. Create the repository

1. Sign in at https://github.com.
2. Click the `+` button at the top-right, then choose **New repository**.
3. Set the repository name to `freeynote`.
4. Choose **Public**.
5. You may initialise it with a README, but do not create another `index.html`.
6. Click **Create repository**.

### 2. Put the website files in the repository

The repository's root should look like this:

```text
freeynote/
├── index.html
├── style.css
├── script.js
├── README.md
└── assets/
    ├── icon.png
    └── screenshots/
        ├── new-presentation.png
        ├── editor-quantum.png
        └── physics-diagrams.png
```

You can upload through the GitHub website:

1. Open your new repository.
2. Click **Add file** → **Upload files**.
3. On your computer, open the extracted `freeynote-site` folder.
4. Select `index.html`, `style.css`, `script.js`, and `README.md`.
5. Upload the `assets` folder as well. If GitHub's upload page does not preserve the folder selection, open `assets`, upload its contents, and create the `screenshots` folder by uploading those files from that folder.
6. Wait for all files to finish uploading.
7. At the bottom, enter a commit message such as `Add FreeyNote website`.
8. Click **Commit changes**.

Important: upload the *contents* of `freeynote-site`, not the enclosing `freeynote-site` folder. `index.html` must be in the repository root for the settings below.

### 3. Enable GitHub Pages

1. In the repository, click **Settings**.
2. In the left sidebar, click **Pages** (under **Code and automation**).
3. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
4. Set the branch to `main`.
5. Set the folder to `/(root)`.
6. Click **Save**.
7. Wait a minute or two. GitHub will show the published website address on the Pages settings screen.

For a repository named `freeynote`, the usual address is:

```text
https://YOUR-GITHUB-USERNAME.github.io/freeynote/
```

Replace the placeholder with your actual username. The exact published URL is also shown by GitHub in **Settings → Pages**.

### 4. Check the live website

1. Open the published URL shown by GitHub.
2. Check the page on both a desktop browser and a narrow/mobile window.
3. Click every navigation link and button.
4. Check that the screenshots and icon load. If an image is missing, verify the filename and letter case: GitHub Pages paths are case-sensitive.
5. Check the GitHub links. If they still contain `YOUR-GITHUB-USERNAME`, edit `index.html`, replace the placeholder, and commit the change.

## Updating the website later

1. Edit the relevant HTML, CSS or image file on your computer.
2. Upload the changed file(s) to the same location in the GitHub repository.
3. Commit the changes.
4. GitHub Pages automatically republishes the website. Refresh the page after deployment completes; a hard refresh may be needed to clear browser cache.

## Important notes

- This is a static site. It does not need a server, database, paid hosting or a JavaScript framework.
- The Google Fonts import requires an internet connection. If you prefer no external font request, remove the `@import` line at the top of `style.css`; the page will use system sans-serif fonts.
- The `.deb` is not bundled into this website ZIP. Attach it to a GitHub Release and link to that release.
- Do not describe all listed distributions as tested. The provided product information says Ubuntu 24.04 LTS is the only distribution actually tested; the others are compatibility expectations based on GTK/libadwaita requirements.
- The current GitHub URLs are placeholders. Replace them before making the site public.
