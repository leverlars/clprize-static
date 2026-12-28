# Claes Lindhardt Prize

A dependency-free static website for Cloudflare Pages. It can be published with a free `*.pages.dev` address, such as `claes-lindhardt-prize.pages.dev` (the final name depends on availability).

## Publish for free

1. Create a free Cloudflare account and a new GitHub repository.
2. Upload this directory to that repository.
3. In Cloudflare Pages, choose **Create a project** and connect the repository.
4. Select **No framework**, use `.` as the build output directory, and deploy.
5. Cloudflare provides a free HTTPS `pages.dev` address. No domain purchase is needed.

Cloudflare rebuilds the site whenever changes are pushed to GitHub. To add a recipient, copy one of the directories in `winners/`, then add its entry to `winners/index.html` and the home-page cards.

## Before cancelling WordPress

The current public recipient photos and logo have been copied into `assets/`, so this site does not load content from WordPress. Keep the WordPress site online until the Cloudflare version has been checked and published.
