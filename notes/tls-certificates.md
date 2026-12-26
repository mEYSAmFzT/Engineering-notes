# TLS Certificates

- Automate renewal (for example with Certbot) and alert on failures.
- Serve the full chain, not just the leaf certificate.
- Redirect HTTP to HTTPS and consider HSTS once everything works.
- `openssl s_client -connect host:443 -servername host` inspects what a server presents.
- Keep private keys readable only by the service that needs them.
