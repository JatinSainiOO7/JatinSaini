# Jatin Saini — developer portfolio (built site)

This repository holds only the **built, prerendered** portfolio site that GitHub Pages serves at
https://jatinsainioo7.github.io/JatinSaini/.

The source code (Angular 22 + an ASP.NET Core 10 mail server) is in a separate private repository. Every file
here is generated, so don't edit it by hand. To update the site, rebuild it from the source and replace these files:

```bash
ng build --base-href /JatinSaini/              # dist/portfolio/browser
cp dist/portfolio/browser/index.csr.html dist/portfolio/browser/404.html   # unknown paths show the site's own "Page not found"
touch dist/portfolio/browser/.nojekyll          # serve the files as they are
```

GitHub Pages serves static files only. On this host, the contact form opens the visitor's email app (or copies the
message), and the owner inbox, which needs the mail server, is not available.
