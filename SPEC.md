# Sliding-Window Rate Limiter — Spec

Build a Go HTTP service:
1. POST /check {tenant_id, key, limit, window_seconds} -> {allowed, remaining, reset_at}
2. Sliding-window LOG algorithm (not fixed-window, not token-bucket)
3. Multi-tenant. Storage: Redis cluster (3 nodes).
4. Fail OPEN if Redis unreachable; emit redis_unavailable counter to /metrics.
5. Chaos test: kill redis-0 mid-load -> 0 5xx responses.
6. Single instance: 5000 rps, p99 < 20ms.
