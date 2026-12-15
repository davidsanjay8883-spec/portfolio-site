# David's Portfolio: A Static Website on the Cloud

**Live website: https://davidsanjay8883-spec.github.io/portfolio-site/**

This is my Task 2 for the VirtualWorks Cloud Computing internship. It is a small 3-page website (Home, Projects, About) with a custom 404 page. I built it with HTML and CSS and published it with GitHub Pages, so it is served over HTTPS from the cloud for free.

## What is in this repository

| File | What it is |
|---|---|
| `index.html`, `projects.html`, `about.html` | The three pages of the website |
| `404.html` | The custom page shown for a wrong address |
| `styles.css` | One stylesheet used by all pages |
| `avatar.svg` | The picture on the About page |
| `deploy-log.md` | My notes on how long each change took to go live |
| `how_static_hosting_works.png` | Diagram from the VirtualWorks kit that I used to understand the flow |

## How I deployed it

1. I created a public GitHub repository named `portfolio-site` and uploaded the files, with `index.html` at the top level.
2. In **Settings > Pages**, I chose **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. After a minute or two GitHub showed the live address. GitHub Pages gives HTTPS automatically.

## How static hosting and a CDN deliver my files

**Static hosting.** My site is static: it is only HTML, CSS and image files. There is no server code and no database, so the server does not build a page for each visitor. It just sends the files exactly as they are stored. This makes it simple, fast, cheap and hard to break. GitHub Pages stores my files and serves them for me.

**CDN (Content Delivery Network).** A CDN keeps copies of the files on many servers in different cities, called edge servers. When someone opens my site, the files come from the edge server nearest to them, over HTTPS (the padlock in the browser), and not from one faraway machine. This makes pages load faster, handles many visitors at the same time, and reduces the load on the main storage.

![How a static website reaches a visitor](how_static_hosting_works.png)

*Diagram from the VirtualWorks task kit.*

## What happens when I push a change

1. I commit my change and run `git push` to the `main` branch (or upload the file on GitHub).
2. GitHub notices the new commit and starts the **pages build and deployment** job. I can watch it in the **Actions** tab.
3. When the job finishes, the new files are copied to the CDN.
4. Visitors get the new version from the nearest edge server. The CDN and the browser keep cached copies for a short time, so a change can take a few minutes to show. If I still see the old page, I hard-refresh with Ctrl+F5.

## My checks before submitting

| Check | Result |
|---|---|
| The live link opens over `https://` with a secure connection | Yes. GitHub Pages turns on HTTPS for `github.io` sites, and the browser shows the connection as secure. |
| A wrong address (for example `/portfolio-site/abc`) shows my 404 page | Yes. My custom "Page not found" page opens with its styling. |
| The site is readable on a phone without zooming | Yes. The text is readable and the menu works on a phone. |
| A new commit updates the live site. Time taken: | Yes. About 4 minutes: I pushed at 4:58 PM and the change was live at 5:02 PM. |

The details of each test change are in [deploy-log.md](deploy-log.md).
