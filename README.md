# CalExpense site

Static marketing and legal site for the CalExpense iOS app. Plain HTML and CSS, no build step, no JavaScript, no external resources.

Live URL (project page): https://tedouni.github.io/CalExpense-site/

## Layout

- `index.html`, `privacy.html`, `terms.html`, `support.html` - English
- `es/`, `fr/` - Spanish and French versions of the same four pages
- `style.css`, `favicon.svg`, `og-image.png` - shared assets
- `404.html` - uses absolute URLs because GitHub Pages serves it from any path
- `.nojekyll` - disables Jekyll processing

All internal links are relative, so the site works under the `/CalExpense-site/` project path.

## Publish on GitHub Pages

1. Create a public GitHub repo named `CalExpense-site` under the `tedouni` account.
2. `git remote add origin git@github.com:tedouni/CalExpense-site.git`
3. `git push -u origin main`
4. In the repo, open Settings > Pages. Under Build and deployment choose Source: Deploy from a branch, Branch: `main`, folder `/ (root)`. Save.
5. Wait about a minute, then open https://tedouni.github.io/CalExpense-site/.
6. Use these URLs in App Store Connect: Privacy Policy `.../privacy.html`, Support `.../support.html`, Marketing `.../`.

## After the app is approved

- Replace the `href="#"` App Store badge link in the three `index.html` files with the real App Store URL.
- Contact email is tayseerdevelops@gmail.com, the same as SupportContact.email in the app. Change the site (9 pages) and the app together.

## Local preview

    python3 -m http.server --bind 127.0.0.1 8000

Then open http://127.0.0.1:8000/ (links are relative, so the root path works locally too).
