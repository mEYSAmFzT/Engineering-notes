# Linux Essentials

- `systemctl status <service>` and `journalctl -u <service> -f` are the first stop for service problems.
- `ss -tulpn` shows listening ports and the processes behind them.
- `df -h` and `du -sh /*` find where disk space went.
- Check `free -h` and `vmstat 1` before blaming the application for slowness.
- Keep file permissions least-privilege: `chmod 600` for keys and secrets.
