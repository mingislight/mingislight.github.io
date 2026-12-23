# Ming Chu • mingislight.com

Personal Jekyll site for GitHub Pages. The profile, page layout, selected papers, latest posts and project collection adapt [al-folio v0.14.6](https://github.com/alshedivat/al-folio/tree/v0.14.6) to a custom lightweight theme. See LICENSE-al-folio.txt. The site uses native Liquid templates instead of upstream plugins requiring a separate deployment workflow. Inter and Source Serif 4 are served locally with their OFL licenses.

## Preview

With Ruby and Bundler installed, run `bundle install` then `bundle exec jekyll serve`. Visit http://localhost:4000/. For a production build run `JEKYLL_ENV=production bundle exec jekyll build`. Keep the existing CNAME, post filenames, feed and contact form action. The live contact form submits to Formspree.

## Update content

- Home biography and profile settings live in index.md. Edit the navigation in _includes/nav.html.
- Add a case study under _projects with a unique importance number. The first three appear on the homepage.
- Edit the publication in _includes/paper.html. To publish your own writing, create _posts and add YYYY-MM-DD-title.md with title and layout: post in YAML front matter. The homepage shows the latest three entries.
- Update cv.md and assets/Ming-Chu-CV.pdf together. Print the CV page to US Letter PDF with headers and footers off.
- Review all case studies before publication. Keep unpublished data and clinical screenshots out of the repository.
- Confirm mobile and desktop layout, internal links, CV, RSS and canonical URLs before merging.
