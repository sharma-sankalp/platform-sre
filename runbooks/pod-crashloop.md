# CrashLoopBackOff Runbook

## Symptoms

- Pod status: CrashLoopBackOff
- Frequent container restarts

---

## Investigation

- kubectl describe pod
- kubectl logs
- Check readiness and liveness probes
- Review resource limits
- Verify mounted secrets and ConfigMaps

---

## Recovery

- Correct application configuration
- Fix environment variables
- Redeploy workload
- Verify pod health
