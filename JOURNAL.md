# Journal

## Week 7 — Issue selection

**Issue link:** https://github.com/ascherj/pathreview/issues/130

**Issue title:** `docker-compose.yml` doesn't set memory limits for the LLM proxy service, causing OOM kills on 8GB machines

**Tier:** [ ] Tier 1  [ ] Tier 2  [x] Tier 3

**Problem summary:**
The dev `docker-compose.yml` defines resource limits for the `db`, `redis`, and `vector-db`
services but has no equivalent limit for the LLM proxy container. On machines at the
project's stated 8 GB RAM minimum, an unbounded proxy process can consume all available
memory and trigger the OS to OOM-kill other containers (most often Postgres or Chroma),
which surfaces to contributors as random, hard-to-diagnose service crashes during normal
use rather than a clear proxy error. A correct fix adds a `deploy.resources.limits.memory`
entry for the proxy service sized appropriately for 8 GB hosts, consistent with the limits
already set on the other three services, so the failure mode becomes a contained,
predictable limit instead of a host-wide memory exhaustion. This affects `docker-compose.yml`
and, by extension, local dev setup reliability described in `docs/SETUP.md`.

**Branch name:** chore/130-docker-compose-memory-limits

**Setup confirmation:** [x] App runs locally at localhost:5173

**Cohort ledger:** [ ] Issue added to cohort ledger
