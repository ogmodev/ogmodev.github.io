# ogmodev.github.io

Organization site for [OGMO](https://ogmo.dev), served at `https://ogmo.dev`.

This repository owns the `ogmo.dev` custom domain. Every other `ogmodev` repository that
publishes GitHub Pages without its own custom domain is served under this domain at
`https://ogmo.dev/<repository>/`. For example, the optimizer payload is at
`https://ogmo.dev/ogmo/select.json`. Do not set a custom domain on product repositories.

DNS for `ogmo.dev` is managed in Cloudflare: apex A/AAAA records point at GitHub Pages and
`www` is a CNAME to `ogmodev.github.io`. All records are DNS-only (not proxied) so that GitHub
can issue the certificate.
