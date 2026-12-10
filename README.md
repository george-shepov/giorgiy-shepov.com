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

Production deployment uses [`deploy-giorgiy-static.yml` in `george-shepov/deploy`](https://github.com/george-shepov/deploy/blob/main/.github/workflows/deploy-giorgiy-static.yml): select site `alias` and provide this repository's immutable source SHA. The central workflow uses the deploy repo's VPS secrets and writes an independent release under `/srv/www/giorgiy-shepov.com`. Dispatch it with a previous immutable SHA to roll back. The shared-edge workflow verifies the public redirect and release identity.
