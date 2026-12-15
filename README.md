# Sajid Manzoor — Portfolio Website

A responsive, single-page engineering portfolio built with HTML, CSS and vanilla JavaScript.

## Sections

- Professional experience timeline
- Interactive browser-only project walkthroughs
- Real screenshots from the locally running Production Support Intelligence demo
- LinkedIn and GitHub contact links

- Animated scroll reveals and subtle motion effects
- Dedicated case-study pages for each featured project
- Architecture flow diagrams and clearly labelled synthetic demo panels

- Introduction and engineering focus
- About and independent portfolio-project context
- Three featured GitHub projects
- Technology toolkit
- Contact links

## Run locally

Open `index.html` in a browser, or start a simple local server:

```bash
python -m http.server 8000
```

Then visit http://localhost:8000.

## Deploy with GitHub Pages

1. Open the repository's **Settings → Pages**.
2. Under **Build and deployment**, choose **Deploy from a branch**.
3. Select the `main` branch and `/(root)` folder, then save.
4. Wait for the Pages deployment workflow to finish. The site URL will be shown in Settings → Pages.

## Resume download verification

Serve the site over HTTP using the local server above. Open `resume.html`, select Download Resume (PDF), and verify that the downloaded file matches the repository's `resume.pdf`. After replacing the PDF, repeat the check against the deployed Pages URL. Do not use browser print output as a substitute for the uploaded resume.

## Customization

- Update the profile copy and links in `index.html`.
- Adjust colors, typography and layout in `styles.css`.
- Mobile navigation and footer year are handled in `script.js`.

All featured repositories are independent portfolio demonstrations. Their README files document implementation scope and limitations.

## Deployment smoke check

After deployment, open the home page and each featured case study from the published site, check navigation on a narrow viewport, and verify the PDF download over HTTP. Check browser developer tools for missing assets or failed requests.

**How to verify:** After publishing, use the résumé page’s download button and check the final URL and file type in the browser. Compare the downloaded bytes against the intended `resume.pdf` to catch stale or mismatched files even when the link returns HTTP 200.
