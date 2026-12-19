# Project Structure

## Recommended GitHub Layout
```text
Fitness-Community-Platform/
├── README.md                 # Project landing page and overview
├── .gitignore                # Excludes generated, private, and local files
├── CONTRIBUTING.md            # Repository workflow
├── LICENSE                   # Only if a license is selected
├── docs/                     # Project and technical documentation
├── web-app/                  # Application source code
├── database/                 # Schema and sanitized SQL resources
├── assets/                   # Images and static assets
├── references/               # Books/research resources, if permitted
└── media/                     # Presentation and demo links/files
```

## Organization Guidelines
- Keep source code in a clearly named application folder.
- Keep SQL schema and safe seed data in the database folder.
- Use descriptive filenames for images and screenshots.
- Keep documentation in `docs/`.
- Avoid committing extracted duplicate copies of large archives.
- Do not upload secrets, private data, or copyrighted books unless you have permission to redistribute them.
- If media is too large, link to it or attach it to a GitHub Release rather than storing it in the main Git history.
