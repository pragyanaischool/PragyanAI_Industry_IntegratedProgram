# PragyanAI Industry Integrated AI Engineering Program Website

A responsive, static website built with HTML, CSS and vanilla JavaScript. It embeds the supplied YouTube video, displays the brochure PDF, links to the existing interactive HTML program, and connects to the public GitHub repository.

## 1. Files to keep together

Place these files in the repository root (same folder as `index.html`):

- `index.html`
- `styles.css`
- `script.js`
- `PragyanAI_Industry_Integrated_AI_Engineering_Program_Brochure.pdf`
- `PragyanAI Industry Integrated AI Engineering Program_ THE FUTURE OF ENGINEERING EDUCATION.pdf`
- `Degree_Dynamic_Industry_Skilling_—_The_Future_of_Enginee.html`
- `College_Program.png`

The PDF, image and interactive HTML filenames above match the files currently listed in the public repository. If you rename any of them, update the corresponding links in `index.html`.

## 2. Run locally

No build tools or package installation are required.

- Open `index.html` in a browser for a quick preview.
- For a local web server, run `python3 -m http.server 8000` from this folder.
- Visit `http://localhost:8000`.

## 3. Deploy to Netlify from GitHub

1. Push the website files and the existing program assets to the repository root:
   `https://github.com/pragyanaischool/PragyanAI_Industry_IntegratedProgram`
2. Sign in at https://app.netlify.com/ and choose **Add new project → Import an existing project**.
3. Connect GitHub and select `PragyanAI_Industry_IntegratedProgram`.
4. Select the `main` branch.
5. For this plain HTML website, leave the build command blank.
6. Set the publish directory to `.` (repository root).
7. Deploy the site.

Every push to the selected branch will trigger a new deployment.

## 4. Deploy using GitHub Pages

1. Open the repository on GitHub.
2. Select **Settings → Pages**.
3. Under Build and deployment, choose **Deploy from a branch**.
4. Select `main` and `/ (root)`, then save.
5. Wait for GitHub Pages to publish the site.

## Notes

- The YouTube video is streamed from YouTube; it is not copied into the website.
- The PDF is served from the repository and can be previewed or downloaded.
- The interactive HTML is opened as a separate page so its original scripts and layout remain intact.
- This is a static frontend. The enquiry CTA currently points to the PragyanAI website; it does not store form submissions or collect personal information.
- Check that the repository's PDF and HTML assets are committed to the same branch and root folder before deploying.
