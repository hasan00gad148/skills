---
name: infra-devops-observability
description: Design and operate CI/CD pipelines, GitOps/Kubernetes platforms, cloud networking/TLS, OpenTelemetry observability, SLIs/SLOs, and end-to-end performance engineering. Use for deployment strategies, K8s architecture, DNS/LB/zero-trust networking, monitoring/alerting, profiling, or load testing.
---

# Infrastructure, DevOps, Networking & Observability

Consolidated from `deployment-engineer`, `deployment-pipeline-design`, `kubernetes-architect`, `network-engineer`, `observability-engineer`, and `performance-engineer`.

## 1. Safety Guardrails
- **No blind production changes:** Require staging validation, approval gates, explicit rollback plans, and secrets/IAM verification before production rollouts.
- **No sensitive data in telemetry:** Never log secrets, tokens, or raw PII.
- **No unapproved prod load tests:** Run k6/Locust/Gatling against staging or with explicit safeguards and abort triggers.

## 2. CI/CD Pipelines & Progressive Delivery
- **Standard stage flow:** `Source → Build (once, immutable artifact) → Fast Checks/Tests + Security Scans (SAST/DAST/Trivy/SBOM) → Staging → E2E/Smoke → Approval Gate → Prod Rollout → Post-Deploy Verify → Auto-Rollback`.
- **Pipeline hygiene:** Fail fast (lint/unit before heavy builds), parallelize independent jobs, cache dependencies, sign images (Sigstore/SLSA), never hardcode secrets (Vault / External Secrets / Sealed Secrets).
- **Delivery strategies:**
  - *Rolling update:* Default, zero downtime with `readinessProbe` + graceful shutdown + `maxSurge`/`maxUnavailable`.
  - *Blue-Green:* Instant switchover & rollback; temporary 2× infra cost. Best for high-risk cuts.
  - *Canary / Progressive (Argo Rollouts / Flagger):* Step traffic weights (`10% → 25% → 50% → 100%`) gated on live error rate/latency metrics.
  - *Feature flags:* Decouple deploy from release for instant kill switches and A/B tests.
- **DORA metrics:** Track deployment frequency, lead time, change failure rate, and MTTR.

## 3. Kubernetes, GitOps & Containers
- **OpenGitOps (ArgoCD / Flux v2):** Declarative, versioned in Git, pulled automatically, continuously reconciled. Use Helm/Kustomize overlays and app-of-apps / env-promotion branches.
- **Containers:** Multi-stage builds, distroless/minimal bases, non-root UID, pinned digests, vulnerability scanning, explicit `requests`/`limits` (QoS classes).
- **Platform security & tenancy:** Pod Security Standards (`restricted`/`baseline`), namespace isolation + RBAC + ResourceQuotas, NetworkPolicies (default deny), policy-as-code (OPA/Gatekeeper/Kyverno), runtime detection (Falco).
- **Scaling & resilience:** HPA (CPU/mem), KEDA (queue/event-driven), VPA/right-sizing, Velero backups + tested restore, KubeCost/OpenCost for bin-packing and spot/reserved FinOps.

## 4. Cloud Networking, TLS & Zero-Trust
- **Layer-by-layer troubleshooting:** Test systematically L1/L2 → IP/routing/NAT/SG → TCP/UDP (`ss`, `mtr`, `iperf3`, `tcpdump`) → DNS (`dig`, authoritative chain, split-horizon) → TLS (`openssl s_client`, cert chain/expiry) → App (`curl -v`, flow logs).
- **Load balancing & ingress:** L4 (NLB) vs. L7 (ALB/Envoy/Traefik/Gateway API/Nginx), global geo-routing/failover, CDN edge caching + HTTP/2 & HTTP/3 (QUIC).
- **Security:** Zero-trust identity-based access, micro-segmentation, WAF + DDoS rate limiting, automated TLS renewal (Let's Encrypt/ACM) and mTLS east-west (Istio/Linkerd/Cilium eBPF).

## 5. Observability, SLIs/SLOs & Alerting
- **Vendor-neutral pipeline:** Standardize on **OpenTelemetry** (auto-instrumentation + OTel Collector) exporting metrics (Prometheus/VictoriaMetrics), logs (Loki/ELK via Fluent Bit), and traces (Jaeger/Tempo/Honeycomb) with **correlated trace IDs**.
- **Control cost & cardinality:** Avoid unbounded labels (user IDs, raw URLs) in metrics; use tail/head trace sampling and tiered retention for logs.
- **SLIs, SLOs & alerts:**
  - Anchor alerts to **user-facing SLOs and error-budget burn rates** (symptom-based), not noisy CPU spikes.
  - Pair every paging alert with a **runbook**, severity level, and clear mitigation; run blameless postmortems focused on systemic fixes.

## 6. End-to-End Performance Engineering
- **Measure → Isolate → Optimize → Guard:**
  1. Establish baselines (RUM/Core Web Vitals: LCP/CLS/INP; backend RED + p50/p95/p99).
  2. Profile the real bottleneck: CPU flame graphs, heap/GC leaks, I/O & network waits, DB query plans, or distributed trace critical path.
  3. Apply highest-ROI fix (algorithm/N+1, caching layers with proper invalidation, bundle splitting/critical CSS, pooling, async/batching, HTTP compression).
  4. Lock in **performance budgets** and CI regression gates (`k6`/Playwright/Lighthouse).

## Key Companion Skills
- CI/CD templates & GitOps: `github-actions-templates`, `gitlab-ci-patterns`, `gitops-workflow`
- Monitoring & SLOs: `grafana-dashboards`, `prometheus-configuration`, `slo-implementation`, `observability-monitoring-monitor-setup`
- Service mesh & benchmarks: `istio-traffic-management`, `service-mesh-expert`, `service-mesh-observability`, `benchmark-checklist`
