# Disk Space Runbook

## Symptoms

- Disk usage exceeds threshold
- Pods fail to write data
- Node pressure warnings

---

## Investigation

- df -h
- du -xh
- Identify large files
- Review log growth

---

## Recovery

- Clean temporary files
- Rotate logs
- Expand storage
- Verify available space
