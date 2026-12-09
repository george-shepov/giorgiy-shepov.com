# Giorgiy-Shepov.com alias

Legacy career-site alias for Giorgiy Shepov. The canonical full résumé is at
[`giorgiy.org`](https://giorgiy.org); this hostname permanently redirects there.

This repository is intentionally separate from
[`george-shepov/giorgiy.org`](https://github.com/george-shepov/giorgiy.org):

- **Giorgiy.org** serves recruiters, hiring managers, and engineering opportunities.
- **Portfolio.giorgiy.org** presents LODEX Software, products, reusable components, services, and case studies.

This domain remains as a redirect alias with its own release manifest and
rollback symlink.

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
