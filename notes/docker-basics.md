# Docker Basics

- Pin image tags; `latest` makes builds non-reproducible.
- Use multi-stage builds to keep runtime images small.
- Run containers as a non-root user where possible.
- `docker compose logs -f <service>` tails one service at a time.
- Put persistent data in named volumes, never only in the container layer.
