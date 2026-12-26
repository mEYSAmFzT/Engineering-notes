# DNS Troubleshooting

- `dig example.com` shows the records a resolver actually returns.
- `dig @1.1.1.1 example.com` bypasses the local resolver for comparison.
- Low TTLs before a migration make cutovers and rollbacks faster.
- Check both A and AAAA records; a stale IPv6 record breaks clients silently.
- `dig +trace` follows delegation from the root when answers look wrong.
