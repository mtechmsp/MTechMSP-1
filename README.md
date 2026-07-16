# MTech MSP website

A single-page static site (plain HTML/CSS/JS, no build step) ready to host on GitHub Pages.

## File structure
```
index.html
assets/
  style.css
  logo.png
```

## Publish it on GitHub Pages

1. Create a new repository on GitHub.
   - For a URL like `yourname.github.io/mtechmsp` → any repo name works.
   - For a bare `mtechmsp.github.io` root domain → the repo must be named exactly `<your-github-username>.github.io`.
2. Upload these three files/folders to the repo (drag-and-drop on github.com, or `git push` from your machine), keeping the folder structure above.
3. In the repo, go to **Settings → Pages**.
4. Under **Build and deployment**, set **Source** to `Deploy from a branch`, branch `main`, folder `/ (root)`. Save.
5. GitHub gives you a live URL within a minute or two, usually `https://<username>.github.io/<repo-name>/`.
6. Optional: to use your own domain (e.g. `www.mtechmsp.com`), add a `CNAME` file with your domain name at the repo root, and point your domain's DNS at GitHub Pages per [GitHub's custom domain docs](https://docs.github.com/en/pages/configuring-a-custom-domain-for-your-github-pages-site).

## Things to double-check before you launch

- **Sales email**: the contact section uses `salse@mtechmsp.com` exactly as provided — confirm that's not meant to be `sales@mtechmsp.com` before publishing.
- **Contact form**: it currently opens the visitor's email client with a pre-filled message (works with zero backend, but requires the visitor to have an email client configured). If you'd rather have submissions land directly in your inbox or a spreadsheet, connect a form service like [Formspree](https://formspree.io) or [Web3Forms](https://web3forms.com) — both have a free tier and just need the form's `action` attribute updated in `index.html`.
- **Remote support link**: points to `https://mtechmsp.screenconnect.com` — confirm this is publicly reachable.
- **Logo file**: `assets/logo.png` was auto-cropped from your uploaded file to remove the white margin. Swap it out any time — just keep the filename or update the `src`/`href` references in `index.html`.

## Editing later
Everything is in two files: content and structure in `index.html`, all colors/fonts/spacing in `assets/style.css` (custom properties at the top of the file). No dependencies to install — open `index.html` directly in a browser to preview changes.
