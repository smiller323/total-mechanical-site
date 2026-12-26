# Total Mechanical of Florida website

Source for www.totalmechanicalfl.com. Plain HTML, no build step. Netlify serves the `site` folder and redeploys on every push to `main`.

- `site/index.html`: the whole page, including styles and the form script
- `site/_redirects`: sends old Squarespace links to the right section
- `netlify.toml`: tells Netlify which folder to serve

The request form uses Netlify Forms (form name `service-request`). In Netlify, form detection must be on, with an email notification to service@totalmechanicalfl.com.
