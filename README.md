# Omkar Chavan | Interactive 3D Portfolio

A personal portfolio presented as a 3D gaming room. Look around the room, use the monitor to open the portfolio, and explore the bookshelf to see my projects.

**[Live portfolio on Netlify](https://spontaneous-cassata-eb84cb.netlify.app/)** · **[GitHub profile](https://github.com/omkarchavan-2006)**

## What's inside

- **Interactive 3D room:** Drag to look around, scroll or pinch to zoom, and use the on-screen controls to explore. On touch devices, tap instead of clicking.
- **Portfolio and résumé:** Open the monitor or use **Open portfolio** to view my background, skills, projects, and contact information. Use the **Resume** button to download the PDF.
- **Music and lighting:** Use **Play music** and the volume control to start the soundtrack. Use the **Beat RGB** checkbox to toggle the music-reactive lighting. The lights follow measured percussion hits from the included soundtrack, using the audio playhead to stay aligned. Keep the included `assets/background.mp3` for the same timing.
- **Project bookshelf:** Explore HOMIE, a social web app for gaming friends; Pandhare Workshop, a business website; and Sikkim Monastery Discovery, a cultural heritage project.

**Built with:** HTML, CSS, JavaScript, and Three.js. This is a static site: no backend, database, npm install, or build command is required. Keep an internet connection while testing because the site loads Three.js from a CDN.

## 1. Extract the portfolio ZIP on Windows

1. Download the **full** `Omkar_Beat_RGB_Portfolio_Enhanced.zip` archive.
2. In File Explorer, right-click the ZIP and choose **Extract All…**. Open the extracted folder, then open any inner folder until you see `index.html`.
3. Copy this `README.md` into that same folder. Keep the other files and subfolders together.
4. The GitHub button is built into this version. No separate patch is required.
5. If you have a more recent résumé, replace `assets/resume.pdf` with your updated PDF, keeping that exact filename. Check the PDF and other assets for anything you don't want to make public before uploading.

The full ZIP already has `index.html` at its top level. After adding this README, the folder you publish should look like this:

```text
portfolio folder/
├── README.md
├── index.html          # Site entry point
├── monitor.html        # Monitor's portfolio view
├── style.css
├── app.js
└── assets/
    ├── background.mp3  # Room soundtrack
    ├── homie.png
    ├── pandhare.jpg
    ├── portfolio.jpg
    ├── portfolio.png
    └── resume.pdf
```

## 2. Preview the site before uploading

If you have Python installed, open the folder containing `index.html` in File Explorer. Click the address bar, type `powershell`, and press Enter. Run:

```powershell
py -m http.server 8000
```

Open [http://localhost:8000/](http://localhost:8000/) in your browser. Keep PowerShell open while testing and press **Ctrl+C** to stop the server. If `py` is not recognized, use VS Code's **Live Server** extension if you already have it, or skip to publishing and test the hosted site. Opening the HTML directly from File Explorer is not the same as testing it on a web server.

Check that the 3D room appears, the monitor opens, the bookshelf works, and the résumé downloads. Press **Play music** to test sound and the Beat RGB toggle.

## 3. Upload the website to GitHub

Use your existing [`omkar` repository](https://github.com/omkarchavan-2006/omkar). If starting from scratch instead, sign in to GitHub, choose **New repository**, name it `omkar`, and select **Public** only if you want the source to be public. With GitHub Free, a Pages site needs a public repository. On an empty repository, use the **uploading an existing file** link in the setup page to get started.

1. On the repository's **Code** tab, switch to **main** and stay at the top level of the repository. Don't open the existing `Omkar_Beat_RGB_Portfolio` folder on GitHub.
2. Click **Add file → Upload files**. In File Explorer, open the folder containing `index.html`. Select its **contents**, including `README.md` and the `assets` folder, and drag them into the GitHub upload box. Do not upload the ZIP or drag the outer folder itself.
3. Check the upload list for `index.html`, `monitor.html`, `app.js`, `style.css`, and entries under `assets/`. Enter a commit message such as `Add 3D portfolio for GitHub Pages`, then click **Commit changes**. If GitHub requires a pull request instead of allowing a direct commit, merge it into `main` before continuing.
4. On the **Code** tab, confirm that `index.html` is visible at the same level as `README.md`. If your older copy is still in a nested folder, it can stay there; the root copy is the one you will update and publish.

GitHub's browser upload accepts up to **25 MiB per file**. If a file is too large, compress it where practical or check [GitHub's file upload guide](https://docs.github.com/en/repositories/working-with-files/managing-files/adding-a-file-to-a-repository).

## 4. Publish with GitHub Pages

1. Open your repository's [**Settings → Pages**](https://github.com/omkarchavan-2006/omkar/settings/pages).
2. Under **Build and deployment**, set **Source** to **Deploy from a branch**.
3. Select **main**, choose **/ (root)**, and click **Save**.
4. Check the **Actions** tab for the Pages build and deployment. When it succeeds, return to **Settings → Pages** and click **Visit site**. The default address for the `omkar` repository is [https://omkarchavan-2006.github.io/omkar/](https://omkarchavan-2006.github.io/omkar/), unless you configure a custom domain.

This publishes a separate GitHub Pages copy. It does not replace the existing Netlify site. The README describes the project on GitHub; `index.html` is what launches the 3D site.

## 5. Test the live site

Open the URL from **Visit site**, not the repository's **Code** page. Check it in a private browser window and on a phone if possible.

- [ ] The 3D room opens and responds to mouse or touch.
- [ ] The monitor opens the portfolio and the bookshelf opens the project panels.
- [ ] The **Resume** button downloads the right PDF.
- [ ] **Play music**, volume, and **Beat RGB** work.
- [ ] The Contact links open correctly. Check that the GitHub button opens the correct profile.

## 6. Update the site later

Edit your local copy, preview it, and upload only the changed files to the **same paths** on `main`. For example, replace the résumé at `assets/resume.pdf`, not in the root. After the new Pages deployment succeeds, refresh the live site and verify the change. Your GitHub Pages address stays the same.

## Troubleshooting

| What you see | What to check |
| --- | --- |
| GitHub Pages shows a 404 | Check that Pages is enabled, the deployment succeeded, and `index.html` is directly in the selected publishing folder. Use the URL shown under **Settings → Pages**. |
| The published page shows the README instead of the room | GitHub Pages may be picking up the README because it can't find `index.html` at the publishing root. Move the site contents up one level or upload them at the root. |
| The room is blank or assets are missing | Check that you uploaded every site file, that filenames match exactly (including upper- and lowercase), and that Three.js can load. In the browser, **F12 → Console** can show missing-file errors. |
| A link works on Netlify but not on GitHub Pages | Keep local paths relative, like `assets/resume.pdf`. A path beginning with `/` goes to the domain root and can skip the `/omkar/` part of the site address. |
| Music doesn't start | Click **Play music** first. If it still won't play, check the file was uploaded under `assets/` and the volume isn't muted. |
| Your update doesn't show | Confirm you committed to the active branch and folder, wait for the deployment to succeed, then press **Ctrl+F5**. |

**Official GitHub guides:** [Create a GitHub Pages site](https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site) · [Configure the publishing source](https://docs.github.com/en/pages/getting-started-with-github-pages/configuring-a-publishing-source-for-your-github-pages-site)
