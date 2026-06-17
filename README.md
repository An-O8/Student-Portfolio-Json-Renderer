# Student Portfolio JSON Renderer

A single-page student portfolio website that renders its visible content from a static JSON file.

## Project Structure

- `index.html` - Main website shell, styles, and JavaScript renderer.
- `data.json` - Student profile data, UI labels, navigation, portfolio sections, certificates, contact details, and resume content.

## Features

- Dynamic content rendering from `data.json`
- No hardcoded visible portfolio copy in the HTML
- Responsive student portfolio layout
- Sections for academics, clubs, achievements, projects, certificates, skills, blog, testimonials, contact, and WordPress customisations
- Dark mode toggle
- Certificate preview modal
- Resume text download

## Run Locally

Because the page loads `data.json` using `fetch()`, run it through a local server.

```powershell
python -m http.server 8000
```

Then open:

```text
http://localhost:8000
```

## Updating Student Data

Edit `data.json` to change the portfolio content. The website will automatically render the updated JSON values into the UI.

Useful top-level sections include:

- `meta`
- `ui`
- `nav`
- `hero`
- `about`
- `academics`
- `clubs`
- `video`
- `achievements`
- `projects`
- `certificates`
- `resume`
- `skills`
- `blog`
- `testimonials`
- `contact`
- `wordpress`

## Deployment

Upload or deploy these files together:

```text
index.html
data.json
README.md
```

Both `index.html` and `data.json` must be in the same folder so the website can load the JSON data correctly.
