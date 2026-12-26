# Redis Caching

- Always set a TTL; unbounded cache entries become stale data.
- Cache at the slowest layer you control, not everywhere at once.
- Use key prefixes per service to avoid collisions.
- Plan for cache misses: the database must survive a cold cache.
- Monitor hit rate and evictions, not just memory usage.
