# Adv. Bhaktee Deshpande: website

Static website. Vercel builds it automatically with `node build.js` into `dist`.

## Put it live on Vercel
1. Create a free GitHub account and a new repository. Upload everything in this folder to it
   (on github.com: "Add file" > "Upload files").
2. On https://vercel.com/new choose "Import" for that repository and press Deploy.
   Vercel reads vercel.json, so no settings need changing.
3. Add the real domain in Vercel (Project > Settings > Domains). Then change "domain" in
   `content/site.json` to the final address (no trailing slash) and commit. This fixes the
   canonical links, sitemap and robots file.
4. Submit `https://YOUR-DOMAIN/sitemap.xml` in Google Search Console.

## Update content (no coding)
- Contact details and domain: `content/site.json`
- Add an article: upload the PDF to `static/files/articles/`, then add an entry to `content/articles.json`:
  `{"title":"Title","author":"Name","date":"2026-12-01","file":"/files/articles/name.pdf","summary":"One line"}`
- Add a judgment: same, in `content/judgments.json` with `"court"` instead of `"author"`, PDFs in `static/files/judgments/`.
- Pictures for the slideshow or new photos go in `static/img/`.
Every commit redeploys the site in about a minute.

## Contact form
Without setup, the form opens the visitor's email program. To receive messages directly,
create a free form endpoint (for example Formspree) and paste its URL into `formEndpoint` in `content/site.json`.

## Preview on your computer
Install Node.js, then run: `node build.js` and `npx serve dist`. 
