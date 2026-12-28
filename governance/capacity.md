# SW-01 · Diagnose before expanding

**Draft · 2026-12-26 · Applies to** planned capacity decisions for a slow online service.

**Decision** — Compare peak and normal traffic, latency, errors and resource saturation. Identify the bottleneck. Test a targeted change against the same workload and service target before committing to permanent expansion. Compare operating cost and measured resource use per successful request as well as totals.

**Exception** — Expansion may be justified when measured demand exceeds capacity and testing confirms the benefit. During an outage, follow the authorized recovery plan first.

**Recheck** after changes in traffic mix, architecture or service targets. Faster responses alone do not establish energy savings.

**Basis** — [Google SRE, The Four Golden Signals](https://sre.google/sre-book/monitoring-distributed-systems/) supports the monitoring inputs. The comparison is project guidance under the [core](../GUARDRAILS.md). Test with Software in the [case set](../evaluations/scenarios.json).
