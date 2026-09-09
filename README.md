# evanova.cloud

Public identity and privacy pages for **Eva Nova Email Triage**, a private single-user application.

This repository contains no mailbox data, OAuth credentials, private service URLs, analytics, forms, or executable client-side code.

## Local check

From the repository root:

```sh
python3 -m http.server 8080
```

Open `http://localhost:8080/`, `/privacy/`, and `/terms/`.

## Publishing

GitHub Pages serves the repository from the `main` branch root. `CNAME` binds the site to `evanova.cloud`; the domain's DNS records must point to GitHub Pages. HTTPS enforcement should be enabled after DNS validation completes.
