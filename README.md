# Narendra Mankena — Data Analyst Portfolio

A responsive, single-page portfolio site built with plain HTML, CSS, and JavaScript. It has no build step or package dependencies.

## Preview locally

Open `index.html` in a browser. The résumé and portrait are stored in `assets/`.

## Before publishing

- Confirm the CGPA to use, since the résumé lists both 7.80/10 and 7.96/10.
- Review all dates, project descriptions, metrics, and contact details.
- This site links to the résumé PDF in `assets/`. Anyone who can access the published site will be able to download that PDF, including the contact details printed in it.
- Replace the project GitHub profile link with a direct repository link if the project is published there.

## Deploy to Vercel

This is a static HTML/CSS/JavaScript site and does not need a build step. Vercel can publish it directly.

### Quick first deployment

1. Sign in to Vercel.
2. Open [Vercel Drop](https://vercel.com/drop) and upload this portfolio folder.
3. Choose a project name and deploy.
4. Open the Vercel URL and check the page, portrait, résumé download, and mobile layout.

### Automatic deployments for future updates

1. Create a GitHub repository and put the contents of this folder at the repository root.
2. In Vercel, choose **Add New → Project** and import that GitHub repository.
3. Use **Other** as the framework preset. Keep the site root as the project root and leave the build command empty.
4. Deploy. Vercel will create a live URL and automatically deploy future pushes to the production branch; pushes to other branches can get preview deployments.

Vercel sites are public. The résumé PDF in `assets/` includes the contact details printed on it, so remove that file and its button from `index.html` if you do not want the PDF downloadable on the public site.
