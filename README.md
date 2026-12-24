# David Sanjay: Personal Portfolio (Static Website on the Cloud)

**Live website: https://davidsanjay8883-spec.github.io/portfolio-site/**

A responsive three-page personal portfolio built with HTML, CSS and a small amount of JavaScript. I made it for the VirtualWorks Cloud Computing internship task **Host a Static Website on the Cloud** and published it with GitHub Pages.

## Pages and features

- `index.html`: Home page and learning interests
- `projects.html`: Project work, with ideas clearly labelled as concepts
- `about.html`: Introduction, learning approach and current study areas
- `404.html`: Custom page-not-found page
- `styles.css` and `script.js`: Shared design, mobile menu and current year
- `assets/`: Favicon and the static hosting diagram
- No build tools or server-side code are needed

## Technologies

- HTML5 for page structure
- CSS3 for layout and responsive design
- JavaScript for the mobile menu and the current year
- Git and GitHub for version control and source hosting
- GitHub Pages for hosting, with HTTPS

## How I deployed it

1. I keep the files in a **public** GitHub repository, with `index.html` at the root.
2. In **Settings > Pages**, the source is **Deploy from a branch**, branch `main`, folder `/ (root)`.
3. GitHub Pages publishes the site at the HTTPS address above.

## How static hosting and a CDN deliver my files

![How a static website reaches a visitor](assets/how_static_hosting_works.png)

*Diagram from the VirtualWorks task kit.*

**Static hosting.** My site is made of ready-made files: HTML, CSS, JavaScript and images. There is no application server building a new page for each visitor, and no database. The host just stores the files and sends them exactly as they are. This makes the site simple, fast and cheap to run.

**CDN (Content Delivery Network).** A CDN is a network of servers in different places. It keeps copies of static files and sends them from a server close to the visitor. This reduces delay, helps when many people visit at the same time, and takes load off the main storage. HTTPS encrypts the connection between the browser and the host.

When a visitor opens the live address:

1. The browser asks the host for a page.
2. The host or its CDN sends back the files.
3. The browser reads the HTML, downloads the linked CSS, JavaScript and images, and shows the page.

## What happens when I push a change

1. I commit my change and push it to the `main` branch.
2. GitHub notices the new commit and starts the **pages build and deployment** job, which I can watch in the **Actions** tab.
3. When the job finishes, the new files are copied to the CDN.
4. Visitors get the new version. Cached copies expire after a short time, so a change can take a few minutes to show. If I still see the old page, I hard-refresh with Ctrl+F5.

## Checks before submitting

Tick each box only after testing the live site.

- [x] The repository is **Public**.
- [x] The live website opens over `https://`.
- [x] Home, Projects and About navigation works.
- [x] The site is readable on a phone, and the mobile menu works.
- [x] A wrong address (for example `/portfolio-site/hi`) shows my custom 404 page, and its home button works.
- [x] A small visible change was pushed and the deploy time is written below.

## Deployment log

| # | Change pushed | Commit time | Live on the site at | Minutes | Notes |
|---|---|---|---|---|---|
| 1 | Small text change in `index.html` (earlier version of the site) | 4:58 PM | 5:02 PM | 4 | Refreshed with Ctrl+F5 until it showed. |
| 2 | Switched to the new portfolio design | 3:38 PM | 3:39 PM | 1 | Faster than test 1, so deploy time varies. I refreshed with Ctrl+F5 until the new design showed. |
