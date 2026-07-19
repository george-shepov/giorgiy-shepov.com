# Giorgiy-Shepov.com

Career-focused website for Giorgiy Shepov.

This repository is intentionally separate from
[`george-shepov/giorgiy.org`](https://github.com/george-shepov/giorgiy.org):

- **Giorgiy-Shepov.com** serves recruiters, hiring managers, and engineering opportunities.
- **Giorgiy.org** presents LODEX Software, products, reusable components, services, and case studies.

The sites share a visual language and cross-link to each other, but they do not
publish duplicate homepages.

## Technology

The career site is deliberately small and portable: semantic HTML, responsive
CSS, no client-side framework, no tracking dependency, and no build step.

## Local preview

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Deployment

The files can be served directly by Nginx, GitHub Pages, Netlify, or any static
host. DNS and production deployment are managed separately from this repository.
