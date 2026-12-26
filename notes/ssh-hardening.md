# SSH Hardening

- Disable password login; use key-based authentication only.
- Set `PermitRootLogin no` and use a named user with sudo.
- Restrict access with `AllowUsers` where practical.
- Keep the system patched; OpenSSH updates fix real vulnerabilities.
- Use `~/.ssh/config` aliases instead of long, error-prone commands.
