# Nginx Reverse Proxy

- Pass `proxy_set_header Host $host;` so the upstream sees the real host.
- Forward client IPs with `X-Forwarded-For` and `X-Real-IP`.
- Set `client_max_body_size` explicitly if uploads are expected.
- Always run `nginx -t` before reloading.
- Use `proxy_http_version 1.1;` with `Upgrade` headers for WebSockets.
