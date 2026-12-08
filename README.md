<div align="center">
Kriti Behl
Software Engineer · AI Agent Infrastructure · Backend · Reliability

Meta Production Engineering Fellow (Meta × MLH) · M.S. Computer Science, University of Florida (GPA 3.8)<br> 📍 Chicago, IL · Open to relocation across the U.S.

Temporal Go SDK Azure SDK Women Techmakers

<table><tr> <td align="center"><b>7</b><br><sub>merged Temporal PRs</sub></td> <td align="center"><b>13 / 13</b><br><sub>injected failures contained<br>AgentGrid</sub></td> <td align="center"><b>+228%</b><br><sub>p95 regression caught<br>DetTrace</sub></td> <td align="center"><b>+333%</b><br><sub>p95 spike caught<br>KubePulse</sub></td> </tr></table> </div>
🔓 Open Source
Temporal Go SDK — 7 merged PRs. Concurrency and correctness fixes (#2200 goroutine leak, #2298 future chaining, #2639 legacy queries) and external storage for large query results (#2459).
Azure SDK for Go. Merged errors.Join retry fix (#26051); W3C Trace Context support in review (#26106).
🛠️ Projects
AgentGrid — AI agent pipeline with an eval gate and per-stage metrics. On a 14-case adversarial benchmark it contained 13/13 injected failures vs 0/13 ungated (gate and corpus co-designed; latency and cost modeled).
DetTrace — OpenTelemetry trace-regression gate for CI, shipped as a GitHub Action. Caught a checkout p95 regression of 43 ms → 141 ms and reports undersampled cohorts as INCONCLUSIVE, not PASS.
KubePulse — 4-layer release-safety gate that caught a +333% p95 spike while every Kubernetes readiness probe stayed green.
Faultline — 58-test failure-injection framework for Celery/BullMQ. Showed fencing alone still double-charged after a mid-call worker kill; idempotency fixed it.
💼 Experience

Meta × MLH — Production Engineering Fellow · June – September 2026

Deployed a three-service NGINX–Flask–MariaDB application on Linux with Docker Compose, TLS, internal networking, and persistent storage; automated test-gated deployments with GitHub Actions and SSH.
Found that load tests bypassed MariaDB; added a database-backed validation endpoint and verified 1,000 requests at concurrency 10 with zero failures across the three-service path (controlled test).
Diagnosed a severe Linux slowdown as concurrent system-CPU and disk-I/O pressure (near-zero CPU idle) under a controlled workload.
Built Bash/Python automation for log analysis across a 237MB dataset, extracting 2.9M+ unique source IPs and HTTP status-code distributions.
🧰 Stack

Python Go C++ TypeScript Kubernetes OpenTelemetry LangGraph MCP Linux PostgreSQL Docker Terraform AWS

<div align="center">

Email LinkedIn Portfolio

</div>
