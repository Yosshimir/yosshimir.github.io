# Personal portfolio — Yosshio Del Angel Zapata

A dependency-free, responsive English-language portfolio for GitHub Pages. It includes a research case study, professional profile, selected engineering projects, an experience timeline, and a public CV.

## Local preview

Open `index.html` in any web browser or run:

    python -m http.server 8000

Open http://localhost:8000 in your browser from the directory containing index.html.

## Publish with GitHub Pages

1. Sign in to GitHub and create a public repository named `yosshimir.github.io` (assuming the account username remains Yosshimir).
2. Upload the extracted files at the repository root: `index.html`, `Yosshio_Del_Angel_Zapata_Public_CV.pdf`, `.nojekyll`, and optionally this README. Do not upload the ZIP itself.
3. Commit to the `main` branch. In **Settings → Pages**, select **Deploy from a branch**, then **main** and **/(root)**, and save.
4. Wait for deployment and open the site from the Pages settings. The expected URL is https://yosshimir.github.io/.
5. Add the site URL to LinkedIn, GitHub, and the private CV used for job applications.

Official instructions: https://docs.github.com/en/pages/getting-started-with-github-pages/creating-a-github-pages-site

## Before going public

- Confirm the official English degree title and undergraduate graduation year (the CV currently states 2022; the website intentionally omits that year until confirmed).
- Review the research summary with the thesis advisor if necessary before publication. The site uses original text and newly constructed graphics showing reported aggregate values, not copied thesis graphics or raw experimental output. The thesis source code must remain in a separate private repository. This portfolio contains no thesis implementation, datasets, manuscript, original thesis figures, or raw outputs.
- Add an institutional thesis permalink when you receive or verify it. No unverified thesis link is present.
- Add project-specific links once the individual repositories have been reviewed and made public. For now the site links to the GitHub profile.
- The downloadable public CV is a redacted copy of the English CV; telephone and email were removed. The original private CV is unchanged. If you update the CV, export a new public PDF with the same filename.
- The website has no tracking, third-party scripts, external fonts, or build dependencies. The only outbound links are to professional social profiles. It works when hosted under a GitHub Pages subpath as well.
