# CalExpense site

Static marketing and legal site for the CalExpense iOS app. Plain HTML and CSS, no build step, no JavaScript, no external resources.

Live URL: https://calexpense.com/ (custom domain; the old project URL https://tedouni.github.io/CalExpense-site/ redirects to it once the domain is active)

## Layout

- `index.html`, `privacy.html`, `terms.html`, `support.html` - English
- `es/`, `fr/` - Spanish and French versions of the same four pages
- `style.css`, `favicon.svg`, `og-image.png` - shared assets
- `404.html` - uses absolute URLs because GitHub Pages serves it from any path
- `.nojekyll` - disables Jekyll processing
- `CNAME` - tells GitHub Pages the custom domain (`calexpense.com`)

All internal links are relative. The canonical, hreflang, og:url and og:image tags, and the `404.html` assets and links, use absolute `https://calexpense.com/` URLs.

## Publish on GitHub Pages

1. Create a public GitHub repo named `CalExpense-site` under the `tedouni` account.
2. `git remote add origin git@github.com:tedouni/CalExpense-site.git`
3. `git push -u origin main`
4. In the repo, open Settings > Pages. Under Build and deployment choose Source: Deploy from a branch, Branch: `main`, folder `/ (root)`. Save.
5. Wait about a minute, then open https://calexpense.com/ (or the github.io URL until the domain is active).
6. Use these URLs in App Store Connect: Privacy Policy `https://calexpense.com/privacy.html`, Support `https://calexpense.com/support.html`, Marketing `https://calexpense.com/`.

## Custom domain (calexpense.com)

1. The `CNAME` file at the repo root contains `calexpense.com`. Keep it; GitHub Pages removes the domain setting if it is missing.
2. At the DNS provider, add records for the apex domain:
   - `A` records: `185.199.108.153`, `185.199.109.153`, `185.199.110.153`, `185.199.111.153`
   - `AAAA` records: `2606:50c0:8000::153`, `2606:50c0:8001::153`, `2606:50c0:8002::153`, `2606:50c0:8003::153`
   - optional: `CNAME` for `www` pointing to `tedouni.github.io`
   (Check GitHub's current values at docs.github.com, "Managing a custom domain for your GitHub Pages site".)
3. In the repo, open Settings > Pages. Under Custom domain enter `calexpense.com` and Save. Wait for the DNS check to pass.
4. Once the certificate is issued, tick **Enforce HTTPS** (it stays unavailable until the DNS check and certificate finish, which can take up to about an hour).
5. Verify https://calexpense.com/, https://calexpense.com/privacy.html, /terms.html and /support.html load, and that the old github.io URL redirects.

## After the app is approved

- Replace the `href="#"` App Store badge link in the three `index.html` files with the real App Store URL.
- Contact email is tayseerdevelops@gmail.com, the same as SupportContact.email in the app. Change the site (9 pages) and the app together.

## Local preview

    python3 -m http.server --bind 127.0.0.1 8000

Then open http://127.0.0.1:8000/ (links are relative, so the root path works locally too).
