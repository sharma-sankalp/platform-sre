# Service Outage Runbook

## Symptoms

- Service unavailable
- High error rates
- Health checks failing
- Customer reports

---

## Investigation

1. Review monitoring dashboards
2. Check recent deployments
3. Inspect application logs
4. Verify infrastructure health
5. Review Kubernetes events

---

## Recovery

- Roll back deployment if required
- Restart unhealthy workloads
- Restore failed infrastructure
- Validate application health

---

## Verification

- Health endpoint returns 200
- Error rate returns to baseline
- Customer impact resolved

---

## Escalation

Escalate to Platform Engineering if service cannot be restored within the defined incident response time.
