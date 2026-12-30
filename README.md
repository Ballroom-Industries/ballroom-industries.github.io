# ballroomindustries.ca

1-page **Proof of Engine** site for [Ballroom Industries](https://ballroomindustries.ca).

## Design Principles

- **Zero dependencies, zero JS, zero trackers:** Pure semantic HTML and modern CSS.
- **Native light/dark support:** Respects system `color-scheme` with WCAG AA contrast.
- **Automated deployment:** Deployed to GitHub Pages via [`.github/workflows/deploy.yml`](.github/workflows/deploy.yml).

## Local Preview

```bash
python3 -m http.server 8080
```

Then open `http://localhost:8080`.

## Cloudflare DNS Setup (`ballroomindustries.ca`)

Point the apex domain and `www` subdomain to GitHub Pages (set Proxy status to **DNS only** while GitHub provisions the TLS certificate):

| Type | Name | Content |
| :--- | :--- | :--- |
| `A` | `@` | `185.199.108.153` |
| `A` | `@` | `185.199.109.153` |
| `A` | `@` | `185.199.110.153` |
| `A` | `@` | `185.199.111.153` |
| `CNAME` | `www` | `ballroom-industries.github.io` |
